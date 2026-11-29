# PRODUCT REQUIREMENTS DOCUMENT (PRD)

## Bank Management System

  -----------------------------------------------------------------------
  Document control                    Value
  ----------------------------------- -----------------------------------
  Product                             Bank Management System (BMS)

  Document type                       Product Requirements Document

  Version                             2.0

  Status                              Detailed draft for review

  Prepared for                        Software development / academic
                                      portfolio project

  Application release                 Version 1: Console-based
                                      application

  Primary stack                       Core Java 21, JDBC, MySQL 8, Maven

  Architecture                        Layered Java application:
                                      Presentation → Service → DAO → JDBC
                                      → MySQL

  Last updated                        29 November 2026
  -----------------------------------------------------------------------

> **Project classification:** This is a software-engineering banking
> simulation for learning and portfolio demonstration. It is not a
> licensed bank, core-banking platform, payment processor, or production
> system for holding real customer funds. KYC, cards, ATM, UPI, NEFT,
> RTGS, IMPS, credit checks, and external notifications are simulated
> unless separately connected to authorized providers and reviewed for
> regulatory compliance.

------------------------------------------------------------------------

# 1. Executive Summary

The Bank Management System (BMS) is a database-backed application that
models the principal operational workflows of a retail bank. The product
provides customer onboarding, identity-document review, deposit-account
opening, account servicing, cash transactions, internal transfers,
transaction history, card lifecycle management, credit-card billing,
term deposits, recurring deposits, loan servicing, cheque-book requests,
fees, interest, customer support, and administrative controls.

The first delivery is a console-based Java application. It is
intentionally implemented with Core Java and JDBC so that the developer
demonstrates object-oriented programming, SQL, transaction management,
database integrity, exception handling, testing, and layered application
design without relying on Spring Boot, Hibernate, or JPA.

The product is designed in releases. The first release concentrates on
the financially critical foundation: customers, users and roles, KYC
workflow, savings/current account applications, account lifecycle,
deposits, withdrawals, internal transfers, transaction ledger, audit
trail, and basic statements. Additional banking products are introduced
only after the core ledger and account workflows are reliable.

## 1.1 Product vision

Provide a clear, reliable, auditable banking simulation in which every
customer, account, application, financial operation, approval, and
status change is traceable.

## 1.2 Product objectives

1.  Deliver end-to-end customer and account lifecycle workflows.
2.  Maintain accurate account balances and a traceable transaction
    ledger.
3.  Ensure multi-step financial operations are atomic and recoverable.
4.  Enforce customer ownership and employee role permissions.
5.  Provide consistent business rules for deposits, withdrawals,
    transfers, cards, deposits, and loans.
6.  Make rates, fees, limits, and product rules configurable rather than
    scattering values through code.
7.  Provide meaningful audit records for sensitive operations.
8.  Demonstrate maintainable Core Java and JDBC engineering practices.
9.  Provide automated unit and database integration tests.
10. Create a foundation that can later support a graphical client or
    HTTP API without rewriting business logic.

## 1.3 Success measures

The project is considered successful when: - All P0 acceptance criteria
in this document pass. - No completed transfer can debit one account
without crediting the other. - No transaction can cause a negative
balance unless an explicitly configured overdraft facility permits it. -
Every completed financial operation has a unique reference and ledger
record. - Customers cannot view or modify another customer's private
records. - Unauthorized staff operations are rejected by the service
layer. - Database integration tests verify commit, rollback, and
concurrent withdrawal behavior. - The application can be built and run
from a clean checkout using the documented Maven and MySQL setup.

------------------------------------------------------------------------

# 2. Product Scope and Boundaries

## 2.1 In scope

The product includes the following functional domains:

1.  Customer registration and profile maintenance.
2.  User authentication and role-based authorization.
3.  Simulated KYC submission and review.
4.  Savings and current account application, approval, activation,
    servicing, freezing, and closure.
5.  Cash deposit and withdrawal simulation.
6.  Internal account-to-account transfers.
7.  Transaction history, receipts, and account statements.
8.  Debit/ATM card application and lifecycle simulation.
9.  Credit-card application, spending simulation, billing, and payments.
10. Fixed Deposit and Recurring Deposit workflows.
11. Loan application, approval, disbursement simulation, repayment, and
    closure.
12. Cheque-book requests and cheque lifecycle simulation.
13. Configurable fees, charges, limits, and interest rules.
14. Notifications and customer service requests.
15. Employee, branch, and administrator operations.
16. Audit logging, operational reporting, and reconciliation.
17. Unit testing, integration testing, database migration, backup, and
    recovery documentation.

## 2.2 Out of scope

The following are not delivered by the standalone application: -
Real-money custody or settlement. - Direct connection to UPI, IMPS,
NEFT, RTGS, SWIFT, card networks, ATM switches, or payment gateways. -
Real Aadhaar/PAN verification or government identity integrations. -
Real credit bureau enquiries or legally binding credit decisions. - Real
cheque clearing through banking networks. - Production SMS/email
delivery unless an approved provider is configured. - Regulatory
reporting or certification for an actual financial institution. -
Internet-facing production deployment with real customer data. - Mobile
banking, internet banking web UI, or public REST API in Release 1.

## 2.3 Assumptions

-   The initial application is operated locally or in a controlled
    demonstration environment.
-   MySQL is the authoritative persistence store.
-   Java 21 is the target runtime.
-   Maven is used for dependency and build management.
-   The console is the initial user interface.
-   Test customers, accounts, cards, identity references, and
    transactions are fictional.
-   One configured currency is used initially (INR for demonstration);
    currency conversion is not part of Release 1.
-   Product rates, charges, limits, and eligibility criteria are sample
    configuration values and must be labelled as such.

## 2.4 Constraints

-   No Spring Boot, Spring MVC, Hibernate, or JPA.
-   JDBC is used for database access.
-   SQL must be parameterized with `PreparedStatement`.
-   Financial values must use `BigDecimal` in Java and `DECIMAL` in
    MySQL.
-   Business logic must not be implemented in `Main.java` or DAO
    classes.
-   Financial operations must use explicit JDBC transaction boundaries.
-   Database credentials and secrets must not be committed to source
    control.

------------------------------------------------------------------------

# 3. Stakeholders and User Personas

## 3.1 Stakeholders

  -----------------------------------------------------------------------
  Stakeholder                         Interest / responsibility
  ----------------------------------- -----------------------------------
  Customer                            Uses banking services and views own
                                      records

  Branch employee                     Assists with customer and account
                                      servicing

  Cashier                             Records simulated cash deposits and
                                      withdrawals

  Loan officer                        Reviews loan applications and
                                      repayments

  Operations administrator            Approves requests and monitors
                                      operations

  Super administrator                 Manages roles, configuration, and
                                      system access

  Developer / maintainer              Builds, tests, deploys, and
                                      supports the application

  Project reviewer                    Evaluates requirements coverage and
                                      implementation quality
  -----------------------------------------------------------------------

## 3.2 Customer persona

A retail customer wants to register, submit KYC information, open a
savings account, deposit money, transfer funds to another account, view
the transaction history, and request a debit card. The customer must
only access accounts linked to their own customer profile.

## 3.3 Branch employee persona

A branch employee searches for a customer, reviews submitted
information, checks application status, assists with account-opening
requests, and records permitted service actions. The employee must not
be able to change system-wide fee configuration unless assigned that
permission.

## 3.4 Cashier persona

A cashier locates an eligible account, records a cash deposit or
permitted withdrawal, receives a unique transaction reference, and
provides a receipt. The cashier cannot approve their own restricted
administrative requests.

## 3.5 Loan officer persona

A loan officer reviews an application, checks the information captured
for the simulation, records a decision and reason, and monitors
repayment schedules. The officer cannot alter a completed repayment
ledger entry.

## 3.6 Administrator persona

An administrator manages applications, customer/account status, staff
access, product configuration, fees, operational reports, and audit
review within the administrator's assigned scope.

------------------------------------------------------------------------

# 4. Roles, Permissions, and Access Control

## 4.1 Role definitions

  -----------------------------------------------------------------------
  Role                                Primary access
  ----------------------------------- -----------------------------------
  CUSTOMER                            Own profile, own applications, own
                                      accounts, own transactions, own
                                      cards and products

  EMPLOYEE                            Customer servicing and permitted
                                      application review

  CASHIER                             Authorized cash deposit/withdrawal
                                      workflows

  LOAN_OFFICER                        Loan application and repayment
                                      workflows

  ADMIN                               Operational administration,
                                      approvals, reports, configuration
                                      within assigned scope

  SUPER_ADMIN                         Role administration and high-level
                                      system configuration
  -----------------------------------------------------------------------

## 4.2 Permission model

Permissions must be represented explicitly. Example permission codes:

-   `CUSTOMER_REGISTER`
-   `CUSTOMER_VIEW_OWN`
-   `CUSTOMER_UPDATE_OWN`
-   `KYC_SUBMIT`
-   `KYC_REVIEW`
-   `ACCOUNT_APPLY`
-   `ACCOUNT_VIEW_OWN`
-   `ACCOUNT_APPROVE`
-   `ACCOUNT_FREEZE`
-   `ACCOUNT_CLOSE`
-   `CASH_DEPOSIT`
-   `CASH_WITHDRAW`
-   `TRANSFER_CREATE`
-   `TRANSACTION_VIEW_OWN`
-   `CARD_APPLY`
-   `CARD_APPROVE`
-   `LOAN_REVIEW`
-   `LOAN_APPROVE`
-   `FEE_CONFIGURE`
-   `EMPLOYEE_MANAGE`
-   `AUDIT_VIEW`
-   `REPORT_VIEW`

## 4.3 Authorization requirements

-   Authorization is checked in the service layer for every protected
    use case.
-   Customer ownership is checked using the authenticated customer
    identity, not a customer ID supplied by the caller alone.
-   A role's menu visibility is not an authorization control.
-   Denied operations must not change business data.
-   Sensitive administrative actions must record actor, action, target,
    timestamp, and outcome.
-   Where maker-checker is enabled, the user who creates a request
    cannot approve that same request.

------------------------------------------------------------------------

# 5. Functional Requirements

Priority: - **P0:** Required for the first usable release. - **P1:**
Required for the extended banking simulation. - **P2:** Optional future
capability.

Each requirement has a stable identifier for implementation and testing.

## 5.1 Customer Onboarding and Profile

### FR-CUS-001: Customer registration (P0)

The system shall allow a new customer to register with the required
profile fields.

Required fields: - Full legal name. - Date of birth. - Mobile number. -
Email address (where available). - Residential address. - Password
credential created through the authentication workflow.

Acceptance criteria: - A unique customer number is generated. - Required
fields are validated. - Duplicate configured identifiers are rejected
with a clear message. - Password plaintext is never persisted. -
Creation timestamp is stored. - Initial customer status is `PENDING` or
the configured onboarding state.

### FR-CUS-002: Customer profile view (P0)

A customer shall be able to view their own profile and account summary.

Acceptance criteria: - The customer can view only their own profile. -
Sensitive identifiers are masked. - Missing optional values are
displayed clearly. - The service layer verifies customer ownership.

### FR-CUS-003: Profile update (P0)

A customer shall be able to update permitted profile fields.

Acceptance criteria: - Updated fields are validated. - Important changes
are timestamped. - Restricted identity changes are routed to review
rather than silently accepted. - The system records the actor and
changed field category.

### FR-CUS-004: Address management (P1)

The system shall support current and permanent addresses, with address
type, line, city, state, postal code, and country.

### FR-CUS-005: Nominee management (P1)

A customer shall be able to add, view, update, or request removal of
nominee details where the product supports nominees. Nominee changes
must be audited.

### FR-CUS-006: Customer status (P0)

The system shall support `PENDING`, `ACTIVE`, `BLOCKED`, and `CLOSED`
customer statuses. Blocked customers cannot initiate prohibited
operations.

## 5.2 Authentication and Session Management

### FR-AUTH-001: Login (P0)

The system shall authenticate customers and employees using a username
or configured login identifier and password.

### FR-AUTH-002: Password storage (P0)

The system shall store only a salted password hash using a recognized
password-hashing library. It shall never store or log plaintext
passwords.

### FR-AUTH-003: Logout (P0)

The system shall terminate the current in-memory application session and
clear authenticated context.

### FR-AUTH-004: Password change (P1)

An authenticated user shall be able to change their password after
validating the current credential.

### FR-AUTH-005: Login throttling (P1)

The system should count failed login attempts and apply a configurable
temporary lockout or delay.

### FR-AUTH-006: Password reset (P2)

A reset workflow may use a simulated one-time verification code. It must
not reveal whether an arbitrary account exists through overly specific
error messages.

## 5.3 KYC and Customer Verification

### FR-KYC-001: KYC submission (P0)

A customer shall be able to submit document metadata and fictional test
identity references.

### FR-KYC-002: KYC review (P0)

An authorized employee shall review a submission and set `PENDING`,
`VERIFIED`, `REJECTED`, or `NEEDS_CORRECTION`.

### FR-KYC-003: KYC decision reason (P0)

A rejection or correction request shall include a reason and reviewer
reference.

### FR-KYC-004: KYC history (P1)

The system shall retain review history including previous status, new
status, reviewer, timestamp, and notes.

### FR-KYC-005: Data minimization (P0)

The learning project shall use fictional test data. It shall not collect
or store real Aadhaar scans, PAN images, biometrics, or other sensitive
identity documents.

## 5.4 Account Product Configuration

### FR-PROD-001: Account types (P0)

The system shall support at minimum: - Savings. - Current.

### FR-PROD-002: Product rules (P1)

An administrator shall configure product name, minimum opening deposit,
minimum balance rule, interest rate, transaction limits, fees,
eligibility notes, and effective dates.

### FR-PROD-003: Product versioning (P1)

A change to a product rule shall not silently rewrite the terms applied
to an existing account. The system shall retain the applicable rule
version or snapshot.

## 5.5 Account Opening and Lifecycle

### FR-ACC-001: Account application (P0)

An eligible customer shall submit an application for a savings or
current account.

Application data: - Customer reference. - Account product. - Branch
reference (if enabled). - Nominee details (where applicable). - Initial
deposit details (if required). - Customer declaration confirmation. -
Submission timestamp.

### FR-ACC-002: Application review (P0)

An authorized employee or administrator shall approve, reject, or
request correction.

### FR-ACC-003: Account number generation (P0)

A unique account number shall be generated only when the application
reaches the configured approval stage. The generation process must
prevent duplicates under concurrent requests.

### FR-ACC-004: Account activation (P0)

An account shall become `ACTIVE` only when all configured onboarding
conditions are met, including KYC and initial funding requirements where
applicable.

### FR-ACC-005: Account inquiry (P0)

A customer shall view their own account number in masked form, account
type, opening date, status, and balances.

### FR-ACC-006: Account freeze/unfreeze (P0)

An authorized staff member shall freeze or unfreeze an account with a
mandatory reason. Each action shall be audited.

### FR-ACC-007: Account closure request (P1)

A customer or authorized employee shall initiate closure. The system
shall check balance, pending transactions, linked products, and
outstanding obligations.

### FR-ACC-008: Account closure completion (P1)

An account shall be closed only after settlement rules pass and approval
is recorded. Closed accounts remain queryable for historical reporting
but cannot perform normal transactions.

### FR-ACC-009: Multiple accounts (P1)

A customer may hold multiple accounts subject to configured product
rules.

Account statuses: `PENDING`, `ACTIVE`, `FROZEN`, `DORMANT`, `CLOSED`,
`REJECTED`.

## 5.6 Balance and Ledger

### FR-LED-001: Ledger entries (P0)

Every completed financial operation shall create immutable ledger
entries.

### FR-LED-002: Debit/credit direction (P0)

Each ledger entry shall identify the account, transaction, entry
direction (`DEBIT` or `CREDIT`), amount, currency, and creation time.

### FR-LED-003: Balance update (P0)

The account balance shall be updated in the same database transaction as
the associated ledger entries.

### FR-LED-004: Balance reconciliation (P0)

The system shall provide a reconciliation process or test that compares
account balances with the sum of ledger activity and opening balance.

### FR-LED-005: No destructive edits (P0)

Completed ledger entries shall not be deleted or edited to correct a
financial operation. Corrections shall use a linked reversal or
adjustment transaction.

### FR-LED-006: Available and ledger balance (P1)

If holds or pending authorizations are introduced, the system shall
distinguish ledger balance from available balance and document the
calculation.

## 5.7 Cash Deposit

### FR-DEP-001: Deposit initiation (P0)

An authorized customer or cashier workflow shall initiate a deposit to
an eligible account.

### FR-DEP-002: Deposit validation (P0)

The system shall reject zero, negative, malformed, or over-limit
amounts.

### FR-DEP-003: Deposit posting (P0)

The system shall create a transaction header, credit ledger entry, and
balance update atomically.

### FR-DEP-004: Deposit receipt (P0)

The system shall display transaction reference, account reference,
amount, timestamp, channel, and status.

### FR-DEP-005: Deposit channel (P1)

The system may identify deposit channel as branch cash, transfer, or
simulated ATM deposit. Unsupported channels shall not be presented as
live integrations.

## 5.8 Cash Withdrawal

### FR-WDR-001: Withdrawal initiation (P0)

An authorized user shall initiate a withdrawal from an eligible account.

### FR-WDR-002: Withdrawal validation (P0)

The system shall validate positive amount, account status, transaction
limits, and sufficient available balance.

### FR-WDR-003: Concurrent withdrawal protection (P0)

The system shall prevent two concurrent withdrawals from spending the
same available funds. Use row locking or an atomic conditional update
within a transaction.

### FR-WDR-004: Withdrawal posting (P0)

The debit ledger entry and balance update shall commit atomically.

### FR-WDR-005: Withdrawal receipt (P0)

The system shall provide a unique reference and final status.

## 5.9 Internal Money Transfer

### FR-TRF-001: Transfer initiation (P0)

A customer shall transfer funds between eligible accounts in the same
bank simulation.

### FR-TRF-002: Transfer validation (P0)

The system shall validate: - Source account exists and is owned by or
accessible to the actor. - Destination account exists. - Source and
destination are different. - Both accounts are eligible for the
operation. - Amount is positive and within configured limits. - Source
has sufficient available balance. - The request reference has not
already been processed.

### FR-TRF-003: Atomic transfer (P0)

The debit from the source and credit to the destination shall occur in
one JDBC transaction. If either side fails, all changes shall roll back.

### FR-TRF-004: Transfer ledger (P0)

The system shall create a transfer record and linked debit and credit
ledger entries using one transfer reference.

### FR-TRF-005: Idempotency (P0)

A repeated request using the same unique request key shall not create a
second transfer.

### FR-TRF-006: Transfer receipt (P0)

The receipt shall show masked source and destination account references,
amount, reference, timestamp, and status.

### FR-TRF-007: Scheduled transfer (P2)

A future extension may schedule transfers. The application must record
schedule state and avoid duplicate execution.

### FR-TRF-008: External payment rail simulation (P1)

NEFT, RTGS, IMPS, and UPI may be represented as simulated transfer types
with clearly labelled simulated statuses. No real settlement shall be
claimed.

## 5.10 Transaction Search and Statements

### FR-TXN-001: Transaction history (P0)

A customer shall view transactions for accounts they own.

### FR-TXN-002: Search and filter (P0)

The system shall filter by date range, transaction type, amount range,
reference, and status.

### FR-TXN-003: Pagination (P1)

Transaction history shall support page size and page number or
cursor-based retrieval.

### FR-TXN-004: Statement generation (P0)

The system shall generate a date-range statement containing opening
balance, entries, debit total, credit total, and closing balance.

### FR-TXN-005: Export (P1)

The system may export statements to CSV and PDF.

### FR-TXN-006: Statement integrity (P0)

The closing balance shall reconcile to the opening balance plus credits
minus debits for the selected period, subject to documented ledger
rules.

## 5.11 Debit / ATM Card Management

### FR-DC-001: Card application (P1)

An eligible customer shall apply for a debit card linked to an eligible
account.

### FR-DC-002: Card review and issuance (P1)

An authorized employee shall approve or reject the request. An approved
card record shall have a masked number, issue date, expiry date, status,
and linked account.

### FR-DC-003: Card activation (P1)

The cardholder shall activate the card through a simulated secure
workflow.

### FR-DC-004: PIN lifecycle (P1)

The application may simulate PIN setup and change. PIN values must never
be logged or stored in plaintext. A recognized secure hash mechanism and
strict attempt limits are required if PIN verification is implemented.

### FR-DC-005: Card status (P1)

The system shall support `PENDING`, `ACTIVE`, `BLOCKED`, `EXPIRED`, and
`CANCELLED`.

### FR-DC-006: ATM simulation (P1)

The application shall simulate cash withdrawal, balance inquiry, and
mini statement. A simulated ATM withdrawal must use the same account
transaction controls as a normal withdrawal.

### FR-DC-007: Card limits (P1)

The system shall enforce configurable daily and per-transaction limits.

### FR-DC-008: Card replacement (P1)

A customer may request replacement for a lost, stolen, or damaged card.
The old card shall be blocked or cancelled according to the workflow.

### FR-DC-009: Card security (P0)

Use fictional test card data only. Do not store CVV, full
magnetic-stripe data, or real payment credentials.

## 5.12 Credit Card Management

### FR-CC-001: Credit-card application (P1)

A customer shall apply for a credit-card product and submit simulated
income and employment information.

### FR-CC-002: Application review (P1)

An authorized reviewer shall record an approve/reject decision and
reason.

### FR-CC-003: Credit limit (P1)

An approved card shall have a configured credit limit, outstanding
balance, and available credit.

### FR-CC-004: Simulated purchase (P1)

The system shall record simulated purchases only when the card is active
and the amount is within available credit and configured limits.

### FR-CC-005: Billing cycle (P1)

The system shall generate a statement for a configured billing period,
including purchases, refunds, fees, interest, payments, minimum amount
due, and due date.

### FR-CC-006: Bill payment (P1)

The customer shall pay a credit-card bill from an eligible bank account.
The payment shall debit the funding account and reduce the card
outstanding balance atomically.

### FR-CC-007: Interest and late fees (P1)

Interest and late fees shall use configurable rules, be traceable to the
statement, and be labelled as sample calculations.

### FR-CC-008: Credit-card status (P1)

Support `PENDING`, `ACTIVE`, `BLOCKED`, `EXPIRED`, and `CLOSED`.

## 5.13 Fixed Deposit

### FR-FD-001: FD application (P1)

A customer shall create an FD using an eligible funding account,
principal, tenure, and configured product.

### FR-FD-002: Funding (P1)

The FD principal shall be debited from the funding account and recorded
in the same transaction as FD creation.

### FR-FD-003: Maturity calculation (P1)

The system shall calculate indicative maturity value using the
configured rate, compounding frequency, tenure, day-count convention,
and rounding policy.

### FR-FD-004: Maturity payout (P1)

At maturity, the system shall credit the maturity amount to an eligible
account and mark the FD matured/paid.

### FR-FD-005: Premature closure (P1)

Premature closure shall apply the configured penalty and require an
auditable request.

## 5.14 Recurring Deposit

### FR-RD-001: RD creation (P1)

A customer shall create an RD with installment amount, frequency,
tenure, start date, and configured product.

### FR-RD-002: Installment tracking (P1)

Each installment shall have due date, amount, payment date, and status.

### FR-RD-003: Missed installment handling (P1)

The system shall record missed installments and apply only configured
sample charges or rules.

### FR-RD-004: Maturity and closure (P1)

The system shall calculate maturity value and support maturity payout or
premature closure.

## 5.15 Loan Management

### FR-LOAN-001: Loan application (P1)

A customer shall apply for a configured loan type and submit requested
amount, tenure, income, employment, and fictional document metadata.

### FR-LOAN-002: EMI calculation (P1)

The system shall calculate an illustrative EMI using principal, annual
interest rate, and number of installments. Calculation inputs and
rounding must be visible.

### FR-LOAN-003: Review and decision (P1)

A loan officer shall record simulated eligibility review, decision,
reason, and timestamp.

### FR-LOAN-004: Loan agreement summary (P1)

For an approved simulation, the system shall store principal, rate,
tenure, installment frequency, start date, and schedule.

### FR-LOAN-005: Disbursement (P1)

Loan disbursement shall credit the selected eligible account and create
linked ledger entries atomically.

### FR-LOAN-006: Repayment (P1)

The system shall record repayments and allocate them according to the
configured sample allocation order (for example, fees, interest,
principal).

### FR-LOAN-007: Delinquency tracking (P1)

The system shall identify due, paid, partially paid, and overdue
installments.

### FR-LOAN-008: Early repayment and closure (P2)

The system may support early repayment and final loan closure with a
traceable settlement calculation.

## 5.16 Cheque Book and Cheque Processing

### FR-CHQ-001: Cheque-book request (P2)

A customer may request a cheque book for an eligible account.

### FR-CHQ-002: Cheque-book issue (P2)

An employee may approve and record cheque range, number of leaves, and
issue status.

### FR-CHQ-003: Cheque status (P2)

Track cheque numbers as `ISSUED`, `PRESENTED`, `CLEARED`, `BOUNCED`,
`STOPPED`, or `CANCELLED`.

### FR-CHQ-004: Stop payment (P2)

A customer may request stop payment for an eligible issued cheque. The
request and result shall be audited.

### FR-CHQ-005: Clearing simulation (P2)

Cheque presentation and clearing are simulated only. No external
clearing network is connected.

## 5.17 Fees, Charges, and Interest

### FR-FEE-001: Fee configuration (P1)

An authorized administrator shall configure fee type, amount or rate,
applicability, product, effective dates, and status.

### FR-FEE-002: Fee assessment (P1)

A fee shall be assessed only when its configured trigger and conditions
are satisfied.

### FR-FEE-003: Duplicate prevention (P1)

The system shall prevent the same fee from being assessed twice for the
same business event.

### FR-FEE-004: Fee ledger (P1)

Every assessed fee shall have a traceable fee record and corresponding
financial entry where it affects an account.

### FR-INT-001: Interest configuration (P1)

Interest rates shall be configured by product and effective date.

### FR-INT-002: Interest calculation (P1)

The system shall document compounding frequency, day-count convention,
rounding, and calculation period.

### FR-INT-003: Interest posting (P1)

Posted interest shall be recorded as a financial transaction and must be
idempotent for a given account and calculation period.

### FR-FEE-005: Sample rates and charges (P0)

All rates and charges in the demo environment shall be clearly marked as
sample values and must not be represented as an actual bank tariff.

## 5.18 Notifications

### FR-NOT-001: In-application notifications (P1)

The system shall create notifications for account decisions, deposits,
withdrawals, transfers, card status changes, loan decisions, and due
reminders.

### FR-NOT-002: Notification status (P1)

Notifications shall support `PENDING`, `READ`, `FAILED`, or `SENT` where
applicable.

### FR-NOT-003: External delivery (P2)

Email or SMS may be integrated through an authorized provider. Provider
credentials must be stored outside source control.

## 5.19 Complaints and Service Requests

### FR-SRV-001: Create complaint (P2)

A customer shall create a complaint with category, subject, description,
and related reference where applicable.

### FR-SRV-002: Complaint assignment (P2)

An authorized employee shall assign or take ownership of a complaint.

### FR-SRV-003: Complaint lifecycle (P2)

Support `OPEN`, `IN_PROGRESS`, `WAITING_FOR_CUSTOMER`, `RESOLVED`, and
`CLOSED`.

### FR-SRV-004: Complaint history (P2)

Store status changes, employee notes, timestamps, and resolution
summary.

## 5.20 Employee, Branch, and Administration

### FR-ADM-001: Employee management (P1)

An administrator shall create, update, deactivate, and assign roles to
employee accounts.

### FR-ADM-002: Application review queue (P0)

Authorized staff shall view pending KYC and account applications.

### FR-ADM-003: Customer and account administration (P0)

Authorized staff shall search customer and account records and perform
permitted status changes.

### FR-ADM-004: Product and fee administration (P1)

Authorized administrators shall maintain product, fee, interest, and
limit configurations.

### FR-ADM-005: Branch management (P2)

The system may maintain branch code, name, address, and status.

### FR-ADM-006: Maker-checker approval (P2)

High-risk changes may require a second authorized user to approve the
action.

## 5.21 Audit, Reconciliation, and Reports

### FR-AUD-001: Audit event (P0)

Record actor, action, target entity, target ID, timestamp, result, and
safe metadata for sensitive operations.

### FR-AUD-002: Sensitive data exclusion (P0)

Never write passwords, PINs, CVVs, tokens, or full identity references
to logs.

### FR-REC-001: Balance reconciliation (P0)

Provide a test or administrative report that compares account balances
against ledger-derived balances.

### FR-REP-001: Core reports (P1)

Provide reports for customers, accounts, deposits, withdrawals,
transfers, applications, and fees.

### FR-REP-002: Product reports (P1)

Provide card, credit-card, FD, RD, and loan reports.

### FR-REP-003: Date filtering (P1)

Reports shall support a defined date range and clearly state the
timezone and currency.

------------------------------------------------------------------------

# 6. Business Rules and State Models

## 6.1 Customer lifecycle

`PENDING → ACTIVE → BLOCKED → ACTIVE`\
`ACTIVE → CLOSED`

Not every transition is permitted. A closed customer cannot be
reactivated without a separate approved process. Blocking must record a
reason and actor.

## 6.2 KYC lifecycle

`NOT_SUBMITTED → PENDING → VERIFIED`\
`PENDING → REJECTED`\
`PENDING → NEEDS_CORRECTION → PENDING`

Only authorized reviewers can change review status.

## 6.3 Account application lifecycle

`DRAFT → SUBMITTED → UNDER_REVIEW → APPROVED → ACCOUNT_CREATED`\
Alternative outcomes: `REJECTED`, `NEEDS_CORRECTION`, `CANCELLED`.

## 6.4 Account lifecycle

`PENDING → ACTIVE → FROZEN → ACTIVE`\
`ACTIVE → DORMANT` (only if dormancy rules are implemented)\
`ACTIVE/FROZEN → CLOSED` only through approved closure checks.

## 6.5 Transaction lifecycle

`INITIATED → PROCESSING → SUCCESS`\
Failure path: `INITIATED/PROCESSING → FAILED`\
Correction path: `SUCCESS → REVERSED` through a separate reversal
transaction.

A committed financial transaction must never be changed back to `FAILED`
by editing its original record.

## 6.6 Card lifecycle

`REQUESTED → APPROVED → ISSUED → ACTIVE → BLOCKED/CANCELLED/EXPIRED`

## 6.7 Loan lifecycle

`DRAFT → SUBMITTED → UNDER_REVIEW → APPROVED/REJECTED`\
`APPROVED → DISBURSED → ACTIVE → CLOSED`\
Overdue status may be represented separately from the main lifecycle.

## 6.8 Amount and currency rules

-   Use `BigDecimal` for all monetary calculations.
-   Use an explicit scale and rounding mode.
-   Use SQL `DECIMAL`, not `FLOAT` or `DOUBLE`.
-   Reject negative and zero transaction amounts.
-   Store currency code with financial records, even if only INR is
    supported initially.
-   Never use binary floating-point arithmetic for money.

------------------------------------------------------------------------

# 7. Detailed Use Cases

## UC-001: Register a customer

**Primary actor:** Visitor\
**Preconditions:** Application is available; registration is enabled.\
**Trigger:** Visitor selects Register.

**Main flow:** 1. System displays required registration fields. 2.
Visitor enters name, date of birth, contact details, address, and
password. 3. System validates required fields and formats. 4. System
checks configured duplicate identifiers. 5. System hashes the password.
6. System creates customer and user records in one database transaction.
7. System generates a unique customer number. 8. System displays
registration confirmation and initial status.

**Alternative flows:** - Invalid input: display field-level validation
errors. - Duplicate identifier: reject registration without creating
partial records. - Database failure: roll back and display a safe error.

**Postconditions:** Customer and user records exist, or no registration
data is committed.

## UC-002: Submit KYC

**Primary actor:** Customer\
**Preconditions:** Customer is registered and authenticated.\
**Main flow:** 1. Customer opens KYC submission. 2. System displays
accepted document categories for the simulation. 3. Customer enters
fictional test references and metadata. 4. System validates fields. 5.
System stores submission with `PENDING` status. 6. System adds the
request to the employee review queue. 7. System confirms submission.

**Postconditions:** KYC submission is traceable and awaiting review.

## UC-003: Review KYC

**Primary actor:** Authorized employee\
**Preconditions:** Employee is authenticated and has `KYC_REVIEW`;
submission is pending.\
**Main flow:** 1. Employee opens pending queue. 2. Employee selects a
submission. 3. System displays permitted customer and document metadata.
4. Employee selects Verify, Reject, or Needs Correction. 5. Employee
enters a decision reason where required. 6. System records reviewer,
decision, timestamp, and history. 7. System updates customer/KYC status
according to configured rules. 8. System creates a customer
notification.

**Postconditions:** Review decision and audit event are stored.

## UC-004: Open a savings/current account

**Primary actor:** Customer; reviewer is employee/admin\
**Preconditions:** Customer meets configured eligibility and KYC
conditions.\
**Main flow:** 1. Customer selects account type. 2. System displays
product terms and sample charges/rates. 3. Customer reviews and confirms
the application. 4. System creates an application with `SUBMITTED`
status. 5. Reviewer opens the pending application. 6. Reviewer approves
or rejects with reason. 7. On approval, system generates a unique
account number. 8. System creates account with the configured initial
status. 9. If initial deposit is required, it is posted through the
deposit workflow. 10. System activates account when all conditions pass.
11. System notifies customer.

**Postconditions:** An approved account exists and its lifecycle is
recorded.

## UC-005: Deposit money

**Primary actor:** Customer or cashier, depending on channel\
**Preconditions:** Account exists and permits deposits.\
**Main flow:** 1. Actor selects account and enters amount. 2. System
validates ownership/permission, account status, amount, and limits. 3.
System begins a database transaction. 4. System inserts transaction
header. 5. System inserts credit ledger entry. 6. System updates account
balance. 7. System commits. 8. System displays receipt.

**Failure handling:** Any database or business failure before commit
rolls back all changes.

## UC-006: Withdraw money

**Primary actor:** Customer or cashier\
**Preconditions:** Account is active and actor is authorized.\
**Main flow:** 1. Actor selects account and enters amount. 2. System
validates amount and configured limits. 3. System begins transaction. 4.
System locks the account row or performs an atomic conditional debit. 5.
System checks sufficient available balance. 6. System inserts
transaction and debit ledger entry. 7. System updates balance. 8. System
commits. 9. System displays receipt.

**Alternative flow:** If funds are insufficient, no ledger or balance
changes are committed.

## UC-007: Transfer money

**Primary actor:** Customer\
**Preconditions:** Customer is authenticated and source account is
eligible.\
**Main flow:** 1. Customer selects source account. 2. Customer enters
destination account and amount. 3. System validates ownership,
destination, status, amount, limits, and duplicate request key. 4.
System begins a JDBC transaction. 5. System locks the two account rows
in a consistent order. 6. System validates source balance. 7. System
debits source. 8. System credits destination. 9. System inserts transfer
header and linked debit/credit entries. 10. System commits. 11. System
displays receipt.

**Failure handling:** Any failure before commit rolls back both account
changes and all associated ledger records.

## UC-008: Freeze an account

**Primary actor:** Authorized employee/admin\
**Preconditions:** Account exists and actor has permission.\
**Main flow:** 1. Actor searches account. 2. System displays masked
account details and current status. 3. Actor selects Freeze and enters
reason. 4. System verifies permission and current state. 5. System
updates status and writes audit event in one transaction. 6. System
notifies customer where appropriate.

## UC-009: Apply for debit card

**Primary actor:** Customer\
**Preconditions:** Customer owns an eligible active account.\
**Main flow:** 1. Customer selects account and card product. 2. System
displays sample card terms and fees. 3. Customer submits application. 4.
System records pending request. 5. Authorized employee approves or
rejects. 6. On approval, system creates a fictional card record with
masked display number and expiry. 7. Customer completes simulated
activation. 8. System records card status and audit events.

## UC-010: Pay credit-card bill

**Primary actor:** Customer\
**Preconditions:** Credit card and funding account are eligible; bill
has an outstanding amount.\
**Main flow:** 1. Customer selects statement and funding account. 2.
System displays total due, minimum due, due date, and outstanding
amount. 3. Customer enters payment amount. 4. System validates amount
and funding balance. 5. System begins a database transaction. 6. System
debits the funding account. 7. System records payment against the
credit-card bill. 8. System reduces card outstanding balance. 9. System
commits and displays receipt.

## UC-011: Apply for loan

**Primary actor:** Customer\
**Preconditions:** Customer is authenticated and meets configured
simulation prerequisites.\
**Main flow:** 1. Customer selects loan product. 2. System displays
illustrative rate and eligibility notes. 3. Customer enters requested
principal, tenure, income, and employment information. 4. System
validates input and calculates indicative EMI. 5. Customer submits
application. 6. System creates pending application. 7. Loan officer
reviews and records a simulated decision. 8. System notifies customer.

## UC-012: Close an account

**Primary actor:** Customer requests; authorized employee completes\
**Preconditions:** Account exists and is eligible for closure review.\
**Main flow:** 1. Customer submits closure request and reason. 2. System
checks account balance, pending transactions, linked cards, deposits,
loans, and other obligations. 3. If blocking conditions exist, system
displays them. 4. Employee reviews the request. 5. Required funds are
settled through a traceable transaction. 6. Linked products are handled
according to their own closure rules. 7. Account status changes to
`CLOSED`. 8. System records approval and audit history.

------------------------------------------------------------------------

# 8. Data Requirements and Database Design

## 8.1 Database principles

-   MySQL 8 with InnoDB.
-   Primary keys on all tables.
-   Foreign keys for relational integrity.
-   Unique constraints for natural identifiers that must not repeat.
-   `DECIMAL(15,2)` or a justified precision for monetary values.
-   UTC timestamps stored consistently; display in the configured local
    timezone.
-   Explicit status values.
-   Indexes on foreign keys and frequent search columns.
-   Database migrations must be versioned.
-   Sensitive values must be minimized, masked, or hashed.
-   Financial history must be append-only from the application
    perspective.

## 8.2 Proposed table inventory

### Core identity and access

  ---------------------------------------------------------------------------
  Table                   Purpose                 Key relationships
  ----------------------- ----------------------- ---------------------------
  `customers`             Customer master record  Parent of accounts and
                                                  applications

  `customer_addresses`    Current/permanent       FK to customers
                          addresses               

  `customer_documents`    KYC document metadata   FK to customers

  `kyc_reviews`           KYC decisions/history   FK to
                                                  customers/documents/users

  `nominees`              Nominee records         FK to customers

  `users`                 Login credentials       Optional FK to customer or
                                                  employee

  `roles`                 Role catalogue          Used by user_roles

  `permissions`           Permission catalogue    Used by role_permissions

  `user_roles`            User-role mapping       FK to users and roles

  `role_permissions`      Role-permission mapping FK to roles and permissions

  `employees`             Staff profile           FK to users and branches

  `branches`              Branch master           Referenced by accounts and
                                                  employees
  ---------------------------------------------------------------------------

### Account and ledger

  ------------------------------------------------------------------------
  Table                    Purpose                 Key relationships
  ------------------------ ----------------------- -----------------------
  `account_types`          Savings/current product Parent of
                           definitions             accounts/applications

  `account_applications`   Account opening         FK to customers and
                           workflow                account_types

  `accounts`               Account master and      FK to customers,
                           cached balance          account_types, branches

  `transactions`           Financial operation     Parent of ledger
                           header                  entries

  `transaction_entries`    Debit/credit postings   FK to transactions and
                                                   accounts

  `transfers`              Internal transfer       FK to transactions and
                           details                 accounts

  `transaction_requests`   Idempotency             Unique request key
                           keys/request state      

  `account_holds`          Optional funds holds    FK to accounts and
                                                   transactions
  ------------------------------------------------------------------------

### Cards and credit

  ----------------------------------------------------------------------------
  Table                        Purpose                 Key relationships
  ---------------------------- ----------------------- -----------------------
  `card_applications`          Debit-card requests     FK to
                                                       customers/accounts

  `cards`                      Debit-card lifecycle    FK to
                                                       accounts/customers

  `card_transactions`          Simulated card activity FK to cards and
                                                       transactions

  `credit_card_applications`   Credit-card requests    FK to customers

  `credit_cards`               Credit-card account     FK to customers

  `credit_card_transactions`   Purchases/refunds       FK to credit_cards

  `credit_card_statements`     Billing statements      FK to credit_cards

  `credit_card_payments`       Statement payments      FK to statements and
                                                       bank transactions
  ----------------------------------------------------------------------------

### Deposits and lending

  ------------------------------------------------------------------------------------
  Table                          Purpose                 Key relationships
  ------------------------------ ----------------------- -----------------------------
  `fixed_deposit_products`       FD terms                Parent of fixed_deposits

  `fixed_deposits`               Individual FD contracts FK to
                                                         customers/accounts/products

  `recurring_deposit_products`   RD terms                Parent of recurring_deposits

  `recurring_deposits`           Individual RD contracts FK to
                                                         customers/accounts/products

  `rd_installments`              RD installment          FK to recurring_deposits
                                 schedule/payments       

  `loan_products`                Loan product rules      Parent of loan applications

  `loan_applications`            Loan application        FK to customers/products
                                 workflow                

  `loans`                        Approved loan account   FK to customers/applications

  `loan_schedules`               Due installment         FK to loans
                                 schedule                

  `loan_repayments`              Repayment records       FK to loans and transactions
  ------------------------------------------------------------------------------------

### Operations and support

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `cheque_book_requests`              Cheque-book application and issue

  `cheques`                           Individual cheque status

  `fee_rules`                         Configurable fee definitions

  `fee_assessments`                   Applied fee instances

  `interest_rate_rules`               Product interest rules and
                                      effective dates

  `interest_postings`                 Posted interest calculations

  `notifications`                     In-application notifications

  `complaints`                        Customer complaints

  `complaint_history`                 Complaint status and notes

  `audit_logs`                        Sensitive action audit records

  `system_settings`                   Non-secret application
                                      configuration

  `schema_version`                    Migration version tracking, if not
                                      using a migration tool
  -----------------------------------------------------------------------

This inventory is the target data model for the extended product.
Release 1 should implement only the tables required by P0 workflows.

## 8.3 Core entity relationships

``` text
CUSTOMER 1 ───── N ACCOUNTS
CUSTOMER 1 ───── N ACCOUNT_APPLICATIONS
CUSTOMER 1 ───── N CUSTOMER_DOCUMENTS
CUSTOMER 1 ───── N NOMINEES

ACCOUNT_TYPE 1 ─ N ACCOUNTS
ACCOUNT 1 ────── N TRANSACTION_ENTRIES
TRANSACTION 1 ── N TRANSACTION_ENTRIES

TRANSFER 1 ───── 1 TRANSACTION (logical relationship)
ACCOUNT 1 ────── N TRANSFERS as source
ACCOUNT 1 ────── N TRANSFERS as destination

USER N ───────── N ROLE through USER_ROLES
ROLE N ───────── N PERMISSION through ROLE_PERMISSIONS

CUSTOMER 1 ───── N CARDS
CUSTOMER 1 ───── N CREDIT_CARDS
CUSTOMER 1 ───── N LOAN_APPLICATIONS
CUSTOMER 1 ───── N FIXED_DEPOSITS
CUSTOMER 1 ───── N RECURRING_DEPOSITS
```

## 8.4 Important data dictionary rules

-   IDs: use `BIGINT` auto-increment or UUID consistently; do not mix
    strategies casually.
-   Account number: unique string, generated by a dedicated service.
-   Customer number: unique string.
-   Transaction reference: unique string.
-   Amount: `DECIMAL`, positive for normal postings; debit/credit
    direction is stored separately.
-   Balance: `DECIMAL`, updated in the same transaction as ledger
    entries.
-   Status: constrained values, preferably enforced by application
    validation and database constraints where practical.
-   Created/updated timestamps: required on mutable business records.
-   Audit metadata: actor and reason required for sensitive status
    changes.
-   Deletion: use controlled deactivation/closure for financial master
    data; do not cascade-delete ledger history.

------------------------------------------------------------------------
el\/
# 9. Application Architecture and Technical Requirements

## 9.1 Runtime structure

``` text
Console UI / Main
       |
       v
Service Layer
       |
       v
DAO Layer
       |
       v
JDBC Connection / Transaction Manager
       |
       v
MySQL
```

## 9.2 Package structure

``` text
BankManagementSystem/
├── pom.xml
├── README.md
├── .gitignore
├── .env.example
├── docs/
│   ├── PRD.md
│   ├── HLD.excalidraw
│   ├── LLD.excalidraw
│   ├── Architecture.excalidraw
│   └── DatabaseSchema.md
├── database/
│   ├── migrations/
│   └── seed/
└── src/
    ├── main/
    │   ├── java/
    │   │   └── org/bankmanagementsystem/
    │   │       ├── Main.java
    │   │       ├── config/
    │   │       ├── model/
    │   │       ├── dto/
    │   │       ├── dao/
    │   │       ├── service/
    │   │       ├── security/
    │   │       ├── validation/
    │   │       ├── exception/
    │   │       ├── util/
    │   │       └── menu/
    │   └── resources/
    │       ├── db.properties.example
    │       └── logback.xml
    └── test/
        ├── java/
        │   └── org/bankmanagementsystem/
        └── resources/
            └── application-test.properties
```

## 9.3 Layer responsibilities

### Presentation / Menu layer

-   Displays menus and prompts.
-   Reads and parses user input.
-   Calls service methods.
-   Displays safe success/error messages.
-   Does not execute SQL.
-   Does not calculate financial business rules.

### Service layer

-   Owns business workflows and business rules.
-   Validates actor permissions and customer ownership.
-   Coordinates multiple DAO operations.
-   Starts, commits, and rolls back multi-step database transactions
    through a transaction manager or shared connection.
-   Returns domain results or application exceptions.

### DAO layer

-   Owns SQL and JDBC row mapping.
-   Uses `PreparedStatement`.
-   Uses try-with-resources for statements and result sets.
-   Does not print to console.
-   Does not decide whether a user is authorized.
-   Does not commit independently when participating in a service-level
    transaction.

### Model layer

-   Holds domain data and state.
-   Uses appropriate types such as `BigDecimal`, `LocalDate`, and
    `LocalDateTime`/`Instant`.
-   Avoids mixing console interaction and persistence code.

### Configuration layer

-   Loads database URL, username, password, pool settings, and
    application settings from environment variables or external
    configuration.
-   Never contains committed production credentials.

### Security layer

-   Provides password hashing/verification.
-   Maintains authenticated principal and role/permission checks.
-   Masks sensitive identifiers for display.

## 9.4 JDBC transaction contract

For every financial workflow: 1. Obtain a connection. 2. Disable
auto-commit. 3. Perform all related reads/writes using the same
connection. 4. Validate affected-row counts. 5. Commit only after every
operation succeeds. 6. Roll back on any exception. 7. Restore connection
state and release resources.

A DAO participating in a service transaction must accept or use the same
connection. It must not open a second connection for part of the same
transfer.

## 9.5 Concurrency control

-   Use InnoDB transactions.
-   Use `SELECT ... FOR UPDATE` or conditional atomic updates for
    balance-changing operations.
-   Lock multiple accounts in a deterministic order to reduce deadlock
    risk.
-   Handle deadlock/lock-timeout errors safely; retry only when the
    operation is designed to be idempotent.
-   Enforce uniqueness for request keys and transaction references in
    the database.
-   Test simultaneous withdrawals and transfers.

## 9.6 Database connection management

For a simple single-user learning version, a basic `DriverManager`
connection helper can be used initially. For multi-user or sustained
operation, use a JDBC connection pool such as HikariCP. Do not share one
global `Connection` across threads.

------------------------------------------------------------------------

# 10. Console UX Requirements

## 10.1 Main menu

``` text
=================================================
              BANK MANAGEMENT SYSTEM
=================================================
1. Customer Registration
2. Customer Login
3. Employee Login
4. Admin Login
0. Exit
=================================================
Select an option:
```

## 10.2 Customer menu

``` text
================ CUSTOMER DASHBOARD ================
1. View Profile
2. Update Profile
3. Submit / View KYC
4. Apply for Savings Account
5. Apply for Current Account
6. View My Accounts
7. Check Account Balance
8. Deposit Money
9. Withdraw Money
10. Transfer Money
11. Transaction History
12. Account Statement
13. Apply for Debit Card
14. Manage Debit Card
15. Apply for Credit Card
16. View / Pay Credit Card Bill
17. Open Fixed Deposit
18. Open Recurring Deposit
19. Apply for Loan
20. View Loan / EMI Details
21. Request Cheque Book
22. Notifications
23. Raise / Track Complaint
0. Logout
=====================================================
```

## 10.3 Employee menu

``` text
================ EMPLOYEE DASHBOARD ================
1. Search Customer
2. Review KYC Queue
3. Review Account Applications
4. View Customer Accounts
5. Record Cash Deposit
6. Record Authorized Withdrawal
7. Freeze / Unfreeze Account
8. Review Card Applications
9. Review Service Requests
10. View Operational Transactions
0. Logout
=====================================================
```

## 10.4 Admin menu

``` text
=================== ADMIN DASHBOARD =================
1. Customer Management
2. Employee Management
3. Role and Permission Management
4. KYC Review
5. Account Application Approval
6. Account Status Management
7. Card Application Approval
8. Loan Application Review
9. Product Configuration
10. Fee and Interest Configuration
11. Transaction Reports
12. Account Reports
13. Audit Log Review
14. Complaint Management
0. Logout
======================================================
```

Menus must be role-specific. The system must still enforce permissions
in service methods.

## 10.5 Input and usability standards

-   Display clear prompts and expected formats.
-   Reject malformed numeric input without terminating the application.
-   Use `BigDecimal` parsing for monetary amounts.
-   Confirm irreversible actions such as account closure or card
    blocking.
-   Mask account/card/identity references in ordinary output.
-   Display a unique reference after every completed financial
    operation.
-   Never echo passwords or PINs.
-   Provide a way to return to the previous menu or log out safely.

------------------------------------------------------------------------

# 11. Non-Functional Requirements

## 11.1 Security

-   Passwords must be hashed with a recognized password hashing
    algorithm.
-   PINs, if simulated, must never be stored in plaintext.
-   All SQL parameters derived from input must use `PreparedStatement`.
-   Secrets must be supplied through environment variables or an
    untracked local configuration file.
-   Authorization must be enforced in services.
-   Customer ownership must be enforced for all customer-facing queries
    and updates.
-   Sensitive output must be masked.
-   Logs must exclude credentials, PINs, CVVs, tokens, and full identity
    references.
-   Error messages shown to users must not reveal SQL, schema,
    credentials, or stack traces.
-   Use fictional records only.

## 11.2 Reliability

-   Multi-step financial operations must be transactional.
-   Database constraints must protect uniqueness and referential
    integrity.
-   Failed transactions must not leave partial balances or ledger
    records.
-   The application must not report success before commit.
-   A reconciliation test must detect balance/ledger mismatch.

## 11.3 Performance

Initial targets for a local demonstration environment: - Common menu
actions should return promptly under a small test dataset. - Transaction
history must be paginated for large datasets. - Queries must use
appropriate indexes. - No requirement is made for production-scale
throughput until a workload and environment are defined.

## 11.4 Maintainability

-   Follow consistent Java naming and package conventions.
-   Keep classes focused on one responsibility.
-   Keep SQL out of menu and service classes.
-   Keep business rules out of DAO classes.
-   Use interfaces where they provide useful separation or testability.
-   Use meaningful exception types.
-   Document non-obvious calculations and transaction boundaries.
-   Avoid unnecessary abstraction and duplicate layers.

## 11.5 Portability

-   The project should build with a documented Java 21 JDK and Maven
    version.
-   Database setup should be documented for MySQL 8.
-   Paths and credentials must not be hardcoded to one developer
    machine.

## 11.6 Observability

-   Record application startup/shutdown and unexpected errors.
-   Record business audit events for sensitive actions.
-   Include correlation/reference IDs in transaction logs where safe.
-   Do not log secrets or sensitive personal information.

## 11.7 Backup and recovery

-   Document how to back up the MySQL database.
-   Document restore steps for a development environment.
-   Test restore using sample data.
-   Do not rely on application logs as a substitute for database backup.

------------------------------------------------------------------------

# 12. Validation Rules

  Field / operation       Validation
  ----------------------- -----------------------------------------------------
  Full name               Required; configured length; reject blank
  Email                   Validate format; normalize for duplicate checks
  Mobile                  Validate configured country format
  Date of birth           Valid date; not in the future
  Password                Enforce configured minimum length and policy
  Account type            Must be an active configured product
  Amount                  Must be positive and within configured precision
  Transfer destination    Must exist and differ from source
  Account status          Must permit the requested operation
  Transaction reference   Must be unique
  Idempotency key         Must be unique within defined scope
  Card expiry             Must be a valid future date for activation
  Credit limit            Must be non-negative and approved
  Loan principal          Must be positive and within product limits
  Tenure                  Must be within configured product bounds
  Fee/rate                Must be non-negative and have valid effective dates
  Complaint description   Required; configured maximum length

Validation errors should identify the field and corrective action
without exposing internal implementation details.

------------------------------------------------------------------------

# 13. Error Handling and Exception Catalogue

Suggested application exceptions:

-   `ValidationException`
-   `AuthenticationException`
-   `AuthorizationException`
-   `CustomerNotFoundException`
-   `DuplicateCustomerException`
-   `KycNotVerifiedException`
-   `AccountNotFoundException`
-   `AccountNotActiveException`
-   `AccountFrozenException`
-   `InsufficientBalanceException`
-   `InvalidAmountException`
-   `TransactionAlreadyProcessedException`
-   `TransactionFailedException`
-   `ApplicationNotFoundException`
-   `CardNotActiveException`
-   `CreditLimitExceededException`
-   `LoanApplicationException`
-   `DatabaseOperationException`

Error-handling requirements: 1. Catch expected business exceptions at
the presentation boundary. 2. Display a short, useful message. 3. Log
unexpected technical details securely. 4. Roll back active transactions
before returning failure. 5. Preserve the original exception as the
cause when wrapping database errors. 6. Never swallow exceptions
silently. 7. Do not expose stack traces to customers.

------------------------------------------------------------------------

# 14. Reporting Requirements

## 14.1 Customer reports

-   Customer profile summary.
-   Customer account list.
-   Account transaction statement.
-   Debit-card status.
-   Credit-card bill and payment history.
-   FD/RD details.
-   Loan repayment schedule and history.
-   Service request history.

## 14.2 Operational reports

-   Daily deposit totals.
-   Daily withdrawal totals.
-   Internal transfer totals.
-   Failed and reversed transaction list.
-   Pending KYC queue.
-   Pending account application queue.
-   Frozen and closed account list.
-   Card application status.
-   Loan application status.
-   Fee assessments.
-   Audit events by actor/date/action.

## 14.3 Report controls

-   Enforce the same role and ownership checks as normal data access.
-   Include selected date range and generation timestamp.
-   Use a consistent currency and timezone.
-   Avoid exposing full sensitive identifiers.
-   Large reports must be paginated or streamed.

------------------------------------------------------------------------

# 15. Test Strategy and Quality Plan

## 15.1 Unit testing

Use JUnit 5 for: - Input validation. - Account eligibility. - Account
state transitions. - Amount validation. - Withdrawal rules. - Transfer
preconditions. - Fee calculation. - Interest calculation. - EMI
calculation. - Permission checks. - Statement arithmetic.

Use Mockito where mocking improves isolation of service tests. Do not
mock JDBC behavior as a substitute for integration tests.

## 15.2 DAO integration testing

Run tests against a dedicated test database/schema: - Insert and
retrieve customer. - Insert and retrieve account. - Verify foreign-key
enforcement. - Verify unique account and transaction references. -
Verify prepared queries and mapping. - Verify transaction commit. -
Verify transaction rollback. - Verify pagination and date filters.

## 15.3 Financial workflow tests

Mandatory scenarios: 1. Successful deposit. 2. Deposit of zero and
negative amount. 3. Successful withdrawal. 4. Withdrawal with
insufficient balance. 5. Withdrawal from frozen account. 6. Successful
internal transfer. 7. Transfer to missing destination. 8. Transfer to
same account. 9. Transfer from frozen account. 10. Simulated failure
after source debit and before destination credit. 11. Duplicate transfer
request. 12. Two concurrent withdrawals against the same balance. 13.
Ledger and account balance reconciliation. 14. Reversal without deleting
original transaction. 15. Account closure with non-zero balance.

## 15.4 Security tests

-   Customer A cannot read Customer B's account.
-   Customer cannot access admin functions.
-   Cashier cannot configure interest rates.
-   Employee without KYC permission cannot review KYC.
-   Blocked user cannot perform protected actions.
-   Password and PIN are absent from logs.
-   SQL injection-like input is treated as data, not executable SQL.

## 15.5 Definition of test completion

-   All P0 unit tests pass.
-   All P0 JDBC integration tests pass.
-   Critical transaction edge cases pass.
-   No known critical/high-severity defects remain in P0 workflows.
-   Test data can be reset reproducibly.

------------------------------------------------------------------------

# 16. Release Plan and Delivery Milestones

## Release 0: Project foundation

Deliverables: - Maven project. - Java package structure. - MySQL schema
and migration strategy. - Database connection configuration. - Logging
and exception conventions. - Console navigation. - README setup guide.

Exit criteria: - Project builds from a clean checkout. - Application
connects to the configured database. - Database schema can be
initialized repeatably.

## Release 1: Core banking MVP (P0)

Deliverables: - Customer registration and login. - Basic profile. - KYC
submission and review. - Savings/current account applications. - Account
approval and activation. - Account inquiry. - Deposit and withdrawal. -
Internal transfer. - Transaction ledger and history. - Basic
statements. - Admin review menu. - Audit trail.

Exit criteria: - All P0 acceptance criteria pass. - Transfer rollback
and concurrent withdrawal tests pass. - Customer ownership checks pass.

## Release 2: Cards and financial products (P1)

Deliverables: - Debit/ATM card simulation. - Credit-card simulation and
bills. - FD and RD. - Loan application and repayment simulation. - Fee
and interest configuration. - Notifications. - Expanded reports.

Exit criteria: - Product lifecycle and financial posting tests pass. -
Rates and fees are configurable and traceable.

## Release 3: Operations and service (P2)

Deliverables: - Cheque-book and cheque simulation. - Complaints and
service requests. - Branch management. - Maker-checker workflow. -
Optional email/SMS provider integration. - CSV/PDF statements. -
Enhanced operational reporting.

Exit criteria: - Role boundaries and audit requirements pass. - External
integrations, if any, are documented and tested independently.

------------------------------------------------------------------------

# 17. Acceptance Criteria and Definition of Done

## 17.1 P0 acceptance criteria

The first release is accepted only if:

-   [ ] A customer can register and receive a unique customer number.
-   [ ] Credentials are stored as password hashes.
-   [ ] A customer can authenticate and log out.
-   [ ] A customer can submit KYC metadata.
-   [ ] An authorized employee can review KYC.
-   [ ] A customer can apply for savings/current account.
-   [ ] An authorized employee can approve or reject an application.
-   [ ] An approved account receives a unique account number.
-   [ ] Account activation follows configured prerequisites.
-   [ ] A customer can view only their own accounts.
-   [ ] An eligible account accepts a valid deposit.
-   [ ] An eligible account accepts a valid withdrawal with sufficient
    funds.
-   [ ] An account cannot be overdrawn unless an explicit overdraft
    feature is implemented and approved.
-   [ ] An internal transfer updates source and destination atomically.
-   [ ] A failed transfer leaves no partial financial update.
-   [ ] Duplicate transfer requests do not post twice.
-   [ ] Each completed financial operation has a unique reference.
-   [ ] Ledger entries reconcile to account balances.
-   [ ] Transaction history can be searched by date and type.
-   [ ] Account statement arithmetic is correct.
-   [ ] Sensitive admin actions are audited.
-   [ ] SQL uses prepared statements.
-   [ ] Database credentials are not committed.
-   [ ] Automated P0 tests pass.

## 17.2 Feature definition of done

A feature is complete only when: 1. Requirement ID and business rules
are understood. 2. Input validation is implemented. 3. Authorization and
ownership checks are implemented. 4. Database schema and constraints are
updated. 5. SQL uses prepared statements. 6. Transaction boundaries are
correct. 7. Error handling is implemented. 8. Audit requirements are
implemented. 9. Unit tests are added. 10. Integration tests are added
where persistence is involved. 11. README or technical documentation is
updated. 12. No real customer data or secrets are included in the
repository.

------------------------------------------------------------------------

# 18. Risks, Dependencies, and Mitigations

  -----------------------------------------------------------------------
  Risk / dependency       Impact                  Mitigation
  ----------------------- ----------------------- -----------------------
  Scope is too large for  Delayed completion      Deliver P0 before P1/P2
  one delivery                                    

  Incorrect transaction   Financial inconsistency Shared JDBC connection
  boundary                                        and rollback tests

  Concurrent balance      Overspending            Row locks or atomic
  updates                                         conditional updates

  Duplicate requests      Duplicate money         Unique idempotency key
                          movement                

  Ledger and balance      Incorrect statements    Reconciliation and
  mismatch                                        immutable postings

  Credential leakage      Account compromise      Hash credentials and
                                                  externalize secrets

  Unauthorized data       Privacy breach          Service-level ownership
  access                                          and permissions

  Hardcoded rates/fees    Incorrect calculations  Versioned configuration

  Poor database migration Environment drift       Versioned migrations
  discipline                                      

  External provider       Incomplete integration  Simulated adapter and
  unavailable                                     explicit integration
                                                  boundary

  Sensitive test          Privacy risk            Fictional data and
  information                                     masking

  Insufficient            Undetected SQL defects  Dedicated MySQL test
  integration tests                               schema
  -----------------------------------------------------------------------

Dependencies: - Java 21 JDK. - Maven. - MySQL 8 server. - MySQL JDBC
driver. - Password-hashing library. - JUnit 5 and test dependencies. -
Optional HikariCP for connection pooling. - Optional logging
implementation.

------------------------------------------------------------------------

# 19. Configuration and Environment Requirements

## 19.1 Configuration values

The application should support external configuration for: - Database
JDBC URL. - Database username. - Database password. - Connection pool
size and timeout (if pooling is enabled). - Application timezone. -
Default currency. - Password hashing parameters. - Login attempt
threshold. - Transaction limits. - Product and fee configuration
location.

## 19.2 Example configuration template

The following is a template only. Actual credentials must be supplied
locally and must not be committed.

``` properties
db.url=jdbc:mysql://localhost:3306/bank_management
db.username=YOUR_LOCAL_DB_USER
db.password=YOUR_LOCAL_DB_PASSWORD
app.currency=INR
app.timezone=Asia/Kolkata
```

## 19.3 Environment separation

-   Development: fictional seed data and relaxed test settings.
-   Test: isolated schema and deterministic test data.
-   Demonstration: fictional customer records only.
-   No production environment with real customer money or identity
    information is defined by this PRD.

------------------------------------------------------------------------

# 20. Documentation Deliverables

The repository shall maintain:

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `README.md`                         Project overview, prerequisites,
                                      setup, build, run, test

  `docs/PRD.md`                       Product requirements and acceptance
                                      criteria

  `docs/HLD.excalidraw`               High-level components and
                                      interactions

  `docs/LLD.excalidraw`               Classes, interfaces, methods, and
                                      relationships

  `docs/Architecture.excalidraw`      Layered architecture and
                                      request/data flow

  `docs/DatabaseSchema.md`            Tables, columns, keys, indexes,
                                      relationships

  `docs/SECURITY.md`                  Security decisions and
                                      sensitive-data handling

  `docs/TEST_PLAN.md`                 Test cases and execution
                                      instructions

  `database/migrations/`              Versioned SQL schema changes
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 21. Open Decisions

The following decisions should be confirmed before implementation.
Recommended defaults are provided.

  -----------------------------------------------------------------------
  Decision                            Recommended initial choice
  ----------------------------------- -----------------------------------
  Database                            MySQL 8

  Java version                        Java 21

  UI                                  Console using `Scanner`

  Currency                            INR only

  Account products                    Savings and Current in MVP

  Customer accounts                   Multiple accounts allowed in
                                      extended release

  Authentication                      Username/email plus password hash

  Password hashing                    BCrypt or Argon2 library

  Account number                      Generated unique identifier, not
                                      sequentially exposed internal ID

  Transaction model                   Transaction header plus ledger
                                      entries

  Transfer scope                      Internal transfers only in MVP

  Payment networks                    Simulated only

  Connection handling                 DriverManager for first learning
                                      step; HikariCP for pooled operation

  Database migrations                 Versioned SQL scripts or Flyway

  Statement output                    Console first; CSV/PDF later

  External notifications              In-app records first; provider
                                      integration later
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 22. Final Product Scope Statement

The Bank Management System is a phased Core Java and JDBC banking
simulation. The first release shall prove the correctness of customer
onboarding, KYC review, savings/current account opening, account
lifecycle, deposits, withdrawals, internal transfers, ledger integrity,
transaction history, and administrative authorization.

Debit cards, credit cards, fixed and recurring deposits, loans, cheque
workflows, configurable fees, notifications, complaints, and advanced
reporting are planned extensions. They must reuse the same account,
transaction, ledger, authorization, and audit foundations.

**The primary engineering objective is correctness and traceability, not
the number of menu options.** A smaller system with reliable account
balances, atomic transfers, secure access, and complete tests is a
stronger foundation than a large collection of banking screens with
inconsistent financial data.
