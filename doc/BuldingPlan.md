# Bank Management System: Product Requirements Document (PRD)

| Item | Value |
|---|---|
| Version | 1.0 |
| Date | 29 November 2026 |
| Stack | Core Java, JDBC, MySQL, Maven |
| App type | Console application, layered architecture |
| Market modelled | India (INR) |
| Nature | **Educational simulation. Test data only.** |

> **Compliance boundary.** This PRD designs the app to *follow the ideas* of important Indian banking rules. It does not make the app certified or legally compliant, and it is not legal advice. It does not cover every law or circular. A real bank needs an RBI licence, authorised integrations, audits and legal review. Never enter a real Aadhaar, PAN, card number, PIN or customer record.

---

## 0. Start Here

**Build in the order of Section 13.** Finish one task, pass its "Done when" check, commit, then start the next.

Your first 5 tasks:

1. **T01** Maven project and packages
2. **T02** MySQL setup and database migrations
3. **T03** Database connection and transaction manager
4. **T04** Money type, errors, validation, logging
5. **T05** Password hashing, roles and the first Super Admin

**MVP (version 1)** = T01 to T21: registration, login, KYC, savings and current accounts, admin approval, deposit, withdrawal, transfer, history and receipts.

### Contents
1. Product overview · 2. Roles and permissions · 3. Architecture · 4. Rules and regulations · 5. Money engine · 6. Functional requirements · 7. Statuses · 8. Database · 9. Core SQL · 10. Security · 11. Quality requirements · 12. Testing · 13. Build order · 14. Release gates · 15. Decisions and sources

---

## 1. Product Overview

### 1.1 Goal
A realistic banking simulation that shows OOP, JDBC transactions, a correct ledger, security and role-based access.

### 1.2 Success measures
| Measure | Target |
|---|---|
| Ledger integrity | Every successful transaction has total debit = total credit |
| Concurrency | 100 parallel withdrawals never break the balance rule |
| Duplicate requests | Same request sent twice moves money once |
| Security | No plain password, PIN, CVV or Aadhaar number in database or logs |
| Tests | At least 80% line coverage on the service layer; all money paths tested |

### 1.3 Not in scope
Real NEFT/RTGS/IMPS/UPI, real ATM or card network, real Aadhaar/PAN verification, real credit bureau, real SMS/email, foreign currency, and web or mobile UI.

---

## 2. Roles and Permissions

`Y` = allowed, `-` = denied. Deny by default.

| Action | Customer | Cashier | Employee | Loan Officer | Bank Admin | Super Admin |
|---|---|---|---|---|---|---|
| View own data | Y | - | - | - | - | - |
| View customer data (need-to-know) | - | Limited | Y | Loan cases | Y | Y |
| Register walk-in customer | - | - | Y | - | Y | Y |
| Verify KYC | - | - | Y | - | Y | Y |
| Approve account | - | - | - | - | Y | Y |
| Cash deposit / withdrawal | - | Y | - | - | - | - |
| Transfer own money | Y | - | - | - | - | - |
| Freeze / unfreeze account | - | - | - | - | Y | Y |
| Approve cards | - | - | - | - | Y | Y |
| Recommend loan | - | - | - | Y | - | - |
| Approve / disburse loan | - | - | - | - | Y | Y |
| Configure fees and interest | - | - | - | - | Y | Y |
| Manage employees and roles | - | - | - | - | - | Y |
| View audit logs | - | - | - | - | Y | Y |
| Edit or delete audit logs | - | - | - | - | - | - |

**Maker-checker:** the person who creates a request cannot approve it. This applies to KYC, account, card, loan, reversal and fee changes. Nobody, including Super Admin, can approve their own request. Customers see only their own records. Test at least two different staff users.

A user can self-register as `Customer` only. Staff are created by Super Admin.

---

## 3. Architecture

### 3.1 Layers
```
Console UI (menu, input, output)
   -> Controller (maps menu choice to a use case)
   -> Service (business rules, authorization, transaction boundary)
   -> DAO (SQL with PreparedStatement only)
   -> MySQL
```
- UI never calls a DAO. DAOs contain no business rules.
- The **service** starts, commits and rolls back transactions.
- All DAOs in one money operation use the **same** `Connection`.
- Every service method checks permission, even if the menu hides the option.

### 3.2 Recommended tools
| Need | Choice |
|---|---|
| Java | 21 (LTS) or a newer LTS |
| Database | MySQL 8.4 LTS, InnoDB, `utf8mb4` |
| Connection pool | HikariCP |
| Migrations | Flyway |
| Password and PIN hashing | Argon2id (maintained library) or BCrypt |
| Logging | SLF4J + Logback |
| Tests | JUnit 5, Mockito, Testcontainers (needs Docker) or a separate test database |
| PDF / CSV | OpenPDF / Apache Commons CSV |

### 3.3 Packages
```
com.example.bank
 ├─ app          (Main, wiring)
 ├─ config       (properties, DataSource)
 ├─ common       (Money, exceptions, validation, Clock)
 ├─ security     (hashing, session, authorization)
 ├─ ui           (console menus)
 ├─ audit
 ├─ customer     ─┐
 ├─ account       │ each module has:
 ├─ ledger        │ controller, service,
 ├─ transfer      │ dao, model, dto
 ├─ card          │
 ├─ creditcard    │
 ├─ deposit       │  (FD, RD)
 ├─ loan          │
 ├─ cheque        │
 ├─ fee           │
 ├─ statement     │
 ├─ support       │  (notifications, complaints)
 └─ admin        ─┘
src/main/resources/db/migration   (V1__core.sql, V2__...)
src/test/java
```

### 3.4 Coding rules
- Money: `BigDecimal` in Java, `DECIMAL(19,2)` in MySQL. Never `float` or `double`. Create from strings. Compare with `compareTo`.
- Rounding: `HALF_UP` to 2 decimals at defined posting points. Keep extra precision during interest calculations.
- Time: inject `java.time.Clock` so tests can move the date. Store timestamps in UTC. Show them and calculate business days in `Asia/Kolkata`.
- Use try-with-resources. No SQL built by joining user input.
- Database secrets come from environment variables or an ignored local file, never Git.
- The app database user gets only the rights it needs. Never connect as `root`.

---

## 4. Rules and Regulations

Rules were researched on 29 November 2026. Re-check them before any later release.

**Basis column:** `Official` = I read it in an RBI page or document (full page or search extract). `Secondary` = from a non-regulator website; confirm with the official text. `Project` = our own safe design choice, not a legal requirement.

| ID | Rule | How the app implements it | Basis |
|---|---|---|---|
| R01 | KYC for commercial banks is under the RBI Commercial Banks KYC Directions, 2025 (updated 1 October 2026; check later amendments) [S1] | KYC workflow, risk category, periodic review date, document history. No transactions before KYC approval | Official (the workflow itself is Project) |
| R02 | A 27 November 2026 amendment adds a procedure for highly suspicious and "money mule" accounts. Check its effective date and full text [S2] | Alert table, review queue, human decision. Never auto-label a customer guilty | Secondary |
| R03 | UIDAI places strict controls on storing Aadhaar numbers (Aadhaar Data Vault) [S3] | **Store no Aadhaar digits at all.** Store a random test reference and a "verified (simulated)" flag | Project |
| R04 | Income-tax Rules, 2026 (Rule 159), from 1 April 2026: PAN is needed to open a bank account (BSBD excluded), and when cash deposits or cash withdrawals total ₹10 lakh or more in a financial year, across a person's accounts [S4] | Configurable rule. Separate yearly deposit and withdrawal totals (April to March). Block and ask for PAN. Treatment of people without PAN needs official confirmation | Secondary |
| R05 | DPDP Rules, 2025 are phased. Most duties such as notice, consent, security, breach reporting and user rights start about 13 May 2027. Check for changes [S5] | Consent record with purpose and version, data minimisation, correction and erasure request (subject to legal retention), breach log | Secondary |
| R06 | From 1 April 2026, domestic digital payments need two distinct authentication factors unless exempted. For non-card-present payments, at least one factor must be dynamic [S6] | Password session + one-time code (simulated, expiring, single use) for each transfer. For card-present, card + PIN | Official + Secondary |
| R07 | RTGS minimum is ₹2,00,000. NEFT has no RBI minimum or maximum [S7] | Validate RTGS minimum | Secondary |
| R08 | IMPS and UPI limits differ by bank, category and NPCI rules. Common figures: IMPS ₹5 lakh, general UPI ₹1 lakh [S7] | Keep limits in configuration with effective dates | Secondary |
| R09 | Deposit and locker nomination rules effective 1 November 2025 allow up to four nominees. Deposits may use simultaneous or successive nomination [S8] | 1 to 4 nominees. Simultaneous shares total exactly 100%. Successive nominees have a unique order. Nomination is optional; record a decline | Secondary (shares/decline handling: confirm) |
| R10 | Savings minimum-balance penalty: notify the shortfall, allow at least one month, keep the charge proportionate, and do not make the balance negative only because of it [S9] | Notice date, grace period, proportional fee, cap at available balance | Official (older circular/answer). Confirm in current Directions |
| R11 | No minimum-balance penalty on inoperative accounts. Account is inoperative after more than 2 years without customer-induced transactions. Reactivation is free and needs KYC [S10] | `INOPERATIVE` status, warning, reactivation flow. Interest and bank charges do not count as customer activity | Secondary |
| R12 | BSBD accounts have no minimum balance and have set free basic facilities (amendment effective 1 April 2026) [S11] | `BSBD` variant, no minimum, no opening deposit | Official |
| R13 | Credit card: written or explicit digital consent; Key Fact Statement; give reason for rejection. If not activated for more than 30 days, ask OTP consent; if none, close free within 7 working days (renewed/replaced cards: subject to dues) [S12] | Consent record, KFS shown and accepted, rejection reason, activation job | Official |
| R14 | Credit card closure within 7 working days after dues are paid; ₹500 per day delay penalty when no amount is outstanding [S12] | Closure request, working-day calculator, penalty record | Official |
| R15 | Customer gets at least a fortnight to pay before interest starts [S12] | Due date at least 14 days after statement delivery | Official |
| R16 | Late charges and "past due" reporting only when past due more than 3 days; days count from the due date; charge applies only to the unpaid amount. Some secondary sources give 1 April 2027 for an amendment, so check the effective date [S12] | Apply this customer-friendly rule now; keep effective date configurable | Official text; date unconfirmed |
| R17 | Minimum amount due must prevent negative amortisation. No interest or charges on unpaid taxes, levies and charges. Interest only on outstanding amount after payments and reversals. If not paid in full, interest may run from transaction date [S12] | Store principal, interest, fees and tax separately | Official |
| R18 | No unsolicited card or upgrade. No limit increase or over-limit use without explicit consent. Billing cycle changeable at least once. Fee changes need advance notice [S12] | Consent checks. 30-day notice for card fee or term changes. New charges apply only to the future | Official |
| R19 | Debit cards only for savings/current account holders; the customer cannot be forced to take one. Block a lost card immediately [S12] | Optional card, instant block, confirmation notification | Official |
| R20 | Pre-payment charges: for loans sanctioned or renewed from 1 January 2026, no charge on floating-rate loans to individuals for non-business purposes. Other cases have separate conditions [S13] | Fields: rate type, borrower type, purpose, sanction date. Disclose any allowed charge before sanction | Official |
| R21 | Loan penalties are charges, not extra interest. Applicable loans need a Key Facts Statement. Confirm the current commercial-bank text, including no interest on penal charges [S14] | Separate penal-charge ledger, never capitalised; KFS with APR and fees before acceptance | Secondary for commercial banks (extracts were for other lender types) |
| R22 | DICGC insures up to ₹5 lakh per depositor, per bank, per capacity, including principal and interest [S15] | Information text only. Our fake bank must say it is **not insured** | Secondary |
| R23 | Never store CVV. Never store plain PIN or full real card number (aligned with PCI DSS ideas; not a PCI certification) | Generate clearly fake card IDs; store token + last 4; no CVV column | Project |
| R24 | Audit and record retention | Append-only history; no hard delete of money records. A real retention schedule needs legal review | Project |

### 4.1 Needs more research before you build that module
These were **not verified** for this PRD. Check official RBI/NPCI text first:
- Cheque truncation, clearing timelines, Positive Pay and bounce handling
- Failed-transaction reversal timelines and compensation
- Customer liability for unauthorised transactions
- Current NEFT/RTGS/IMPS charges, and GST on bank fees
- FD/RD rules (premature closure, renewal, senior rates), savings interest method, and TDS
- Loan eligibility and loan-to-value limits, overdraft rules, education loan rules
- Complaint timelines and the current RBI Ombudsman scheme (the card text names the 2021 scheme; check for a replacement)
- Minor accounts, joint accounts, deceased-customer claims
- Unclaimed deposits and suspicious-transaction reporting

---

## 5. Money Engine (Build This Correctly First)

### 5.1 Double entry
Every money movement creates one `transactions` row and two or more `transaction_entries` rows. **Total DEBIT = total CREDIT.**

One simple convention for this project: **CREDIT adds to a stored balance; DEBIT subtracts.** Internal accounts may be negative. The sum of all balances is always zero. (This is a simulation convention, not a full accounting chart.)

| Event | Debit | Credit |
|---|---|---|
| Cash deposit | Internal CASH | Customer |
| Cash withdrawal | Customer | Internal CASH |
| Internal transfer | Sender | Receiver |
| Fee | Customer | FEE_INCOME |
| Interest paid | INTEREST_EXPENSE | Customer |
| External transfer (simulated) | Sender | SETTLEMENT |
| Loan disbursal | LOAN_CONTROL | Customer |
| Loan principal repaid | Customer | LOAN_CONTROL |

Add other internal accounts (tax payable, penalty income, FD control, card control) when needed.

### 5.2 Balances
- **Ledger balance:** result of posted entries.
- **Available balance:** ledger balance − active holds + approved unused overdraft.
- A debit is allowed only if available balance after the debit and fee is **0 or more**. Savings minimum balance follows the product rule (R10); it is not the same as insufficient funds.
- `accounts.ledger_balance` is a cached value. Change it only in the same database transaction as its entries. A daily reconciliation compares both.

### 5.3 Atomic transfer algorithm
1. Check session, role, ownership, second factor and input (amount > 0, 2 decimals, different accounts).
2. Begin transaction (`autoCommit=false`).
3. Insert the transaction as `PENDING` with an **idempotency key** and request hash. If the key exists: same hash returns the old result; different hash is rejected.
4. Lock all involved accounts with `SELECT ... FOR UPDATE`, **always in ascending account ID order**.
5. Re-check status, balance, holds and daily limits **after** locking. Lock the customer or limit row for limits shared across accounts.
6. Insert entries, update balances, post fees.
7. Set `SUCCESS`, write the audit record and notification (outbox) in the same transaction.
8. Commit. On any error, roll back all of it.
9. After rollback, record the failed attempt in a **new** transaction (attempt/audit log).
10. On deadlock or lock timeout, retry a few times with the **same** key.
11. If the commit result is unknown (connection lost), look up the key before doing anything again.

### 5.4 Reversal and external transfers
- Never edit or delete posted entries. A reversal is a **new** transaction with opposite entries, linked to the original. The original becomes `REVERSED`. One full reversal only (unique link); partial refunds are outside version 1.
- A reversal needs maker-checker and must not break balance rules without a defined exception.
- A failed internal transfer is rolled back, so it needs no refund.
- Simulated external transfer: first transaction debits sender and credits SETTLEMENT (`SUCCESS`); `transfers.status` stays `PENDING`. If the simulated network fails, post a reversal. This avoids a second debit.

---

## 6. Functional Requirements

Priority: **P0** = MVP, **P1** = high, **P2** = medium, **P3** = later. `AC` = acceptance criteria.

### 6.1 Customer, login and KYC
| ID | P | Requirement | AC |
|---|---|---|---|
| CUS-01 | P0 | Register: full name, date of birth, gender, mobile, email | Unique customer ID; status `PENDING`; invalid or duplicate data rejected. Version 1 accepts adults (18+) only (Project) |
| CUS-02 | P0 | Current and permanent address | Both stored; "same as current" supported |
| CUS-03 | P0 | Identity: test PAN, Aadhaar test reference, other accepted ID | Masked on screen; R03 followed |
| CUS-04 | P0 | Submit and verify documents (metadata only in v1) | Approve/reject with reason; maker ≠ checker; history kept |
| CUS-05 | P0 | Consent notice | Purpose, version, time stored; withdrawal recorded |
| CUS-06 | P0 | Login by customer ID or username | Generic error message; lock rules in Section 10 |
| CUS-07 | P0 | View and update profile | Changing identity or address triggers re-verification; old value audited |
| CUS-08 | P1 | Password change, reset and recovery | Expiring single-use code; all sessions end after reset |
| CUS-09 | P0 | Add, update, remove nominees per account | R09 |
| CUS-10 | P0 | Status: pending, active, blocked, closed | Blocked or closed customers cannot transact. Close only when all products are closed |

### 6.2 Accounts
| ID | P | Requirement | AC |
|---|---|---|---|
| ACC-01 | P0 | Apply for savings or current account, choose variant (incl. BSBD) | Apply only after registration |
| ACC-02 | P0 | Approve or reject application | KYC must be approved; reason on rejection |
| ACC-03 | P0 | Generate unique account number and details; activate | `UNIQUE` constraint; `ACTIVE` only after required opening deposit, if any |
| ACC-04 | P0 | View details, ledger and available balance | Owner or authorised staff only |
| ACC-05 | P1 | Freeze, unfreeze, block | Freeze type: `DEBIT_ONLY` or `ALL`; reason and actor recorded |
| ACC-06 | P1 | Close on request | No balance, holds, pending items, dues or linked active products |
| ACC-07 | P2 | Change account type or variant | Only allowed pairs; approval required; history kept |
| ACC-08 | P1 | Savings: interest, minimum balance, monthly limits | Versioned rate; R10 to R12 |
| ACC-09 | P2 | Current: business details, charges, approved overdraft | Overdraft limit has approval and expiry; interest and charges separate |
| ACC-10 | P2 | Inoperative and reactivation | R11 |

**Account opening flow:** Register → submit KYC → verify → apply → select type and variant → nominee or decline → approve → generate number (`PENDING`) → opening deposit if required → `ACTIVE`.

The opening deposit is the only credit allowed on a `PENDING` account.

### 6.3 Transactions and transfers
| ID | P | Requirement | AC |
|---|---|---|---|
| TXN-01 | P0 | Cash deposit by cashier | Balanced entries; receipt; PAN rule (R04) |
| TXN-02 | P0 | Cash withdrawal | Insufficient funds blocked; PAN rule (R04) |
| TXN-03 | P0 | Own-account transfer | Atomic (5.3) |
| TXN-04 | P0 | Transfer to another customer of this bank | Show masked beneficiary name; confirm before posting |
| TXN-05 | P1 | NEFT, RTGS, IMPS, UPI simulation | Clearly marked SIMULATED; R06 to R08; test IFSC/UPI ID; NEFT may use simulated batches |
| TXN-06 | P2 | Scheduled and recurring transfers | Job runs at start-up or admin command; each run has a unique key (schedule ID + due date); re-check balance and consent; user can cancel |
| TXN-07 | P0 | History and search by date, ID, amount, status | Paginated; own data only |
| TXN-08 | P0 | Receipt and status | Unique transaction reference, time, masked accounts, amount, fee, status |
| TXN-09 | P1 | Refund and reversal | Section 5.4 |
| TXN-10 | P0 | Duplicate protection and audit trail | Same key moves money once |

### 6.4 ATM and debit cards
| ID | P | Requirement | AC |
|---|---|---|---|
| CRD-01 | P1 | Apply, approve, issue | R19; unique fake number; application and card are separate records |
| CRD-02 | P1 | Activate, set and change PIN | PIN hidden on input, hashed with a secret kept outside DB (pepper); 3 wrong tries lock card (Project) |
| CRD-03 | P1 | ATM withdrawal, balance, mini statement | Card active, not expired, PIN correct, within daily limit, funds available |
| CRD-04 | P1 | Daily limit | Customer may lower or raise only within bank maximum |
| CRD-05 | P1 | Block, expire, replace | Old card can never be used after replacement; consent per R18/R19 |
| CRD-06 | P2 | Issue, annual, replacement fees | From fee table; shown before consent |

### 6.5 Credit cards (separate module)
| ID | P | Requirement | AC |
|---|---|---|---|
| CC-01 | P1 | Apply with card type, income, employment | KFS and consent stored (R13) |
| CC-02 | P1 | Simulated assessment, approve/reject, assign limit | Rules explainable; reason on rejection |
| CC-03 | P1 | Generate record and activate | R13 |
| CC-04 | P1 | Spend simulation, available limit, outstanding, history | No over-limit without consent |
| CC-05 | P1 | Billing cycle, statement, due date, MITC summary and minimum-payment warning | R15, R17, R18 |
| CC-06 | P1 | Pay full, minimum or custom amount | Allocation order documented and tested; confirm applicable rules |
| CC-07 | P2 | Interest, late fee, annual fee | R16, R17; job is safe to run twice |
| CC-08 | P1 | Block, unblock, replace | Immediate effect and notification |
| CC-09 | P2 | Limit increase request, close card, unused-card closure | Explicit consent; R14. Unused for over 1 year: notify, wait 30 days, then close subject to dues |

### 6.6 Fixed and recurring deposits
| ID | P | Requirement | AC |
|---|---|---|---|
| DEP-01 | P2 | Open FD: amount, tenure, payout choice | Rate and terms snapshot saved at opening |
| DEP-02 | P2 | FD interest, maturity, payout, premature closure | Pays once only; penalty disclosed at opening |
| DEP-03 | P2 | Open RD, monthly instalments | Schedule created; missed instalments tracked |
| DEP-04 | P2 | RD maturity and payout | Interest uses actual instalment dates |

Example for quarterly compounding (a product assumption): `A = P × (1 + r/4)^(4t)`, where `r` is annual rate as a decimal and `t` is years. ₹1,00,000 at an assumed 7% for 1 year gives ₹1,07,185.90.

### 6.7 Loans
| ID | P | Requirement | AC |
|---|---|---|---|
| LN-01 | P2 | Types: personal, home, education, vehicle, business | Common fields + type details (property, course, vehicle, business) |
| LN-02 | P2 | Apply with income and documents | Status history |
| LN-03 | P2 | Simulated eligibility, officer recommendation, admin decision | Maker ≠ checker; reason recorded |
| LN-04 | P2 | KFS, EMI schedule, acceptance, disbursal | R21; disburse only after acceptance, only once |
| LN-05 | P2 | Pay EMI; track outstanding and missed EMIs | Split into principal, interest, charges |
| LN-06 | P2 | Interest, penal charges, prepayment, closure | R20, R21; close only at zero dues; simulate document return where relevant |

**EMI (monthly reducing balance):** `EMI = P × r × (1+r)^n / ((1+r)^n − 1)`, with `r = annual rate / 1200` and `n` = months. If `r = 0`, EMI = `P / n`.
Test case: P = 1,00,000, rate 12%, n = 12 gives **₹8,884.88**. The final instalment absorbs the rounding difference.

### 6.8 Fees and interest
| ID | P | Requirement | AC |
|---|---|---|---|
| FEE-01 | P0 | Fee engine with account type, variant, transaction type, channel, amount band, effective from/to | No hardcoded amount; no overlapping active rules; zero fee allowed |
| FEE-02 | P2 | Fee catalogue: account opening, minimum balance, ATM annual, ATM replacement, debit card, SMS, cheque bounce, NEFT, RTGS, IMPS, credit card annual, late payment, loan processing, premature FD | Each charge stores rule version and reason; shown before the action; waiver needs approval |
| FEE-03 | P2 | Interest engine for savings, FD, RD, loan, card | Versioned rates; day-count method documented; re-run creates no double posting |

All sample amounts and rates are test data. GST is configurable; confirm treatment before use.

### 6.9 Cheques
| ID | P | Requirement | AC |
|---|---|---|---|
| CHQ-01 | P2 | Request book, choose leaves, approve, track delivery, replace | Status history; unique cheque number per account |
| CHQ-02 | P2 | Issue, deposit, clear | Unclear funds are not available; one cheque clears once |
| CHQ-03 | P2 | Stop payment and bounce | Stopped cheque cannot clear; bounce reason and fee recorded. Research 4.1 first |

### 6.10 Statements and reports
| ID | P | Requirement | AC |
|---|---|---|---|
| ST-01 | P0 | Mini statement and date-range history | Correct opening and closing balance |
| ST-02 | P1 | Monthly, quarterly, yearly, custom; PDF and CSV | `opening + credits − debits = closing`; protect CSV cells from formula injection |
| ST-03 | P2 | Account opening statement, interest certificate (marked sample), loan and credit card statements | Matches ledger and schedules |
| REP-01 | P1 | Registered customers, active accounts, savings, current | Counts match database |
| REP-02 | P1 | Deposits, withdrawals, transfers, fees collected, daily transactions | Successful items only by default; reversals shown separately |
| REP-03 | P2 | Total loans, outstanding loans, card applications | Date filter; no unnecessary personal data |

Statement files contain personal data: save in a restricted folder, use random file names, never commit to Git.

### 6.11 Notifications and support
| ID | P | Requirement | AC |
|---|---|---|---|
| NT-01 | P3 | Simulated SMS/email for deposit, withdrawal, transfer, low balance, card use, password change | Outbox table; send failure never reverses money; no secrets in message. Create outbox rows from the start |
| NT-02 | P3 | Card bill and EMI reminders | One reminder per due event and type |
| SUP-01 | P3 | Register and track complaints | Ticket number, owner, history, escalation |
| SUP-02 | P3 | Service requests and feedback | Customer sees status |

### 6.12 Administration
| ID | P | Requirement | AC |
|---|---|---|---|
| ADM-01 | P0 | Admin and staff login | First Super Admin from one-time setup; no default password |
| ADM-02 | P0 | Create employees and assign roles | Role change ends active sessions; cannot remove last Super Admin |
| ADM-03 | P0 | Customer management and approval queues | KYC and account first; later card, credit card, loan |
| ADM-04 | P0 | Block and freeze accounts | Reason required |
| ADM-05 | P1 | Fee and interest configuration | Maker-checker; future effective date |
| ADM-06 | P1 | Transaction monitoring and suspicious activity queue | Example rules are test thresholds; human review (R02) |
| ADM-07 | P1 | Audit log viewer and dashboard | Read only; filter by actor, action, date |
| ADM-08 | P2 | Complaint management | Status history |

---

## 7. Statuses (Java `enum` + database constraint)

Your original list is extended so every feature has a valid state.

| Entity | Status values |
|---|---|
| Customer | PENDING, ACTIVE, BLOCKED, CLOSED |
| KYC | NOT_SUBMITTED, SUBMITTED, APPROVED, REJECTED, REVIEW_DUE |
| User | ACTIVE, LOCKED, DISABLED |
| Account | PENDING, ACTIVE, FROZEN, BLOCKED, INOPERATIVE, CLOSED |
| Application | PENDING, APPROVED, REJECTED, CANCELLED |
| Transaction | PENDING, SUCCESS, FAILED, REVERSED |
| External transfer | PENDING, COMPLETED, FAILED, RETURNED |
| Card (debit and credit) | PENDING, ACTIVE, BLOCKED, EXPIRED, CLOSED |
| Loan | PENDING, APPROVED, ACTIVE, CLOSED, CANCELLED |
| Deposit (FD/RD) | ACTIVE, MATURED, PREMATURELY_CLOSED, PAID |
| Cheque | UNUSED, ISSUED, DEPOSITED, CLEARED, BOUNCED, STOPPED, CANCELLED |
| Complaint | OPEN, IN_PROGRESS, RESOLVED, CLOSED |

Main allowed changes (anything not listed in a module's transition map is rejected):

| Entity | Allowed |
|---|---|
| Customer | PENDING→ACTIVE; ACTIVE↔BLOCKED; PENDING/ACTIVE/BLOCKED→CLOSED |
| Account | PENDING→ACTIVE or CLOSED; ACTIVE↔FROZEN; ACTIVE↔BLOCKED; ACTIVE→INOPERATIVE→ACTIVE; ACTIVE→CLOSED |
| Application | PENDING→APPROVED, REJECTED or CANCELLED |
| Transaction | PENDING→SUCCESS or FAILED; SUCCESS→REVERSED |
| Card | PENDING→ACTIVE or CLOSED; ACTIVE↔BLOCKED; ACTIVE/BLOCKED→EXPIRED or CLOSED; EXPIRED→CLOSED |
| Loan | PENDING→APPROVED or CANCELLED; APPROVED→ACTIVE or CANCELLED; ACTIVE→CLOSED. Rejection belongs to the application |
| Complaint | OPEN→IN_PROGRESS→RESOLVED→CLOSED; RESOLVED→IN_PROGRESS |

---

## 8. Database

Create tables **only when their task starts**. Your list has **33** tables (your text says 32).

| # | Table | Key columns (besides ID and timestamps) | Task |
|---|---|---|---|
| 1 | roles | code (unique) | T05 |
| 2 | users | username, password_hash, role_id, status, failed_attempts, locked_until | T05 |
| 3 | audit_logs | actor_user_id, action, entity, entity_id, outcome, details | T06 |
| 4 | branches | code, name, ifsc_test | T07 |
| 5 | employees | user_id, branch_id, employee_code | T07 |
| 6 | customers | user_id, customer_no, name, dob, gender, mobile, email, status, kyc_status | T08 |
| 7 | customer_addresses | customer_id, type, lines, city, state, pin_code | T09 |
| 8 | customer_documents | customer_id, type, masked_ref, status, verified_by, reason | T10 |
| 9 | account_types | code, minimum_balance, rules | T11 |
| 10 | account_applications | customer_id, account_type_id, status, made_by, checked_by | T11 |
| 11 | accounts | account_no, customer_id, account_type_id, class, status, ledger_balance | T11 |
| 12 | nominees | account_id, name, relationship, mode, share_percent, priority | T12 |
| 13 | transactions | reference, type, status, amount, initiated_by, idempotency_key, request_hash, reversal_of_id | T14 |
| 14 | transaction_entries | transaction_id, account_id, direction, amount, balance_after | T14 |
| 15 | bank_fees | code, scope, amount_or_percent, effective_from, effective_to, approved_by | T15 |
| 16 | fee_transactions | fee_id, transaction_id, account_id, amount, tax | T15 |
| 17 | transfers | transaction_id, mode, source_id, destination_ref, status, simulated_ref | T19 |
| 18 | statements | account_or_product_ref, from_date, to_date, format, created_by | T20 |
| 19 | card_applications | customer_id, account_id (nullable), card_kind, status | T27 |
| 20 | cards | application_id, account_id, token, last4, pin_hash, expiry, daily_limit, status | T27 |
| 21 | credit_cards | application_id, customer_id, token, last4, limit, cycle_day, status | T30 |
| 22 | credit_card_bills | card_id, period, total_due, minimum_due, due_date | T31 |
| 23 | credit_card_payments | card_id, bill_id, transaction_id, amount | T32 |
| 24 | interest_rates | product, rate, day_count, effective_from, effective_to | T34 |
| 25 | fixed_deposits | account_id, principal, rate_snapshot, maturity_date, status | T35 |
| 26 | recurring_deposits | account_id, instalment, tenure, rate_snapshot, status | T36 |
| 27 | loan_applications | customer_id, loan_type, amount, tenure, income, status | T37 |
| 28 | loans | application_id, principal, rate, rate_type, outstanding, status | T38 |
| 29 | loan_repayments | loan_id, instalment_no, due_date, principal, interest, charges, paid_transaction_id | T38 |
| 30 | cheque_books | account_id, leaves, delivery_status, status | T40 |
| 31 | cheques | cheque_book_id, cheque_no, amount, status, reason | T40 |
| 32 | notifications | user_id, type, channel, message, status, dedupe_key | T14 (outbox), T43 |
| 33 | complaints | customer_id, ticket_no, subject, status, assigned_to | T44 |

### 8.1 Extra tables needed for full coverage
`consents`, `nomination_declines`, `status_history`, `approval_requests`, `auth_challenges`, `sessions`, `transaction_attempts`, `account_holds`, `overdrafts`, `scheduled_transfers` (also recurring), `scheduled_transfer_runs`, `card_transactions`, `credit_card_entries`, `rd_instalments`, `loan_documents`, `job_runs`, `risk_alerts`, `service_requests`, `feedback`, `data_requests`, `breach_logs`.

Add each in the migration of the feature that uses it. The `account_types` table also supports variants such as BSBD.

### 8.2 Database rules
- InnoDB, foreign keys, `NOT NULL` by default.
- Unique: customer number, username, account number, transaction reference, `(initiated_by, idempotency_key)`, `reversal_of_id`, `(account_id, cheque_no)`.
- Index: `(account_id, created_at)` for history and every foreign key used in searches.
- Checks: transaction and entry amounts > 0; fee amounts ≥ 0. Check debit = credit in the service and in reconciliation.
- Never edit an applied Flyway migration. Add a new one.
- No `ON DELETE CASCADE` on financial or audit data.
- App user cannot `UPDATE` or `DELETE` `audit_logs` or `transaction_entries`.

---

## 9. Core SQL Starter

This is a starting point for the main tables. Run and test it on your MySQL version. Split it across migrations in task order. Add `created_at`, `updated_at`, and other columns from Section 8 as required.

```sql
CREATE TABLE roles (
  id    INT AUTO_INCREMENT PRIMARY KEY,
  code  VARCHAR(30) NOT NULL UNIQUE
) ENGINE=InnoDB;

CREATE TABLE users (
  id               BIGINT AUTO_INCREMENT PRIMARY KEY,
  username         VARCHAR(60)  NOT NULL UNIQUE,
  password_hash    VARCHAR(255) NOT NULL,
  role_id          INT NOT NULL,
  status           VARCHAR(10) NOT NULL DEFAULT 'ACTIVE',
  failed_attempts  INT NOT NULL DEFAULT 0,
  locked_until     TIMESTAMP(6) NULL,
  FOREIGN KEY (role_id) REFERENCES roles(id),
  CHECK (status IN ('ACTIVE','LOCKED','DISABLED'))
) ENGINE=InnoDB;

CREATE TABLE customers (
  id           BIGINT AUTO_INCREMENT PRIMARY KEY,
  user_id      BIGINT NULL UNIQUE,
  customer_no  VARCHAR(20) NOT NULL UNIQUE,
  full_name    VARCHAR(120) NOT NULL,
  dob          DATE NOT NULL,
  gender       VARCHAR(20) NOT NULL,
  mobile       VARCHAR(15) NOT NULL UNIQUE,
  email        VARCHAR(254) NOT NULL UNIQUE,
  status       VARCHAR(10) NOT NULL DEFAULT 'PENDING',
  kyc_status   VARCHAR(15) NOT NULL DEFAULT 'NOT_SUBMITTED',
  FOREIGN KEY (user_id) REFERENCES users(id),
  CHECK (status IN ('PENDING','ACTIVE','BLOCKED','CLOSED'))
) ENGINE=InnoDB;

CREATE TABLE account_types (
  id               INT AUTO_INCREMENT PRIMARY KEY,
  code             VARCHAR(30) NOT NULL UNIQUE,
  minimum_balance  DECIMAL(19,2) NOT NULL DEFAULT 0
) ENGINE=InnoDB;

CREATE TABLE accounts (
  id               BIGINT AUTO_INCREMENT PRIMARY KEY,
  account_no       VARCHAR(24) NOT NULL UNIQUE,
  customer_id      BIGINT NULL,
  account_type_id  INT NULL,
  account_class    VARCHAR(10) NOT NULL,
  status           VARCHAR(12) NOT NULL DEFAULT 'PENDING',
  ledger_balance   DECIMAL(19,2) NOT NULL DEFAULT 0,
  FOREIGN KEY (customer_id) REFERENCES customers(id),
  FOREIGN KEY (account_type_id) REFERENCES account_types(id),
  CHECK (account_class IN ('CUSTOMER','INTERNAL')),
  CHECK (status IN ('PENDING','ACTIVE','FROZEN','BLOCKED','INOPERATIVE','CLOSED'))
) ENGINE=InnoDB;

CREATE TABLE transactions (
  id               BIGINT AUTO_INCREMENT PRIMARY KEY,
  reference        CHAR(36) NOT NULL UNIQUE,
  type             VARCHAR(30) NOT NULL,
  status           VARCHAR(10) NOT NULL,
  amount           DECIMAL(19,2) NOT NULL,
  initiated_by     BIGINT NOT NULL,
  idempotency_key  VARCHAR(64) NOT NULL,
  request_hash     CHAR(64) NOT NULL,
  reversal_of_id   BIGINT NULL UNIQUE,
  created_at       TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  UNIQUE KEY uq_idem (initiated_by, idempotency_key),
  FOREIGN KEY (initiated_by) REFERENCES users(id),
  FOREIGN KEY (reversal_of_id) REFERENCES transactions(id),
  CHECK (amount > 0),
  CHECK (status IN ('PENDING','SUCCESS','FAILED','REVERSED'))
) ENGINE=InnoDB;

CREATE TABLE transaction_entries (
  id              BIGINT AUTO_INCREMENT PRIMARY KEY,
  transaction_id  BIGINT NOT NULL,
  account_id      BIGINT NOT NULL,
  direction       VARCHAR(6) NOT NULL,
  amount          DECIMAL(19,2) NOT NULL,
  balance_after   DECIMAL(19,2) NOT NULL,
  created_at      TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  FOREIGN KEY (transaction_id) REFERENCES transactions(id),
  FOREIGN KEY (account_id) REFERENCES accounts(id),
  INDEX ix_account_time (account_id, created_at),
  CHECK (amount > 0),
  CHECK (direction IN ('DEBIT','CREDIT'))
) ENGINE=InnoDB;
```

---

## 10. Security Requirements

Numbers marked here are project defaults. Make them configurable.

| ID | Requirement |
|---|---|
| SEC-01 | Passwords: Argon2id or BCrypt with per-user salt. Minimum 12 characters. With BCrypt, respect its 72-byte input limit |
| SEC-02 | Lock for 15 minutes after 5 failed logins; add increasing delay; audit it |
| SEC-03 | Session ends after 5 minutes of inactivity, and on logout, block, password or role change. A console app must check expiry before each action |
| SEC-04 | Role **and ownership** check inside every service method |
| SEC-05 | `PreparedStatement` for all values. Allow-list sort and column names |
| SEC-06 | Validate type, length, range, format and business state |
| SEC-07 | One-time codes: random (`SecureRandom`), hashed, 5-minute expiry, single use, limited tries, bound to amount and beneficiary |
| SEC-08 | PIN: never log, show or store plain. A hash alone is weak for short PINs, so use pepper and attempt limits. Real banks use hardware security modules |
| SEC-09 | Mask account, card, PAN, mobile and email in screens, logs and reports as appropriate |
| SEC-10 | Encrypt sensitive fields (such as test PAN) with AES-GCM; key outside DB and Git |
| SEC-11 | Audit logins, failures, approvals, money events, config changes, sensitive views. Never log secrets |
| SEC-12 | Users see safe error messages; detailed errors go to protected logs without sensitive data |
| SEC-13 | Use TLS if the database is on another machine; keep dependencies updated and scanned |
| SEC-14 | Show the one-time code only through a separate "simulator inbox" clearly marked as test mode. A same-screen code is not real two-factor security |

---

## 11. Quality Requirements (Project Targets)

| Area | Target |
|---|---|
| Reliability | No partial posting after a crash or error |
| Performance | 95% of core operations under 1 second locally with 10,000 accounts and 1,00,000 transactions |
| Lists | Paginated, 20 rows by default |
| Jobs | Interest, EMI, billing, maturity, schedules: safe to rerun; `UNIQUE(job_type, business_key)` in `job_runs` |
| Backup | Backup script and one tested restore |
| Reconciliation | Total debit = credit; cached balances match entries; sum of balances = 0 |
| Usability | Clear menus, confirm before money moves, cancel option, bad input never crashes the app |
| Maintainability | Small classes, constructor injection, README with setup steps |

---

## 12. Testing

| Level | What to test |
|---|---|
| Unit | Validation, fees, EMI, interest, status changes, permissions |
| DAO | Real MySQL: constraints, queries, rollback |
| Integration | Full flows from registration to statement |
| Concurrency | Parallel withdrawals; opposite transfers A→B and B→A; same key in parallel |
| Failure | Force an exception after the debit; confirm nothing changed |
| Security | Another user's account ID, SQL injection text, wrong role, self-approval, expired code, locked user |
| Date | Leap day, month end, financial year boundary, due date + 3 and + 4 days |

**Must-pass scenarios**
1. Balance ₹1,000; two parallel ₹800 withdrawals (no overdraft or fee) → one success, one failure, balance ₹200.
2. Same transfer key sent twice → one posting.
3. Receiver frozen with `ALL` → transfer fails, sender unchanged.
4. RTGS ₹1,99,999.99 → rejected; ₹2,00,000 → passes this check.
5. Simultaneous nominee shares 99% → rejected.
6. EMI test in 6.7 → ₹8,884.88.
7. Staff approves own request → denied.
8. Reversal run twice → one reversal.

---

## 13. Build Order (Do These One by One)

**Rule for every task:** migration → model → DAO → service rules and permission → console menu → tests → audit → commit.

**Done** means: the "Done when" check passes, all old tests pass, no secret is in code or logs.

### Stage A: Foundation
| ☐ | Task | Work | Needs | Done when |
|---|---|---|---|---|
| ☐ | **T01** | Maven project, packages, `.gitignore`, README | - | `mvn test` runs |
| ☐ | **T02** | MySQL, app DB user, Flyway | T01 | Empty database migrates |
| ☐ | **T03** | HikariCP, transaction manager, base DAO pattern | T02 | Commit and rollback tests pass |
| ☐ | **T04** | Money, exceptions, validators, Clock, logging, console input | T03 | Bad input is handled; unit tests pass |
| ☐ | **T05** | Roles, users, hashing, login, lockout, session, permissions, Super Admin setup | T04 | Admin logs in; wrong role denied |
| ☐ | **T06** | Audit logs, approval requests, maker-checker, status history | T05 | Self-approval fails; actions audited |
| ☐ | **T07** | Branches, employees, role assignment | T06 | Two staff users with different roles work |

### Stage B: Customer and account (MVP)
| ☐ | Task | Work | Needs | Done when |
|---|---|---|---|---|
| ☐ | **T08** | Registration, customer login, profile, consent | T07 | Customer is `PENDING` and can log in only to onboarding/profile |
| ☐ | **T09** | Addresses | T08 | Add and update with history |
| ☐ | **T10** | KYC documents and verification | T09 | Different staff approves; customer becomes `ACTIVE` |
| ☐ | **T11** | Account types, applications, approval, account number | T10 | Savings, current, BSBD applications work; account `PENDING` or `ACTIVE` as rules require |
| ☐ | **T12** | Nominees and decline record | T11 | Nominee tests pass |
| ☐ | **T13** | Account view, freeze, unfreeze, block | T11 | Status rules enforced |

### Stage C: Money (MVP)
| ☐ | Task | Work | Needs | Done when |
|---|---|---|---|---|
| ☐ | **T14** | Ledger, internal accounts, idempotency, locks, holds, attempts, outbox, reconciliation | T13 | Balanced posting, rollback and duplicate tests pass |
| ☐ | **T15** | Minimal fee engine | T14 | Zero and test fees post correctly |
| ☐ | **T16** | Cash deposit, activation on opening deposit | T15 | PAN threshold and receipt data tested |
| ☐ | **T17** | Cash withdrawal, balance inquiry | T16 | Must-pass 1 passes |
| ☐ | **T18** | Own and same-bank transfer with one-time code | T17 | Must-pass 2 and 3 pass |
| ☐ | **T19** | Transfer records and transaction status | T18 | Every transfer has traceable details |
| ☐ | **T20** | History, search, receipt, mini statement | T19 | Totals match ledger |
| ☐ | **T21** | Account closure + MVP hardening and demo data | T20 | **MVP release gate passes** |

### Stage D: More payments and operations
| ☐ | Task | Work | Needs | Done when |
|---|---|---|---|---|
| ☐ | **T22** | NEFT, RTGS, IMPS, UPI simulators | T21 | Limits and must-pass 4 pass |
| ☐ | **T23** | Refunds and reversals | T22 | Must-pass 8 passes; failed external case works |
| ☐ | **T24** | Scheduled and recurring transfers | T22 | Rerun makes no duplicate |
| ☐ | **T25** | Password recovery, privacy requests, inoperative accounts | T21 | Old sessions end; reactivation works |
| ☐ | **T26** | Monitoring, basic dashboard and daily reports, audit viewer, PDF/CSV | T23 | Reports reconcile |

### Stage E: Cards
| ☐ | Task | Work | Needs | Done when |
|---|---|---|---|---|
| ☐ | **T27** | Debit card application, issue, activate, PIN | T21 | No plain PIN anywhere |
| ☐ | **T28** | ATM withdrawal, balance, mini statement, daily limit | T27 | Parallel limit test passes |
| ☐ | **T29** | Block, expiry, replacement, card fees | T28 | Old card rejected |
| ☐ | **T30** | Credit card application, KFS, assessment, approval, limit, activation, block | T29 | Consent and rejection tests pass |
| ☐ | **T31** | Spending, billing cycle, statements | T30 | Bill matches entries; due-date rule passes |
| ☐ | **T32** | Bill payments: full, minimum, custom | T31 | Ledger and outstanding match |
| ☐ | **T33** | Interest, late/annual fees, limit change, replacement, closure | T32 | R14, R16, R17 tests pass |

### Stage F: Financial products
| ☐ | Task | Work | Needs | Done when |
|---|---|---|---|---|
| ☐ | **T34** | Full interest engine, savings interest, minimum balance, overdraft, account type change, full fee setup | T26 | Versioned rules; no double posting |
| ☐ | **T35** | Fixed deposits | T34 | Maturity pays once |
| ☐ | **T36** | Recurring deposits | T35 | Missed instalment tracked |
| ☐ | **T37** | Loan applications for 5 types, documents, eligibility, EMI, approval | T34 | Must-pass 6 passes |
| ☐ | **T38** | KFS, disbursal, schedule, repayment | T37 | Disburses once; outstanding correct |
| ☐ | **T39** | Missed EMI, penal charges, prepayment, closure | T38 | R20, R21 tests pass |

### Stage G: Bank services
| ☐ | Task | Work | Needs | Done when |
|---|---|---|---|---|
| ☐ | **T40** | Cheque books, delivery, cheque numbers, replacement (research 4.1 first) | T34 | Unique leaves |
| ☐ | **T41** | Cheque issue, deposit, clearance, stop, bounce | T40 | Stopped cheque cannot clear |
| ☐ | **T42** | All statements, certificates and admin reports | T33, T36, T39, T41 | Values match source records |
| ☐ | **T43** | Notification sender, alerts, reminders | T42 | Failed send retries safely |
| ☐ | **T44** | Complaints, service requests, feedback | T26 | History and role checks pass |
| ☐ | **T45** | Final security, concurrency, restore and documentation review | T24, T25, T43, T44 | **Final release gate passes** |

Security and testing happen **inside every task**. T45 is only the final review.

### 13.1 Coverage of your 67-item tracker
| Group | Items in order → task |
|---|---|
| Customer & KYC (6) | registration T08 · login T08 · profile T08 · KYC T10 · address T09 · nominee T12 |
| Accounts (8) | savings T11 · current T11 · opening T11 · approval T11 · activation T11/T16 · freeze/unfreeze T13 · closure T21 · balance T17 |
| Transactions (12) | deposit T16 · withdrawal T17 · own T18 · bank transfer T18 · NEFT T22 · RTGS T22 · IMPS T22 · UPI T22 · scheduled T24 · history T20 · receipt T20 · refund T23 |
| Cards (10) | debit application T27 · issue/activate T27 · PIN T27 · ATM T28 · block T29 · replace T29 · credit application T30 · limit T30 · bills T31 · payments T32 |
| Products (8) | FD T35 · RD T36 · personal T37 · home T37 · education T37 · vehicle T37 · EMI T37 · repayment T38 |
| Operations (7) | cheque book T40 · cheque clearance T41 · stop T41 · charges T15/T34 · interest T34 · statements T20/T42 · reports T26/T42 |
| Admin (8) | login T05 · employees T07 · roles T07 · approvals T06/T10/T11 · fees T15/T34 · audit T06/T26 · complaints T44 · dashboard T26 |
| Security & testing (8) | hashing T05 · validation T04 · PreparedStatement T03 · DB transactions T03 · authorization T05 · errors T04 · unit tests T04 onward · integration tests T03 onward |

Business loan (not in the tracker, but in your requirements) is in T37.

---

## 14. Release Gates

### MVP (after T21)
- [ ] Register → KYC → open account → deposit → transfer → withdraw → statement works
- [ ] Must-pass scenarios 1, 2, 3, 5 and 7 pass
- [ ] Reconciliation shows zero mismatch
- [ ] Rollback and cross-customer access tests pass
- [ ] No secret or sensitive value in Git or logs
- [ ] Clean-machine setup works from README
- [ ] "SIMULATION: test data only, not an insured bank" shows at start-up

### Final (after T45)
- [ ] All 67 tracker items and all requirements in Section 6 are checked
- [ ] All must-pass scenarios and tests pass
- [ ] Backup restore tested
- [ ] Rules in Section 4 re-checked; open items in 4.1 resolved or marked as unverified simulation

---

## 15. Decisions and Sources

### 15.1 Default decisions (change if needed)
| Topic | Default |
|---|---|
| Customers | Single-holder, adults only |
| Currency | INR only |
| Branches | One test branch, schema supports more |
| Documents | Metadata only; no real document files |
| MFA | Simulated inbox |
| FD/RD | Linked to a savings or current account |
| Interest, fees, limits | Invented test values in config, visibly marked |
| Account number | Generated test format, never presented as a real bank number |

### 15.2 Sources
- [S1] RBI KYC Directions: https://rbidocs.rbi.org.in/rdocs/notification/PDFs/169MD.pdf
- [S2] KYC Second Amendment 2026 (secondary): https://taxguru.in/rbi/rbi-commercial-banks-customer-amendment-directions-2026.html
- [S3] UIDAI Data Vault FAQ: https://www.uidai.gov.in/images/FAQs_Aadhaar_Data_Vault_03112025_v10.pdf
- [S4] PAN rules (secondary): https://finpulseindia.com/savings-account-deposit-withdrawal-limits/ and https://www.hdfc.bank.in/blogs/taxes/draft-income-tax-rules-2026-pan-reporting-changes (the second describes the draft)
- [S5] DPDP timeline (secondary): https://www.mirvolegal.com/insights/dpdp-rules-2025-compliance-timeline/
- [S6] RBI authentication directions: https://website.rbi.org.in/documents/d/rbi/finaldirectionsauthenticationmechanismsfordigitalpaymenttransactionsnew and https://www.tribuneindia.com/news/business/rbi-unveils-new-directions-to-strengthen-digital-payment-security/amp ; dynamic factor: https://india.entrepreneur.com/news-and-trends/rbis-new-rules-for-enhanced-digital-payment-security-move/497665
- [S7] Payment limits (secondary): https://glide.co/learn/upi-imps-neft-rtgs and https://rojgarfactory.com/study/10
- [S8] Nomination (secondary): https://www.business-standard.com/amp/finance/personal-finance/bank-nomination-rules-amended-to-align-with-will-avoid-disputes-125102700915_1.html
- [S9] Minimum balance: https://sansad.in/getFile/loksabhaquestions/annex/184/AU3869_3kgVEe.pdf and https://www.rbi.org.in/commonman/english/scripts/Notification.aspx?Id=1571 (the latter is for co-operative banks)
- [S10] Inoperative accounts (secondary): https://businessupturn.com/finance/personal-finance/what-happens-to-a-dormant-or-inoperative-bank-account-and-how-do-you-reactivate-it-rbi-rules-2026/
- [S11] RBI BSBD amendment: https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13173
- [S12] RBI Credit and Debit Card Directions: https://www.rbi.org.in/scripts/BS_ViewMasDirections.aspx?id=13155
- [S13] RBI Pre-payment Charges Directions: https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12878
- [S14] RBI penal charges text for All India Financial Institutions: https://rbi.org.in/scripts/NotificationUser.aspx?Id=12968&Mode=0
- [S15] DICGC cover (secondary): https://paisesamjho.com/dicgc-deposit-insurance-explained/
