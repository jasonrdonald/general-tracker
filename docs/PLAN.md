# Expense Tracker for Android: Analysis & Build Plan

## 1. What the existing database contains

Source: the `day-to-day-expenses` SQLite backup (Android app DB, `user_version` 21).

### Tables

| Table | Rows | Purpose |
|---|---|---|
| `profile` | 3 | Expense "books": profile_id, name, purpose, info, default flag, avatar key |
| `account` | 3 | One account per profile (name, bank, colour, opening balance = 0) |
| `category_table` | 81 | category_id, name key (e.g. `eating_out`), `category_type` (0 = income, 1 = expense), `is_custom_category` |
| `transaction_table` | 4,198 | date, name, amount, category_id, description, from_account / to_account, `type` (0 = credit, 1 = debit) |
| `cf_details` | 84 | Monthly cash-flow cache per account (net, carried-forward, credit, debit), kept up to date by three large triggers |
| `notes` | 1 | Test note, can be ignored |
| `android_metadata` | 1 | Locale |

### Profiles

| Profile | Account | Transactions | Date range | Total spend |
|---|---|---|---|---|
| Primary Profile (personal) | Primary Account (id 1) | 4,047 debits + 68 credits | Jul 2021 to Dec 2026 | ≈ ₹39.7 L |
| BigTicketExpenses | BigTicket (id 2) | 15 debits | Apr 2026 to Oct 2026 | ≈ ₹2.7 L |
| RealEstate | LandAccount (id 3) | 68 debits | Dec 2025 to Oct 2026 | ≈ ₹42.0 L |

### Encoding rules (needed for import)

- **Amounts** are integers scaled ×10,000 (`2000000` = ₹200.00). Every value is a multiple of 100, so dividing by 100 gives exact **paise** with no loss.
- **Dates** are `YYYY-MM-DD` text, and all 4,198 are valid. There is no time of day.
- **Direction:** debit (`type=1`) uses `from_account`, credit (`type=0`) uses `to_account`. There are no transfers between accounts (no row has both).
- **Categories** are stored as resource-style keys (`petrol_gas`, `bills_and_utilities`), which need display labels. There are 8 income and 72 expense categories, plus one custom category (`⛪Church`). All 81 are used.
- **`name`** is the payee or item ("Car Petrol", "Snacks", "Groceries"): 1,332 distinct values, very repetitive. This is useful for autocomplete and category prediction. `description` is filled in on only 204 rows.

### Data quirks the importer must handle

1. **"Reset Monthly Balance" entries:** 65 of the 68 credits in the personal profile are synthetic "paycheck" credits equal to that month's spend (≈ ₹38.8 L in total). They zero the monthly balance and are **not real income**. Flag them as `ADJUSTMENT` and leave them out of income reports. Only 3 credits are real (a gift, a refund and an insurance payout).
2. **3 orphaned credits** have `category_id = 0`, which does not exist (2021-07-13, 2021-08-31, 2021-09-30). Map them to an "Uncategorized income" category.
3. **3 possible duplicates** have the same date, name and amount (2022-12-28 Bike Petrol, 2023-01-14 Coffee, 2026-03-29 Car Petrol). Import them, but list them in the import report for review.
4. **`cf_details` and its triggers** are a derived cache. Don't import them; compute balances and monthly totals with queries.
5. `other_bank_indicator` is `NULL` or `'n'` on every row, so it can be dropped.

## 2. Target app: scope

**Must have (v1)**
- Import the legacy `.db` backup (one tap, with a reconciliation report).
- Profiles: switch, create, edit and archive (the 3 existing ones plus any new ones).
- Quick add of an expense or income: amount, name, category, date, note. Name autocomplete suggests the category and last amount from history.
- Category management: rename, icon, colour, hide, and add custom categories (income or expense).
- Transaction list: by month, search, filters (profile, category, date range, amount range), edit, delete, duplicate.
- Reports (see §5).
- Reminders for recurring payments, detected from history (see [REMINDERS.md](REMINDERS.md)).
- Backup and restore (local file and Google Drive via SAF), and CSV export.

**Later (v2)**
- Budgets per category and profile with alerts.
- Multiple accounts per profile and transfers between them (the schema already supports this).
- Home-screen widget for quick add, and a quick-settings tile.
- Receipt photo attachment.
- Biometric app lock.

## 3. Technology

| Concern | Choice | Why |
|---|---|---|
| Language / UI | Kotlin + Jetpack Compose (Material 3) | Current Android standard, fast to build forms and lists |
| Architecture | MVVM + unidirectional state (ViewModel → `StateFlow`) with a repository layer | Testable, simple |
| Storage | Room (SQLite) | Typed DAOs, migrations, `Flow` queries for live reports |
| DI | Hilt | Standard with ViewModels and WorkManager |
| Charts | Vico (Compose-native) | Bar, line and column charts. Donut can be a small custom Canvas composable |
| Background | WorkManager | Scheduled auto-backup, recurring transactions |
| Preferences | DataStore | Active profile, currency, theme |
| Files | Storage Access Framework (`OpenDocument` / `CreateDocument`) | Import the backup and export CSV or PDF without storage permissions |
| PDF reports | `android.graphics.pdf.PdfDocument` | No dependency needed |
| Min SDK | 26 (Android 8.0) | Covers about 97% of devices, with java.time available |

## 4. New data model (Room)

Keep it close to the legacy model so import is a straight mapping, but clean it up:

```text
profile(id PK, name, purpose, notes, avatar, color, is_default, is_archived, created_at)
account(id PK, profile_id FK, name, bank, color, opening_balance_paise, is_default)
category(id PK, legacy_id UNIQUE NULL, key, display_name, kind{INCOME,EXPENSE},
         icon, color, parent_id NULL, is_custom, is_hidden, sort_order)
txn(id PK, legacy_id UNIQUE NULL, profile_id FK, account_id FK, category_id FK,
    kind{EXPENSE,INCOME,TRANSFER,ADJUSTMENT}, amount_paise INTEGER CHECK(>0),
    date TEXT 'YYYY-MM-DD', name, note, to_account_id NULL,
    created_at, updated_at)
  INDEX (profile_id, date), INDEX (category_id), INDEX (name)
recurring_rule(...)   -- v2
budget(profile_id, category_id NULL, month 'YYYY-MM', limit_paise)   -- v2
```

Decisions:
- **Money is stored as `Long` paise.** Never use floating point.
- **`profile_id` is stored on `txn` directly**, so reports don't need a join through `account`.
- **`kind = ADJUSTMENT`** holds the "Reset Monthly Balance" rows. They count towards running balances but are excluded from income and expense reports.
- **`parent_id` on category** allows optional grouping (for example Transport containing petrol_gas, car, bike, taxi, toll, bus and train). This makes roll-up reports readable when there are 72 fine-grained expense categories.
- **No triggers.** Monthly totals come from `GROUP BY substr(date,1,7)` queries, which stay fast at this size (about 1,000 rows a year).
- **`legacy_id`** makes the import idempotent: re-importing a newer backup only adds new rows (upsert on `legacy_id`).

## 5. Reporting

All reports are scoped by **profile** (or "All profiles") and by **period** (month, quarter, year, custom), and leave out `ADJUSTMENT` rows by default.

1. **Dashboard:** this month's spend vs last month and the 12-month average, top 5 categories, recent transactions, a quick-add button.
2. **Category breakdown:** a donut chart plus a ranked list with % of total. Tap to drill into the transactions. Toggle between parent group and fine category.
3. **Monthly trend:** stacked bars of spend per month over 12 or 24 months, with an optional category filter.
4. **Year over year:** each month vs the same month last year (the data covers 2021–2026).
5. **Payee / item report:** top names by count and amount ("Car Petrol", "Lunch @ Office" and so on), with average price over time, which is useful for fuel and groceries.
6. **Profile comparison:** totals per profile. For RealEstate and BigTicket, a running total ("project cost so far") instead of a monthly view.
7. **Calendar heatmap:** daily spend intensity.
8. **Budget vs actual** (v2).
9. **Export:** CSV of any filtered list, and a PDF monthly or annual statement.

## 6. Legacy import: how it works

1. The user picks the backup file through SAF. The app copies it to cache and opens it **read-only** with `SQLiteDatabase.openDatabase(..., OPEN_READONLY)`, which needs no Room and runs no triggers.
2. Validate: the required tables and columns exist, and `user_version` is read and logged.
3. Map in one Room transaction:
   - profile → profile, account → account (same ids as `legacy_id`).
   - category → category: key preserved, `display_name` from a key → label map (`eating_out` → "Eating out"), icon and colour from a built-in table, custom categories kept as they are.
   - txn → `amount_paise = amount / 100`; `profile_id` from the account; `kind` = EXPENSE when type=1, INCOME when type=0, ADJUSTMENT when type=0 and name = "Reset Monthly Balance" (configurable rule); `category_id = 0` goes to "Uncategorized income".
4. **Reconciliation report** shown after import: rows read, imported and skipped; totals per profile per type compared before and after (they must match to the paisa); the orphan and duplicate lists.
5. Importing the same file again changes nothing, and a newer backup adds only the new rows.

## 7. Screens

```text
Bottom nav:  Home | Transactions | Reports | Settings
Top bar:     Profile switcher (avatar chip) on every tab
FAB:         Add transaction (bottom sheet)

Add/Edit sheet: [Expense|Income] toggle → amount keypad → name (autocomplete)
                → category grid (recent first) → date (defaults to today) → note → Save
Settings: Profiles, Accounts, Categories, Import legacy backup, Backup/Restore,
          Export CSV, Currency/format, Theme, App lock (v2)
```

## 8. Milestones

| # | Milestone | Deliverable | Rough effort |
|---|---|---|---|
| 0 | Project setup | Gradle (version catalog), Compose, Hilt, Room, CI build on GitHub Actions, lint and ktlint | 0.5 day |
| 1 | Data layer | Room entities, DAOs, repository, migrations; unit tests for queries | 1–2 days |
| 2 | Legacy importer | SAF pick, mapper, reconciliation report; tests on a **synthetic** fixture DB with the same schema (no personal data in the repo) | 1–2 days |
| 3 | Core UI | Profile switcher, transaction list with month sections, add/edit sheet with autocomplete, search and filters | 3–4 days |
| 4 | Categories & profiles management | CRUD screens, icons and colours, grouping | 1–2 days |
| 5 | Reports | Dashboard, category donut, monthly trend, YoY, payee report, profile comparison | 3–4 days |
| 5b | Reminders | Recurring-payment reminders detected from history, notifications, auto-match, upcoming commitments. See [REMINDERS.md](REMINDERS.md) | 2–3 days |
| 6 | Backup / export | Room DB file backup and restore, CSV export, PDF statement, WorkManager auto-backup | 1–2 days |
| 7 | Polish & release | Dark theme, empty states, accessibility, R8, signed APK/AAB, sideload or Play internal testing | 1–2 days |
| 8 | v2 | Budgets, widget, transfers, app lock | later |

## 9. Testing & verification

- **Importer:** compare totals per profile and per month against direct SQL run on the source DB. Expected figures: personal profile 4,047 debits ≈ ₹39,66,293; BigTicket 15 debits ≈ ₹2,71,475; RealEstate 68 debits ≈ ₹42,04,998.
- **DAO tests:** in-memory Room for report queries (month grouping, ADJUSTMENT excluded).
- **UI tests:** Compose tests for the add flow and the profile switch.
- **Privacy:** the real backup is **never committed**. Add `*.db` and `*backupfile*` to `.gitignore`.

## 10. Open questions for you

1. Should "Reset Monthly Balance" credits be hidden from reports (recommended), or do you want a "carry-forward balance" view like the old app?
2. Currency fixed to INR (₹, lakh/crore grouping), or configurable?
3. Keep all 72 expense categories flat, or group them into about 12 parent groups for reports?
4. Distribution: personal APK sideload, or the Play Store (internal testing track)?
5. Should new entries keep going into one account per profile, or do you want multiple accounts (cash, card, bank) per profile?
