# Reminders: feature design

Reminders for recurring payments (rent, bills, insurance, subscriptions, fees, birthdays), detected from history and editable by the user. This moves "recurring transactions" from v2 into v1 (see [PLAN.md](PLAN.md), milestone 5b).

## 1. What was found in the legacy data

Running a detector over the 4,198 legacy transactions turned up candidates at every cadence:

| Cadence | Examples (generic) |
|---|---|
| Monthly | Rent, milk delivery, home-loan EMI, broadband, software subscription, medicine refill |
| Every 2 months | Electricity bill (bi-monthly billing) |
| ~45 days | Cooking-gas cylinder |
| Quarterly / term | Internet bill, school term fees |
| Half-yearly | Car / two-wheeler service, water-purifier service, health check-up |
| Yearly | Vehicle insurance (×3), mobile annual plans, tax filing, annual subscriptions, birthdays, festivals |
| Every N days | Prepaid plans with odd validity (336 days) |

It also showed that **reminders catch gaps**: several yearly payments had no renewal logged for the current cycle, and a monthly EMI stopped being logged after two months. The detector reports these as "missed / overdue?" for the user to confirm.

The personal list for review is kept outside git (`private/reminders-review.md`).

## 2. Data model (Room)

```text
reminder(
  id PK, profile_id FK, category_id FK NULL,
  title, expected_amount_paise NULL, amount_is_estimate BOOL,
  kind {BILL, SUBSCRIPTION, INSURANCE, FEE, LOAN_EMI, SERVICE, BIRTHDAY, FESTIVAL, TASK},
  schedule_type {MONTHLY_DAY, EVERY_N_MONTHS, YEARLY_DATE, EVERY_N_DAYS, WEEKLY, ONE_OFF},
  schedule_value TEXT,        -- e.g. "day=5", "n=2;day=12", "month=9;day=23", "n=336"
  anchor_date TEXT,           -- last paid / start date; next due is computed from this
  lead_days INT,              -- notify N days before
  match_pattern TEXT NULL,    -- name keywords used to auto-match a logged txn
  source {USER, DETECTED}, confidence REAL NULL,
  is_active BOOL, created_at, updated_at)

reminder_occurrence(
  id PK, reminder_id FK, due_date TEXT,
  status {UPCOMING, DUE, PAID, SKIPPED, SNOOZED, MISSED},
  txn_id FK NULL,             -- the transaction that settled it
  snoozed_until TEXT NULL)
```

- `next_due` is computed from `anchor_date` and the schedule. A paid occurrence moves the anchor forward, so the reminder follows the real payment date. For example, rent paid on the 7th instead of the 5th doesn't make the next month look late.
- Month-end clamping applies: "day 31" falls on Feb 28/29.

## 3. Detection (runs after import, and monthly afterwards)

1. Group expense transactions by **normalised name** (lowercase, trimmed, punctuation stripped, synonyms merged: "rent", "house rent", "house rent withdrawn") within a profile, with the category as a tiebreak.
2. For groups with ≥3 occurrences, compute the gaps between dates. Classify by median gap: 7 (weekly), 28–35 (monthly), 56–70 (bi-monthly), 85–100 (quarterly), 170–200 (half-yearly), 330–380 (yearly). An odd steady interval becomes EVERY_N_DAYS.
3. Confidence = share of gaps within ±20% of the median, weighted by the share of payments in the last 18 months. Below 0.6 is not suggested.
4. Expected amount = median of the last 3 payments, flagged as an estimate if they vary by more than 15%.
5. **Exclusions:** high-frequency discretionary items (food, fuel, snacks) are budget items, not reminders. Exclude categories `eating_out`, `grocery` and `petrol_gas` by default, and anything with a median gap under 20 days.
6. **Lapse check:** if `last + interval + grace` is earlier than today and nothing has matched, surface "overdue or not logged?".
7. Suggestions appear in a **Review suggestions** screen (accept, edit, dismiss), never activated silently.

## 4. Behaviour

- **Notifications:** WorkManager daily check at 08:00 plus an exact alarm on the due date. Actions on the notification: **Mark paid** (opens a pre-filled add sheet), **Snooze** (1 day / 3 days / custom), **Skip this time**.
- **Auto-match:** when a transaction is saved whose name matches `match_pattern` (or same category, amount within ±25%) inside the window `[due − lead, due + 15 days]`, the occurrence is marked PAID automatically and linked.
- **Default lead times:** bills 3 days, birthdays 7 days, insurance and annual renewals 15 days, EMI 2 days. All editable.
- **Daily logging nudge** (setting, default 21:00): "Anything to log today?", skipped if something was already logged that day.
- **Month-end close** (last day): a summary notification linking to the monthly report.

## 5. Screens

```text
Reminders tab (or Home card "Upcoming")
 ├─ Overdue / not logged   (red)
 ├─ Due in next 7 days
 ├─ This month
 └─ Later (grouped by month)
Reminder detail: schedule, expected amount, history of occurrences (paid date vs due, amount trend)
Add/Edit reminder: title, profile, category, amount, schedule picker, lead time, match keywords
Review suggestions: detected candidates with evidence ("12 payments, every ~31 days, last 3 Dec")
```

## 6. Reports that use reminders

- **Upcoming commitments:** total expected outflow for the next 30, 90 and 365 days per profile, for cash-flow planning.
- **Fixed vs variable spend:** spend linked to reminders against everything else, per month.
- **Price drift:** expected vs actual amount over time, for example the electricity bill rising across a year or a cylinder price change.
- **Annual renewals calendar:** a 12-month strip showing insurance, subscriptions and birthdays.

## 7. Milestone 5b: reminders (≈ 2–3 days)

1. Entities, DAOs, schedule maths and tests (month-end clamping, leap years, EVERY_N_DAYS).
2. Detector and suggestion review screen; unit tests on a synthetic history.
3. Notifications (WorkManager and exact alarm, POST_NOTIFICATIONS permission on Android 13+), actions, auto-match.
4. Upcoming card on Home, Reminders list, commitments report.
