# Personal Finance & Digital Wallet
Windows desktop finance manager built with Python, PySide6, PostgreSQL, SQLAlchemy and Argon2. It is an offline bookkeeping application: it does not execute real payments or connect to bank, bKash or Nagad APIs.

Implemented modules in this delivery:
Admin/user login with Argon2 password hashes
Admin user creation and activation/deactivation
User-scoped account and wallet management (Cash, Bank, Savings, bKash, Nagad, Other)
Opening balances posted to the ledger
Income and expense entry with date/category/description
Internal account transfers (same currency; insufficient funds rejected)
Double-entry journal lines with debit/credit balancing
Dashboard with current BDT balances and current-month summary
Searchable transaction history
Monthly income/expense report and CSV export
Ledger view
Monthly budget creation
Savings goal creation and progress display
Admin audit log
Manual PostgreSQL backup and restore UI )

