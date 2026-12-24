<img src="docs/readme/hero.png" width="100%" alt="Settle: split bills, share a list. The app's Expenses screen shows who is owed and who owes.">

# Settle

Settle helps people who live together split bills, share one shopping list and see who owes what. It began as our entry for a Riphah competition, and I kept building it into a full app for iPhone, iPad and Android.

**Coming soon.** This page shows how the app works. The source code is private.

<p>
  <img src="docs/screens/01-expenses.jpg" width="24%" alt="Expenses screen with each person's balance and a Smart Settle button">
  <img src="docs/screens/02-split.jpg" width="24%" alt="Adding a grocery expense and choosing who paid">
  <img src="docs/screens/03-shopping.jpg" width="24%" alt="Shared shopping list showing who is getting each item">
  <img src="docs/screens/04-home.jpg" width="24%" alt="Home screen with the amount owed and the monthly budget">
</p>

## What it does

- **Split any bill.** Share it equally or set custom amounts.
- **Scan a receipt.** Snap & Split reads the items, and you check them before saving.
- **Shop together.** Claim what you'll pick up, then split the cost at checkout.
- **Settle up.** Smart Settle suggests who should pay whom.
- **Watch the budget.** See what the household has spent and what's left this month.
- **Ask about your home.** Type a question about your household's spending and get an answer.
- **Invite people.** Share a code or let them scan a QR code.

## How it works

```mermaid
flowchart LR
  A[Flutter app] -- request with an ID --> B[Database function]
  B --> C{Allowed and adds up?}
  C -- yes --> D[(Postgres)]
  C -- no --> A
  D --> A
  A <--> E[(Offline copy)]
```

- **Exact money.** Amounts are stored as whole paisa or cents, never decimals, so rounding can't lose any.
- **No duplicates.** Every expense or payment record carries its own ID, so sending it twice records it once.
- **Rules in the database.** Splits, balances and settlements are checked there, not just in the app.
- **Private households.** Row level security limits people to their own household's data.
- **Private receipts.** Receipt text is read on the phone, so the photo is never uploaded.
- **Tested.** The app has more than 240 automated tests, plus a security test suite for the database.

| Part | Built with |
| :-- | :-- |
| App | Flutter, Riverpod, SQLite |
| Backend | Supabase: Postgres, Auth and Edge Functions in TypeScript |
| Receipt scanning | Google ML Kit, on the phone |
| Household questions | Gemini |

## Team

Built by [Abdullah Mahmood](https://github.com/mavrik018), with the first database schema and screen designs by [Rayyan Wahid](https://github.com/Rayyan-Wahid).

© 2026 Abdullah Mahmood and Rayyan Wahid. All rights reserved.
