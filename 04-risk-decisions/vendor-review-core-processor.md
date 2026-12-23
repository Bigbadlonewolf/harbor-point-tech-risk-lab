# Vendor Review: Core Processor

> Fictional bank and vendor. Lab simulation. The audit report and its findings are invented.

**Tier:** Critical | **Risk:** R03, R13 | **Reviewer:** Lanre Oluokun, Technology Risk Officer (lab role) | **Status:** Draft, not approved | **Version:** 0.1 | **Date:** 2026-12-21

## The answer

Keep using the vendor, with conditions. It promises to restore service in 8 hours. Its own test took 11. Until it passes a new test, the CEO should not sign RA-02.

## What we reviewed

- SOC 2 Type II report, covering 12 months
- The vendor's standard contract
- The vendor's replies to our contract terms

## Our terms against theirs

| What we asked for | What they offer | Met? |
|---|---|---|
| Incident notice in 24 hours | 24 hours | Yes |
| Outage notice in 1 hour | 1 hour | Yes |
| 15 minutes of data lost at most | 15 minutes | Yes, on paper. The report does not show a test |
| Service restored in 4 hours | 8 hours | **No** |

## What the auditor found

| # | Finding | Rating | What it means for us | What we ask for | By |
|---|---|---|---|---|---|
| 1 | The recovery test took 11 hours | High | The 8-hour promise is not proven | Cause, fix, and a new test at 8 hours or less. Show data loss too | 2027-03-31 |
| 2 | 4 of 25 leavers (16%) still had access after 10 days | High | Someone who left could reach our customer data | Proof the 4 are removed. Logs showing if any was used | 2027-01-15 |
| 3 | 2 of 40 changes (5%) had no approval | Medium | One person may have changed the system alone | What the 2 changes were. Proof of a later review | 2027-01-29 |

Finding 3 becomes High if either change touched wires or customer balances.

## Conditions

1. RA-02 stays unsigned until the new test passes.
2. The bank builds manual mode for branches now. It does not wait for the vendor.
3. The search for a new vendor goes on.
4. If the new test fails, the CISO takes the case to the board.

## Next review

After the new test, or by December 2027 at the latest.
