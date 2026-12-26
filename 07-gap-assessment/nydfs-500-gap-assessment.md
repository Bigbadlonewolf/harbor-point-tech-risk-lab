# Gap Assessment: NYDFS 500

> Fictional bank. Lab simulation. The facts about the bank are made up.

**Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Period:** calendar year 2026 | **Status:** Draft, not approved | **Version:** 0.4 | **Date:** 2026-12-24

## The answer

**The bank cannot certify for 2026.** Of 16 sections, it met 2, partly met 7 and did not meet 7. It must file an Acknowledgment of Noncompliance by April 15, 2027, with a fix date for each gap.

**Why these gaps are serious enough.** The law asks if the bank "materially complied", so a small gap does not block a certification. These are not small:

- One person could send a wire alone, and did it 3 times.
- Some stored customer data is not encrypted.
- The risk assessment is out of date, and the 2026 exam said so.
- The bank's own recovery plan has never been tested.

Legal confirms which gaps are material before the bank files.

## How sections were marked

- **Met:** the bank does it and has proof.
- **Partly met:** the bank does some of it. This is still a gap.
- **Not met:** the bank does not do it, or cannot prove it. A policy nobody has approved is not proof.

## Results

| Section | Mark | Why |
|---|---|---|
| 500.2 Security program | Partly met | Tools and a team are in place, but the risk assessment behind them is out of date |
| 500.3 Policies | **Not met** | 7 policies are written. None is approved. The law lists 15 areas, and at least 5 have no policy at all: data retention, the asset list, training, physical security and customer privacy |
| 500.4 CISO | Partly met | The bank has a qualified CISO, but the board got no written report in 2026 |
| 500.5 Vulnerabilities | Partly met | Systems are scanned every month, but there was no penetration test, and critical patches often passed the bank's 7-day limit. Test 04 found 2 of 6 critical findings fixed on time |
| 500.6 Records | Partly met | Transaction records are kept for 5 years. Login records are deleted after 1 year, and the law says 3 |
| 500.7 Access | Partly met | 5 of 8 leavers were removed on time. 3 were not, and one account was used after the person left. A supervisor could approve his own wires. Developers could release their own work. [Test 01](../05-control-tests/test-01-leaver-access.md), [Test 02](../05-control-tests/test-02-wire-two-person-rule.md), [Test 03](../05-control-tests/test-03-system-changes.md) |
| 500.8 Safe software | **Not met** | The bank has no written rules for building its own software safely, or for checking the security of software it buys |
| 500.9 Risk assessment | **Not met** | The exam found the old one out of date. The new one is not approved |
| 500.10 Security staff | Met | The team is qualified and trained. One weakness: only one person knows a key system |
| 500.11 Vendors | **Not met** | The vendor policy is not approved, and contracts do not say how fast a vendor must report an incident |
| 500.12 MFA | Partly met | MFA is on most systems, but not the loan system. The CISO has not approved another control in writing |
| 500.13 Assets and old data | **Not met** | There is a list of systems, but no owners on it and no written policy behind it. Old customer data is never deleted |
| 500.14 Monitoring and training | Partly met | All staff were trained, but nobody noticed a former employee's account being used |
| 500.15 Encryption | **Not met** | Data is encrypted when sent, but some stored customer data is not. There is no written encryption policy, and the law asks for one |
| 500.16 Incidents and recovery | **Not met** | The incident plan and the [recovery plan](../09-recovery-plan/recovery-plan.md) are drafts. Neither is approved or tested, and there was no restore test in the last year |
| 500.17 Telling NYDFS | Met | The filing due in 2026 was made on time, and no incident has been confirmed as reportable. One is open: Legal must decide on the November 16 login |

## Fix plan

| # | Fix | Closes | Owner | By |
|---|---|---|---|---|
| 1 | Decide if the November 16 login must be reported. If yes, report within 72 hours of deciding | 500.17 | Head of Legal | 2026-12-31 |
| 2 | Block one person from creating and approving a wire | 500.7 | Chief Operating Officer (COO) | 2027-01-29 |
| 3 | Put MFA in front of the loan system, and get the CISO's written approval | 500.12 | Head of Lending | 2027-01-29 |
| 4 | Board approves the policies, the incident plan and the risk assessment | 500.2, 500.3, 500.9, 500.11, 500.16 | CISO | 2027-02-26 |
| 5 | CISO gives the board a written report | 500.4 | CISO | 2027-02-26 |
| 6 | Turn off access by itself on the last day. Start the daily access audit, and alert on any use of a leaver's account | 500.7, 500.14 | Head of IT | 2027-02-26 |
| 7 | Patch every 2 weeks, and remove release rights from developers | 500.5, 500.7 | Head of IT | 2027-02-26 |
| 8 | Run a full restore test | 500.16 | Head of IT | 2027-02-26 |
| 9 | Keep login records for 3 years | 500.6 | Head of IT | 2027-02-26 |
| 10 | Encrypt all stored customer data | 500.15 | CISO | 2027-03-31 |
| 11 | Name an owner for every system. Delete customer data that is past its keep date | 500.13 | Head of IT | 2027-03-31 |
| 12 | Hire a tester for a penetration test | 500.5 | CISO | 2027-03-31 |
| 13 | Put 24-hour incident notice in every critical vendor contract | 500.11 | CISO | 2027-04-30 |
| 14 | Approve and test the recovery plan | 500.16 | COO | 2027-05-31 |
| 15 | Write and approve the missing policies: encryption, data retention, the asset list, training, physical security, customer privacy and secure software | 500.3, 500.8, 500.13, 500.15 | CISO | 2027-03-31 |

Fixes 13 and 14 finish after the April filing. The filing must say so.

**Also recommended:** staff who handle wires or run a key system take two weeks' leave in a row each year while someone else does their job. It shows up hidden fraud, and it means more than one person knows the work. The law does not require it.

## What this does not cover

- It uses the main points of each section, not every line of the law.
- Only access, wires and system changes were tested. The other marks rest on what the bank says it does.
- The bank is not a Class A company, so the extra Class A rules do not apply.
- Anti-money-laundering monitoring (Part 504) is a separate law with its own filing.
