# Test Cases for Reinstate Contract Feature - Core+ App

## AC01: Button Visibility for Authorized Users

### TC_AC01_001 - Positive: Contract Specialist can see Reinstate button
**Preconditions:**
- User role: Contract Specialist
- User is logged into Core+ app
- Contract with status = 'Cancelled' exists

**Steps:**
1. Navigate to Core+ app
2. Go to Contracts section
3. Open a contract with status 'Cancelled'

**Expected Result:**
- 'Reinstate Contract' button is visible in the top-right corner of the contract record page

**Test Data:** User: Contract Specialist | Contract Status: Cancelled | Button Location: Top-right

**Priority:** High | **Type:** Positive

---

### TC_AC01_002 - Positive: Contract Supervisor can see Reinstate button
**Preconditions:**
- User role: Contract Supervisor
- User is logged into Core+ app
- Contract with status = 'Cancelled' exists

**Steps:**
1. Navigate to Core+ app
2. Go to Contracts section
3. Open a contract with status 'Cancelled'

**Expected Result:**
- 'Reinstate Contract' button is visible in the top-right corner

**Test Data:** User: Contract Supervisor | Contract Status: Cancelled

**Priority:** High | **Type:** Positive

---

### TC_AC01_003 - Edge Case: Button visible on recently cancelled contract
**Preconditions:**
- User role: Contract Specialist
- Contract was cancelled within last 1 minute

**Steps:**
1. Navigate to recently cancelled contract

**Expected Result:**
- Button is immediately visible without delay

**Test Data:** Cancellation Time: < 1 minute ago

**Priority:** Medium | **Type:** Edge Case

---

### TC_AC01_004 - Edge Case: Button visible on old cancelled contract
**Preconditions:**
- User role: Contract Specialist
- Contract was cancelled > 1 year ago

**Steps:**
1. Navigate to archived cancelled contract

**Expected Result:**
- Button remains visible regardless of cancellation age

**Test Data:** Cancellation Time: > 365 days ago

**Priority:** Low | **Type:** Edge Case

---

### TC_AC01_005 - Edge Case: Multiple cancelled contracts
**Preconditions:**
- User role: Contract Specialist
- Multiple contracts exist with Cancelled status

**Steps:**
1. Navigate through multiple cancelled contracts

**Expected Result:**
- Button is visible on each cancelled contract

**Test Data:** Contract Count: 5+

**Priority:** Medium | **Type:** Edge Case

---

## AC02: Button Not Visible for Unauthorized Users

### TC_AC02_001 - Negative: End User cannot see Reinstate button
**Preconditions:**
- User role: End User (non-specialist)
- User is logged into Core+ app
- Contract with status = 'Cancelled'

**Steps:**
1. Navigate to Core+ app
2. Go to Contracts section
3. Open a cancelled contract

**Expected Result:**
- 'Reinstate Contract' button is NOT visible

**Test Data:** User: End User | Contract Status: Cancelled

**Priority:** High | **Type:** Negative

---

### TC_AC02_002 - Negative: Administrator cannot see Reinstate button
**Preconditions:**
- User role: Administrator (without Specialist/Supervisor role)
- Contract status = 'Cancelled'

**Steps:**
1. Open a cancelled contract

**Expected Result:**
- 'Reinstate Contract' button is NOT visible

**Test Data:** User: Administrator

**Priority:** High | **Type:** Negative

---

### TC_AC02_003 - Negative: Guest user cannot see button
**Preconditions:**
- User role: Guest/Read-only
- Contract status = 'Cancelled'

**Steps:**
1. Navigate to cancelled contract as guest

**Expected Result:**
- Button is NOT visible
- Contract is readable but no action buttons appear

**Test Data:** User: Guest User

**Priority:** High | **Type:** Negative

---

### TC_AC02_004 - Negative: Unauthorized user via direct URL
**Preconditions:**
- User role: End User
- Direct URL access to contract record attempted

**Steps:**
1. Attempt to access contract via direct URL
2. Check for button visibility

**Expected Result:**
- Button is NOT visible regardless of access method

**Test Data:** User: End User | Access Method: Direct URL

**Priority:** Medium | **Type:** Negative

---

### TC_AC02_005 - Edge Case: Contract Specialist with limited permissions
**Preconditions:**
- User role: Contract Specialist
- Permission level: View-only (no reinstate permission)
- Contract status = 'Cancelled'

**Steps:**
1. Navigate to cancelled contract

**Expected Result:**
- Button is NOT visible due to permission restriction

**Test Data:** User: Specialist (Limited Permissions)

**Priority:** Medium | **Type:** Edge Case

---

## AC03: Reinstate Contract Screen - Payment Type = Check

### TC_AC03_001 - Positive: New sub-tab opens with Check payment
**Preconditions:**
- User role: Contract Specialist
- Contract status = 'Cancelled'
- Latest Cancellation Quote Payment Type = 'Check'
- User on contract record page

**Steps:**
1. Click 'Reinstate Contract' button in top-right corner
2. Wait for page load

**Expected Result:**
- New sub-tab opens under Contract record
- Sub-tab is labeled 'Reinstate Contract'
- Reinstate Contract flow/form is displayed

**Test Data:** Payment Type: Check | Role: Specialist

**Priority:** High | **Type:** Positive

---

### TC_AC03_002 - Positive: Supervisor can open Check payment flow
**Preconditions:**
- User role: Contract Supervisor
- Latest Cancellation Quote Payment Type = 'Check'

**Steps:**
1. Click 'Reinstate Contract' button

**Expected Result:**
- New sub-tab opens with Reinstate Contract form for Check payment

**Test Data:** Payment Type: Check | Role: Supervisor

**Priority:** High | **Type:** Positive

---

### TC_AC03_003 - Edge Case: Multiple quotes - latest is Check
**Preconditions:**
- Contract has multiple cancellation quotes
- Latest submitted: Check | Previous: Dealer Credit
- System must use latest quote

**Steps:**
1. Click 'Reinstate Contract' button

**Expected Result:**
- Sub-tab opens with Check payment flow (latest quote)
- Previous quote data not used

**Test Data:** Quotes: [Dealer Credit (old), Check (latest)]

**Priority:** Medium | **Type:** Edge Case

---

### TC_AC03_004 - Edge Case: Sub-tab already open
**Preconditions:**
- Reinstate Contract sub-tab already exists
- User clicks button again
- Payment Type = Check

**Steps:**
1. Click 'Reinstate Contract' button (second click)

**Expected Result:**
- Either refreshes existing tab OR opens new tab with unique identifier
- No duplicate tabs created
- No errors

**Test Data:** Duplicate Tab Scenario

**Priority:** Medium | **Type:** Edge Case

---

### TC_AC03_005 - Negative: Pop-up blocker prevents tab opening
**Preconditions:**
- Browser pop-up blocker enabled
- Payment Type = Check

**Steps:**
1. Click 'Reinstate Contract' button

**Expected Result:**
- System handles gracefully
- Error message displayed: "Pop-up blocked. Please disable pop-up blocker."
- OR tab opens successfully (browser-dependent)

**Test Data:** Pop-up Blocker: Enabled

**Priority:** Medium | **Type:** Negative

---

### TC_AC03_006 - Edge Case: Check payment with special characters
**Preconditions:**
- Contract data contains: é, ñ, $, &, <, >
- Payment Type = Check

**Steps:**
1. Click 'Reinstate Contract' button
2. Check data rendering

**Expected Result:**
- Sub-tab opens successfully
- All special characters display correctly
- No rendering errors

**Test Data:** Special Characters: é, ñ, $, &, <, >

**Priority:** Low | **Type:** Edge Case

---

## AC03: Reinstate Contract Screen - Payment Type = Dealer Credit

### TC_AC04_001 - Positive: Reinstatement processes with Dealer Credit
**Preconditions:**
- User role: Contract Specialist
- Contract status = 'Cancelled'
- Latest Cancellation Quote Payment Type = 'Dealer Credit'

**Steps:**
1. Click 'Reinstate Contract' button

**Expected Result:**
- Reinstatement is processed immediately
- Confirmation message displayed: "Contract reinstatement is processed successfully."
- Page remains on contract record
- Contract status changes to 'Active'

**Test Data:** Payment Type: Dealer Credit | Role: Specialist

**Priority:** High | **Type:** Positive

---

### TC_AC04_002 - Positive: Supervisor can reinstate with Dealer Credit
**Preconditions:**
- User role: Contract Supervisor
- Latest Cancellation Quote Payment Type = 'Dealer Credit'

**Steps:**
1. Click 'Reinstate Contract' button

**Expected Result:**
- Reinstatement processed successfully
- Success message: "Contract reinstatement is processed successfully."
- Contract status updated to 'Active'

**Test Data:** Payment Type: Dealer Credit | Role: Supervisor

**Priority:** High | **Type:** Positive

---

### TC_AC04_003 - Positive: Confirmation message persists appropriately
**Preconditions:**
- Dealer Credit reinstatement just completed

**Steps:**
1. Observe confirmation message on screen
2. Wait 5-10 seconds

**Expected Result:**
- Message displays: "Contract reinstatement is processed successfully."
- Message remains visible for 5-10 seconds
- Message styling matches app standards

**Test Data:** Message Text: Exact match required

**Priority:** High | **Type:** Positive

---

### TC_AC04_004 - Edge Case: Large Dealer Credit amount
**Preconditions:**
- Dealer Credit amount = $999,999.99
- Payment Type = Dealer Credit

**Steps:**
1. Click 'Reinstate Contract' button

**Expected Result:**
- Reinstatement processes successfully
- Large amount handled without errors
- Confirmation message displays

**Test Data:** Amount: $999,999.99

**Priority:** Medium | **Type:** Edge Case

---

### TC_AC04_005 - Edge Case: Reinstatement with pending approvals
**Preconditions:**
- Contract has pending approvals
- Payment Type = Dealer Credit

**Steps:**
1. Click 'Reinstate Contract' button

**Expected Result:**
- Either:
  a) Reinstatement proceeds with success message, OR
  b) Error: "Cannot reinstate with pending approvals"
- Behavior is consistent and documented

**Test Data:** Pending Approvals: 1+

**Priority:** Medium | **Type:** Edge Case

---

### TC_AC04_006 - Negative: Insufficient Dealer Credit balance
**Preconditions:**
- Dealer Credit amount < Required reinstatement amount
- Payment Type = Dealer Credit

**Steps:**
1. Click 'Reinstate Contract' button

**Expected Result:**
- Reinstatement fails
- Error message: "Insufficient dealer credit balance"
- Contract remains in 'Cancelled' status

**Test Data:** Available: $1,000 | Required: $5,000

**Priority:** High | **Type:** Negative

---

### TC_AC04_007 - Negative: Network error during processing
**Preconditions:**
- Payment Type = Dealer Credit
- Network interruption mid-process

**Steps:**
1. Click 'Reinstate Contract' button
2. Network disconnects mid-process

**Expected Result:**
- Request fails gracefully
- Error message displayed
- Contract remains 'Cancelled' (rollback)
- User can retry

**Test Data:** Network Interruption: Simulated

**Priority:** High | **Type:** Negative

---

### TC_AC04_008 - Edge Case: Rapid button clicks (double-click)
**Preconditions:**
- Payment Type = Dealer Credit
- User fast-clicks button

**Steps:**
1. Double-click 'Reinstate Contract' button rapidly

**Expected Result:**
- System prevents duplicate processing
- Only one reinstatement processes
- Single confirmation message
- No data corruption

**Test Data:** Click Interval: < 2 seconds

**Priority:** Medium | **Type:** Edge Case

---

### TC_AC04_009 - Edge Case: Expired cancellation quote
**Preconditions:**
- Latest Cancellation Quote = Dealer Credit
- Quote created > 90 days ago
- Payment Type = Dealer Credit

**Steps:**
1. Click 'Reinstate Contract' button

**Expected Result:**
- Either:
  a) Reinstatement proceeds with warning, OR
  b) Error: "Cancellation quote expired"
- Behavior is documented

**Test Data:** Quote Age: 90+ days

**Priority:** Low | **Type:** Edge Case

---

## Cross-Cutting Test Cases

### TC_CROSS_001 - Negative: Button visibility after role change
**Preconditions:**
- User initially: End User
- Contract status = Cancelled

**Steps:**
1. View contract (no button)
2. Admin changes user role to Specialist
3. User refreshes page

**Expected Result:**
- Button becomes visible after role change and refresh

**Test Data:** Role: End User → Specialist

**Priority:** Medium | **Type:** Negative

---

### TC_CROSS_002 - Negative: Button visibility after status change (Active → Cancelled)
**Preconditions:**
- Contract status = Active
- Button not visible

**Steps:**
1. View contract
2. Contract cancelled by system/user
3. Refresh page

**Expected Result:**
- Button becomes visible after status change

**Test Data:** Status: Active → Cancelled

**Priority:** Medium | **Type:** Negative

---

### TC_CROSS_003 - Negative: Button hidden after reinstatement
**Preconditions:**
- Contract status = Cancelled
- Button visible
- Contract just reinstated

**Steps:**
1. Reinstate contract
2. Refresh page

**Expected Result:**
- Button is no longer visible
- Contract status shows as Active

**Test Data:** Status: Cancelled → Active

**Priority:** Medium | **Type:** Negative

---

### TC_CROSS_004 - Edge Case: Session timeout during processing
**Preconditions:**
- Session times out mid-reinstatement

**Steps:**
1. Click 'Reinstate Contract'
2. Session expires before completion

**Expected Result:**
- User redirected to login
- No partial processing
- Contract remains Cancelled
- Can log in and retry

**Test Data:** Session Timeout: 30 minutes

**Priority:** High | **Type:** Edge Case

---

### TC_CROSS_005 - Edge Case: Concurrent reinstatement attempts
**Preconditions:**
- Two users with Specialist role
- Same cancelled contract
- Simultaneous reinstatement attempts

**Steps:**
1. User A clicks Reinstate
2. User B clicks Reinstate (simultaneously)

**Expected Result:**
- Only one processes successfully
- Other receives error or is blocked
- No data corruption

**Test Data:** Concurrent Users: 2

**Priority:** High | **Type:** Edge Case

---

### TC_CROSS_006 - Negative: API failure
**Preconditions:**
- Backend API is down
- User attempts reinstatement

**Steps:**
1. Click 'Reinstate Contract' button

**Expected Result:**
- Error message displayed
- User informed to retry later
- Contract not modified

**Test Data:** API Status: Down

**Priority:** High | **Type:** Negative

---

### TC_CROSS_007 - Edge Case: Screen reader accessibility
**Preconditions:**
- User using screen reader
- Contract status = Cancelled
- User role = Specialist

**Steps:**
1. Navigate using screen reader
2. Find and interact with button

**Expected Result:**
- Button properly labeled
- Keyboard accessible (Tab key works)
- ARIA attributes correct

**Test Data:** Screen Reader: NVDA/JAWS

**Priority:** Medium | **Type:** Edge Case

---

### TC_CROSS_008 - Edge Case: Mobile device testing
**Preconditions:**
- Accessing Core+ app on mobile
- Contract status = Cancelled
- User role = Specialist

**Steps:**
1. Navigate to contract
2. Tap 'Reinstate Contract' button

**Expected Result:**
- Button visible and properly sized
- Tappable without difficulty
- Flow works on mobile
- Responsive design maintained

**Test Data:** Device: iOS/Android

**Priority:** Medium | **Type:** Edge Case

---

## Summary Table

| AC | Test Case | Scenario | Priority | Status |
|----|-----------|----------|----------|--------|
| AC01 | TC_AC01_001 | Specialist sees button | High | Not Executed |
| AC01 | TC_AC01_002 | Supervisor sees button | High | Not Executed |
| AC01 | TC_AC01_003 | Recent cancellation | Medium | Not Executed |
| AC01 | TC_AC01_004 | Old cancellation | Low | Not Executed |
| AC01 | TC_AC01_005 | Multiple contracts | Medium | Not Executed |
| AC02 | TC_AC02_001 | End User no button | High | Not Executed |
| AC02 | TC_AC02_002 | Admin no button | High | Not Executed |
| AC02 | TC_AC02_003 | Guest no button | High | Not Executed |
| AC02 | TC_AC02_004 | URL access denied | Medium | Not Executed |
| AC02 | TC_AC02_005 | Limited permissions | Medium | Not Executed |
| AC03 | TC_AC03_001 | Check payment tab | High | Not Executed |
| AC03 | TC_AC03_002 | Supervisor Check | High | Not Executed |
| AC03 | TC_AC03_003 | Multiple quotes | Medium | Not Executed |
| AC03 | TC_AC03_004 | Duplicate tab | Medium | Not Executed |
| AC03 | TC_AC03_005 | Pop-up blocker | Medium | Not Executed |
| AC03 | TC_AC03_006 | Special characters | Low | Not Executed |
| AC03 | TC_AC04_001 | Dealer Credit success | High | Not Executed |
| AC03 | TC_AC04_002 | Supervisor DC | High | Not Executed |
| AC03 | TC_AC04_003 | Confirmation message | High | Not Executed |
| AC03 | TC_AC04_004 | Large amount | Medium | Not Executed |
| AC03 | TC_AC04_005 | Pending approvals | Medium | Not Executed |
| AC03 | TC_AC04_006 | Insufficient credit | High | Not Executed |
| AC03 | TC_AC04_007 | Network error | High | Not Executed |
| AC03 | TC_AC04_008 | Double click | Medium | Not Executed |
| AC03 | TC_AC04_009 | Expired quote | Low | Not Executed |
| Cross | TC_CROSS_001 | Role change | Medium | Not Executed |
| Cross | TC_CROSS_002 | Status change | Medium | Not Executed |
| Cross | TC_CROSS_003 | Post-reinstate | Medium | Not Executed |
| Cross | TC_CROSS_004 | Session timeout | High | Not Executed |
| Cross | TC_CROSS_005 | Concurrent users | High | Not Executed |
| Cross | TC_CROSS_006 | API failure | High | Not Executed |
| Cross | TC_CROSS_007 | Accessibility | Medium | Not Executed |
| Cross | TC_CROSS_008 | Mobile | Medium | Not Executed |

---

**Total Test Cases: 33**
- High Priority: 15
- Medium Priority: 14
- Low Priority: 4