# DATABASE SCHEMA DESIGN

## Bank Management System

  Document control   Value
  ------------------ -------------------------------
  Product            Bank Management System (BMS)
  Document           Database Schema Design
  Version            1.0
  Status             Proposed
  Database           MySQL 8.x
  Storage engine     InnoDB
  Character set      utf8mb4
  Application        Core Java 21 + JDBC + Maven
  Currency           INR for initial demonstration
  Related document   `docs/PRD.md`

> **Important:** This schema belongs to an educational banking
> simulation. Use fictional customer, identity, account, card, and
> transaction data only. It is not a production core-banking schema and
> does not implement real payment-network settlement, government KYC,
> card-network processing, or regulatory controls.

------------------------------------------------------------------------

# 1. Purpose

This document defines the relational database design for the Bank
Management System. It describes the database conventions, entities,
relationships, constraints, indexes, core SQL definitions,
transaction-ledger model, and implementation sequence.

The schema is designed to support the PRD's phased delivery:

-   **P0:** Customer registration, users and roles, KYC workflow,
    savings/current account applications, accounts, deposits,
    withdrawals, internal transfers, transaction ledger, audit logs, and
    basic statements.
-   **P1:** Debit cards, credit cards, fixed deposits, recurring
    deposits, loans, fees, interest, notifications, and reports.
-   **P2:** Cheque books, complaints, branches, maker-checker approvals,
    and additional operational features.

The initial implementation should create the P0 tables first. P1 and P2
tables are extensions and should be added through later migrations.

# 2. Database Design Principles

## 2.1 Naming conventions

-   Database name: `bank_management`.
-   Table names: lowercase `snake_case`, plural nouns.
-   Column names: lowercase `snake_case`.
-   Primary key: `id`.
-   Foreign key: `<referenced_entity>_id`.
-   Boolean columns: `is_...` where appropriate.
-   Timestamps: `created_at`, `updated_at`.
-   Status columns: `status`.
-   Monetary columns: `DECIMAL`, never `FLOAT` or `DOUBLE`.
-   All tables use InnoDB.
-   All text columns use `utf8mb4`.

## 2.2 Data types

  Data                      MySQL type                Java type
  ------------------------- ------------------------- ------------------------------
  Internal numeric ID       `BIGINT`                  `Long`
  UUID/reference            `CHAR(36)` or `VARCHAR`   `UUID` / `String`
  Customer/account number   `VARCHAR`                 `String`
  Name/title                `VARCHAR`                 `String`
  Description/notes         `TEXT`                    `String`
  Money                     `DECIMAL(19,2)`           `BigDecimal`
  Interest rate             `DECIMAL(9,6)`            `BigDecimal`
  Date only                 `DATE`                    `LocalDate`
  Date and time             `DATETIME(6)`             `LocalDateTime`
  Status                    `VARCHAR`                 `Enum` or validated `String`
  Boolean                   `BOOLEAN`                 `boolean`

Use a documented timezone policy. This design stores application
timestamps in UTC using `DATETIME(6)` by convention. Convert to the
user's configured timezone only for display. The application must set
the JDBC/session timezone consistently.

## 2.3 Monetary precision

-   Account balances and transaction amounts use `DECIMAL(19,2)` for the
    INR demonstration.
-   Rates use `DECIMAL(9,6)`.
-   Java calculations use `BigDecimal`.
-   Never construct monetary `BigDecimal` values from a `double`.
-   Define the rounding mode and scale in the service layer.
-   Store currency code with financial records, even though Release 1
    supports only INR.

## 2.4 Primary key strategy

This schema uses `BIGINT AUTO_INCREMENT` for internal relational primary
keys. Public identifiers such as customer number, account number, and
transaction reference are separate unique columns. Do not expose
sequential internal IDs as account numbers.

## 2.5 Delete and update policy

-   Financial transaction and ledger history must not be physically
    deleted.
-   Customer/account records with financial history should be closed or
    deactivated, not cascade-deleted.
-   Avoid `ON DELETE CASCADE` on financial records.
-   Correct a posted transaction with a linked reversal/adjustment, not
    an update to the original financial posting.
-   Use foreign-key restrictions to prevent accidental deletion of
    referenced records.

------------------------------------------------------------------------

# 3. Entity Relationship Overview

``` text
CUSTOMERS
  |----< CUSTOMER_ADDRESSES
  |----< CUSTOMER_DOCUMENTS ----< KYC_REVIEWS
  |----< NOMINEES
  |----< ACCOUNT_APPLICATIONS >---- ACCOUNT_TYPES
  |----< ACCOUNTS >--------------- ACCOUNT_TYPES
  |          |----< TRANSACTION_ENTRIES >---- TRANSACTIONS
  |          |----< CARDS
  |          |----< FIXED_DEPOSITS
  |          |----< RECURRING_DEPOSITS
  |          |----< LOAN_REPAYMENTS (through loan/account workflows)
  |
  |----< CREDIT_CARDS
  |----< LOAN_APPLICATIONS

USERS
  |----< USER_ROLES >---- ROLES
  |                         |----< ROLE_PERMISSIONS >---- PERMISSIONS
  |
  |----< AUDIT_LOGS
  |----< KYC_REVIEWS
  |----< APPLICATION_REVIEWS

TRANSACTIONS
  |----< TRANSACTION_ENTRIES
  |----0..1 TRANSFERS
  |----< FEE_ASSESSMENTS
  |----< INTEREST_POSTINGS

CREDIT_CARDS
  |----< CREDIT_CARD_TRANSACTIONS
  |----< CREDIT_CARD_STATEMENTS
                |----< CREDIT_CARD_PAYMENTS

LOANS
  |----< LOAN_SCHEDULES
  |----< LOAN_REPAYMENTS

RECURRING_DEPOSITS
  |----< RD_INSTALLMENTS
```

The ER diagram is logical. Some relationships are optional or added only
in P1/P2 migrations.

# 4. Table Inventory and Release Priority

## 4.1 P0 tables

    \# Table                    Purpose
  ---- ------------------------ ------------------------------
     1 `customers`              Customer master
     2 `users`                  Login credentials
     3 `roles`                  Role catalogue
     4 `permissions`            Permission catalogue
     5 `user_roles`             User-role mapping
     6 `role_permissions`       Role-permission mapping
     7 `customer_addresses`     Customer addresses
     8 `customer_documents`     KYC metadata
     9 `kyc_reviews`            KYC review history
    10 `nominees`               Nominee information
    11 `account_types`          Savings/current products
    12 `account_applications`   Account opening workflow
    13 `application_reviews`    Application decisions
    14 `accounts`               Customer bank accounts
    15 `transactions`           Financial transaction header
    16 `transaction_entries`    Debit/credit ledger
    17 `transfers`              Internal transfer details
    18 `transaction_requests`   Idempotency protection
    19 `audit_logs`             Sensitive activity audit

## 4.2 P1 tables

    \# Table                          Purpose
  ---- ------------------------------ ----------------------------------
    20 `employees`                    Staff profile
    21 `branches`                     Branch master
    22 `card_applications`            Debit card applications
    23 `cards`                        Debit/ATM card records
    24 `credit_card_applications`     Credit card requests
    25 `credit_cards`                 Credit card account
    26 `credit_card_transactions`     Simulated card purchases/refunds
    27 `credit_card_statements`       Credit card bills
    28 `credit_card_payments`         Credit card bill payments
    29 `fixed_deposit_products`       FD product rules
    30 `fixed_deposits`               Customer FDs
    31 `recurring_deposit_products`   RD product rules
    32 `recurring_deposits`           Customer RDs
    33 `rd_installments`              RD installment schedule
    34 `loan_products`                Loan product rules
    35 `loan_applications`            Loan application
    36 `loans`                        Approved loan account
    37 `loan_schedules`               Loan installment schedule
    38 `loan_repayments`              Loan repayment records
    39 `fee_rules`                    Configurable fee rules
    40 `fee_assessments`              Fee event records
    41 `interest_rate_rules`          Interest rules
    42 `interest_postings`            Posted interest
    43 `notifications`                In-app notifications

## 4.3 P2 tables

    \# Table                    Purpose
  ---- ------------------------ ---------------------------------
    44 `cheque_book_requests`   Cheque book requests
    45 `cheques`                Cheque lifecycle
    46 `complaints`             Customer complaints
    47 `complaint_history`      Complaint status history
    48 `account_holds`          Optional funds holds
    49 `system_settings`        Non-secret application settings

------------------------------------------------------------------------

# 5. P0 SQL Schema

The following DDL is the proposed initial schema. Run it in order
because foreign keys depend on previously created tables.

## 5.1 Database creation

``` sql
CREATE DATABASE IF NOT EXISTS bank_management
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_0900_ai_ci;

USE bank_management;
```

## 5.2 Customers

Stores the primary customer record. Login credentials are stored
separately in `users`.

``` sql
CREATE TABLE customers (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_number VARCHAR(24) NOT NULL UNIQUE,
    first_name VARCHAR(80) NOT NULL,
    middle_name VARCHAR(80) NULL,
    last_name VARCHAR(80) NOT NULL,
    date_of_birth DATE NOT NULL,
    email VARCHAR(254) NULL,
    phone VARCHAR(20) NOT NULL,
    gender VARCHAR(30) NULL,
    status VARCHAR(24) NOT NULL DEFAULT 'PENDING',
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),

    CONSTRAINT uq_customers_email UNIQUE (email),
    CONSTRAINT uq_customers_phone UNIQUE (phone),
    CONSTRAINT chk_customers_status CHECK (
        status IN ('PENDING', 'ACTIVE', 'BLOCKED', 'CLOSED')
    )
) ENGINE=InnoDB;
```

Design notes: - `customer_number` is the public customer identifier. -
Email is nullable for customers without email; MySQL permits multiple
`NULL` values in a unique index. - Normalize email and phone in Java
before duplicate checks. - If the product later supports shared phone
numbers or family accounts, revisit the uniqueness policy.

## 5.3 Users

Stores authentication identity. A customer login links to `customers`;
employee logins can link to `employees` after that table is introduced.

``` sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NULL,
    username VARCHAR(80) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    failed_login_attempts INT NOT NULL DEFAULT 0,
    locked_until DATETIME(6) NULL,
    last_login_at DATETIME(6) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),

    CONSTRAINT uq_users_customer UNIQUE (customer_id),
    CONSTRAINT fk_users_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT chk_users_status CHECK (
        status IN ('ACTIVE', 'LOCKED', 'DISABLED')
    ),
    CONSTRAINT chk_users_failed_attempts CHECK (failed_login_attempts >= 0)
) ENGINE=InnoDB;
```

A unique nullable `customer_id` means one customer can have at most one
login in this initial design. Staff account linkage is added in the
employee extension.

## 5.4 Roles and permissions

``` sql
CREATE TABLE roles (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    role_code VARCHAR(40) NOT NULL UNIQUE,
    role_name VARCHAR(80) NOT NULL,
    description VARCHAR(255) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
) ENGINE=InnoDB;

CREATE TABLE permissions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    permission_code VARCHAR(80) NOT NULL UNIQUE,
    description VARCHAR(255) NULL
) ENGINE=InnoDB;

CREATE TABLE user_roles (
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    assigned_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    assigned_by BIGINT NULL,

    PRIMARY KEY (user_id, role_id),
    CONSTRAINT fk_user_roles_user FOREIGN KEY (user_id)
        REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT fk_user_roles_role FOREIGN KEY (role_id)
        REFERENCES roles(id) ON DELETE RESTRICT,
    CONSTRAINT fk_user_roles_assigner FOREIGN KEY (assigned_by)
        REFERENCES users(id) ON DELETE SET NULL
) ENGINE=InnoDB;

CREATE TABLE role_permissions (
    role_id BIGINT NOT NULL,
    permission_id BIGINT NOT NULL,
    PRIMARY KEY (role_id, permission_id),
    CONSTRAINT fk_role_permissions_role FOREIGN KEY (role_id)
        REFERENCES roles(id) ON DELETE RESTRICT,
    CONSTRAINT fk_role_permissions_permission FOREIGN KEY (permission_id)
        REFERENCES permissions(id) ON DELETE RESTRICT
) ENGINE=InnoDB;
```

Seed role codes: - `CUSTOMER` - `EMPLOYEE` - `CASHIER` -
`LOAN_OFFICER` - `ADMIN` - `SUPER_ADMIN`

Do not rely on role names alone in Java. Use stable role and permission
codes.

## 5.5 Customer addresses

``` sql
CREATE TABLE customer_addresses (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    address_type VARCHAR(20) NOT NULL,
    address_line_1 VARCHAR(150) NOT NULL,
    address_line_2 VARCHAR(150) NULL,
    city VARCHAR(80) NOT NULL,
    state VARCHAR(80) NOT NULL,
    postal_code VARCHAR(16) NOT NULL,
    country_code CHAR(2) NOT NULL DEFAULT 'IN',
    is_primary BOOLEAN NOT NULL DEFAULT FALSE,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),

    INDEX idx_customer_addresses_customer (customer_id),
    CONSTRAINT fk_customer_addresses_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT chk_customer_address_type CHECK (
        address_type IN ('CURRENT', 'PERMANENT', 'OTHER')
    )
) ENGINE=InnoDB;
```

## 5.6 Customer documents and KYC reviews

Only fictional document metadata should be used in the project.

``` sql
CREATE TABLE customer_documents (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    document_type VARCHAR(40) NOT NULL,
    masked_reference VARCHAR(80) NULL,
    document_status VARCHAR(24) NOT NULL DEFAULT 'PENDING',
    submitted_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_customer_documents_customer (customer_id),
    INDEX idx_customer_documents_status (document_status),
    CONSTRAINT fk_customer_documents_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT chk_customer_document_status CHECK (
        document_status IN ('PENDING', 'VERIFIED', 'REJECTED', 'NEEDS_CORRECTION')
    )
) ENGINE=InnoDB;

CREATE TABLE kyc_reviews (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_document_id BIGINT NOT NULL,
    reviewed_by BIGINT NULL,
    previous_status VARCHAR(24) NULL,
    decision VARCHAR(24) NOT NULL,
    reason VARCHAR(500) NULL,
    reviewed_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_kyc_reviews_document (customer_document_id),
    INDEX idx_kyc_reviews_reviewer (reviewed_by),
    CONSTRAINT fk_kyc_reviews_document FOREIGN KEY (customer_document_id)
        REFERENCES customer_documents(id) ON DELETE RESTRICT,
    CONSTRAINT fk_kyc_reviews_user FOREIGN KEY (reviewed_by)
        REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT chk_kyc_review_decision CHECK (
        decision IN ('VERIFIED', 'REJECTED', 'NEEDS_CORRECTION')
    )
) ENGINE=InnoDB;
```

The current document status is stored in `customer_documents`;
`kyc_reviews` preserves each decision. The service must update the
document status and insert the review record in one transaction.

## 5.7 Nominees

``` sql
CREATE TABLE nominees (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    full_name VARCHAR(160) NOT NULL,
    relationship VARCHAR(60) NOT NULL,
    date_of_birth DATE NULL,
    phone VARCHAR(20) NULL,
    address VARCHAR(500) NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),

    INDEX idx_nominees_customer (customer_id),
    CONSTRAINT fk_nominees_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT
) ENGINE=InnoDB;
```

## 5.8 Account types

Account products hold configurable rules. Existing accounts should
retain the product terms/version applied when they were opened.

``` sql
CREATE TABLE account_types (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    type_code VARCHAR(30) NOT NULL UNIQUE,
    type_name VARCHAR(80) NOT NULL,
    description VARCHAR(500) NULL,
    minimum_opening_deposit DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    minimum_balance DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    annual_interest_rate DECIMAL(9,6) NOT NULL DEFAULT 0.000000,
    daily_withdrawal_limit DECIMAL(19,2) NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    effective_from DATE NOT NULL,
    effective_to DATE NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    CONSTRAINT chk_account_type_opening CHECK (minimum_opening_deposit >= 0),
    CONSTRAINT chk_account_type_min_balance CHECK (minimum_balance >= 0),
    CONSTRAINT chk_account_type_rate CHECK (annual_interest_rate >= 0),
    CONSTRAINT chk_account_type_dates CHECK (
        effective_to IS NULL OR effective_to >= effective_from
    )
) ENGINE=InnoDB;
```

Seed codes: - `SAVINGS` - `CURRENT`

## 5.9 Account applications and reviews

``` sql
CREATE TABLE account_applications (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    application_number VARCHAR(30) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    account_type_id BIGINT NOT NULL,
    nominee_id BIGINT NULL,
    branch_id BIGINT NULL,
    application_status VARCHAR(24) NOT NULL DEFAULT 'SUBMITTED',
    initial_deposit DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    customer_declaration BOOLEAN NOT NULL DEFAULT FALSE,
    submitted_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    decided_at DATETIME(6) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),

    INDEX idx_account_app_customer (customer_id),
    INDEX idx_account_app_status (application_status, submitted_at),
    CONSTRAINT fk_account_app_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_account_app_type FOREIGN KEY (account_type_id)
        REFERENCES account_types(id) ON DELETE RESTRICT,
    CONSTRAINT fk_account_app_nominee FOREIGN KEY (nominee_id)
        REFERENCES nominees(id) ON DELETE RESTRICT,
    CONSTRAINT chk_account_app_status CHECK (
        application_status IN (
            'DRAFT', 'SUBMITTED', 'UNDER_REVIEW', 'NEEDS_CORRECTION',
            'APPROVED', 'REJECTED', 'CANCELLED', 'ACCOUNT_CREATED'
        )
    ),
    CONSTRAINT chk_account_app_initial_deposit CHECK (initial_deposit >= 0)
) ENGINE=InnoDB;

CREATE TABLE application_reviews (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    application_type VARCHAR(30) NOT NULL,
    application_id BIGINT NOT NULL,
    reviewed_by BIGINT NOT NULL,
    decision VARCHAR(24) NOT NULL,
    reason VARCHAR(500) NULL,
    reviewed_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_application_reviews_target (application_type, application_id),
    INDEX idx_application_reviews_reviewer (reviewed_by),
    CONSTRAINT fk_application_reviews_user FOREIGN KEY (reviewed_by)
        REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT chk_application_review_type CHECK (
        application_type IN ('ACCOUNT', 'CARD', 'CREDIT_CARD', 'LOAN')
    ),
    CONSTRAINT chk_application_review_decision CHECK (
        decision IN ('APPROVED', 'REJECTED', 'NEEDS_CORRECTION')
    )
) ENGINE=InnoDB;
```

`application_reviews.application_id` is a polymorphic reference and
therefore cannot have a normal foreign key to several application
tables. If strict referential integrity is required, use separate review
tables per application type or a shared application supertable. For this
learning project, validate the target in the service layer and document
this limitation.

The `branch_id` foreign key is added when the P1 `branches` table is
created.

## 5.10 Accounts

``` sql
CREATE TABLE accounts (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    account_number VARCHAR(24) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    account_type_id BIGINT NOT NULL,
    account_application_id BIGINT NULL UNIQUE,
    branch_id BIGINT NULL,
    currency_code CHAR(3) NOT NULL DEFAULT 'INR',
    balance DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    account_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    opened_at DATETIME(6) NULL,
    frozen_at DATETIME(6) NULL,
    closed_at DATETIME(6) NULL,
    status_reason VARCHAR(500) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),

    INDEX idx_accounts_customer (customer_id),
    INDEX idx_accounts_type_status (account_type_id, account_status),
    INDEX idx_accounts_status (account_status),
    CONSTRAINT fk_accounts_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_accounts_type FOREIGN KEY (account_type_id)
        REFERENCES account_types(id) ON DELETE RESTRICT,
    CONSTRAINT fk_accounts_application FOREIGN KEY (account_application_id)
        REFERENCES account_applications(id) ON DELETE RESTRICT,
    CONSTRAINT chk_accounts_balance CHECK (balance >= 0),
    CONSTRAINT chk_accounts_status CHECK (
        account_status IN ('PENDING', 'ACTIVE', 'FROZEN', 'DORMANT', 'CLOSED', 'REJECTED')
    )
) ENGINE=InnoDB;
```

Design notes: - `balance` is a cached/current balance for efficient
inquiry. The ledger remains the financial history. - Account opening
must create an account only once for an approved application. - If
overdraft is introduced, the non-negative balance constraint must be
redesigned together with overdraft-limit rules. Do not simply remove
it. - `account_application_id` is unique to prevent creating two
accounts from one application. - `branch_id` foreign key is added in the
branch extension.

## 5.11 Transactions

A transaction is the business event header. The financial impact is
represented by one or more entries in `transaction_entries`.

``` sql
CREATE TABLE transactions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    transaction_reference VARCHAR(40) NOT NULL UNIQUE,
    transaction_type VARCHAR(30) NOT NULL,
    transaction_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    amount DECIMAL(19,2) NOT NULL,
    currency_code CHAR(3) NOT NULL DEFAULT 'INR',
    description VARCHAR(255) NULL,
    initiated_by BIGINT NULL,
    channel VARCHAR(30) NOT NULL DEFAULT 'INTERNAL',
    related_transaction_id BIGINT NULL,
    posted_at DATETIME(6) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_transactions_type_status (transaction_type, transaction_status),
    INDEX idx_transactions_created (created_at),
    INDEX idx_transactions_actor (initiated_by),
    CONSTRAINT fk_transactions_actor FOREIGN KEY (initiated_by)
        REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT fk_transactions_related FOREIGN KEY (related_transaction_id)
        REFERENCES transactions(id) ON DELETE RESTRICT,
    CONSTRAINT chk_transactions_amount CHECK (amount > 0),
    CONSTRAINT chk_transactions_type CHECK (
        transaction_type IN (
            'DEPOSIT', 'WITHDRAWAL', 'TRANSFER', 'FEE',
            'INTEREST', 'CARD_PAYMENT', 'LOAN_DISBURSEMENT',
            'LOAN_REPAYMENT', 'FD_OPEN', 'FD_MATURITY',
            'RD_INSTALLMENT', 'REFUND', 'REVERSAL', 'ADJUSTMENT'
        )
    ),
    CONSTRAINT chk_transactions_status CHECK (
        transaction_status IN ('PENDING', 'SUCCESS', 'FAILED', 'REVERSED')
    )
) ENGINE=InnoDB;
```

## 5.12 Transaction entries (ledger)

For a simple account-to-account transfer, create two entries: one debit
and one credit. A transfer must balance: total debits equal total
credits for the transaction.

``` sql
CREATE TABLE transaction_entries (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    transaction_id BIGINT NOT NULL,
    account_id BIGINT NOT NULL,
    entry_type VARCHAR(10) NOT NULL,
    amount DECIMAL(19,2) NOT NULL,
    currency_code CHAR(3) NOT NULL DEFAULT 'INR',
    entry_description VARCHAR(255) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_entries_account_created (account_id, created_at, id),
    INDEX idx_entries_transaction (transaction_id),
    CONSTRAINT fk_entries_transaction FOREIGN KEY (transaction_id)
        REFERENCES transactions(id) ON DELETE RESTRICT,
    CONSTRAINT fk_entries_account FOREIGN KEY (account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT chk_entries_type CHECK (entry_type IN ('DEBIT', 'CREDIT')),
    CONSTRAINT chk_entries_amount CHECK (amount > 0)
) ENGINE=InnoDB;
```

Important: - A database `CHECK` constraint cannot easily enforce that
all entries for a transaction balance. Validate this in the
service/transaction posting layer and add reconciliation tests. - Only
post entries for a transaction that is being committed as successful. -
Do not update or delete posted entries through normal application
code. - A reversal creates a new transaction with opposite entries and a
reference to the original transaction.

## 5.13 Transfers

``` sql
CREATE TABLE transfers (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    transaction_id BIGINT NOT NULL UNIQUE,
    source_account_id BIGINT NOT NULL,
    destination_account_id BIGINT NOT NULL,
    transfer_channel VARCHAR(20) NOT NULL DEFAULT 'INTERNAL',
    transfer_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    idempotency_key VARCHAR(80) NOT NULL UNIQUE,
    transfer_note VARCHAR(255) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    completed_at DATETIME(6) NULL,

    INDEX idx_transfers_source_created (source_account_id, created_at),
    INDEX idx_transfers_destination_created (destination_account_id, created_at),
    INDEX idx_transfers_status (transfer_status),
    CONSTRAINT fk_transfers_transaction FOREIGN KEY (transaction_id)
        REFERENCES transactions(id) ON DELETE RESTRICT,
    CONSTRAINT fk_transfers_source FOREIGN KEY (source_account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT fk_transfers_destination FOREIGN KEY (destination_account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT chk_transfers_different_accounts CHECK (
        source_account_id <> destination_account_id
    ),
    CONSTRAINT chk_transfers_channel CHECK (
        transfer_channel IN ('INTERNAL', 'NEFT_SIMULATED', 'RTGS_SIMULATED',
                             'IMPS_SIMULATED', 'UPI_SIMULATED')
    ),
    CONSTRAINT chk_transfers_status CHECK (
        transfer_status IN ('PENDING', 'SUCCESS', 'FAILED', 'REVERSED')
    )
) ENGINE=InnoDB;
```

For a transfer, insert the transaction, transfer record, two ledger
entries, and update both account balances using one JDBC connection with
auto-commit disabled. The transaction must commit as one unit.

## 5.14 Idempotency request records

This table protects operations from duplicate submissions (for example,
a user retries after a timeout).

``` sql
CREATE TABLE transaction_requests (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    idempotency_key VARCHAR(80) NOT NULL UNIQUE,
    operation_type VARCHAR(30) NOT NULL,
    request_fingerprint CHAR(64) NOT NULL,
    transaction_id BIGINT NULL,
    request_status VARCHAR(20) NOT NULL DEFAULT 'PROCESSING',
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    completed_at DATETIME(6) NULL,

    CONSTRAINT fk_transaction_requests_transaction FOREIGN KEY (transaction_id)
        REFERENCES transactions(id) ON DELETE RESTRICT,
    CONSTRAINT chk_transaction_request_status CHECK (
        request_status IN ('PROCESSING', 'COMPLETED', 'FAILED')
    )
) ENGINE=InnoDB;
```

The application must compare the request fingerprint when a key is
reused. The same key with different request content must be rejected.

## 5.15 Audit logs

``` sql
CREATE TABLE audit_logs (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    actor_user_id BIGINT NULL,
    action_code VARCHAR(80) NOT NULL,
    entity_type VARCHAR(60) NOT NULL,
    entity_id VARCHAR(80) NULL,
    outcome VARCHAR(20) NOT NULL,
    reason VARCHAR(500) NULL,
    metadata_json JSON NULL,
    ip_address VARCHAR(45) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_audit_actor_created (actor_user_id, created_at),
    INDEX idx_audit_entity (entity_type, entity_id),
    INDEX idx_audit_action_created (action_code, created_at),
    CONSTRAINT fk_audit_actor FOREIGN KEY (actor_user_id)
        REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT chk_audit_outcome CHECK (
        outcome IN ('SUCCESS', 'FAILURE', 'DENIED')
    )
) ENGINE=InnoDB;
```

Do not put passwords, PINs, CVVs, tokens, full identity numbers, or
sensitive document contents in `metadata_json`.

------------------------------------------------------------------------

# 6. P1 Extension Schema

Create these tables only after the P0 workflows and ledger have been
tested.

## 6.1 Branches and employees

``` sql
CREATE TABLE branches (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    branch_code VARCHAR(20) NOT NULL UNIQUE,
    branch_name VARCHAR(120) NOT NULL,
    address VARCHAR(500) NULL,
    city VARCHAR(80) NOT NULL,
    state VARCHAR(80) NOT NULL,
    postal_code VARCHAR(16) NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    CONSTRAINT chk_branches_status CHECK (status IN ('ACTIVE', 'INACTIVE'))
) ENGINE=InnoDB;

CREATE TABLE employees (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL UNIQUE,
    employee_number VARCHAR(24) NOT NULL UNIQUE,
    branch_id BIGINT NULL,
    first_name VARCHAR(80) NOT NULL,
    last_name VARCHAR(80) NOT NULL,
    job_title VARCHAR(80) NULL,
    employment_status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    CONSTRAINT fk_employees_user FOREIGN KEY (user_id)
        REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT fk_employees_branch FOREIGN KEY (branch_id)
        REFERENCES branches(id) ON DELETE RESTRICT,
    CONSTRAINT chk_employees_status CHECK (
        employment_status IN ('ACTIVE', 'INACTIVE', 'SUSPENDED')
    )
) ENGINE=InnoDB;

ALTER TABLE account_applications
    ADD CONSTRAINT fk_account_app_branch
    FOREIGN KEY (branch_id) REFERENCES branches(id) ON DELETE RESTRICT;

ALTER TABLE accounts
    ADD CONSTRAINT fk_accounts_branch
    FOREIGN KEY (branch_id) REFERENCES branches(id) ON DELETE RESTRICT;
```

For staff authentication, the `users` table can remain the shared
authentication table. Add a nullable `employee_id` relationship only if
the chosen user/employee lifecycle requires it; avoid circular foreign
keys. One practical design is to keep `employees.user_id` as the
one-to-one link.

## 6.2 Debit card applications and cards

``` sql
CREATE TABLE card_applications (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    application_number VARCHAR(30) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    account_id BIGINT NOT NULL,
    card_product_code VARCHAR(30) NOT NULL,
    status VARCHAR(24) NOT NULL DEFAULT 'SUBMITTED',
    submitted_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    decided_at DATETIME(6) NULL,

    INDEX idx_card_app_customer (customer_id),
    INDEX idx_card_app_status (status),
    CONSTRAINT fk_card_app_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_card_app_account FOREIGN KEY (account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT chk_card_app_status CHECK (
        status IN ('SUBMITTED', 'UNDER_REVIEW', 'APPROVED',
                   'REJECTED', 'NEEDS_CORRECTION', 'CANCELLED')
    )
) ENGINE=InnoDB;

CREATE TABLE cards (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    card_reference VARCHAR(40) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    account_id BIGINT NOT NULL,
    card_application_id BIGINT NULL UNIQUE,
    masked_card_number VARCHAR(25) NOT NULL,
    card_type VARCHAR(20) NOT NULL DEFAULT 'DEBIT',
    issue_date DATE NULL,
    expiry_date DATE NOT NULL,
    card_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    daily_withdrawal_limit DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_cards_customer (customer_id),
    INDEX idx_cards_account (account_id),
    CONSTRAINT fk_cards_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_cards_account FOREIGN KEY (account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT fk_cards_application FOREIGN KEY (card_application_id)
        REFERENCES card_applications(id) ON DELETE RESTRICT,
    CONSTRAINT chk_cards_type CHECK (card_type = 'DEBIT'),
    CONSTRAINT chk_cards_status CHECK (
        card_status IN ('PENDING', 'ACTIVE', 'BLOCKED', 'EXPIRED', 'CANCELLED')
    ),
    CONSTRAINT chk_cards_limit CHECK (daily_withdrawal_limit >= 0)
) ENGINE=InnoDB;
```

Security: this schema intentionally does not include a CVV column or
plaintext PIN column. Use fictional card references. If PIN verification
is demonstrated, store only a suitably protected verifier and enforce
attempt limits.

## 6.3 Credit-card applications and accounts

``` sql
CREATE TABLE credit_card_applications (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    application_number VARCHAR(30) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    requested_product_code VARCHAR(30) NOT NULL,
    monthly_income DECIMAL(19,2) NULL,
    employment_type VARCHAR(40) NULL,
    status VARCHAR(24) NOT NULL DEFAULT 'SUBMITTED',
    decision_reason VARCHAR(500) NULL,
    submitted_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    decided_at DATETIME(6) NULL,

    INDEX idx_cc_app_customer (customer_id),
    INDEX idx_cc_app_status (status),
    CONSTRAINT fk_cc_app_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT chk_cc_app_status CHECK (
        status IN ('SUBMITTED', 'UNDER_REVIEW', 'APPROVED',
                   'REJECTED', 'NEEDS_CORRECTION', 'CANCELLED')
    ),
    CONSTRAINT chk_cc_app_income CHECK (
        monthly_income IS NULL OR monthly_income >= 0
    )
) ENGINE=InnoDB;

CREATE TABLE credit_cards (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    card_reference VARCHAR(40) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    application_id BIGINT NOT NULL UNIQUE,
    masked_card_number VARCHAR(25) NOT NULL,
    credit_limit DECIMAL(19,2) NOT NULL,
    outstanding_balance DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    annual_fee DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    billing_cycle_day TINYINT NOT NULL,
    payment_due_days TINYINT NOT NULL DEFAULT 20,
    card_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    issue_date DATE NULL,
    expiry_date DATE NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_credit_cards_customer (customer_id),
    CONSTRAINT fk_credit_cards_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_credit_cards_application FOREIGN KEY (application_id)
        REFERENCES credit_card_applications(id) ON DELETE RESTRICT,
    CONSTRAINT chk_credit_cards_limit CHECK (credit_limit >= 0),
    CONSTRAINT chk_credit_cards_outstanding CHECK (
        outstanding_balance >= 0 AND outstanding_balance <= credit_limit
    ),
    CONSTRAINT chk_credit_cards_annual_fee CHECK (annual_fee >= 0),
    CONSTRAINT chk_credit_cards_billing_day CHECK (
        billing_cycle_day BETWEEN 1 AND 28
    ),
    CONSTRAINT chk_credit_cards_due_days CHECK (
        payment_due_days BETWEEN 1 AND 60
    ),
    CONSTRAINT chk_credit_cards_status CHECK (
        card_status IN ('PENDING', 'ACTIVE', 'BLOCKED', 'EXPIRED', 'CLOSED')
    )
) ENGINE=InnoDB;
```

The outstanding balance constraint is a simplified demonstration rule.
Real credit-card systems need separate treatment for authorizations,
posted purchases, refunds, fees, interest, payments, disputes, and
credit-limit holds.

## 6.4 Credit-card transactions, statements, and payments

``` sql
CREATE TABLE credit_card_transactions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    credit_card_id BIGINT NOT NULL,
    transaction_reference VARCHAR(40) NOT NULL UNIQUE,
    transaction_type VARCHAR(20) NOT NULL,
    amount DECIMAL(19,2) NOT NULL,
    description VARCHAR(255) NULL,
    transaction_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    status VARCHAR(20) NOT NULL DEFAULT 'POSTED',

    INDEX idx_cct_card_date (credit_card_id, transaction_at),
    CONSTRAINT fk_cct_card FOREIGN KEY (credit_card_id)
        REFERENCES credit_cards(id) ON DELETE RESTRICT,
    CONSTRAINT chk_cct_type CHECK (
        transaction_type IN ('PURCHASE', 'REFUND', 'FEE', 'INTEREST', 'ADJUSTMENT')
    ),
    CONSTRAINT chk_cct_amount CHECK (amount > 0),
    CONSTRAINT chk_cct_status CHECK (status IN ('PENDING', 'POSTED', 'REVERSED'))
) ENGINE=InnoDB;

CREATE TABLE credit_card_statements (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    credit_card_id BIGINT NOT NULL,
    statement_number VARCHAR(40) NOT NULL UNIQUE,
    period_start DATE NOT NULL,
    period_end DATE NOT NULL,
    statement_balance DECIMAL(19,2) NOT NULL,
    minimum_due DECIMAL(19,2) NOT NULL,
    due_date DATE NOT NULL,
    statement_status VARCHAR(20) NOT NULL DEFAULT 'GENERATED',
    generated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_cc_statement_card_due (credit_card_id, due_date),
    CONSTRAINT fk_cc_statements_card FOREIGN KEY (credit_card_id)
        REFERENCES credit_cards(id) ON DELETE RESTRICT,
    CONSTRAINT chk_cc_statement_period CHECK (period_end >= period_start),
    CONSTRAINT chk_cc_statement_amounts CHECK (
        statement_balance >= 0 AND minimum_due >= 0
        AND minimum_due <= statement_balance
    ),
    CONSTRAINT chk_cc_statement_status CHECK (
        statement_status IN ('GENERATED', 'PARTIALLY_PAID', 'PAID', 'OVERDUE')
    )
) ENGINE=InnoDB;

CREATE TABLE credit_card_payments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    statement_id BIGINT NOT NULL,
    funding_account_id BIGINT NOT NULL,
    transaction_id BIGINT NOT NULL UNIQUE,
    payment_amount DECIMAL(19,2) NOT NULL,
    payment_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    paid_at DATETIME(6) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_cc_payments_statement (statement_id),
    CONSTRAINT fk_cc_payments_statement FOREIGN KEY (statement_id)
        REFERENCES credit_card_statements(id) ON DELETE RESTRICT,
    CONSTRAINT fk_cc_payments_account FOREIGN KEY (funding_account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT fk_cc_payments_transaction FOREIGN KEY (transaction_id)
        REFERENCES transactions(id) ON DELETE RESTRICT,
    CONSTRAINT chk_cc_payment_amount CHECK (payment_amount > 0),
    CONSTRAINT chk_cc_payment_status CHECK (
        payment_status IN ('PENDING', 'SUCCESS', 'FAILED', 'REVERSED')
    )
) ENGINE=InnoDB;
```

## 6.5 Fixed deposits

``` sql
CREATE TABLE fixed_deposit_products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_code VARCHAR(30) NOT NULL UNIQUE,
    product_name VARCHAR(100) NOT NULL,
    annual_interest_rate DECIMAL(9,6) NOT NULL,
    compounding_frequency VARCHAR(20) NOT NULL,
    minimum_principal DECIMAL(19,2) NOT NULL,
    minimum_tenure_days INT NOT NULL,
    maximum_tenure_days INT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    effective_from DATE NOT NULL,
    effective_to DATE NULL,

    CONSTRAINT chk_fd_product_rate CHECK (annual_interest_rate >= 0),
    CONSTRAINT chk_fd_product_principal CHECK (minimum_principal > 0),
    CONSTRAINT chk_fd_product_tenure CHECK (
        minimum_tenure_days > 0 AND maximum_tenure_days >= minimum_tenure_days
    ),
    CONSTRAINT chk_fd_product_frequency CHECK (
        compounding_frequency IN ('SIMPLE', 'MONTHLY', 'QUARTERLY', 'HALF_YEARLY', 'YEARLY')
    )
) ENGINE=InnoDB;

CREATE TABLE fixed_deposits (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    fd_number VARCHAR(30) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    funding_account_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    principal DECIMAL(19,2) NOT NULL,
    annual_interest_rate DECIMAL(9,6) NOT NULL,
    start_date DATE NOT NULL,
    maturity_date DATE NOT NULL,
    maturity_amount DECIMAL(19,2) NULL,
    fd_status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_fd_customer_status (customer_id, fd_status),
    INDEX idx_fd_maturity (maturity_date, fd_status),
    CONSTRAINT fk_fd_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_fd_funding_account FOREIGN KEY (funding_account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT fk_fd_product FOREIGN KEY (product_id)
        REFERENCES fixed_deposit_products(id) ON DELETE RESTRICT,
    CONSTRAINT chk_fd_principal CHECK (principal > 0),
    CONSTRAINT chk_fd_rate CHECK (annual_interest_rate >= 0),
    CONSTRAINT chk_fd_dates CHECK (maturity_date > start_date),
    CONSTRAINT chk_fd_status CHECK (
        fd_status IN ('ACTIVE', 'MATURED', 'CLOSED_PREMATURELY', 'CANCELLED')
    )
) ENGINE=InnoDB;
```

## 6.6 Recurring deposits

``` sql
CREATE TABLE recurring_deposit_products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_code VARCHAR(30) NOT NULL UNIQUE,
    product_name VARCHAR(100) NOT NULL,
    annual_interest_rate DECIMAL(9,6) NOT NULL,
    minimum_installment DECIMAL(19,2) NOT NULL,
    minimum_tenure_months INT NOT NULL,
    maximum_tenure_months INT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,

    CONSTRAINT chk_rd_product_rate CHECK (annual_interest_rate >= 0),
    CONSTRAINT chk_rd_product_installment CHECK (minimum_installment > 0),
    CONSTRAINT chk_rd_product_tenure CHECK (
        minimum_tenure_months > 0 AND maximum_tenure_months >= minimum_tenure_months
    )
) ENGINE=InnoDB;

CREATE TABLE recurring_deposits (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    rd_number VARCHAR(30) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    funding_account_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    installment_amount DECIMAL(19,2) NOT NULL,
    installment_frequency VARCHAR(20) NOT NULL DEFAULT 'MONTHLY',
    annual_interest_rate DECIMAL(9,6) NOT NULL,
    start_date DATE NOT NULL,
    maturity_date DATE NOT NULL,
    rd_status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_rd_customer_status (customer_id, rd_status),
    CONSTRAINT fk_rd_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_rd_account FOREIGN KEY (funding_account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT fk_rd_product FOREIGN KEY (product_id)
        REFERENCES recurring_deposit_products(id) ON DELETE RESTRICT,
    CONSTRAINT chk_rd_installment CHECK (installment_amount > 0),
    CONSTRAINT chk_rd_rate CHECK (annual_interest_rate >= 0),
    CONSTRAINT chk_rd_frequency CHECK (installment_frequency = 'MONTHLY'),
    CONSTRAINT chk_rd_dates CHECK (maturity_date > start_date),
    CONSTRAINT chk_rd_status CHECK (
        rd_status IN ('ACTIVE', 'MATURED', 'CLOSED_PREMATURELY', 'CANCELLED')
    )
) ENGINE=InnoDB;

CREATE TABLE rd_installments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    recurring_deposit_id BIGINT NOT NULL,
    installment_number INT NOT NULL,
    due_date DATE NOT NULL,
    amount_due DECIMAL(19,2) NOT NULL,
    amount_paid DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    installment_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    paid_at DATETIME(6) NULL,

    UNIQUE KEY uq_rd_installment_number (recurring_deposit_id, installment_number),
    INDEX idx_rd_installment_due (due_date, installment_status),
    CONSTRAINT fk_rd_installments_rd FOREIGN KEY (recurring_deposit_id)
        REFERENCES recurring_deposits(id) ON DELETE RESTRICT,
    CONSTRAINT chk_rd_installment_amounts CHECK (
        amount_due > 0 AND amount_paid >= 0 AND amount_paid <= amount_due
    ),
    CONSTRAINT chk_rd_installment_status CHECK (
        installment_status IN ('PENDING', 'PARTIALLY_PAID', 'PAID', 'MISSED')
    )
) ENGINE=InnoDB;
```

## 6.7 Loans

``` sql
CREATE TABLE loan_products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_code VARCHAR(30) NOT NULL UNIQUE,
    product_name VARCHAR(100) NOT NULL,
    annual_interest_rate DECIMAL(9,6) NOT NULL,
    minimum_amount DECIMAL(19,2) NOT NULL,
    maximum_amount DECIMAL(19,2) NOT NULL,
    minimum_tenure_months INT NOT NULL,
    maximum_tenure_months INT NOT NULL,
    processing_fee_rate DECIMAL(9,6) NOT NULL DEFAULT 0.000000,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,

    CONSTRAINT chk_loan_product_rate CHECK (annual_interest_rate >= 0),
    CONSTRAINT chk_loan_product_amount CHECK (
        minimum_amount > 0 AND maximum_amount >= minimum_amount
    ),
    CONSTRAINT chk_loan_product_tenure CHECK (
        minimum_tenure_months > 0 AND maximum_tenure_months >= minimum_tenure_months
    ),
    CONSTRAINT chk_loan_processing_fee CHECK (processing_fee_rate >= 0)
) ENGINE=InnoDB;

CREATE TABLE loan_applications (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    application_number VARCHAR(30) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    loan_product_id BIGINT NOT NULL,
    requested_amount DECIMAL(19,2) NOT NULL,
    requested_tenure_months INT NOT NULL,
    declared_monthly_income DECIMAL(19,2) NULL,
    employment_type VARCHAR(50) NULL,
    application_status VARCHAR(24) NOT NULL DEFAULT 'SUBMITTED',
    decision_reason VARCHAR(500) NULL,
    submitted_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    decided_at DATETIME(6) NULL,

    INDEX idx_loan_app_customer (customer_id),
    INDEX idx_loan_app_status (application_status, submitted_at),
    CONSTRAINT fk_loan_app_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_loan_app_product FOREIGN KEY (loan_product_id)
        REFERENCES loan_products(id) ON DELETE RESTRICT,
    CONSTRAINT chk_loan_app_amount CHECK (requested_amount > 0),
    CONSTRAINT chk_loan_app_tenure CHECK (requested_tenure_months > 0),
    CONSTRAINT chk_loan_app_income CHECK (
        declared_monthly_income IS NULL OR declared_monthly_income >= 0
    ),
    CONSTRAINT chk_loan_app_status CHECK (
        application_status IN ('SUBMITTED', 'UNDER_REVIEW', 'APPROVED',
                               'REJECTED', 'NEEDS_CORRECTION', 'CANCELLED')
    )
) ENGINE=InnoDB;

CREATE TABLE loans (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    loan_number VARCHAR(30) NOT NULL UNIQUE,
    loan_application_id BIGINT NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    disbursement_account_id BIGINT NOT NULL,
    principal_amount DECIMAL(19,2) NOT NULL,
    annual_interest_rate DECIMAL(9,6) NOT NULL,
    tenure_months INT NOT NULL,
    emi_amount DECIMAL(19,2) NOT NULL,
    outstanding_principal DECIMAL(19,2) NOT NULL,
    loan_status VARCHAR(20) NOT NULL DEFAULT 'APPROVED',
    disbursed_at DATETIME(6) NULL,
    maturity_date DATE NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_loans_customer_status (customer_id, loan_status),
    CONSTRAINT fk_loans_application FOREIGN KEY (loan_application_id)
        REFERENCES loan_applications(id) ON DELETE RESTRICT,
    CONSTRAINT fk_loans_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_loans_account FOREIGN KEY (disbursement_account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT chk_loans_principal CHECK (principal_amount > 0),
    CONSTRAINT chk_loans_rate CHECK (annual_interest_rate >= 0),
    CONSTRAINT chk_loans_tenure CHECK (tenure_months > 0),
    CONSTRAINT chk_loans_emi CHECK (emi_amount > 0),
    CONSTRAINT chk_loans_outstanding CHECK (
        outstanding_principal >= 0 AND outstanding_principal <= principal_amount
    ),
    CONSTRAINT chk_loans_status CHECK (
        loan_status IN ('APPROVED', 'ACTIVE', 'OVERDUE', 'CLOSED', 'REJECTED')
    )
) ENGINE=InnoDB;

CREATE TABLE loan_schedules (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    loan_id BIGINT NOT NULL,
    installment_number INT NOT NULL,
    due_date DATE NOT NULL,
    principal_due DECIMAL(19,2) NOT NULL,
    interest_due DECIMAL(19,2) NOT NULL,
    total_due DECIMAL(19,2) NOT NULL,
    amount_paid DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    installment_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',

    UNIQUE KEY uq_loan_installment (loan_id, installment_number),
    INDEX idx_loan_schedule_due (due_date, installment_status),
    CONSTRAINT fk_loan_schedule_loan FOREIGN KEY (loan_id)
        REFERENCES loans(id) ON DELETE RESTRICT,
    CONSTRAINT chk_loan_schedule_amounts CHECK (
        principal_due >= 0 AND interest_due >= 0
        AND total_due = principal_due + interest_due
        AND amount_paid >= 0 AND amount_paid <= total_due
    ),
    CONSTRAINT chk_loan_schedule_status CHECK (
        installment_status IN ('PENDING', 'PARTIALLY_PAID', 'PAID', 'OVERDUE')
    )
) ENGINE=InnoDB;

CREATE TABLE loan_repayments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    loan_id BIGINT NOT NULL,
    loan_schedule_id BIGINT NULL,
    transaction_id BIGINT NOT NULL UNIQUE,
    repayment_amount DECIMAL(19,2) NOT NULL,
    principal_component DECIMAL(19,2) NOT NULL,
    interest_component DECIMAL(19,2) NOT NULL,
    fee_component DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    repayment_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    paid_at DATETIME(6) NULL,

    INDEX idx_loan_repayments_loan (loan_id, paid_at),
    CONSTRAINT fk_loan_repayments_loan FOREIGN KEY (loan_id)
        REFERENCES loans(id) ON DELETE RESTRICT,
    CONSTRAINT fk_loan_repayments_schedule FOREIGN KEY (loan_schedule_id)
        REFERENCES loan_schedules(id) ON DELETE RESTRICT,
    CONSTRAINT fk_loan_repayments_transaction FOREIGN KEY (transaction_id)
        REFERENCES transactions(id) ON DELETE RESTRICT,
    CONSTRAINT chk_loan_repayment_amounts CHECK (
        repayment_amount > 0 AND principal_component >= 0
        AND interest_component >= 0 AND fee_component >= 0
        AND repayment_amount = principal_component + interest_component + fee_component
    ),
    CONSTRAINT chk_loan_repayment_status CHECK (
        repayment_status IN ('PENDING', 'SUCCESS', 'FAILED', 'REVERSED')
    )
) ENGINE=InnoDB;
```

## 6.8 Fee rules and fee assessments

``` sql
CREATE TABLE fee_rules (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    fee_code VARCHAR(40) NOT NULL,
    fee_name VARCHAR(120) NOT NULL,
    applies_to VARCHAR(40) NOT NULL,
    calculation_type VARCHAR(20) NOT NULL DEFAULT 'FIXED',
    fee_amount DECIMAL(19,2) NOT NULL DEFAULT 0.00,
    fee_rate DECIMAL(9,6) NOT NULL DEFAULT 0.000000,
    currency_code CHAR(3) NOT NULL DEFAULT 'INR',
    effective_from DATE NOT NULL,
    effective_to DATE NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_fee_rules_code_dates (fee_code, effective_from, effective_to),
    CONSTRAINT chk_fee_calculation_type CHECK (
        calculation_type IN ('FIXED', 'PERCENTAGE')
    ),
    CONSTRAINT chk_fee_values CHECK (fee_amount >= 0 AND fee_rate >= 0),
    CONSTRAINT chk_fee_dates CHECK (
        effective_to IS NULL OR effective_to >= effective_from
    )
) ENGINE=InnoDB;

CREATE TABLE fee_assessments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    fee_rule_id BIGINT NOT NULL,
    account_id BIGINT NULL,
    customer_id BIGINT NOT NULL,
    transaction_id BIGINT NULL,
    business_event_key VARCHAR(100) NOT NULL UNIQUE,
    assessed_amount DECIMAL(19,2) NOT NULL,
    assessment_status VARCHAR(20) NOT NULL DEFAULT 'ASSESSED',
    assessed_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_fee_assessments_customer (customer_id, assessed_at),
    CONSTRAINT fk_fee_assessment_rule FOREIGN KEY (fee_rule_id)
        REFERENCES fee_rules(id) ON DELETE RESTRICT,
    CONSTRAINT fk_fee_assessment_account FOREIGN KEY (account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT fk_fee_assessment_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_fee_assessment_transaction FOREIGN KEY (transaction_id)
        REFERENCES transactions(id) ON DELETE RESTRICT,
    CONSTRAINT chk_fee_assessed_amount CHECK (assessed_amount >= 0),
    CONSTRAINT chk_fee_assessment_status CHECK (
        assessment_status IN ('ASSESSED', 'POSTED', 'WAIVED', 'REVERSED')
    )
) ENGINE=InnoDB;
```

The unique `business_event_key` prevents charging the same fee twice for
the same event. Define a stable key format in the service layer, for
example `ACCOUNT:123:ANNUAL_FEE:2027`.

## 6.9 Interest rules and postings

``` sql
CREATE TABLE interest_rate_rules (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    rule_code VARCHAR(40) NOT NULL,
    product_type VARCHAR(30) NOT NULL,
    product_id BIGINT NULL,
    annual_rate DECIMAL(9,6) NOT NULL,
    compounding_frequency VARCHAR(20) NOT NULL,
    day_count_convention VARCHAR(20) NOT NULL DEFAULT 'ACTUAL_365',
    effective_from DATE NOT NULL,
    effective_to DATE NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,

    INDEX idx_interest_rules_product_dates (product_type, product_id, effective_from),
    CONSTRAINT chk_interest_rate CHECK (annual_rate >= 0),
    CONSTRAINT chk_interest_compounding CHECK (
        compounding_frequency IN ('SIMPLE', 'MONTHLY', 'QUARTERLY',
                                  'HALF_YEARLY', 'YEARLY')
    ),
    CONSTRAINT chk_interest_day_count CHECK (
        day_count_convention IN ('ACTUAL_365', 'ACTUAL_366', '30_360')
    ),
    CONSTRAINT chk_interest_dates CHECK (
        effective_to IS NULL OR effective_to >= effective_from
    )
) ENGINE=InnoDB;

CREATE TABLE interest_postings (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    interest_rule_id BIGINT NOT NULL,
    account_id BIGINT NOT NULL,
    transaction_id BIGINT NOT NULL UNIQUE,
    period_start DATE NOT NULL,
    period_end DATE NOT NULL,
    principal_basis DECIMAL(19,2) NOT NULL,
    applied_rate DECIMAL(9,6) NOT NULL,
    interest_amount DECIMAL(19,2) NOT NULL,
    posting_status VARCHAR(20) NOT NULL DEFAULT 'POSTED',
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    UNIQUE KEY uq_interest_account_period (account_id, period_start, period_end),
    CONSTRAINT fk_interest_posting_rule FOREIGN KEY (interest_rule_id)
        REFERENCES interest_rate_rules(id) ON DELETE RESTRICT,
    CONSTRAINT fk_interest_posting_account FOREIGN KEY (account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT fk_interest_posting_transaction FOREIGN KEY (transaction_id)
        REFERENCES transactions(id) ON DELETE RESTRICT,
    CONSTRAINT chk_interest_posting_period CHECK (period_end >= period_start),
    CONSTRAINT chk_interest_posting_values CHECK (
        principal_basis >= 0 AND applied_rate >= 0 AND interest_amount >= 0
    ),
    CONSTRAINT chk_interest_posting_status CHECK (
        posting_status IN ('POSTED', 'REVERSED')
    )
) ENGINE=InnoDB;
```

## 6.10 Notifications

``` sql
CREATE TABLE notifications (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer_id BIGINT NOT NULL,
    notification_type VARCHAR(40) NOT NULL,
    title VARCHAR(160) NOT NULL,
    message VARCHAR(1000) NOT NULL,
    related_entity_type VARCHAR(50) NULL,
    related_entity_id VARCHAR(80) NULL,
    notification_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    read_at DATETIME(6) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_notifications_customer_status (customer_id, notification_status, created_at),
    CONSTRAINT fk_notifications_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT chk_notifications_status CHECK (
        notification_status IN ('PENDING', 'READ', 'SENT', 'FAILED')
    )
) ENGINE=InnoDB;
```

------------------------------------------------------------------------

# 7. P2 Extension Schema

## 7.1 Cheque books and cheques

``` sql
CREATE TABLE cheque_book_requests (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    request_number VARCHAR(30) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    account_id BIGINT NOT NULL,
    leaf_count INT NOT NULL,
    request_status VARCHAR(20) NOT NULL DEFAULT 'SUBMITTED',
    requested_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    decided_at DATETIME(6) NULL,

    INDEX idx_cheque_requests_customer (customer_id),
    CONSTRAINT fk_cheque_req_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_cheque_req_account FOREIGN KEY (account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT chk_cheque_leaf_count CHECK (leaf_count IN (10, 25, 50)),
    CONSTRAINT chk_cheque_request_status CHECK (
        request_status IN ('SUBMITTED', 'APPROVED', 'REJECTED', 'ISSUED', 'CANCELLED')
    )
) ENGINE=InnoDB;

CREATE TABLE cheques (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    cheque_book_request_id BIGINT NOT NULL,
    account_id BIGINT NOT NULL,
    cheque_number VARCHAR(30) NOT NULL UNIQUE,
    cheque_status VARCHAR(20) NOT NULL DEFAULT 'ISSUED',
    payee_name VARCHAR(160) NULL,
    amount DECIMAL(19,2) NULL,
    issue_date DATE NULL,
    presented_at DATETIME(6) NULL,
    status_reason VARCHAR(500) NULL,

    INDEX idx_cheques_account_status (account_id, cheque_status),
    CONSTRAINT fk_cheques_book_request FOREIGN KEY (cheque_book_request_id)
        REFERENCES cheque_book_requests(id) ON DELETE RESTRICT,
    CONSTRAINT fk_cheques_account FOREIGN KEY (account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT chk_cheque_status CHECK (
        cheque_status IN ('ISSUED', 'PRESENTED', 'CLEARED', 'BOUNCED', 'STOPPED', 'CANCELLED')
    ),
    CONSTRAINT chk_cheque_amount CHECK (amount IS NULL OR amount > 0)
) ENGINE=InnoDB;
```

## 7.2 Complaints and complaint history

``` sql
CREATE TABLE complaints (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    complaint_number VARCHAR(30) NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    category VARCHAR(50) NOT NULL,
    subject VARCHAR(160) NOT NULL,
    description TEXT NOT NULL,
    complaint_status VARCHAR(30) NOT NULL DEFAULT 'OPEN',
    assigned_to BIGINT NULL,
    resolution_summary VARCHAR(1000) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),

    INDEX idx_complaints_customer_status (customer_id, complaint_status),
    INDEX idx_complaints_assignee_status (assigned_to, complaint_status),
    CONSTRAINT fk_complaints_customer FOREIGN KEY (customer_id)
        REFERENCES customers(id) ON DELETE RESTRICT,
    CONSTRAINT fk_complaints_assignee FOREIGN KEY (assigned_to)
        REFERENCES users(id) ON DELETE RESTRICT,
    CONSTRAINT chk_complaints_status CHECK (
        complaint_status IN (
            'OPEN', 'IN_PROGRESS', 'WAITING_FOR_CUSTOMER', 'RESOLVED', 'CLOSED'
        )
    )
) ENGINE=InnoDB;

CREATE TABLE complaint_history (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    complaint_id BIGINT NOT NULL,
    changed_by BIGINT NOT NULL,
    previous_status VARCHAR(30) NULL,
    new_status VARCHAR(30) NOT NULL,
    note VARCHAR(1000) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_complaint_history_complaint (complaint_id, created_at),
    CONSTRAINT fk_complaint_history_complaint FOREIGN KEY (complaint_id)
        REFERENCES complaints(id) ON DELETE RESTRICT,
    CONSTRAINT fk_complaint_history_user FOREIGN KEY (changed_by)
        REFERENCES users(id) ON DELETE RESTRICT
) ENGINE=InnoDB;
```

## 7.3 Account holds (optional)

Use this table only if the application implements pending authorizations
or reserved funds. Do not add it to the first release unless the
available-balance model is clearly defined.

``` sql
CREATE TABLE account_holds (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    account_id BIGINT NOT NULL,
    hold_reference VARCHAR(40) NOT NULL UNIQUE,
    amount DECIMAL(19,2) NOT NULL,
    hold_reason VARCHAR(255) NOT NULL,
    hold_status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    expires_at DATETIME(6) NULL,
    released_at DATETIME(6) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),

    INDEX idx_account_holds_account_status (account_id, hold_status),
    CONSTRAINT fk_account_holds_account FOREIGN KEY (account_id)
        REFERENCES accounts(id) ON DELETE RESTRICT,
    CONSTRAINT chk_account_hold_amount CHECK (amount > 0),
    CONSTRAINT chk_account_hold_status CHECK (
        hold_status IN ('ACTIVE', 'RELEASED', 'CAPTURED', 'EXPIRED')
    )
) ENGINE=InnoDB;
```

## 7.4 System settings

``` sql
CREATE TABLE system_settings (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    setting_key VARCHAR(100) NOT NULL UNIQUE,
    setting_value VARCHAR(1000) NOT NULL,
    description VARCHAR(255) NULL,
    is_sensitive BOOLEAN NOT NULL DEFAULT FALSE,
    updated_by BIGINT NULL,
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),

    CONSTRAINT fk_system_settings_user FOREIGN KEY (updated_by)
        REFERENCES users(id) ON DELETE RESTRICT
) ENGINE=InnoDB;
```

Do not store database passwords, API secrets, private keys, or other
credentials in this table. Use environment variables or a secrets
manager.

------------------------------------------------------------------------

# 8. Seed Data

The following seed data creates initial roles, permissions, and account
types. It contains no real customer information.

## 8.1 Roles

``` sql
INSERT INTO roles (role_code, role_name, description) VALUES
('CUSTOMER', 'Customer', 'Access to own banking records'),
('EMPLOYEE', 'Employee', 'General branch servicing'),
('CASHIER', 'Cashier', 'Authorized cash operations'),
('LOAN_OFFICER', 'Loan Officer', 'Loan application and repayment operations'),
('ADMIN', 'Administrator', 'Bank operations administration'),
('SUPER_ADMIN', 'Super Administrator', 'System and role administration');
```

## 8.2 Permissions

``` sql
INSERT INTO permissions (permission_code, description) VALUES
('CUSTOMER_VIEW_OWN', 'View own customer profile'),
('CUSTOMER_UPDATE_OWN', 'Update permitted own profile fields'),
('KYC_SUBMIT', 'Submit KYC information'),
('KYC_REVIEW', 'Review KYC submissions'),
('ACCOUNT_APPLY', 'Apply for a bank account'),
('ACCOUNT_VIEW_OWN', 'View own accounts'),
('ACCOUNT_APPROVE', 'Approve account applications'),
('ACCOUNT_FREEZE', 'Freeze or unfreeze accounts'),
('ACCOUNT_CLOSE', 'Complete account closure'),
('CASH_DEPOSIT', 'Record authorized cash deposits'),
('CASH_WITHDRAW', 'Record authorized cash withdrawals'),
('TRANSFER_CREATE', 'Create internal transfers'),
('TRANSACTION_VIEW_OWN', 'View own transaction history'),
('CARD_APPLY', 'Apply for debit card'),
('CARD_APPROVE', 'Review debit card applications'),
('CREDIT_CARD_REVIEW', 'Review credit card applications'),
('LOAN_REVIEW', 'Review loan applications'),
('FEE_CONFIGURE', 'Configure bank fees'),
('PRODUCT_CONFIGURE', 'Configure banking products'),
('EMPLOYEE_MANAGE', 'Manage employee access'),
('AUDIT_VIEW', 'View audit events'),
('REPORT_VIEW', 'View operational reports');
```

Assign permissions to roles in `role_permissions` through seed scripts
after agreeing the exact permission matrix. Do not automatically grant
every permission to every employee role.

## 8.3 Account types

``` sql
INSERT INTO account_types (
    type_code, type_name, description,
    minimum_opening_deposit, minimum_balance,
    annual_interest_rate, daily_withdrawal_limit,
    effective_from
) VALUES
(
    'SAVINGS', 'Savings Account',
    'Demonstration savings account product',
    0.00, 0.00, 2.500000, 50000.00,
    CURRENT_DATE
),
(
    'CURRENT', 'Current Account',
    'Demonstration current account product',
    0.00, 0.00, 0.000000, 200000.00,
    CURRENT_DATE
);
```

These are fictional demonstration values. They are not a bank's actual
product terms or charges.

------------------------------------------------------------------------

# 9. Critical Database Workflows

## 9.1 Deposit transaction

All operations must use one JDBC connection and one database
transaction.

Logical sequence: 1. Validate account and amount. 2. Begin transaction.
3. Lock the account row. 4. Insert `transactions` row. 5. Insert one
`CREDIT` row in `transaction_entries`. 6. Update `accounts.balance`. 7.
Mark the transaction `SUCCESS` and set `posted_at`. 8. Commit.

If any step fails, roll back.

Example balance update:

``` sql
UPDATE accounts
SET balance = balance + ?
WHERE id = ?
  AND account_status = 'ACTIVE';
```

Verify exactly one row was updated.

## 9.2 Withdrawal transaction

Logical sequence: 1. Validate account, amount, status, and limits. 2.
Begin transaction. 3. Lock the account row using
`SELECT ... FOR UPDATE`. 4. Check sufficient balance. 5. Insert
transaction header. 6. Insert `DEBIT` ledger entry. 7. Update account
balance. 8. Mark transaction successful. 9. Commit.

Example conditional update:

``` sql
UPDATE accounts
SET balance = balance - ?
WHERE id = ?
  AND account_status = 'ACTIVE'
  AND balance >= ?;
```

Verify exactly one row was updated. If zero rows were updated, treat it
as an ineligible account or insufficient balance after checking the
exact reason safely.

## 9.3 Internal transfer transaction

Use a single JDBC connection. Lock source and destination rows in a
deterministic order to reduce deadlocks.

Logical sequence: 1. Validate request and idempotency key. 2. Begin
transaction. 3. Insert or claim the idempotency request key. 4. Lock
both accounts in ascending internal ID order. 5. Verify both accounts
are active and eligible. 6. Verify source balance. 7. Insert
`transactions` header. 8. Insert `transfers` record. 9. Insert source
`DEBIT` ledger entry. 10. Insert destination `CREDIT` ledger entry. 11.
Debit source balance. 12. Credit destination balance. 13. Mark transfer,
transaction, and request successful. 14. Commit.

If any step fails, roll back the entire operation. A retry using the
same idempotency key must return the original result rather than post
again.

## 9.4 Reversal

Never delete or edit the original posted transaction. Create a new
`REVERSAL` transaction with opposite ledger entries and set its
`related_transaction_id` to the original transaction. Validate that the
original has not already been reversed.

## 9.5 Ledger reconciliation

For each account:

`Expected balance = opening balance + total credits - total debits`

The project must define how the opening balance is represented.
Recommended: create an opening-balance transaction and ledger posting
when an account is initially funded. Do not silently seed a non-zero
balance without a corresponding ledger record.

------------------------------------------------------------------------

# 10. Indexing Strategy

Indexes should support the queries used by the application, not be added
indiscriminately.

  -----------------------------------------------------------------------------------------
  Table                    Index / unique key                       Query supported
  ------------------------ ---------------------------------------- -----------------------
  `customers`              unique `customer_number`                 Customer lookup

  `customers`              unique `email`, unique `phone`           Duplicate checks

  `users`                  unique `username`                        Login

  `accounts`               unique `account_number`                  Account lookup

  `accounts`               `(customer_id)`                          Customer account list

  `accounts`               `(account_type_id, account_status)`      Account reporting

  `account_applications`   `(application_status, submitted_at)`     Pending application
                                                                    queue

  `customer_documents`     `(customer_id)`                          Customer KYC details

  `customer_documents`     `(document_status)`                      KYC review queue

  `transactions`           unique `transaction_reference`           Receipt lookup

  `transactions`           `(created_at)`                           Date reports

  `transaction_entries`    `(account_id, created_at, id)`           Account statement

  `transaction_entries`    `(transaction_id)`                       Transaction ledger

  `transfers`              unique `idempotency_key`                 Duplicate prevention

  `transfers`              `(source_account_id, created_at)`        Sent transfer history

  `transfers`              `(destination_account_id, created_at)`   Received transfer
                                                                    history

  `audit_logs`             `(actor_user_id, created_at)`            Actor audit history

  `audit_logs`             `(entity_type, entity_id)`               Entity audit history
  -----------------------------------------------------------------------------------------

Avoid redundant indexes that duplicate the leftmost columns of existing
indexes. Confirm query plans with `EXPLAIN` as data grows.

------------------------------------------------------------------------

# 11. Data Retention and Privacy

-   Use fictional data in development, tests, and demonstrations.
-   Collect only the fields needed for the feature.
-   Mask customer identity references and card numbers in UI output.
-   Never store card CVV.
-   Never store passwords or PINs in plaintext.
-   Do not log authentication secrets.
-   Restrict audit logs to authorized roles.
-   Do not cascade-delete financial history.
-   Define a retention and deletion policy before any real personal data
    is introduced.
-   This project does not define legal retention periods or satisfy
    banking regulatory obligations.

------------------------------------------------------------------------

# 12. Migration Plan

Use numbered, immutable SQL migrations. Once a migration has been
applied to a shared environment, do not edit it; add a new migration.

Recommended files:

``` text
database/
└── migrations/
    ├── V1__create_customers_and_users.sql
    ├── V2__create_roles_and_permissions.sql
    ├── V3__create_customer_kyc_tables.sql
    ├── V4__create_account_products_and_applications.sql
    ├── V5__create_accounts.sql
    ├── V6__create_transactions_and_ledger.sql
    ├── V7__create_transfers_and_idempotency.sql
    ├── V8__create_audit_logs.sql
    ├── V9__seed_initial_roles_and_products.sql
    ├── V10__create_branches_and_employees.sql
    ├── V11__create_debit_cards.sql
    ├── V12__create_credit_cards.sql
    ├── V13__create_fixed_and_recurring_deposits.sql
    ├── V14__create_loans.sql
    ├── V15__create_fees_and_interest.sql
    ├── V16__create_notifications.sql
    └── V17__create_cheques_and_complaints.sql
```

Flyway is optional. If not used, implement a simple schema-version table
and migration runner or execute scripts in documented order. Do not run
the entire schema repeatedly against an existing database without
migration tracking.

------------------------------------------------------------------------

# 13. Java Model Mapping

Suggested Java model classes:

  Java class             Database table(s)
  ---------------------- ------------------------
  `Customer`             `customers`
  `User`                 `users`
  `Role`                 `roles`
  `Permission`           `permissions`
  `CustomerAddress`      `customer_addresses`
  `CustomerDocument`     `customer_documents`
  `KycReview`            `kyc_reviews`
  `Nominee`              `nominees`
  `AccountType`          `account_types`
  `AccountApplication`   `account_applications`
  `Account`              `accounts`
  `Transaction`          `transactions`
  `TransactionEntry`     `transaction_entries`
  `Transfer`             `transfers`
  `AuditLog`             `audit_logs`
  `Card`                 `cards`
  `CreditCard`           `credit_cards`
  `FixedDeposit`         `fixed_deposits`
  `RecurringDeposit`     `recurring_deposits`
  `Loan`                 `loans`

Use `BigDecimal` for all monetary fields. Use `LocalDate` for date-only
fields and `LocalDateTime` for `DATETIME(6)` values, with a consistent
UTC policy.

------------------------------------------------------------------------

# 14. Required Database Tests

The following tests are mandatory before considering P0 complete:

1.  Duplicate customer number is rejected.
2.  Duplicate account number is rejected.
3.  Duplicate username is rejected.
4.  Invalid foreign-key reference is rejected.
5.  Customer cannot be deleted while referenced by accounts.
6.  Zero/negative financial amount is rejected.
7.  Deposit creates one transaction and one credit ledger entry.
8.  Withdrawal creates one transaction and one debit ledger entry.
9.  Failed withdrawal leaves balance unchanged.
10. Successful transfer creates linked debit and credit entries.
11. Failed transfer rolls back both account balances.
12. Duplicate idempotency key does not create a second transfer.
13. Concurrent withdrawals cannot spend the same balance twice.
14. Ledger reconciliation matches account balance.
15. Reversal creates a new transaction and preserves the original.
16. Customer ownership checks prevent cross-customer access.
17. Audit events are created for sensitive administrative actions.
18. Migration scripts run in order on an empty database.

------------------------------------------------------------------------

# 15. Implementation Order

Build the database in this order:

  ----------------------------------------------------------------------------
                          Step Tables                    Why
  ---------------------------- ------------------------- ---------------------
                             1 `customers`, `users`      Identity and login
                                                         foundation

                             2 `roles`, `permissions`,   Authorization
                               mappings                  

                             3 Addresses, documents, KYC Customer onboarding
                               reviews, nominees         

                             4 `account_types`,          Account application
                               `account_applications`,   workflow
                               reviews                   

                             5 `accounts`                Account lifecycle

                             6 `transactions`,           Financial ledger
                               `transaction_entries`     

                             7 `transfers`,              Safe internal
                               `transaction_requests`    transfers

                             8 `audit_logs`              Operational
                                                         traceability

                             9 Branches, employees       Staff operations

                            10 Cards and credit cards    Card products

                            11 FD, RD, loans             Deposit and lending
                                                         products

                            12 Fees, interest,           Product operations
                               notifications             

                            13 Cheques, complaints,      Future operations
                               holds                     
  ----------------------------------------------------------------------------

Do not create every extension table before the core workflows work.
Build and test each migration with the Java DAO and service
implementation that uses it.

------------------------------------------------------------------------

# 16. Open Design Decisions

These decisions must be finalized before implementation of the relevant
module:

  -----------------------------------------------------------------------
  Decision                            Initial recommendation
  ----------------------------------- -----------------------------------
  Primary key                         `BIGINT AUTO_INCREMENT`

  Public identifiers                  Unique generated strings

  Currency                            INR only

  Account balance                     Cached balance reconciled to ledger

  Ledger model                        Transaction header plus
                                      debit/credit entries

  Opening balance                     Posted opening-balance transaction

  Transaction status                  Pending, success, failed, reversed

  Transfer scope                      Internal accounts only in P0

  Idempotency                         Unique request key plus request
                                      fingerprint

  Employee identity                   Shared `users` table with
                                      one-to-one employee profile

  KYC                                 Fictional metadata only

  Card security                       No CVV or plaintext PIN columns

  Migration                           Versioned SQL migrations

  Timestamps                          UTC storage convention

  Branches                            P1 extension

  Account holds                       P2 unless available-balance
                                      simulation is required
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 17. Final Database Design Rules

1.  The ledger is the historical source of financial activity.
2.  The account balance is a current-state value and must reconcile to
    the ledger.
3.  Every financial operation must have a unique transaction reference.
4.  Transfers must debit and credit within one database transaction.
5.  Duplicate requests must not create duplicate postings.
6.  Completed ledger entries are immutable.
7.  Corrections are represented by reversal or adjustment transactions.
8.  Foreign keys and unique constraints are part of correctness, not
    optional decoration.
9.  Every query that accepts user input must use `PreparedStatement`.
10. Every customer-facing query must enforce customer ownership.
11. Sensitive status changes must be audited.
12. Rates, fees, and limits must be configurable and versioned.
13. The P0 schema must be implemented and tested before P1/P2 modules.
14. This schema is a learning-project baseline, not a certified
    production banking database.

**End of Database Schema Design**
