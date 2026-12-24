# When an Engineer Leaves: Access Risk at a SaaS Firm

> Fictional company. Lab simulation. The numbers are made up.

**Author:** Lanre Oluokun | **Status:** Draft, not reviewed | **Version:** 0.2 | **Date:** 2026-12-24

## The case

A SaaS firm has 3,000 staff and sells software to 40 banks. About 450 people leave each year (assumed, 15%). An engineer's last day is Friday. On Monday his login still works, and it can open customer data for all 40 banks.

This is the vendor's side of [Test 01](../05-control-tests/test-01-leaver-access.md) at Harbor Point. The bank asks its vendors to report an incident within 24 hours. Here, the firm is the vendor.

## The answer

**This is a high risk: 15 out of 25.** Turn logins off automatically, check every day, and tell the banks within 24 hours of finding a misuse.

## 1. The risk

A leaver's login is used to commit fraud or steal customer data. It could be used alone, or with a second person's login where two people are required.

The login staying on is the broken rule. The fraud or theft is the harm. We score the harm.

## 2. The score

| | Score | Why |
|---|---|---|
| Likelihood | 3 | Once in 2 to 5 years. With 450 leavers a year, some logins will be missed. Few of those will be used to do serious harm |
| Impact | 5 | One login reaches customer data at 40 banks. We judge that a serious misuse would cost over $5M in investigation, claims and lost contracts |
| **Total** | **15, High** | 3 x 5 |

Likelihood 3 means once in 2 to 5 years. Impact 5 means a loss over $5M.

This is a judgment. The firm has no incident history to check it against.

## 3. The control

1. HR records the last day. The system then turns the login off by itself.
2. Staff with powerful access, such as engineers, lose it the day they give notice. Everyone else loses access at the end of the last day.
3. Anyone dismissed loses access before they are told.
4. The same step turns off keys and tokens the engineer created. They can still work after the login is off.
5. Every day, a script compares active logins with HR's staff list and each person's job. It catches what the automation missed.

## 4. The test

**Question:** was every leaver's access turned off on time?

1. Take HR's list of all 450 leavers. Check it against payroll, so nobody is missing.
2. Take the date each login was turned off from the login system.
3. Compare the two dates with a script. No sample is needed.
4. For each late one, check if the login was used after the person left.

**Target:** 0 late. The person who runs the automation does not run the test.

## 5. If the login was used

| Order | Action | When |
|---|---|---|
| 1 | IT Security turns the login off and saves the logs | At once |
| 2 | Tell the CISO, Legal, HR and the user's manager | Same day |
| 3 | Find out what was opened, and for which banks | Starts the same day |
| 4 | **Tell every affected bank** | **Within 24 hours of finding it** |
| 5 | Internal Audit checks why the control failed | After the login is off and the banks are told |

**The clock starts when the firm finds out, not when the login was used.** That has a weakness: a firm that never looks never finds out. The daily check closes that gap.

If a bank's contract gives less than 24 hours, the contract wins.

## What this does not prove

- No real system was tested.
- The leaver rate and both scores are judgments.
- Legal has not checked what each contract or law requires.
