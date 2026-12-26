# Internal Audit

> Fictional bank. Lab simulation. No branch audit has been carried out. Part 3 is a check of these files by their own author, not an audit.

**Author:** Lanre Oluokun (lab role) | **Status:** Draft, not approved | **Version:** 0.2 | **Date:** 2026-12-24

## 1. Who checks the bank

| Line | Who | What they do | Who they report to |
|---|---|---|---|
| 1 | Branch staff and managers | Do the work and follow the rules | Their manager |
| 2 | Control staff and compliance staff | Check branches all year | Head of Control and Risk. Head of Compliance |
| 3 | Internal audit | Visits, asks for evidence, checks lines 1 and 2 | The board's audit committee |

- One control person and one compliance person cover 3 branches. Six branches need 4 people.
- **They never report to the branch manager.** They would have to report on their own boss.
- Pairs swap branches every year, so they do not get too close to the staff.
- Internal audit reports to the board, so the CEO cannot bury a finding.
- The Technology Risk Officer covers the main office: IT, wires and developers. All three failed tests started there.

**Who checks the Technology Risk Officer**

The officer writes rules and tests them, so two others check the work.

| Who | What they do | Why |
|---|---|---|
| Head of Control and Risk | Challenges the scores and reasons before they go to the board | Sees every risk the bank faces, such as credit risk, and has the experience to judge |
| Internal audit | Repeats some of the officer's tests every year from the raw data | Reports to the audit committee, not to the Head of Control and Risk |

If internal audit has no IT auditor, it hires an outside firm.

## 2. The branch audit

**No warning.** Only the Head of Internal Audit knows the date. If staff know, they prepare, and the auditor sees a show. Each branch is visited at least once a year.

**It looks back.** The auditor checks what happened since the last visit, not only what is happening today.

| # | Check | How | What it proves |
|---|---|---|---|
| 1 | **Who can log in** | Compare the branch's live logins with who works there today | Only authorized staff can get in. This comes first |
| 2 | **The vault** | Count the cash and match it to the ledger. Watch the vault being opened | The money is there, and no one opens the vault alone |
| 3 | **The call-over register** | Look for tickets taken and not returned. Re-do 5 that are marked finished | Call-over is really done, not only ticked |
| 4 | **Withdrawal forms** | Pick 25 and check the customer's signature | A form the customer did not sign is a red flag for fraud |

**Late call-over**

| How late | What it means | What happens |
|---|---|---|
| 1 day | A slip | Note it |
| 2 to 5 business days | A habit | Finding for the branch manager |
| More than 5 business days | **Red flag** | Someone else re-does it the same day. Tell the Head of Control and Risk |

Many people one day late is a finding against the branch, not the staff.

**Audit does not do Compliance's job.** Compliance checks each new customer's KYC file. Audit only checks that Compliance did it, using 5 files Compliance has already passed.

## 3. Check of these files

In a real bank, someone else would do this. The author looked for mistakes across every page.

| # | Found | Status |
|---|---|---|
| 1 | **Two pages disagreed about an outage.** The impact analysis said the bank may not recover from 8 hours. The dollar estimate put an 11-hour outage at $715,000, about 0.5% of equity | Fixed. An 8-hour outage now scores 4, not 5. Operations and finance should still confirm it |
| 2 | Test 03 said the CISO approves the change policy by January 29. The policy says the board does, and the fix plan says February 26 | Fixed |
| 3 | The wire fraud policy still used an old job title in 4 places | Fixed |
| 4 | The risk register said the recovery plan was not written. It is now a draft | Fixed |
| 5 | The daily access check starts February 26, but the list of what each job may have is due March 31 | **Open.** Start with leavers only, then add the rest |
| 6 | Nothing is approved or signed, so no policy counts as in use | **Open.** Board approval is due February 26 |
| 7 | The risk register gave R03 a due date of June 20, 2027. The board report and RA-02 set the stay-or-move decision for June 11 | Fixed. All three say June 11 |
| 8 | The board report named only two of the five risks scored 15. Customer data theft, ransomware and phishing were missing | Fixed |
| 9 | The register said R17 is accepted for 12 months, but RA-01 accepts nothing until the MFA gateway is live | Fixed. Both say the acceptance starts when the gateway passes its test |

All 20 risks have an owner, a decision and a date. All scores multiply correctly.
