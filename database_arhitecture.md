# Database architecture for the Finance Management web application

## 1. Purpose

This document defines the database architecture for the personal finance management application. The database is responsible for storing user accounts, financial transactions, categories, invoice records, and supporting data needed to calculate summaries and maintain data integrity.

The MVP uses a relational database for reliability, structured querying, and future growth. PostgreSQL is recommended for production, while SQLite may be used for local development and testing.

## 2. Database choice

### Production database

- PostgreSQL

### Development database

- SQLite

### Why PostgreSQL

PostgreSQL is appropriate because it offers:

- strong relational data integrity;
- support for transactions and constraints;
- mature SQL tooling;
- good performance for moderate application workloads;
- straightforward migration management;
- compatibility with Rust-based application stacks using SQLx.

## 3. Architectural approach

The database follows a relational model with normalized tables and clear ownership relationships. The system is designed around a single-user account model, where each record is tied to a user.

Key design principles:

- one user can have many transactions;
- one user can have many categories;
- one transaction can optionally reference one invoice;
- each table should enforce data integrity through constraints;
- foreign keys should be used to preserve data relationships.

## 4. Core entities

### 4.1 users

Stores user account information.

Columns:

- id: UUID or BIGSERIAL
- email: VARCHAR(255), unique
- password_hash: TEXT
- created_at: TIMESTAMP WITH TIME ZONE
- updated_at: TIMESTAMP WITH TIME ZONE

Constraints:

- email must be unique;
- email must be non-null;
- password_hash must be non-null.

### 4.2 categories

Stores categories that users can assign to transactions.

Columns:

- id: UUID or BIGSERIAL
- user_id: UUID or BIGINT, foreign key to users.id
- name: VARCHAR(100)
- description: TEXT, nullable
- created_at: TIMESTAMP WITH TIME ZONE

Constraints:

- user_id must exist in users;
- category name must be non-null;
- each user should not have duplicate category names unless explicitly allowed.

### 4.3 transactions

Stores financial transactions such as income and expenses.

Columns:

- id: UUID or BIGSERIAL
- user_id: UUID or BIGINT, foreign key to users.id
- category_id: UUID or BIGINT, foreign key to categories.id, nullable
- type: VARCHAR(20) or ENUM
- amount: DECIMAL(12,2)
- currency: CHAR(3), default 'USD'
- date: DATE
- description: TEXT, nullable
- invoice_reference: VARCHAR(255), nullable
- created_at: TIMESTAMP WITH TIME ZONE
- updated_at: TIMESTAMP WITH TIME ZONE

Constraints:

- user_id must exist in users;
- category_id may be null but, if provided, must exist in categories;
- type must be one of: income, expense;
- currency must be three upper-case letters (an ISO 4217 code); the application further limits it to the supported currencies;
- amount must be greater than zero;
- date must be non-null;

Implementation note: the MVP stores income records in an `incomes` table whose amount is an integer number of minor units (`amount_cents BIGINT`). Its `currency` column was added in a backward-compatible migration, and rows without a currency are USD.

### 4.4 invoices

The implemented invoice component stores payment obligations independently from the current income table. A transaction reference is optional until the expense/transaction model is unified.

Columns in the current migration:

- id: UUID primary key;
- transaction_id: UUID, nullable;
- invoice_number: TEXT, required, 1–120 characters;
- amount_cents: BIGINT, required and positive;
- issued_on: DATE, required;
- due_on: DATE, required and on or after `issued_on`;
- status: `open` or `paid`, default `open`;
- notes: TEXT, nullable, maximum 500 characters;
- created_at and updated_at: TIMESTAMP WITH TIME ZONE.

The API derives `overdue` when an open invoice has a due date before the current date; it is not stored as a third database value. Indexes support due-date, status, and transaction lookups.

### 4.5 exchange_rates

Stores the reference exchange rates used to convert records into the display currency. Rates are quoted against EUR (1 EUR = `rate` units of the currency), so EUR itself has no row.

Columns:

- rate_date: DATE
- currency: CHAR(3)
- rate: NUMERIC(18,8)
- source: VARCHAR(32), `provider` or `manual`
- created_at: TIMESTAMP WITH TIME ZONE

Constraints:

- the primary key is (rate_date, currency), so there is one rate per currency and day;
- currency must be three upper-case letters;
- rate must be greater than zero;
- a manual rate replaces a provider rate of the same day, and a provider refresh never replaces a manual rate;
- there is no foreign key to transactions: records and rates are joined by currency code and date when records are listed.

## 5. Relationships

### User to categories

- One user can have many categories.
- Each category belongs to one user.

### User to transactions

- One user can have many transactions.
- Each transaction belongs to one user.

### Category to transactions

- One category can be associated with many transactions.
- Each transaction can have one category.

### User to invoices

- One user can have many invoices.
- Each invoice belongs to one user.

### Transaction to invoice

- One transaction may have zero or one invoice record.
- One invoice may belong to one transaction.

### Currency to exchange rates

- A record refers to its currency by code, not by foreign key.
- Each currency other than EUR has at most one rate per day.
- To convert a record, the rate in effect on the record date is used, and a rate older than 7 days counts as missing.

## 6. Data integrity rules

The database should enforce the following rules:

- user email must be unique;
- category_name must not be blank;
- transaction amount must be positive;
- invoice amount must be positive;
- transaction type must be limited to valid values;
- foreign keys must prevent orphaned records;
- currency codes must be three upper-case letters;
- exchange rates must be positive and unique per currency and day;
- text is stored as UTF-8 and the length limits count characters, not bytes, so accented Hungarian text is stored unchanged;
- date fields must not be null when required;
- soft-delete behavior may be considered later if needed.

## 7. Example SQL schema

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE categories (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE transactions (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    category_id UUID REFERENCES categories(id) ON DELETE SET NULL,
    type VARCHAR(20) NOT NULL CHECK (type IN ('income', 'expense')),
    amount DECIMAL(12,2) NOT NULL CHECK (amount > 0),
    currency CHAR(3) NOT NULL DEFAULT 'USD' CHECK (currency ~ '^[A-Z]{3}$'),
    date DATE NOT NULL,
    description TEXT,
    invoice_reference VARCHAR(255),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE invoices (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    transaction_id UUID REFERENCES transactions(id) ON DELETE SET NULL,
    invoice_number VARCHAR(100),
    amount DECIMAL(12,2) NOT NULL CHECK (amount > 0),
    issue_date DATE NOT NULL,
    due_date DATE,
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Rates are quoted against EUR: 1 EUR = rate units of the currency.
CREATE TABLE exchange_rates (
    rate_date DATE NOT NULL,
    currency CHAR(3) NOT NULL CHECK (currency ~ '^[A-Z]{3}$'),
    rate NUMERIC(18,8) NOT NULL CHECK (rate > 0),
    source VARCHAR(32) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (rate_date, currency)
);

CREATE INDEX transactions_currency_idx ON transactions (currency);
CREATE INDEX exchange_rates_lookup_idx ON exchange_rates (currency, rate_date DESC);
```

## 8. Query patterns

The database should support efficient access for common operations:

- list all transactions for a user ordered by date desc;
- filter transactions by type, category, or date range;
- calculate total income and total expenses for a period;
- retrieve a user’s category list;
- get invoice records associated with transactions;
- fetch a single transaction or invoice by id;
- filter transactions by currency;
- list transactions with their amount converted into a display currency, using for each record the newest rate of its currency and of the display currency that is on or before the record date and at most 7 days older (a future-dated record uses the latest rate); a record without a usable rate gets no converted amount and is left out of the total;
- find the rates in effect on a given date.

## 9. Indexing strategy

Indexes should be added for high-use access patterns, for example:

- users.email unique index;
- transactions.user_id index;
- transactions.date index;
- transactions.user_id + date index;
- categories.user_id index;
- invoices.user_id index;
- invoices.transaction_id index;
- transactions.currency index;
- exchange_rates (currency, rate_date DESC) index for the rate lookup.

## 10. Migration strategy

The application should use migrations to evolve the schema safely.

Recommended process:

- define schema changes in migration files;
- run migration scripts during deployment;
- validate existing data before destructive changes;
- keep migration history versioned in source control.

Example: the multi-currency feature is backward compatible. The `currency` column (`0002_add_income_currency`) defaults to USD, so existing rows and older clients keep working, and `exchange_rates` (`0003_create_exchange_rates`) is a new table, so no existing data has to be rewritten.

## 11. Backup and recovery

The production database should include:

- regular automated backups;
- point-in-time recovery where supported;
- retention policies for backups;
- restoration testing to verify recoverability.

## 12. Performance considerations

The design should support simple performance goals for the MVP.

Recommended optimization measures:

- proper indexes on common search filters;
- limiting large result sets when listing transactions;
- using efficient aggregate queries for summary calculations;
- avoiding unnecessary joins in dashboard queries;
- monitoring slow query performance.

## 13. Security requirements for the database

The database layer must support application security requirements:

- use authentication for database access;
- restrict privileges to the application service account;
- store secrets outside source control;
- use SSL/TLS for production connections;
- avoid exposing raw database credentials to the frontend;
- validate all data before persistence.

## 14. Future extension considerations

The schema is designed for future enhancement without major redesign.

Possible additions:

- recurring transactions table;
- budgets table;
- tags or labels table;
- recurring invoice table;
- reporting snapshots or analytics tables;
- audit trail tables for data changes;
- currencies with other than two minor-unit digits, which would need a minor unit per currency;
- stored per-user language and display currency preferences (they are kept in the browser for now).

## 15. Summary

The database architecture for the Finance Management web application is a relational model built around a user-owned transaction ledger. PostgreSQL is the recommended production database, with SQLite suitable for local development. The schema is designed to maintain integrity, support common finance queries, and provide a clean path for future expansion without requiring a major redesign.
