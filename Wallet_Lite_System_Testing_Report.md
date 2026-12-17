Here is the complete Markdown file content. Save it as `System_Testing_Report.md`:

```markdown
# System Testing Report — Wallet-Lite V1

**United International University**  
**Course:** Software Testing and Quality Assurance (CSE 4495)  
**Assignment:** Assignment 01  
**Project:** Wallet-Lite Testing  
**Name:** Md Shariful Islam Shahed  
**Student ID:** 0112230392  
**Team:** 9  
**Testing Tool:** Postman

---

## 1. Test Plans

### 1.1 Authentication and Registration

| Endpoint | Test Scenario | Expected Result | Expected Status |
|---|---|---|---|
| POST /auth/register | Register with valid information | Account created successfully | 201 |
| POST /auth/register | Missing required fields | Validation error | 400 |
| POST /auth/register | Invalid role, including admin | Invalid role rejected | 400 |
| POST /auth/register | Duplicate email | Duplicate email rejected | 409 |
| POST /auth/register | Duplicate phone | Duplicate phone rejected | 409 |
| POST /auth/register | Invalid phone length | Invalid phone rejected | 400 |
| POST /auth/register | Invalid phone prefix | Invalid phone rejected | 400 |
| POST /auth/register | Password shorter than 6 characters | Password validation error | 400 |
| POST /auth/register | Invalid email format | Email validation error | 400 |
| POST /auth/login | Login with valid credentials | JWT returned | 200 |
| POST /auth/login | Missing login fields | Validation error | 400 |
| POST /auth/login | Incorrect credentials | Authentication rejected | 401 |

### 1.2 Profile and PIN Management

| Endpoint | Test Scenario | Expected Result | Expected Status |
|---|---|---|---|
| GET /me | Access profile using valid JWT | User profile returned | 200 |
| GET /me | Access profile without valid JWT | Authentication rejected | 401 |
| PIN management | Customer changes PIN with valid information | PIN updated successfully | Success |
| PIN management | Admin attempts customer PIN/wallet operation | Operation forbidden | 403 |

### 1.3 Send Money and Fee Rules

| Endpoint | Test Scenario | Expected Result | Expected Status |
|---|---|---|---|
| POST /transactions/send | Successful money transfer | Transaction completed | 201 |
| POST /transactions/send | Send 1,000 poisha | Minimum fee of 500 poisha applied | 201 |
| POST /transactions/send | Send 1,001 poisha | Minimum fee of 500 poisha applied | 201 |
| POST /transactions/send | Send 10,000 poisha | Fee of 500 poisha applied | 201 |
| POST /transactions/send | Send 100,000 poisha | 1% fee of 1,000 poisha applied | 201 |
| POST /transactions/send | Recipient does not exist | Transaction rejected | Error |
| POST /transactions/send | Send money to own account | Transaction rejected | Error |
| POST /transactions/send | Insufficient wallet balance | Transaction rejected | Error |
| POST /transactions/send | Incorrect PIN | Transaction rejected | Error |
| POST /transactions/send | Missing transaction amount | Validation error | 400 |
| POST /transactions/send | Verify ledger balance after transaction | Ledger balances match wallet balances | Correct ledger values |

### 1.4 PIN Lockout Logic

| Endpoint | Test Scenario | Expected Result | Expected Status |
|---|---|---|---|
| PIN verification | Enter incorrect PIN repeatedly | PIN becomes temporarily locked after three consecutive failures | Error |
| PIN management | Attempt PIN operation during lockout | Locked operation rejected | Error |
| PIN management | Check behavior after lockout period | PIN operation becomes available after expiry | Success |

### 1.5 Customer BASIC Limits and Idempotency

| Endpoint | Test Scenario | Expected Result | Expected Status |
|---|---|---|---|
| GET /wallet | Retrieve BASIC wallet information | Wallet balance and limits returned | 200 |
| POST /transactions/send | Missing idempotency key | Request rejected | 400 |
| POST /transactions/send | Idempotency key shorter than 8 characters | Request rejected | 400 |
| POST /transactions/send | Idempotency key longer than 64 characters | Request rejected | 400 |
| POST /transactions/send | Same key and same request submitted twice | Original transaction replayed without duplicate deduction | — |
| POST /transactions/send | Same key reused with different request | Conflict returned | 409 |

### 1.6 Admin User Suspension and Activation

| Endpoint | Test Scenario | Expected Result | Expected Status |
|---|---|---|---|
| POST /admin/users/:id/status | Admin suspends customer | Customer status becomes suspended | Success |
| POST /auth/login | Suspended customer attempts login | Login may still succeed according to API reference | 200 |
| POST /transactions/send | Suspended customer attempts money transfer | Transaction rejected | Error |
| POST /admin/users/:id/status | Admin activates suspended customer | Customer status becomes active | Success |
| POST /transactions/send | Normal customer attempts admin status endpoint | Access forbidden | 403 |

---

## 2. Test Cases

A total of 40 test scenarios were reconstructed from the testing history. Both successful and unsuccessful tests are included.

**Verdict definitions:**

- **PASS:** Actual behavior matched expected behavior.
- **FAIL:** Actual behavior differed from expected behavior.

| ID | Short Title | Expected Status / Result | Actual Status / Result | Verdict |
|---|---|---|---|---|
| Not saved | Registration – Missing fields | 400 | Missing-field validation rejected request | PASS |
| Not saved | Registration – Invalid role | 400 | Invalid role rejected | PASS |
| Not saved | Registration – Duplicate email | 409 | Duplicate email rejected | PASS |
| Not saved | Registration – Duplicate phone | 409 | Duplicate phone rejected | PASS |
| f9b21e | Registration – 10-digit phone | 400 | 201; account registered | FAIL |
| 5b7cc1 | Registration – Invalid phone prefix | 400 | 201; account registered | FAIL |
| 926a75 | Registration – 13-digit phone | 400 | 201; account registered | FAIL |
| 01f0b9 | Registration – Short password | 400 | 201; account registered | FAIL |
| 38b49c | Registration – Email missing @ | 400 | 201; account registered | FAIL |
| 31cafd | Registration – Malformed email (missing .com/.org) | 400 | 201; account registered | FAIL |
| Not saved | Login – Missing fields | 400 | Missing-field validation rejected request | PASS |
| Not saved | Login – Incorrect credentials | 401 | Incorrect credentials rejected | PASS |
| Not saved | Profile – Valid JWT | 200 | Profile access tested | PASS |
| Not saved | Profile – Invalid/missing JWT | 401 | Unauthorized access rejected | PASS |
| Not saved | PIN – Change PIN | Success | PIN change performed | PASS |
| Not saved | Admin – Wallet/PIN restriction | 403 | Admin has no customer wallet/PIN | PASS |
| Not saved | Cash-in – 60,000 poisha | Success; commission 300 | Cash-in succeeded; commission 300 | PASS |
| ec49a0 | Send – 10,000 poisha and ledger verification | 201; correct ledger balances | Transaction succeeded, but ledger balances differed from wallet balances | FAIL |
| Not saved | Send – 1,000 poisha | 201; fee 500 | Successful transfer; fee 500 | PASS |
| Not saved | Send – 1,001 poisha | 201; fee 500 | Successful transfer; fee 500 | PASS |
| Not saved | Send – 100,000 poisha | 201; fee 1,000 | Successful transfer; fee 1,000 | PASS |
| Not saved | Send – Nonexistent recipient | Rejected | Rejected | PASS |
| Not saved | Send – Self-transfer | Rejected | Rejected | PASS |
| Not saved | Send – Insufficient balance | Rejected | Rejected | PASS |
| Not saved | Send – Incorrect PIN | Rejected | Rejected | PASS |
| Not saved | Send – Missing amount | 400 | Validation tested | PASS |
| Not saved | PIN – Repeated wrong attempts | Lockout after three failures | Lockout message observed | PASS |
| Not saved | PIN – Lockout recovery | Remains locked until expiry | Later PIN change accepted | PASS |
| c1c1f5 | Wallet – BASIC limits | 200; expected limits returned | Wallet and BASIC limits returned | PASS |
| Not saved | Idempotency – Missing key | 400 | Rejected | PASS |
| Not saved | Idempotency – Short key | 400 | Short-key validation passed | PASS |
| Not saved | Idempotency – Long key | 400 | Long-key validation passed | PASS |
| 7857bc / c4f5e8 | Idempotency – Same key, same request | Replay original transaction; no second deduction | Two different completed transactions created | FAIL |
| Not saved | Idempotency – Same key, different request | 409 | Second request accepted and created another transaction | FAIL |
| Not saved | Admin – Suspend customer | Successful suspension | Customer suspended successfully | PASS |
| Not saved | Suspended user – Login | Login may still succeed | Suspended user logged in | PASS |
| Not saved | Suspended user – Send money | Transaction rejected | Send attempt blocked | PASS |
| Not saved | Admin – Activate customer | Successful activation | Customer activated successfully | PASS |
| Not saved | Customer – Admin status endpoint | 403 | Normal customer successfully suspended and activated another user | FAIL |

---

## 3. Defect Reports

The following defects were observed during testing. Passed tests are not included in this section.

| Defect ID | Short Title | Severity |
|---|---|---|
| f9b21e | Registration accepts invalid 10-digit phone number | Major |
| 5b7cc1 | Registration accepts invalid phone prefix | Major |
| 926a75 | Registration accepts 13-digit phone number | Major |
| 01f0b9 | Registration accepts short password | Major |
| 38b49c | Registration accepts email without @ | Major |
| 31cafd | Registration accepts malformed email (without any .com/.org etc) | Major |
| ec49a0 | Ledger balanceAfter does not match wallet balance | Major |
| 7857bc | Duplicate Transaction Despite Same Idempotency Key | Critical |
| 0d14e0 | Different Request Accepted with Reused Idempotency Key | Critical |
| c59281 | Normal customer suspended another customer | Critical |
| 98bb36 | Normal customer activated another customer | Critical |

### 3.1 Defect Details

#### Defect 1: Registration accepts invalid 10-digit phone number

**Severity:** Major  
**Lab ID:** f9b21e

**Steps to Reproduce**
1. Send a POST /auth/register request with a 10-digit phone number.
2. Submit the registration request.

**Expected:** The API should reject the invalid phone number and return 400 Bad Request.  
**Actual:** The API returned 201 Created and successfully registered the account.

#### Defect 2: Registration accepts an invalid phone prefix [Starting without 01(3-9)]

**Severity:** Major  
**Lab ID:** 5b7cc1

**Steps to Reproduce**
1. Send a POST /auth/register request with a phone number starting with an invalid prefix [Starting without 01(3-9)].
2. Submit the registration request.

**Expected:** The API should reject the invalid phone prefix and return 400 Bad Request.  
**Actual:** The API returned 201 Created and successfully registered the account.

#### Defect 3: Registration accepts a 13-digit phone number

**Severity:** Major  
**Lab ID:** 926a75

**Steps to Reproduce**
1. Send a POST /auth/register request with a 13-digit phone number.
2. Submit the registration request.

**Expected:** The API should reject the invalid phone number length and return 400 Bad Request.  
**Actual:** The API returned 201 Created and successfully registered the account.

#### Defect 4: Registration accepts a password shorter than six characters

**Severity:** Major  
**Lab ID:** 01f0b9

**Steps to Reproduce**
1. Send a POST /auth/register request with a password shorter than six characters.
2. Submit the registration request.

**Expected:** The API should reject the short password and return 400 Bad Request.  
**Actual:** The API returned 201 Created and successfully registered the account.

#### Defect 5: Registration accepts an email address without @

**Severity:** Major  
**Lab ID:** 38b49c

**Steps to Reproduce**
1. Send a POST /auth/register request with an email address that does not contain @.
2. Submit the registration request.

**Expected:** The API should reject the invalid email address and return 400 Bad Request.  
**Actual:** The API returned 201 Created and successfully registered the account.

#### Defect 6: Registration accepts a malformed email address (without any .com/.org)

**Severity:** Major  
**Lab ID:** 31cafd

**Steps to Reproduce**
1. Send a POST /auth/register request with a malformed email address.
2. Submit the registration request.

**Expected:** The API should reject the malformed email address and return 400 Bad Request.  
**Actual:** The API returned 201 Created and successfully registered the account.

#### Defect 7: Ledger balance does not match wallet balance

**Severity:** Major  
**Lab ID:** ec49a0

**Steps to Reproduce**
1. Perform a send-money transaction of 10,000 poisha.
2. Inspect the returned ledger entries.
3. Retrieve the sender's and receiver's wallet balances using GET /wallet.
4. Compare the ledger balanceAfter values with the actual wallet balances.

**Expected:** The ledger balanceAfter values should match the corresponding wallet balances after the transaction.  
**Actual:** The sender's ledger showed a balanceAfter value of 50,000, while the actual wallet balance was 49,500. The receiver's ledger showed 0, while the actual wallet balance was 10,000.

#### Defect 8: Duplicate transaction created with the same idempotency key

**Severity:** Critical  
**Lab ID:** 7857bc

**Steps to Reproduce**
1. Send a POST /transactions/send request with idempotency key `send-sm009-idem-001`.
2. Submit the exact same request again using the same idempotency key.
3. Compare the transaction IDs and wallet balances.

**Expected:** The second request should replay the original transaction, return the same transaction ID, and include `Idempotent-Replayed: true`. No additional money should be deducted.  
**Actual:** The API created two different completed transactions and deducted money again.

#### Defect 9: Different request accepted with a reused idempotency key

**Severity:** Critical  
**Lab ID:** 0d14e0

**Steps to Reproduce**
1. Send a POST /transactions/send request with idempotency key `test-different-001`.
2. Submit another send-money request using the same key but a different request body and amount (1,001 poisha).
3. Observe the second API response.

**Expected:** The API should reject the second request and return 409 Conflict because the same idempotency key was reused with different request data.  
**Actual:** The API accepted the second request and created another transaction instead of returning 409 Conflict.

#### Defect 10: Normal customer can suspend another customer

**Severity:** Critical  
**Lab ID:** c59281

**Steps to Reproduce**
1. Log in using a normal customer account and obtain its JWT.
2. Use the customer JWT to call POST /admin/users/:id/status.
3. Provide another customer's ID and set the status to suspended.
4. Observe the API response and the affected customer's status.

**Expected:** The API should reject the request and return 403 Forbidden because a normal customer does not have administrator privileges.  
**Actual:** The API successfully suspended another customer's account using the normal customer's JWT.

#### Defect 11: Normal customer can activate another customer

**Severity:** Critical  
**Lab ID:** 98bb36

**Steps to Reproduce**
1. Log in using a normal customer account and obtain its JWT.
2. Use the customer JWT to call POST /admin/users/:id/status.
3. Provide another customer's ID and set the status to active.
4. Observe the API response and the affected customer's status.

**Expected:** The API should reject the request and return 403 Forbidden because a normal customer does not have administrator privileges.  
**Actual:** The API successfully activated another customer's account using the normal customer's JWT.

---

## 4. Individual Reflections

- Authentication & Registration
- Profile & PIN Management
- Send Money with Fee Rules
- PIN Lockout Logic
- Customer BASIC Limits & Idempotency
- Admin User Suspension & Activation

---

*End of Report*
```