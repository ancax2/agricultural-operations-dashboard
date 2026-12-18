# Agricultural Operations Dashboard (GAM Michaud Farms Practicum)

**Mobile-first business operations dashboard for agricultural businesses**

A full-stack, mobile-first dashboard that gives management, field staff, and office staff real-time visibility into sales, inventory, shipping, and client data. I designed and built it during my Software Developer & Data Analyst practicum at GAM Michaud Farms (January 2026 to June 2026). Although it was built for a farm, the same approach applies to any agricultural product or company that needs its operational data in one place.

## Features

**Overview**
- KPI cards for the day: produced today, left to ship today, sales today, cost of production, profit margin, and active clients.
- Shipping progress for the day (ordered, shipped, and left to ship).
- Shipping orders list with carrier, pick date, and ship date, filterable by today, tomorrow, and the rest of the week.
- Inventory summary with stock levels and low-stock alerts.
- "Updated ago" indicator showing whether the data is live or cached.

**Sales**
- Invoice totals, revenue, gross profit, and margin.
- Revenue vs. profit charting.
- Repacking report comparing input cost and output value.

**Inventory**
- Stock on hand grouped by packaging type.
- Full inventory list with received, issued, and net quantities for a selected date range.

**Clients**
- Client list with invoice counts and total sales.
- Drill-down into each client's invoices for the selected date range.

**General**
- Date range filter across views.
- Sign-in with username and password.
- User settings: display name, profile picture, password change, and appearance.
- Dark mode.
- Mobile-first layout with bottom navigation on phones and a sidebar on larger screens.
- Manual refresh and automatic refresh when the page is visible.
- Cached data fallback when the database cannot be reached.

## Data and integration

- Reads from a legacy Famous ERP Oracle 19c database through a **read-only** connection. The application never writes to the ERP database.
- I reverse-engineered the undocumented schema of that ERP system and mapped the core business tables myself.
- Database access from the remote development environment was set up over a secure VPN tunnel.

## Tech stack

- **Frontend:** Next.js 14 (App Router), React, Tailwind CSS, shadcn/ui, Recharts
- **Backend:** Node.js
- **Database access:** node-oracledb (Oracle 19c)
- **Authentication:** NextAuth.js (credentials)
- **Deployment:** Docker on Oracle Cloud

## About this repository

This repository is a public overview of the project. The source code, database details, and connection configuration are kept private.

**Live demo (sample data):** https://farm.129-153-149-13.sslip.io

## Author

Juan Rivera · [GitHub](https://github.com/ancax2) · [LinkedIn](https://linkedin.com/in/rivera-jc)
