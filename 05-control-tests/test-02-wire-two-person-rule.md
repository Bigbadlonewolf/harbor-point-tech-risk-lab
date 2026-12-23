# Control Test 02: Two People for Every Wire

> Fictional bank. Lab simulation. The data is made up, and the problems were planted in it. One person played every role.

**Controls:** AC-01 (two people), AC-14 (customer confirmation) | **Risks:** R01, R15 | **Tester:** Lanre Oluokun, Technology Risk Officer (lab role) | **Test date:** 2026-12-22 | **Status:** Draft, not reviewed | **Version:** 0.1

## The answer

**Both controls failed.** One supervisor could create and approve a wire alone, and did so 3 times. The board has zero tolerance for this. No loss was found.

## What was tested

- **Rights:** all 4 wire users.
- **Wires:** all 8 staff wires sent December 14 to 18, 2026.
- **Look-back:** every wire W-04 created or approved since November 16, checked for self-approval.

## What was found

| # | Finding | Rule | Rating |
|---|---|---|---|
| 1 | W-04, a wire supervisor, can both create and approve wires | AC-01, role matrix | Zero tolerance |
| 2 | Wire 3 ($4,900) was created and approved by W-04. The look-back found 2 more | AC-01 | Zero tolerance |
| 3 | Wire 5 ($15,000) was created by W-04. A supervisor's job is only to approve | UA-03 | High |
| 4 | Wire 4 ($8,500) was confirmed by email only | AC-14 | High |
| 5 | Wire 8 ($9,750) was confirmed on a phone number taken from the wire request | AC-14 | High |

2 of the 5 wires over $5,000 were not properly confirmed. Wire 6 was exactly $5,000. The rule starts above $5,000, so it passed.

**Watch the amounts.** All 3 self-approved wires were just under $5,000, where no customer call is needed. That alone does not prove fraud, but the amounts need a closer look.

## Why it matters when no money was lost

The customers for all 3 self-approved wires say they asked for them. But one person could have sent money out alone, and the system would have allowed it. The test asks whether the control works, not whether money was stolen.

## Why it happened

- W-04 got the create right on November 16, to cover for wire clerk E-105, who left on November 13 (see Test 01).
- The right had no end date, so nobody removed it.
- The wire system lets the same person create and approve.
- The wire system releases a wire without checking how the customer was confirmed.

## What must change

| # | Action | Owner | By |
|---|---|---|---|
| 1 | Remove W-04's create right and tell the CISO | Head of IT | Same day |
| 2 | Call the customers for wires 4 and 8, on the number on file. W-04 does not make the calls | Head of Operations | Same day |
| 3 | **System block: the person who created a wire can never approve it, whatever rights they hold** | Head of Operations | 2027-01-29 |
| 4 | System hold: a wire over $5,000 is not released until an accepted confirmation is recorded | Head of Operations | 2027-01-29 |
| 5 | Every temporary right gets an end date and removes itself | Head of IT | 2027-01-29 |

Until the block is live, a second supervisor checks every wire approval at the end of each day.

## The number to watch

Wires created and approved by the same person. **Target: 0. Now: 3.**

## How we will know it is fixed

Try to approve a wire with the same ID that created it. The system must refuse. Then retest one full week of wires.

## What this test does not prove

- The week tested covers only 8 wires.
- Wires customers start in the app were not tested.
- The look-back covers W-04 only.

## Evidence

- `data/wire-rights-2026-12-21.csv`
- `data/staff-wires-2026-12-14-to-18.csv`
- `data/w-04-self-approved-since-2026-11-16.csv`
