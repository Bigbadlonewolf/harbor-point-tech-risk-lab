# Risk Register

> Fictional bank. Lab simulation. All facts and scores are invented.

**Owner:** Lanre Oluokun, Technology Risk Officer (lab role) | **Status:** Draft, not approved | **Version:** 0.5 | **Date:** 2026-12-24

## Summary

Harbor Point has 20 technology risks. Today, 18 are high and none is critical. If every fix lands, none stays high.

| Level | Before controls | Today | After the fixes |
|---|---|---|---|
| Critical | 6 | 0 | 0 |
| High | 13 | 18 | 0 |
| Medium | 1 | 2 | 14 |
| Low | 0 | 0 | 6 |

## How to read the scores

Likelihood (1-5) x Impact (1-5). The scales are in the Risk Appetite Statement.

- **Before:** no controls at all.
- **Today:** with the controls that work now. A written policy does not count until it is in use.
- **Target:** after the fix is done.

## The risks, worst first

| ID | Risk | Before | Today | Target | Decision | Owner | Due |
|---|---|---|---|---|---|---|---|
| R01 | One employee creates and approves the same wire, and steals money | 20 | **15** High | 5 Medium | Mitigate | Chief Operating Officer (COO) | 2027-01-29 |
| R20 | An unapproved or untested change breaks or opens a key system | 20 | **15** High | 5 Medium | Mitigate | Head of IT | 2027-02-26 |
| R04 | An attacker steals customer data, and the bank faces lawsuits and lost trust | 20 | **15** High | 8 Medium | Mitigate | CISO | 2027-03-31 |
| R05 | Ransomware locks bank systems, and branches cannot work | 20 | **15** High | 8 Medium | Mitigate and transfer | CISO | 2027-03-31 |
| R07 | Staff are tricked by a phishing email, and an attacker gets in | 20 | **15** High | 8 Medium | Mitigate | CISO | 2027-03-31 |
| R06 | Backups fail when needed, and data is lost for good | 15 | **15** High | 5 Medium | Mitigate | Head of IT | 2027-02-26 |
| R08 | A critical patch is missed, and an attacker uses the hole | 20 | **12** High | 8 Medium | Mitigate | Head of IT | 2027-02-26 |
| R03 | The core processor goes down or is hacked, and customers cannot reach their money | 15 | **12** High | 8 Medium | Mitigate. Acceptance on hold | CISO | 2027-06-11 |
| R10 | Someone who left still has access, and misuses it | 15 | **12** High | 6 Medium | Mitigate | Head of IT | 2027-02-26 |
| R11 | Staff keep old access when they change jobs, and hold too much | 15 | **12** High | 6 Medium | Mitigate | Head of IT | 2027-03-31 |
| R15 | A customer's email is hacked, and the bank sends a wire on a fake request | 15 | **12** High | 6 Medium | Mitigate | COO | 2027-01-29 |
| R02 | The AI misses a fraud, or the reviewer approves without looking, and a bad wire leaves | 12 | **12** High | 6 Medium | Mitigate | COO | 2027-06-30 |
| R09 | The bank certifies compliance when it was not compliant, and is fined | 12 | **12** High | 4 Low | Avoid | CEO | 2027-04-15 |
| R12 | The risk assessment is out of date, and money goes to the wrong fixes | 12 | **12** High | 3 Low | Mitigate | Technology Risk Officer | 2027-02-26 |
| R13 | A critical vendor hides or delays news of an incident, and the bank reacts late | 12 | **12** High | 6 Medium | Mitigate | CISO | 2027-04-30 |
| R19 | A thief takes over a customer's app and sends a wire | 12 | **12** High | 4 Low | Mitigate | COO | 2027-06-30 |
| R14 | A disaster closes the main office, and the bank cannot recover in time | 10 | **10** High | 6 Medium | Mitigate | COO | 2027-05-31 |
| R18 | Staff paste customer data into public AI tools, and it leaks | 10 | **10** High | 4 Low | Mitigate | CISO | 2027-04-30 |
| R17 | An old loan system cannot use MFA for ordinary staff, and a stolen password gets in | 12 | **9** Medium | 3 Low | Accept once the MFA gateway is live | Head of Lending | 2027-12-20 |
| R16 | Only one IT person knows a key system, and leaves | 6 | **6** Medium | 4 Low | Mitigate | Head of IT | 2027-06-30 |

## Why each score, and what we will do

| ID | True today | Fix | Policy rule | NYDFS 500 | CSF 2.0 |
|---|---|---|---|---|---|
| R01 | The wire system does not block it. Test 02 found 3 wires created and approved by the same person | Turn on the system block. Remove double rights. Start the daily call-over | AC-01, AC-18 | 500.7 | PR.AA |
| R20 | No change policy. Developers can release their own work. Test 03 found 5 of 8 changes broke a rule | Approve the change policy. Remove release rights from developers. Release tool blocks changes with no approval | CH-02 to CH-07 | 500.3, 500.7 | PR.PS |
| R04 | Some customer data is not encrypted when stored | Encrypt it. Cut access to what each job needs | AC-02 | 500.7, 500.15 | PR.DS |
| R05 | Security tools are in place. Restoring from backup is untested | Fix patching and backups. Buy cyber insurance | IR-04, IR-05, VM-05 | 500.16 | PR.IR |
| R07 | Yearly training only. MFA is not on every system | MFA everywhere. Test staff every quarter | AC-04 | 500.12, 500.14 | PR.AT |
| R06 | No restore test in the last year | Run a full restore test. Repeat every year | IR-04, IR-05 | 500.16 | RC.RP |
| R08 | Patches go out monthly. Critical ones often pass 7 days. Test 04 found 2 of 6 critical findings fixed on time | Patch every 2 weeks. Report late fixes weekly | VM-05, VM-06 | 500.5 | PR.PS |
| R03 | Our limit is 4 hours. The vendor promises 8. Its last test took 11 | Manual mode in branches. New vendor test by 2027-03-31. Search for another vendor. See RA-02 | VR-03, VR-06, VR-09 | 500.11, 500.16 | GV.SC |
| R10 | HR tells IT by email, sometimes late. Test 01 found 3 of 8 leavers kept access | HR feed to IT. Daily check | AC-10, UA-01 | 500.7 | PR.AA |
| R11 | No role matrix. Reviews are late | Build the role matrix. Start the daily check | AC-09, UA-01 to UA-03 | 500.7 | PR.AA |
| R15 | Callbacks happen, but are not required. Test 02 found 2 of 5 wires over $5,000 not properly confirmed | Confirm every staff-started wire over $5,000 by phone or in person | AC-14 | None. Bank internal control | PR.AA |
| R02 | The AI system is not bought yet | Buy and test the system. Train reviewers. Check samples every month | WF-02 to WF-05 | 500.14 | DE.CM |
| R09 | The 2026 exam already found gaps | File an Acknowledgment of Noncompliance with a fix plan | None yet | 500.17 | GV.OC |
| R12 | The 2026 exam found this | Approve this register. Update it every year | None yet | 500.9 | ID.RA |
| R13 | Contracts say 'reasonable time' | Put 24 hours and 1 hour in every critical contract | VR-06 | 500.11 | GV.SC |
| R19 | MFA at login only. No daily cap and no holds | Cap app wires at $2,500 in 24 hours. MFA again on higher limits. Hold high scores and recent changes | WF-08 | 500.12, 500.14 | DE.CM |
| R14 | The recovery plan is a draft and untested. No backup site | Build a warm site in the cloud. Rent a recovery office in Manhattan. Set up work from home. Approve and test the recovery plan | None yet | 500.16 | RC.RP |
| R18 | No rule. No block | Put DLP on every bank computer. Block customer data going to unapproved sites. Give staff one approved AI tool | AC-17 | 500.14 | PR.DS |
| R17 | The system is cut off from the internet. Replacement is due in 12 months | Put an MFA gateway in front of it by 2027-01-29. Replace the system. See RA-01 | AC-04 | 500.12(b) | PR.AA |
| R16 | Nothing is written down | Rotate roles inside the department every 6 months. Write a runbook at every handover | AC-16 | 500.10 | GV.RR |

## What stands out

- **R01 breaks a zero-tolerance rule.** No one can accept it. It must be fixed. After the fix it still scores 5, because two staff could work together, or an admin could turn the block off. That is what is left, not permission to break the rule.
- **R20 scores the same as R01.** Both let one person act alone: one sends a wire, the other changes the system that sends it. Likelihood is 3, not 4, because it scores how often a bad change causes serious harm, not how often staff break the rule.
- **R05 depends on R06.** If backups fail, ransomware gets much worse. Fix backups first.
- **R08 was critical and is now high.** On December 24, its likelihood went from 4 to 3. Patches are often late, but a late patch that leads to a costly attack is rarer, about once in 3 years. See the [dollar estimates](../10-dollar-estimates/dollar-estimates.md). The fix and its date have not changed.
- **R09 is the only risk we avoid.** The bank does not certify what is not true.
- **R17 is the only risk we plan to accept,** and only once the MFA gateway is live (target 2027-01-29). What is accepted is the leftover risk with the gateway in place, score 6, until 2027-12-20 (memo RA-01). Until then it stays open at 9. Accepting the 8-hour recovery in R03 is on hold until the vendor proves it (memo RA-02).
