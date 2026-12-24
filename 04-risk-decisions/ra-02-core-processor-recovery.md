# Risk Acceptance RA-02: Core processor recovery time

> Fictional bank and vendor. Lab simulation.

**Risk:** R03 | **Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Status:** ON HOLD, not signed | **Version:** 0.2 | **Date:** 2026-12-21 | **Expires:** 6 months after signing

## On hold

The vendor promises 8 hours. Its last recovery test took 11. The CEO should not accept 8 hours until a new test proves it. See the core processor vendor review. The 6 months start on the day the CEO signs, so the end date will be reset.

Eight hours is also as long as the bank can bear. So the CEO signs only if the test passes **and** manual mode works in every branch.

Manual mode and the vendor search go ahead now.

## The decision we need, once the test passes

1. Accept an 8-hour recovery time from the core processor for 6 months.
2. Approve the search for a new vendor, starting now.

## The problem

Our limit for core banking is 4 hours. The vendor's standard contract says 8, and it will not change it. An outage could last twice as long as the board allows.

The vendor does agree to our other terms: 24 hours for incidents, 1 hour for outages, and 15 minutes of data lost at most.

## The choices

| Choice | Result |
|---|---|
| **Accept 8 hours for 6 months, with a manual way to work** | **Chosen.** Customers can still get cash |
| **Look for a new vendor** | **Chosen.** Gives the bank an exit if the vendor will not improve |
| Raise our own limit to 8 hours | Not chosen. The business impact analysis scores an 8-hour outage at 5, the worst score |
| Leave the vendor now | Not possible. A change takes a year or more |

## How branches work during an outage

1. Branches switch to manual mode after 1 hour.
2. Staff use an encrypted list of balances, saved every night. Only branch managers can open it.
3. Cash withdrawals are limited to $500 per customer per day, only at the branch where the account was opened.
4. Every transaction goes on a numbered paper form, signed by two staff.
5. **No wires.** The bank cannot check balances.
6. When the system is back, one person enters the forms and another checks them. Withdrawals go first.

The [recovery plan](../09-recovery-plan/recovery-plan.md) has the full rules.

**Live by:** February 26, 2027, after a practice run in every branch. **The acceptance starts only when the practice run passes.**

## The score

| | Likelihood | Impact | Score |
|---|---|---|---|
| Today | 3 | 4 | 12 High |
| With manual mode | 3 | 3 | 9 Medium |
| 4-hour vendor in place | 2 | 4 | 8 Medium |

Manual mode lowers the impact. It does not change the likelihood.

## The way out

| Step | By |
|---|---|
| Ask the vendor again, and ask for the price of a 4-hour service | 2027-01-29 |
| Check the contract end date and the cost of leaving | 2027-01-29 |
| Send requirements to at least 3 vendors. 4 hours is a must | 2027-04-30 |
| Report to the CEO: stay, pay more or move | 2027-06-11 |

## What is still at risk

- **This memo will run out before a new vendor is ready.** The CEO must decide again in June. It does not renew by itself.
- Moving to a new core system is a large risk of its own. It gets its own risk entry if we go ahead.
- Paper forms bring mistakes and some fraud risk.

## This acceptance ends early if

- One outage lasts more than 8 hours.
- Two outages last more than 4 hours.
- The vendor misses its 1-hour or 24-hour deadline.

## Sign-off

Today's score is High, so the CEO decides on the CISO's advice.

| Role | Name | Date |
|---|---|---|
| CEO | Not signed | |
| CISO (advice) | Not signed | |
