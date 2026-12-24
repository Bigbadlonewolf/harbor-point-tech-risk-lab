# Control Test 03: System Changes

> Fictional bank. Lab simulation. The data is made up, and the problems were planted in it. One person played every role.

**Control:** System changes are approved, tested and released by a second person | **Risk:** R20 | **Tester:** Lanre Oluokun, Technology Risk Officer (lab role) | **Test date:** 2026-12-22 | **Status:** Draft, not reviewed | **Version:** 0.1

## The answer

**The control failed.** 5 of 8 changes (63%) broke at least one rule. One developer changed the wire system with no approval and released it alone. The bank also had no written change policy.

## What was tested

All 8 changes logged from December 1 to 18, 2026. The bank had no policy, so the test used four common rules:

1. A normal change is approved before it goes live.
2. An emergency change is approved within 2 business days after it goes live.
3. The person who built it does not release it.
4. It is tested first.

## What was found

| Change | System | Finding | Rule | Rating |
|---|---|---|---|---|
| C-8 | Wire system | No approval, and Dev-2 built and released it | 1 and 3 | High |
| C-2 | Wire system | Approved one day after it went live | 1 | High |
| C-3 | Online banking | Dev-1 built and released it | 3 | High |
| C-5 | Email security | Emergency approval came 6 business days later | 2 | Medium |
| C-6 | Branch PCs | Not tested | 4 | Medium |

C-1, C-4 and C-7 passed.

## Why C-8 matters most

One developer could change the system that sends the bank's money, and no one else would know. They could switch off a check or redirect a wire.

| Check on C-8 | Result |
|---|---|
| What it changed | Wording on the wire approval screen |
| Checks switched off | None |
| Wires sent by Dev-2 | None |

No harm was found. The control still failed, because the next change could be a harmful one.

## Why it happened

- There was no change policy. Dev-2 said nobody told them approval was needed.
- Developers have more access than their job needs. The release tool lets any of them put a change live alone.

## What must change

| # | Action | Owner | By |
|---|---|---|---|
| 1 | Save the C-8 code and logs, then roll it back. Someone other than Dev-2 does it, with approval | Head of IT | Same day |
| 2 | Review C-2, C-3, C-5 and C-6 one by one, and keep or roll back each. C-5 fixes a security hole, so it stays on while it is reviewed | Head of IT | 2027-01-08 |
| 3 | **Remove release rights from all developers. The release tool refuses any change with no approval or with the same builder and releaser** | Head of IT | 2027-02-26 |
| 4 | Approve the [change management policy](../02-policies/change-management-policy.md) and train all IT staff on it | Board approves. CISO trains | 2027-02-26 |

Until action 3 is done, the Head of IT compares every live change with its approval each week.

## The number to watch

Changes built and released by the same person. **Target: 0. Now: 2.**

## How we will know it is fixed

A developer tries to release their own change. The tool must refuse. Then retest every change in the first full month.

## What this test does not prove

- It covers 8 changes over 18 days.
- It trusts the change log. A change nobody logged would not be found.
- "Tested: Yes" was taken from the log. The test results were not checked.

## Evidence

- `data/system-changes-2026-12-01-to-18.csv`
