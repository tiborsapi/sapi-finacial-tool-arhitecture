# Software architecture for the Finance Management web application

## 1. Overview

This software is a personal finance management web application designed for a single user. The system allows the user to record income, expenses, and invoice-related financial records, review transaction history, and view a summary of their financial activity.

The architecture follows a modular web application model with a React frontend, a Rust backend, and a PostgreSQL relational database. The design prioritizes security, maintainability, testability, and extensibility while keeping the MVP focused and lightweight.

## 2. Architectural goals

The main architectural goals are:

- build a secure and user-friendly finance dashboard;
- support a simple single-user workflow;
- keep the application maintainable and easy to extend;
- separate concerns between UI, business logic, and data access;
- provide reliable persistence and validation for financial records;
- prepare the system for future enhancements such as reporting, recurring transactions, and exports.

## 3. Non-functional constraints

- The MVP will be a web application, not a mobile app.
- The system must support a single authenticated user.
- Financial and personal data must be protected through secure design.
- The application must support reliable transaction creation and editing.
- The architecture should be easy to test and deploy.
- The system must be compatible with a standard cloud deployment model.
- The user interface must be available in English and Hungarian, and the user must be able to switch the language at any time.
- Records may be stored in different currencies. The application must show totals and amounts in one display currency chosen by the user, without changing the stored values.

## 4. High-level architecture

The application follows a three-tier architecture:

1. Presentation layer
   - React single-page application
   - Browser-based UI for login, dashboard, transaction forms, and summaries

2. Application layer
   - Rust backend using Axum
   - REST API endpoints for authentication, transactions, categories, and summaries
   - Business logic for validation, totals, and rules

3. Data layer
   - PostgreSQL for persistent storage
   - SQLx for data access
   - schema and migrations for database changes

### Basic component view

- Frontend UI
  - Dashboard page
  - Transaction list page
  - Add/edit transaction form
  - Invoice entry form
  - Summary and filter view
  - Language selector and display currency selector
  - Currency field in the add/edit form

- Backend API
  - Auth service
  - Transaction service
  - Category service
  - Invoice service
  - Summary service
  - Currency service (supported currencies)
  - Exchange rate service (stored rates, manual rates, provider client)
  - Validation layer
  - Repository/data access layer

- Database
  - users
  - transactions
  - categories
  - invoices
  - exchange_rates
  - maybe recurring entries in future versions

## 5. Architecture style

This project uses a layered architecture with a service-oriented backend.

### Frontend architecture

The frontend is organized into the following concerns:

- pages and routes
- components and reusable UI elements
- hooks for API calls and state management
- validation and input rules
- API client layer
- utilities and formatting helpers
- internationalization layer (language dictionaries, language detection, locale-aware formatting)

The frontend should use a clean React structure, with state normalized and server data handled in a predictable way.

### Backend architecture

The backend should be organized into modules by domain and responsibility.

Example backend structure:

- src/
  - main.rs
  - config/
  - api/
    - routes/
    - handlers/
    - dto/
  - domain/
    - models/
    - services/
    - validators/
  - infrastructure/
    - db/
    - repositories/
    - migrations/
    - rate_provider/ (client of the external exchange rate service)
  - security/
    - auth/
    - session/
    - middleware/
  - utils/

This keeps business logic separate from transport and persistence concerns.

## 6. Major components

### 6.1 Authentication and session service

This component manages:

- user registration;
- login and logout;
- password hashing;
- session creation or JWT handling;
- access checks for authenticated routes.

It must ensure that each user can only access their own data.

### 6.2 Transaction service

Responsible for:

- creating transactions;
- updating transactions;
- deleting transactions;
- retrieving transactions by date or category;
- validating transaction fields before persistence.

### 6.3 Category service

Responsible for:

- managing categories such as food, rent, salary, transport, or other custom entries;
- assigning categories to transactions;
- retrieving category lists for UI selection.

### 6.4 Invoice service

Responsible for:

- storing invoice metadata;
- associating invoice entries with transactions;
- retrieving invoice records for review and reporting.

### 6.5 Summary and reporting service

Responsible for:

- total income calculation;
- total expense calculation;
- net balance calculation;
- summary for selected periods;
- future reporting features such as filters and trend overview.

### 6.6 Repository and data access layer

This layer abstracts database access and handles:

- SQL queries;
- transaction persistence;
- result mapping to domain models;
- data filtering and sorting logic.

### 6.7 Currency and exchange rate service

Responsible for:

- exposing the supported currencies (USD, EUR, GBP, CHF, HUF, RON) and the default currency (USD) through `GET /api/currencies`;
- validating the currency of every record and every filter (error code `CURRENCY_UNSUPPORTED`);
- storing exchange rates quoted against EUR, the pivot currency (1 EUR = `rate` units of the currency), one rate per currency and day;
- accepting manual rates, which a provider refresh never overwrites;
- fetching reference rates from an ECB-based provider (Frankfurter API) at start-up, then once a day in the background, on demand through `POST /api/exchange-rates/refresh`, and for the date of every record that is created or updated (the rates of up to 100 recent record dates are backfilled per refresh);
- converting records into the display currency when they are listed.

Conversion rules:

- amounts are integer minor units and rates are decimals, so no floating-point arithmetic is involved: `converted = ROUND(amount × rate[to] / rate[from])`;
- the rate in effect on the record date is used (a future-dated record uses the latest rate); EUR has the rate 1 and no stored row;
- a rate older than 7 days relative to the record date counts as missing;
- each record is rounded on its own (half away from zero), so the total always equals the sum of the converted amounts shown;
- a record without a usable rate is excluded from the total and returned with `converted_amount_cents = null`, and the response is marked `incomplete` with the `unconverted_count` and the date of the newest rate used (`rates_as_of`);
- saving a record never depends on the provider: a failed fetch is only logged.

Privacy: the provider receives only currency codes and dates, never amounts, sources, or descriptions.

### 6.8 Localization

The language of the user interface is a frontend concern. The backend stays language-neutral and sends English messages together with stable error codes.

- Supported languages are English (`en`) and Hungarian (`hu`), implemented with i18next and react-i18next. Each dictionary is a TypeScript object typed with the same `Messages` type, so a missing or extra key is a compile error.
- The language is taken from the stored choice (`localStorage` key `finwell.language`), then from the browser language. Regional variants such as `hu-HU` count as `hu`, and the fallback is `en`.
- Money and dates are formatted with `Intl` for the locale of the language (`en-US`, `hu-HU`). The amount input accepts both "." and "," as the decimal separator.
- Stored values are never translated. A category stays English in the database and in the API, and the label is looked up as `category.<value>`.
- An API error is shown by looking up `errors.api.<code>` in the current language and falling back to the English message of the server, then to a generic message.
- Switching the language also updates `document.documentElement.lang` and `document.title`.
- The display currency is stored in `localStorage` under `finwell.displayCurrency` (default USD). Both preferences are kept in the browser only; there are no server-side user settings in the MVP.

## 7. Data model

### Invoice management component

The invoice service manages invoice metadata independently from expenses and optionally associates an invoice with a transaction. It exposes CRUD operations and a status transition endpoint. `overdue` is derived from an open invoice whose due date has passed, avoiding a scheduled job and keeping status consistent on every read.

The database should include the following main entities:

### User

- id
- email
- password_hash
- created_at
- updated_at

### Category

- id
- user_id
- name
- description
- created_at

### Transaction

- id
- user_id
- category_id
- type
- amount
- currency (ISO 4217 code, for example USD or HUF)
- date
- description
- invoice_reference
- created_at
- updated_at

### Invoice

- id
- user_id
- transaction_id
- invoice_number
- amount
- issue_date
- due_date
- notes
- created_at

### ExchangeRate

- rate_date
- currency
- rate (1 EUR = rate units of the currency)
- source (`provider` or `manual`)
- created_at

### Design notes

- Each transaction belongs to one user.
- Each category belongs to one user.
- Invoices may be associated with a transaction when relevant.
- Amounts should be stored as precise decimal values, not floating-point text values. The implemented MVP stores integer minor units (cents) instead; every supported currency has two minor-unit digits.
- An amount is always stored in the currency of its record. Conversion happens only when records are read and is never written back.

## 8. Communication flow

### User registration flow

1. User submits registration form.
2. Frontend sends user data to the backend.
3. Backend validates data.
4. Backend hashes password.
5. Backend stores user in the database.
6. Backend returns success or validation error.

### Add transaction flow

1. User enters transaction information in the frontend.
2. Frontend validates form input.
3. Frontend sends data to the API.
4. Backend validates data and user permissions.
5. Backend stores the transaction in PostgreSQL.
6. Backend returns the created transaction.
7. Frontend updates the UI and recalculates summary values.

### Summary generation flow

1. User requests financial summary for a date range.
2. Backend queries transactions for the authenticated user.
3. Business logic calculates total income, total expenses, and net balance.
4. Backend returns JSON summary to frontend.
5. Frontend renders the financial overview.

### Display currency flow

1. The user chooses a display currency in the frontend, which remembers the choice in the browser.
2. The frontend requests `GET /api/incomes?display_currency=HUF` together with the usual filters.
3. For every record, the backend finds the rate of the record currency and the rate of the display currency in effect on the record date.
4. The backend converts and rounds each record and sums the converted amounts.
5. The backend returns the rows with their converted amounts, the total, the `incomplete` flag, `unconverted_count`, and `rates_as_of`.
6. The frontend formats the values for the current language and shows a notice when the total is incomplete.

### Exchange rate refresh flow

1. At start-up and then every 24 hours, the backend requests the latest rates (base EUR) from the provider.
2. The backend stores one row per currency and date. Manual rates are kept.
3. The backend backfills the rates for the most recent record dates.
4. When a record is created or updated, the rates of its date are fetched if missing. A failure is logged and the record is saved anyway.
5. An operator can force a refresh with `POST /api/exchange-rates/refresh`, which answers `503 RATES_UNAVAILABLE` when the provider cannot be reached.

## 9. API design

The backend should expose a REST API with JSON payloads.

### Example endpoints

- POST /api/auth/register
- POST /api/auth/login
- POST /api/auth/logout
- GET /api/transactions
- POST /api/transactions
- GET /api/transactions/:id
- PUT /api/transactions/:id
- DELETE /api/transactions/:id
- GET /api/categories
- POST /api/categories
- GET /api/summary
- GET /api/invoices
- POST /api/invoices
- GET /api/currencies
- GET /api/exchange-rates (optional `date` query parameter)
- PUT /api/exchange-rates (stores a manual rate)
- POST /api/exchange-rates/refresh

### API conventions

- Use HTTP status codes consistently.
- Validate request payloads before processing.
- Return structured responses for both success and failure.
- Protect all user-owned data routes with authentication middleware.
- Records carry an ISO 4217 `currency`. A request that omits it is treated as USD, so older clients keep working.
- List endpoints accept `display_currency` (default USD) for the converted amounts and the total, and `currency` to show only records stored in one currency. Sorting by amount uses the converted amount.
- Error responses have the form `{ "error": "<English message>", "code": "<STABLE_CODE>" }`. The frontend translates the code (for example `CURRENCY_UNSUPPORTED`, `RATE_INVALID`, `RATES_UNAVAILABLE`, `AMOUNT_NOT_POSITIVE`).

## 10. Security architecture

The application should follow secure design principles.

### Authentication and authorization

- Use secure password hashing.
- Use session tokens or JWTs if applicable.
- Restrict access to user-specific records.
- Ensure all protected routes check the authenticated identity.

### Transport security

- Use HTTPS in production.
- Enforce secure cookies if sessions are used.
- Add CSRF protection for cookie-based auth.

### Data security

- Store secrets in environment variables.
- Restrict database access to application services only.
- Do not log sensitive personal or financial payloads.
- Validate all input at the boundary.
- Send only currency codes and dates to the exchange rate provider, never amounts, sources, or descriptions.

### Web security headers

The backend should include standard HTTP security measures such as:

- HSTS
- X-Frame-Options
- X-Content-Type-Options
- Referrer Policy
- Content-Security-Policy

## 11. Deployment architecture

The system should be deployed as a cloud-based web application.

### Recommended deployment model

- Frontend: Vercel or Netlify
- Backend: Render, Railway, Azure App Service, or a container-based platform
- Database: managed PostgreSQL service
- CI/CD: GitHub Actions
- Monitoring: Sentry, logs, and uptime checks

This deployment model allows for simple staging and production environments with minimal operational complexity.

### Exchange rate configuration

- `EXCHANGE_RATE_REFRESH`: automatic rate fetching is on by default; the value `off` disables it (for example in tests or offline environments), and manual rates still work.
- `EXCHANGE_RATE_PROVIDER_URL`: base URL of the rate provider, `https://api.frankfurter.dev/v1` by default.

## 12. Observability and operations

The system must provide enough visibility for debugging and operational maintenance.

### Required operational features

- application logs with request IDs;
- error tracking for backend and frontend issues;
- database connection and query monitoring;
- performance tracking for critical endpoints;
- automated alerts for failed deployments or elevated error rates.

### Log examples

- authentication attempts;
- API failures;
- transaction validation errors;
- database errors;
- unusually slow request times;
- failed exchange rate refreshes and records without a usable rate.

## 13. Testing strategy

The architecture must support testability.

### Unit tests

- validation routines;
- summary calculation logic;
- amount and date handling;
- business rules;
- currency validation, listing filter validation, and the mapping of errors to stable codes.

### Integration tests

- API behavior;
- database operations;
- authorization rules;
- transaction workflows;
- database constraints for currencies and exchange rates, including the precision of stored rates and the storage of accented Hungarian text.

### End-to-end tests

- login flow;
- create/edit/delete transaction;
- summary view;
- validation errors and user feedback;
- switching the language and the display currency.

Use automated testing in CI before deployment.

## 14. Scalability and extensibility

The system is designed to support future enhancements without major structural changes.

Possible future features:

- recurring transactions;
- CSV/PDF export;
- rich analytics;
- multi-category budgets;
- multi-user or family support;
- more languages (a new dictionary typed with the shared `Messages` type and one entry in the language list);
- more currencies (one entry in the backend and frontend lists; a currency without two minor-unit digits also needs a per-currency minor unit);
- reporting enhancements.

The architecture can absorb these features by extending the existing service and repository layers.

## 15. Risks and assumptions

### Risks

- inadequate validation may lead to data integrity issues;
- poor session security may expose confidential financial data;
- missing monitoring may delay detection of production issues;
- weak architecture boundaries may make future features harder to add;
- an unavailable exchange rate provider leaves totals incomplete, which is mitigated by stored rates, manual rates, and a visible notice.

### Assumptions

- the application is used by one authenticated user per account;
- the MVP does not integrate with banking APIs;
- data is stored in a secure application environment;
- browser-based access is the primary delivery mode;
- every supported currency has two minor-unit digits.

## 16. Summary

The proposed software architecture for the Finance Management web application is a modular, secure, and maintainable web system based on a React frontend and a Rust Axum backend with PostgreSQL persistence. It separates presentation, business logic, security, and data access into well-defined layers, enabling reliable transaction management and future extension with minimal structural risk.

This architecture aligns with the project goals, supports secure personal finance tracking, and provides a strong foundation for the MVP and future iterations.
