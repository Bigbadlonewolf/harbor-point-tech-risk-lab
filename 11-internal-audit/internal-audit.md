# Internal Audit

> Fictional bank. Lab simulation. No branch audit has been carried out. Part 3 is a check of these files by their own author, not an audit.

**Author:** Lanre Oluokun (lab role) | **Status:** Draft, not approved | **Version:** 0.4 | **Date:** 2026-12-29

**Scope of part 3.** Cross-document checks across every file as at 29 December 2026: scores, counts, dates, owners and references that span two or more documents. A check has an as-of date or it rots, so anything written after that date is unchecked whatever this page says.

**What it is not.** It is not a line-by-line read of each document against itself. The v0.3 scope line claimed every file and was wrong within hours: items 11 to 13 below are defects inside the vendor review, written the same day, that this check did not catch. An outside review did. A self-check finds drift between documents far better than it finds errors inside one, because the author's own reading of a file they just wrote is the thing least likely to be independent.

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
- The Technology Risk Officer covers the main office: IT, wires and developers. All four control tests failed, and three of them — wires, system changes and patching — started at the main office. Test 01's leavers include branch staff, so that one spans both.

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
| 8 | The board report named only two of the risks scored 15. Customer data theft, ransomware and phishing were missing | **Reopened 29 Dec. Two errors.** There are **six** risks at 15, not five: R01, R04, R05, R06, R07, R20. And R06 (backups fail, data lost for good) still has no line of its own in the board report — it appears only as a restore test inside the ransomware entry. A risk scored 15 with its own owner and date is not covered by a clause in another risk's paragraph |
| 9 | The register said R17 is accepted for 12 months, but RA-01 accepts nothing until the MFA gateway is live | Fixed. Both say the acceptance starts when the gateway passes its test |
| 10 | **Two pages score the same risks differently.** [dollar-estimates](../10-dollar-estimates/dollar-estimates.md) puts R01 and R03 one level below the [register](../03-risk-register/risk-register.md), and says so on its own page. Neither page was changed to match | **Open.** Both are defensible. The register scores a bad case and counts fines and lost trust, which the dollar page leaves out. Leaving two numbers in the repo is not. Pick one basis at the next review and say which |
| 11 | The vendor review's VR-09 row pointed at finding 6. The exit plan is finding 5; finding 6 is the audit right | Fixed 29 Dec |
| 12 | The vendor review's condition 1 said RA-02 was blocked on the recovery test alone. [RA-02](../04-risk-decisions/ra-02-core-processor-recovery.md) requires the test **and** manual mode in every branch | Fixed 29 Dec. Both halves now stated in both files |
| 13 | **A refused contract term has no risk entry.** The [vendor policy](../02-policies/vendor-risk-policy.md) says a term the vendor will not agree to is recorded as a risk and scored. Marlwood refused an on-site audit right. RA-02 covers the 4-hour gap, but the audit-right refusal is on no register | **Open.** Needs a register line and a score from the risk owner. Not scored here — the author of a finding should not also set its score |

All 20 risks have an owner, a decision and a date. All scores multiply correctly.
