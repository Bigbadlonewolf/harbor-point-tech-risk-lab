# Control Test 04: Patch Deadlines

> Fictional bank. Lab simulation. The data is made up, and the problems were planted in it. One person played every role.

**Control:** Security findings are fixed within the policy deadline, or have an approved exception first, and are closed only after a clean re-scan | **Risk:** R08 | **Tester:** Lanre Oluokun, Technology Risk Officer (lab role) | **Test date:** 2026-12-26 | **Status:** Draft, not reviewed | **Version:** 0.1

## The answer

**The control failed.** 5 of 12 findings (42%) broke the [vulnerability management policy](../02-policies/vulnerability-management-policy.md). Three of them are on systems with customer data, which is a zero-tolerance breach. The worst is a critical flaw on the wire system, still open 25 days after the scan found it.

## What was tested

Every exploited, critical and high finding from scans between November 1 and December 18, 2026: 12 findings. Status was checked on December 26.

Each finding was checked against four rules:

1. Its level is set right: KEV first, then CVSS, then one level up for EPSS of 10% or more or a system that faces the internet (VM policy).
2. It is fixed by the deadline: 3 days exploited, 7 critical, 14 high (VM-05).
3. If the deadline cannot be met, the CISO approves an exception **before** it passes.
4. It is closed only after a new scan shows it is gone (VM-07).

## What was found

| Finding | System | Level | Deadline | Finding | Rule | Rating |
|---|---|---|---|---|---|---|
| F-06 | Wire system server | Critical | 2026-12-08 | Still open after 25 days. No exception | 2 and 3 | High. Zero tolerance |
| F-02 | Online banking web server | Critical (high, raised because it faces the internet) | 2026-11-16 | Fixed after 11 days. No exception | 2 and 3 | High. Zero tolerance |
| F-08 | Old loan system | Critical (high, raised because EPSS is 15%) | 2026-12-14 | Exception approved 2 days after the deadline. Still open | 3 | High. Zero tolerance |
| F-05 | Email gateway | Critical (high, raised because it faces the internet) | 2026-12-07 | Marked fixed, but never re-scanned | 4 | Medium |
| F-12 | Branch printers | High | 2026-12-22 | Still open after 18 days. No exception | 2 and 3 | Medium |

F-01, F-03, F-04, F-07, F-09, F-10 and F-11 passed. F-04 was fixed after 10 days, but its exception was approved before the deadline, so it passed.

F-08 counts as a zero-tolerance breach. For the 2 days between the deadline and the late exception, a finding on a system with customer data was past its fix date with no exception. A late exception does not undo that.

## On time, by level

| Level | Passed | Policy target | Average days to fix, closed findings |
|---|---|---|---|
| Exploited (KEV) | 3 of 3 | 95% | 4.7 |
| Critical | 2 of 6 | 95% | 6.3 |
| High | 2 of 3 | 95% | 10.0 |
| **All** | **7 of 12 (58%)** | **95%** | |

The averages count only closed findings. F-06 (25 days) and F-08 (19 days) are still open, so the real critical average is worse. The exploited average is above 3 days because F-04 had an approved exception.

## Why F-06 matters most

The wire system moves the bank's money. A critical flaw left open for 25 days is the kind of hole an attacker uses to change or send wires. No one asked for an exception, so no one decided to take the risk. It simply was not tracked.

## Why it happened

- Patches go out monthly. A finding found just after a patch day waits up to four weeks.
- Nobody reports late findings each week, so open ones go unnoticed.
- The rise in level for EPSS and internet-facing systems is in the policy but not in the scan tool. F-02, F-05 and F-08 were treated as high, with 14 days, not 7.
- Closing a ticket does not require a re-scan.

## What must change

| # | Action | Owner | By |
|---|---|---|---|
| 1 | Patch F-06 now, or isolate the server and get a CISO exception the same day | Head of IT | 2026-12-28 |
| 2 | Fix or get exceptions for F-08 and F-12. Re-scan F-05 | Head of IT | 2027-01-08 |
| 3 | **Patch every 2 weeks. Exploited and critical fixes do not wait (VM-06)** | Head of IT | 2027-02-26 |
| 4 | Set the scan tool to raise the level for EPSS 10% or more and internet-facing systems | Head of IT | 2027-01-29 |
| 5 | The ticket system refuses to close a finding without a clean re-scan | Head of IT | 2027-01-29 |
| 6 | Weekly report to the CISO: every finding past its deadline and every exception | CISO | 2027-01-08 |

## The number to watch

Critical findings fixed on time. **Target: 95%. Now: 2 of 6.**

## How we will know it is fixed

Pull every exploited, critical and high finding from the first full month after action 3. At least 95% are on time or have an exception approved before the deadline, and every closed one has a clean re-scan.

## What this test does not prove

- It covers 12 findings over 7 weeks.
- It trusts the scan results. A system the scanner cannot reach would not show up.
- It does not check whether each fix was the right one, only that the re-scan was clean.

## Evidence

- `data/vulnerability-fixes-2026-11-01-to-12-18.csv`
