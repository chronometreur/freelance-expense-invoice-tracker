# Freelance Expense & Invoice Tracker

A full-stack web application for freelancers and independent contractors to track income, deductible expenses, and invoice statuses, with automated monthly tax estimates and CSV export. It eliminates manual spreadsheet tracking and gives solo professionals a clear, real-time view of their monthly cash flow and estimated tax obligations.

## Front-End Plan

- **UI Framework & Styling:** Responsive Single-Page Application (SPA) built with clean, accessible components (e.g., Blazor / React + CSS) optimized for both desktop and mobile viewports.
- **Authentication Views:** Login and registration pages with client-side validation to protect each user's financial data.
- **Dashboard Overview:** Summary cards displaying total monthly income, deductible expenses, net profit, and estimated taxes (IVA/ISR), plus a quick-glance list of pending invoices.
- **Transactions & Invoice Management:** Interactive data tables with search, filtering by date range, category, and invoice status (*Pending*, *Paid*, *Received*), paired with modal or dedicated forms to create, edit, and delete records.
- **Form Validation & Feedback:** Real-time input validation (e.g., positive amounts, valid dates, required categories) and clear success/error toast notifications for every user action.
- **Data Export:** One-click button to trigger a CSV download of the filtered monthly transactions for accounting or backup purposes.

## Back-End Plan

- **RESTful API Architecture:** Clean API endpoints handling authentication (`/api/auth`) and full CRUD operations for transactions, categories, and invoices (`/api/transactions`, `/api/categories`, `/api/dashboard`).
- **Database & Data Model:** Relational SQL database (e.g., SQL Server / SQLite via Entity Framework Core) featuring normalized tables:
  - `Users` (credentials, display name, default tax rate settings)
  - `Categories` (name, type: *Income* or *Expense*, deductible flag)
  - `Transactions` (amount, date, description, `isDeductible`, invoice status, foreign keys to `UserId` and `CategoryId`)
- **Authentication & Authorization:** Token-based authentication (JWT) or cookie-based identity so that every API request is scoped strictly to the authenticated user's records.
- **Business Logic & Calculations:** Server-side aggregation endpoints to compute monthly income/expense totals, deductible balances, and estimated tax liabilities based on configurable rates.
- **CSV Generation & Error Handling:** Server-side CSV export endpoint returning properly formatted downloadable files, along with global exception handling, input validation, and appropriate HTTP status codes (`200`, `201`, `400`, `401`, `404`).
