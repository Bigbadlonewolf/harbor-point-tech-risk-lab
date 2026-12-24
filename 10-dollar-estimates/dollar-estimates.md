# Dollar Estimates for Three Risks

> Fictional bank. Lab simulation. These figures are illustrative guesses, not forecasts.

**Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Method:** simplified FAIR | **Status:** Draft, not reviewed | **Version:** 0.1 | **Date:** 2026-12-24

## The answer

Together, these three risks could cost the bank about **$1.6 million a year** on average. The planned fixes could cut that to about **$600,000**. So they are worth paying for if they cost less than about **$960,000 a year**.

The likely range is wide: about $290,000 to $6.1 million a year.

## The method

**Loss each time ÷ years between events = average loss per year.**

An average is not a yearly bill. Most years the bank loses nothing. In a bad year it loses the full amount.

## The estimates

| Risk | How often | Loss each time | Per year, likely | Low to high |
|---|---|---|---|---|
| R01 One person sends a wire alone and steals | Every 3 years | $1.5M | **$500,000** | $21,000 to $2.5M |
| R03 Core banking is down for 11 hours | Every 3 years | $715,000 | **$238,000** | $68,000 to $1.1M |
| R08 A late patch lets ransomware in | Every 3 years | $2.5M | **$833,000** | $200,000 to $2.5M |

Every 3 years is near the middle of likelihood score 3, which is once in 2 to 5 years.

## Where the losses come from

**R01.** The average employee fraud in a 2026 study cost [$1.46 million](https://www.deloitte.com/mt/en/services/consulting/perspectives/the-cost-of-fraud.html). The middle case was $104,000. We used the average because wires move large sums and no system block stops them. Low: the middle case, every 5 years. High: $5M, every 2 years.

**R03.** One lost business day is about $340,000 of revenue. We assume 1% of deposits ($12.5M) leave afterwards. Most unhappy customers do not complain. They just leave. At an assumed 3% margin, that is $375,000 in the first year. Low: no one leaves, every 5 years. High: 5% leave, every 2 years.

**R08.** US organizations spent an average of [$2.51 million](https://assets.sophos.com/X24WTUEQ/at/tsttpn5wtvfzjw7f4cn89/sophos-state-of-ransomware-in-us-2026.pdf) to recover from ransomware in a 2026 survey, before any ransom. Low: $1M, every 5 years. High: $5M, every 2 years. Both are our guesses.

## What the fixes change

| Risk | Fix | How often after | Per year after | Saved |
|---|---|---|---|---|
| R01 | System block on wires | Every 10 years | $150,000 | $350,000 |
| R03 | Vendor that recovers in 4 hours | Every 7 years | $102,000 | $136,000 |
| R08 | Patch every 2 weeks | Every 7 years | $357,000 | $476,000 |

The years after each fix match the target scores in the [risk register](../03-risk-register/risk-register.md). The loss each time is kept the same, to be careful.

## Why R08 went down to high

R08 was scored 16, critical, because patches are often late. But a late patch is a broken rule, not a loss. In a 2026 survey of financial firms hit by ransomware, unpatched holes were the way in for [12%, down from 40%](https://www.sophos.com/en-us/blog/the-state-of-ransomware-in-financial-services-2026) a year earlier. Its likelihood is now 3, and its score is 12, high.

That survey covers only firms that were hit. It does not show how often a bank like this one gets hit.

## What is weak here

- One person chose these numbers. A real estimate asks fraud, operations, finance and IT staff.
- The studies cover many countries and industries, not small New York banks.
- The register scores R01 and R03 one level higher than these likely losses. It scores a bad case and counts harm this page leaves out, such as fines and lost trust. Check both scores at the next review.
- We have no prices for the fixes yet.
- Fines, lawsuits and lost reputation are left out.
