# Vendor Review: Core Processor

> Fictional bank and vendor. Lab simulation. Marlwood Core Systems does not exist. The audit report, the contract terms and all findings are invented.

**Vendor:** Marlwood Core Systems | **Tier:** Critical | **Risk:** R03, R13 | **Reviewer:** Lanre Oluokun, Technology Risk Officer (lab role) | **Status:** Draft, not approved | **Version:** 0.2 | **Date:** 2026-12-29

## The answer

Keep using the vendor, on four conditions. Only the first blocks RA-02.

1. **Recovery.** Marlwood promises 8 hours. Its own test took 11. [RA-02](ra-02-core-processor-recovery.md) stays unsigned until a new test passes **and** manual mode works in every branch. Both halves, as RA-02 states them.
2. **Leavers at the vendor.** 4 of 25 of Marlwood's leavers kept access for over 10 days. Ex-staff at our processor could reach our customer data. Due 15 January, the earliest date on this review.
3. **The firms behind Marlwood.** Its contract does not mention them. Our 1-hour outage deadline binds Marlwood and nobody behind it.
4. **No exit plan.** The bank has not written down how it would leave. This is ours to fix, not Marlwood's.

Conditions 2, 3 and 4 do not block RA-02. They are separate work with their own dates and owners. Condition 2 is the most urgent of the four by date, and the only one where someone outside the bank can already reach customer data.

## What we reviewed

- SOC 2 Type II report, 1 October 2025 to 30 September 2026
- The vendor's standard contract
- The vendor's replies to our contract terms

**What the SOC 2 covered.** Security and Availability. The auditor gave an unqualified opinion and listed three exceptions. Processing Integrity and Confidentiality were not in scope.

**Three months are not covered by anything.** The report's period ends 30 September 2026 and this review is dated 29 December. Nobody has independently tested a Marlwood control since September. A bridge letter from the auditor covers that gap, and asking for one is finding 8, due 15 January. Until it arrives, VR-03 is met for the period to September and for no day since.

**Two questions this review did not ask, and should have.** Which subservice organisations the report names — Marlwood's hosting provider will be one — and whether they were carved out or included. If carved out, their controls were never tested by anyone, and that is direct evidence for finding 4 rather than an inference from the contract. And which complementary user entity controls the report lists: the controls Marlwood's auditor assumes **Harbor Point** performs for Marlwood's own controls to work. We do not know what they are or whether we run them.

That matters. Marlwood moves our customers' money. Processing Integrity is the criterion that asks whether it does so completely and correctly. Nobody has tested it.

## Our terms against theirs

| What we asked for | What they offer | Met? |
|---|---|---|
| Incident notice in 24 hours | 24 hours | Yes |
| Outage notice in 1 hour | 1 hour | Yes |
| 15 minutes of data lost at most | 15 minutes | Yes, on paper. The report does not show a test |
| Service restored in 4 hours | 8 hours | **No** |
| MFA and encryption | MFA on all remote access. AES-256 stored, TLS 1.2 or better in transit | Yes |
| The bank's right to audit | No on-site audit. SOC 2 and a shared audit once a year instead | **Partial** |
| Rules for its own vendors | The contract does not mention them | **No** |
| Return and deletion of our data at the end | 30 days after the contract ends, with a certificate | Yes |

## Our policy rules, tested

Every rule in the [Vendor Risk Policy](../02-policies/vendor-risk-policy.md) that applies to the vendor.

| Rule | Result |
|---|---|
| VR-03 Independent audit report every year | Met. SOC 2 Type II received and read |
| VR-04 MFA to reach bank systems or data | Met |
| VR-05 Encryption stored and in transit | Met |
| VR-06 Incident and outage deadlines | Met in the contract. Never tested in a real event |
| VR-07 Contract states security meets our minimum | Partial. It states it, but the 4-hour recovery minimum is not met |
| VR-08 Least access, ending with the contract | **Not met.** See finding 2 |
| VR-09 Exit plan for every critical vendor | **Not met.** See finding 5. This is a bank control, not a Marlwood one — nothing Marlwood does can close it |

VR-01 and VR-02 are bank-side controls. They are not tested here.

## What the auditor found

| # | Finding | Rating | What it means for us | What we ask for | Owner | By |
|---|---|---|---|---|---|---|
| 1 | The recovery test took 11 hours | High | The 8-hour promise is not proven | Cause, fix, and a new test at 8 hours or less. Show data loss too | CISO | 2027-03-31 |
| 2 | 4 of 25 leavers (16%) still had access after 10 days | High | Someone who left could reach our customer data | Proof the 4 are removed. Logs showing if any was used | CISO | 2027-01-15 |
| 3 | 2 of 40 changes (5%) had no approval | Medium | One person may have changed the system alone | What the 2 changes were. Proof of a later review | CISO | 2027-01-29 |

Finding 3 becomes High if either change touched wires or customer balances.

**A pass at 8 hours is not compliance.** It only clears RA-02. Our limit is 4 hours and the contract says 8, so [VR-07](../02-policies/vendor-risk-policy.md) stays unmet and R03 stays open either way. Finding 1 closing is a smaller event than it looks.

**The report's own responses are not recorded here.** A SOC 2 normally carries management's reply to each exception and any remediation claimed. Whether Marlwood gave one for these three is not stated in this review, which is a gap in the review and not in the report.

Finding 2 is the same control Harbor Point failed in [Test 01](../05-control-tests/test-01-leaver-access.md), one layer further out. [The vendor's side of it](../12-vendor-side-case/saas-leaver-access-case.md) works the risk from inside a supplier: 450 leavers a year, and one login that reaches customer data at 40 banks. Marlwood is in that position with us.

## What we found

The auditor did not raise these. They come from reading the contract against our policy.

| # | Finding | Rating | What it means for us | What we do about it | Owner | By |
|---|---|---|---|---|---|---|
| 4 | The contract says nothing about Marlwood's own vendors | High | Marlwood runs on someone else's data centres. Our 24-hour and 1-hour deadlines bind Marlwood and nobody behind it. If its hosting provider goes down, we may hear late or not at all | Ask for a written list of the firms Marlwood depends on for core banking, and a contract change passing our deadlines down to them | CISO | 2027-03-31 |
| 5 | No exit plan | High | The bank has not written down how it would move off Marlwood. We are telling the board we are looking for another vendor without knowing what leaving costs or how long it takes | **Harbor Point writes it.** What data comes back, in what format, how long a move takes, what it costs. Marlwood supplies the data-return terms it has already agreed; the plan is ours | COO | 2027-02-26 |
| 6 | No on-site audit right | Medium | We see only what Marlwood's auditor chose to look at. We cannot check anything ourselves | Keep the shared audit. Ask for a right to audit on site after an incident. **Marlwood has already refused this, so the policy requires a scored risk entry** — see below | CISO | 2027-04-30 |
| 7 | Processing Integrity not in the SOC 2 scope | Medium | No independent party has tested whether our customers' transactions process completely and correctly | Ask Marlwood to add Processing Integrity at the next audit. If it refuses, say why in writing | CISO | 2027-06-30 |
| 8 | No bridge letter. The SOC 2 period ends 30 September 2026 and we are relying on it on 29 December | Medium | Three months of Marlwood's operation have been tested by nobody. VR-03 is met to September and for no day since | Ask the auditor for a bridge letter covering 1 October to date. If Marlwood will not get one, record why and treat VR-03 as partially met | CISO | 2027-01-15 |

**Finding 5 is ours, not Marlwood's.** VR-09 is a bank internal control with no NYDFS citation behind it. No amount of pressure on Marlwood closes it, and putting it in a list of vendor asks was an error in v0.2. It moves to the COO at 26 February, before the 30 April date in RA-02 for sending requirements to three other vendors — a search that cannot be measured without it.

**Finding 4 is the one to watch.** It is the same weakness as R13, one layer further out. R13's cause and fix in the register do not yet cover Marlwood's own vendors.

**Two refused terms are not yet on the register.** The [Vendor Risk Policy](../02-policies/vendor-risk-policy.md) says that where a vendor will not agree, the bank records it as a risk and scores it. The 4-hour recovery gap has RA-02. The refused on-site audit right (finding 6) has nothing. **The audit-right refusal needs a register entry and a score, and does not have one** — recorded as an open item in the [internal audit](../11-internal-audit/internal-audit.md), not scored here, because scoring it is the risk owner's call.

## Conditions

1. RA-02 stays unsigned until the new recovery test passes **and** manual mode works in every branch. Both, as RA-02 requires.
2. The bank builds manual mode for branches now. It does not wait for the vendor.
3. The exit plan (finding 5) is written by 26 February, before requirements go to other vendors on 30 April. The search cannot be measured without it.
4. If the new test fails, the CISO takes the case to the board.
5. Ask Marlwood's auditor for a bridge letter covering 1 October to date, by 15 January. We are relying on a report that stops three months short.
6. Findings 2, 4 and 6 go to the CISO at the next quarterly review, whether or not the recovery test has happened.

## What this review does not prove

- The vendor, the audit report and every finding are invented. No real vendor was assessed.
- The contract was read. No control at Marlwood was tested by the bank.
- The deadlines in findings 4 to 8 are judgments. No vendor has agreed to them.
- Three months since the SOC 2 period ended are untested by anyone. Finding 8 asks for the bridge letter; it has not arrived.

## Next review

After the new recovery test, or by December 2027 at the latest.
