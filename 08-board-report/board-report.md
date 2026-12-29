# Technology Risk Report to the Board

> Fictional bank and vendor. Lab simulation. All facts and numbers are made up.

**From:** Lanre Oluokun, Technology Risk Officer (lab role) | **For:** January 2027 board meeting | **Status:** Draft, not presented | **Version:** 0.4 | **Date:** 2026-12-29

## Summary

The bank cannot certify that it met New York's cybersecurity rules in 2026. One employee sent three wires alone, which the board has said must never happen. The core banking vendor cannot recover as fast as the bank needs. We ask the board for three decisions.

## What the board must know

**1. We cannot certify for 2026.** Of 16 sections of NYDFS 500, the bank met 2, partly met 7 and did not meet 7. The law asks if the bank "materially complied". These gaps are too serious to say yes. The CEO and CISO must sign an Acknowledgment of Noncompliance by April 15, 2027. Signing the certification instead would be a false statement to the regulator.

**2. One employee sent three wires alone.** A supervisor created and approved them. The board has zero tolerance for this. The customers say they asked for all three, and no loss was found. But the system would have let a thief do the same.

**3. The core banking vendor is too slow to recover.** The bank needs its core system back in 4 hours. Marlwood Core Systems promises 8, its last test took 11, and it has refused to change its standard contract. Until it is back, customers can take out only small amounts of cash and cannot send wires. Even that depends on a recovery plan nobody has tested. A few hours does serious harm. A full day could threaten the bank.

## Decisions we ask for

| # | We ask the board to | By |
|---|---|---|
| 1 | Direct management to file an accurate Acknowledgment of Noncompliance, backed by evidence, with a fix date for every gap | 2027-04-15 |
| 2 | Require a system block that stops anyone approving a wire they created, and order an independent review of the three wires | Block 2027-01-29. Review 2027-02-26 |
| 3 | Back a two-track plan for the vendor, with a monthly report to the board. Track 1: the vendor proves it can recover in 8 hours and prices a 4-hour service. Track 2: management asks at least 3 other vendors for 4 hours. If the current vendor will not commit to 4 hours, we move | New test 2027-03-31. Stay or move 2027-06-11 |

## The numbers to watch

| Measure | Target | Now |
|---|---|---|
| Wires created and approved by the same person | 0 | 3 |
| Hours for the vendor to recover core banking | 4 | 11 |
| Leavers who kept access after their last day | 0 | 3 of 8 |
| System changes that broke a rule | 0 | 5 of 8 |
| NYDFS sections met | 16 | 2 |
| Critical security findings fixed on time | 95% | 2 of 6 |

## What it could cost

Rough guesses, not forecasts. See the [dollar estimates](../10-dollar-estimates/dollar-estimates.md).

| Risk | Likely loss per year today | After the fix |
|---|---|---|
| One person sends a wire alone | $500,000 | $150,000 |
| Core banking goes down | $238,000 | $102,000 |
| A late patch lets ransomware in | $833,000 | $357,000 |

## Other top risks

Management is fixing these and does not need a decision today. There are 20 technology risks: 18 high and 2 medium.

- **Customer data theft (high, 15 of 25).** Some customer data is not encrypted when stored. Encryption and tighter access are due March 31, 2027.
- **Ransomware (high, 15 of 25).** Security tools are in place, but no one has tested a restore from backup. The restore test comes first — it is the risk below — then cyber insurance by March 31, 2027.
- **Backups fail and data is lost for good (high, 15 of 25).** No restore test has been run in the last year, so nobody knows whether the backups work. A full restore test is due February 26, 2027 and repeats every year. This risk carries the test that the ransomware fix depends on, which is why it is listed in its own right.
- **Phishing (high, 15 of 25).** Training is once a year and MFA is not on every system. MFA everywhere and quarterly phishing tests are due March 31, 2027.
- **Late critical patches (high, 12 of 25).** Attackers use known holes to get in. Only 2 of 6 critical findings were fixed on time, and one on the wire system was open after 25 days ([test 04](../05-control-tests/test-04-patch-deadlines.md)). Patching moves to every 2 weeks by February 26, 2027.
- **Unapproved system changes (high, 15 of 25).** Developers lose the right to release their own work by February 26, 2027.
- **The disaster recovery plan is a draft and has never been tested.** Testing is due May 31, 2027, which is after the April filing. The filing will say so.

## What we do not know yet

- What the fixes will cost.
- Who used a former wire clerk's account on November 16. No wires were sent from it.

**Details:** [gap assessment](../07-gap-assessment/nydfs-500-gap-assessment.md), [risk register](../03-risk-register/risk-register.md), [wire test](../05-control-tests/test-02-wire-two-person-rule.md), [vendor review](../04-risk-decisions/vendor-review-core-processor.md)
