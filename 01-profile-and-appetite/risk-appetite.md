# Risk Appetite Statement

> Fictional bank. Lab simulation. All figures are invented.

**Owner:** Lanre Oluokun, Technology Risk Officer (lab role) | **Approver:** Board of Directors (fictional) | **Status:** Draft, not approved | **Version:** 0.2 | **Date:** 2026-12-22

## Summary

Harbor Point has zero tolerance for four gaps: one person controlling a wire, a legal breach with no fix plan, overdue gaps on customer data, and admin access without MFA. It sets limits on core banking downtime.

## Zero tolerance

No one can accept these gaps. Not the CEO. Not the board.

| # | The bank will not allow | Why | How we check |
|---|---|---|---|
| 1 | One employee to create and approve the same wire | Money leaves fast and is hard to recover | Employees holding both rights: 0 |
| 2 | A known breach of law or regulation left without a fix plan | Fines, enforcement orders, loss of the charter | Known breaches with no owner, plan or date: 0 |
| 3 | Customer data exposed through a known gap past its fix date | Lost trust, lawsuits, a report to the regulator | Overdue gaps on customer data systems: 0 |
| 4 | Admin access without MFA | One stolen password can open the core system | Admin accounts without MFA: 0 |

**Why no one person can control a wire:**

- A disgruntled employee could use their access to commit fraud and damage the bank's name.
- A careless employee could have their login stolen, and a thief could commit fraud with it.

With two people, neither can send a wire alone. A dishonest employee needs an accomplice. A thief needs a second login.

**When one is found:**

1. Report it to the CISO the same day.
2. Put a temporary control in place within 24 hours.
3. Set an owner and a fix date.
4. Tell the board at its next meeting.

## Limited tolerance

| # | Risk | Limit | How we check |
|---|---|---|---|
| 5a | Core banking is down: CISO told | Within 1 hour | Outage log: start time to CISO notice |
| 5b | Core banking is down: data lost (RPO) | 15 minutes of data at most | Recovery test results |
| 5c | Core banking is down: service restored (RTO) | Within 4 hours | Longest outage each quarter |

These limits come from the business impact analysis (`bia-core-banking.md`).

## Impact scale

| Score | Loss | Share of equity ($135M) |
|---|---|---|
| 1 | Under $50K | Under 0.04% |
| 2 | $50K to under $250K | Up to 0.2% |
| 3 | $250K to under $1M | Up to 0.7% |
| 4 | $1M to $5M | Up to 3.7% |
| 5 | Over $5M | Over 3.7% |

## Likelihood scale

| Score | Meaning |
|---|---|
| 1 | Less than once in 10 years |
| 2 | Once in 5 to 10 years |
| 3 | Once in 2 to 5 years |
| 4 | About once a year |
| 5 | Several times a year |

## Who can accept a risk

Use the residual score: likelihood x impact, after controls.

| Score | Level | Who can accept | For how long |
|---|---|---|---|
| 1-4 | Low | Business owner | 12 months |
| 5-9 | Medium | Department head and Technology Risk Officer | 12 months |
| 10-15 | High | CEO, on the CISO's advice | 6 months |
| 16-25 | Critical | Board only | 90 days |

- Every acceptance is written, signed and dated.
- When the time runs out, the risk is fixed or reviewed again.
- Zero-tolerance gaps cannot be accepted at any score.

## Review

Every year, and after any major change or incident.
