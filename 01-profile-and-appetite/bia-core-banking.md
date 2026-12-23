# Business Impact Analysis: Core Banking

> Fictional bank. Lab simulation. Scores are judgment, not measured data.

**Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Status:** Draft, not approved | **Version:** 0.1 | **Date:** 2026-12-21

## The answer

Core banking must be back within **4 hours**. At 8 hours the harm reaches the top of the scale.

## How bad it gets

Scores assume branches have no manual mode. 1 is a nuisance. 5 is harm the bank may not recover from.

| Down for | What customers and staff face | Score |
|---|---|---|
| 1 hour | Queues and complaints | 3 |
| 4 hours | Half a day of cash, transfers and payments missed | 4 |
| 8 hours | A full business day lost | 5 |
| 24 hours | Payroll and bills missed. Customers start to panic | 5 |

## The limits this sets

| Limit | Value | Why |
|---|---|---|
| Longest the bank can bear (MTD) | Under 8 hours | The score reaches 5 |
| Target to restore (RTO) | 4 hours | Leaves time to spare before 8 |
| Most data lost (RPO) | 15 minutes | Set in the Risk Appetite Statement |

## What this means for the vendor

| | Hours | Against our limits |
|---|---|---|
| Vendor's promise | 8 | Misses the RTO. Leaves no time to spare |
| Vendor's last test | 11 | Past the longest the bank can bear |

So 8 hours is acceptable only for a short time, and only with manual mode working in every branch.

## What we have not proven

- **The money.** Revenue is $85M a year, or about $340,000 per business day. That loss alone scores 3 on the bank's impact scale. A 5 depends on customers pulling out deposits. We have not estimated that.
- **The scores.** One person gave them. A real BIA asks branch, operations, finance and IT staff.
- **Manual mode.** Score this again after the practice run.
