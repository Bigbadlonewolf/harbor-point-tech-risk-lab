# Business Impact Analysis: Core Banking

> Fictional bank. Lab simulation. Scores are judgment, not measured data.

**Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Status:** Draft, not approved | **Version:** 0.2 | **Date:** 2026-12-24

## The answer

Core banking must be back within **4 hours**. By then the harm is already serious. By 24 hours the bank may not recover from it.

## How bad it gets

Scores assume branches have no manual mode. 1 is a nuisance. 5 is harm the bank may not recover from.

| Down for | What customers and staff face | Score |
|---|---|---|
| 1 hour | Queues and complaints | 3 |
| 4 hours | Half a day of cash, transfers and payments missed | 4 |
| 8 hours | A full business day lost | 4 |
| 24 hours | Payroll and bills missed. Customers start to panic | 5 |

## The limits this sets

| Limit | Value | Why |
|---|---|---|
| Longest the bank can bear (MTD) | Under 24 hours | The score reaches 5 |
| Target to restore (RTO) | 4 hours | The harm is already serious, and every hour adds to it |
| Most data lost (RPO) | 15 minutes | Set in the Risk Appetite Statement |

## What this means for the vendor

| | Hours | Against our limits |
|---|---|---|
| Vendor's promise | 8 | Misses the RTO by 4 hours |
| Vendor's last test | 11 | Misses the RTO by 7 hours, and breaks the vendor's own promise |

So 8 hours is acceptable only for a short time, and only with manual mode working in every branch.

## What we have not proven

- **The money.** The [dollar estimate](../10-dollar-estimates/dollar-estimates.md) puts an 11-hour outage at about $715,000, which scores 3. We score it 4 because that figure leaves out fines, news coverage and lost trust.
- **Why 8 hours went from 5 to 4 on December 24.** An outage hurts, but a bank with good service and a good name keeps most of its customers. It would not close the bank.
- **The scores.** One person gave them. A real BIA asks branch, operations, finance and IT staff.
- **Manual mode.** Score this again after the practice run.
