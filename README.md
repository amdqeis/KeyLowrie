# KeyLowrie (KeySpace)

Repository for **KeySpace**, an offline-first, chat-first Flutter personal assistant app for nutrition logging, personal finance, net worth analytics, smart scheduling, voice input, and dual reminders. Local SQLite/Drift is the source of truth with no backend, account, or telemetry. Optional Gemini API integration uses user-provided API keys stored locally with key-pool failover.

## Key Features

- **Unified Chat & Voice Input**: Auto, Calorie, Expense, Income, and Schedule modes with locally persisted drafts; OS voice-to-text updates editable drafts without auto-sending.
- **Nutrition Tracking**: Local food logging, daily targets, history, and review-before-save chat parsing.
- **Personal Finance & Net Worth Analytics**: Reactive IDR finance dashboard, cycle day (1-28), budgets, category filters, reimbursement tracking, net worth cash-flow ledger, and local SQL-aggregated analytics charts at `/finance/analytics`.
- **Smart Scheduler & Dual Reminders**: Hourly, daily, weekly, and task views with daily/weekly/monthly recurrence, conflict warnings, and dual reminders (H-1 and 30m/15m) using a 30-day rolling horizon, snooze, complete actions, and bootstrap reconciliation.
- **Home Widget & Report Export**: Local home screen widget and report export support.

## Tech Stack

- Flutter (Dart SDK `^3.12.2`)
- Drift (SQLite, schema v4)
- Riverpod
- `go_router`
- `flutter_local_notifications`
- Secure storage for user-provided Gemini API keys

## Getting Started

Prerequisites: Flutter SDK matching Dart `^3.12.2`.

```bash
flutter pub get
flutter run
```

### Validation Commands

```bash
flutter pub get
dart run build_runner build
dart format --output=none --set-exit-if-changed lib test tool
flutter analyze
flutter test
```

Optional live Gemini PoC runner (prompts interactively for API key and uses user quota):

```bash
dart run tool/gemini_poc.dart
```

## Technical Contracts

### Scheduler Time Contract

- Timed events are stored as UTC with their original IANA timezone.
- All-day events and date-only due dates retain their local date and trigger reminders at 09:00 local time.
- Recurrence uses ISO weekdays (1-7); edit/delete applies to the full series.
- OS notification registration happens outside SQLite transactions; the database remains the source of truth and failed registrations are reconciled on bootstrap.

### Finance & Net Worth Formulas

- `budgetUsage = expense non-reimburse`
- `remainingBudget = budgetAmount - budgetUsage`
- `totalReimburse = expense with isReimburse=true`
- `netBalance = totalIncome - totalExpense`
- `currentNetWorth = initialAmount + income - expense + adjustments` (on/after initialization date)
- `periodChange = periodIncome - periodExpense + periodAdjustments`

Reimbursed expenses still count toward total expense and net balance, but do not reduce the budget. Income and adjustments do not affect budget.

## Documentation

- [PRD](prd.md)
- [SRS](srs.md)
- [Design](design.md)
- [User Flow](userflow.md)
- [Architecture Notes](ARCHITECTURE_NOTES.md)
