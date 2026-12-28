# DHIMAM (ذمم) screenshots

A debt ledger for shops: customers, debts, payments and financial reports, on the web (React) and on Android (Flutter). The interface is Arabic, right to left.

All shops, people, phone numbers and amounts shown here are made-up demo data.

## Live demo

**https://dhimam-frankfurt.onrender.com**

| Username | Password |
| --- | --- |
| `dhimam.demo` | `mo12345MO@@` |

The demo account is view-only: browse everything, nothing is saved. The server sleeps when idle, so the first page can take about a minute to open.

## Dashboard
Outstanding debts, collections, overdue amount and collection rate.

![Dashboard](screenshots/01-dashboard.png)

## Customers
Every customer with their balance.

![Customers](screenshots/02-customers.png)

## Customer statement
Debts and payments by date, with a separate balance for each currency.

![Customer statement](screenshots/03-customer-statement.png)

## Recording a payment
A bank transfer whose receipt the owner confirms.

![Recording a payment](screenshots/04-record-payment.png)

## Financial reports
Each currency is totalled on its own, never mixed or converted.

![Reports overview](screenshots/05-reports.png)
![Daily financial activity](screenshots/06-reports-activity.png)
![Outstanding receivables report](screenshots/07-reports-detailed.png)

## Users and permissions
![Users](screenshots/08-users.png)

## Subscription plans
![Subscription plans](screenshots/09-subscription.png)

## Mobile app
![Android app: dashboard, customers and customer statement](screenshots/10-mobile.png)

## Telegram assistant

The owner or the accountant writes to a Telegram bot in everyday Arabic, and the bot prepares the entry. **Nothing is recorded until they press "Confirm"** on the summary.

| Message | What the bot does |
| --- | --- |
| `سعيد دفع ٥٠ ألف` (Saeed paid 50,000) | Prepares a cash payment and applies it to the customer's oldest due debts first |
| `أعطيت أبو خالد دين ١٢٠ ألف لشهر` (I gave Abu Khaled 120,000 on credit for a month) | Prepares a debt due in 30 days |
| `كم على سعيد؟` (How much does Saeed owe?) | Answers with the balance |
| `كشف حساب سعيد` (Saeed's statement) | Lists the latest debts and payments |

- The same actions are available as buttons (`/menu`) for those who prefer tapping to typing.
- The summary shows the amount in digits and in words, so a wrong zero is noticed before confirming.
- If several customers match a name, the bot asks which one.
- Pressing "Confirm" twice records the entry once.
- A chat is linked with a one-time code; private chats only, and the user's role and the shop's subscription rules still apply.
- The owner can receive a daily report: who owes the most and what is overdue.

Messages are read by built-in rules that work without any external service. An optional language-model parser (Claude API) can be enabled for messages the rules cannot read; it only interprets the text and never records anything by itself.

The bot runs as a separate process and **is not enabled on the hosted live demo**.
