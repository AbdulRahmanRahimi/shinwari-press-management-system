# Shinwari Press: Printing Business Management System

> **Client project** · Built by **Abdul Rahman Rahimi** ([Rahimi Tech Solution](https://github.com/AbdulRahmanRahimi)) · The source code is private to the client.

A management system for **New Afghan Shinwari Printing Services** (افغان شینواری مطبعه). It covers inventory, customer orders, customer and supplier accounts, and WhatsApp notices.

## Features

- **Inventory**: raw materials (paper, ink, cups, card stock), opening stock, corrections and wastage, low-stock alerts, a stock card per material, and stock value at average cost
- **Customer orders** that bill the customer and deduct the materials used from stock in one step, with advances, payments, printed invoices, receipts and account statements
- **Customer accounts** with opening balances, and search by name, phone number or its last 4 digits
- **Suppliers**: purchases that add stock, payments and statements
- **WhatsApp click-to-send** messages in Pashto for "order booked", "order ready", "payment received" and balance reminders, from editable templates
- **Payment promises**: reminders on the dashboard and in the notification bell on the day a customer promised to pay
- **Dashboard** with money paid by customers for any period (this or last month, this or last year, all time)
- **Reports**: daily summary, receivables, payables, stock and material usage
- **Staff logins with roles** (owner, manager, counter/sales, store keeper) and an activity log for the owner

## Engineering highlights

- **Stock is never typed in.** It is always the sum of stock movements, and an order that needs more than is in stock is refused.
- **Balances are never stored.** They are calculated from opening balances, orders and payments, so they cannot drift.
- **Permissions are enforced in the database.** Row Level Security controls reads, and every write goes through a role-checked `SECURITY DEFINER` function.
- **Made for slow connections.** If the internet drops, forms keep what was typed and say whether the save went through, and printouts use fonts already on the computer.
- **Business-rule test suite** for stock, balances, roles and permissions, which runs only on a separate test database.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS 4 |
| Backend | Supabase: PostgreSQL functions, Auth, Row Level Security |
| Hosting | Vercel |

---

Designed, built and deployed by **Abdul Rahman Rahimi**.
