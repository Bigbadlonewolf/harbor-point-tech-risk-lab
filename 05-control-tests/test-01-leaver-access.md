# Control Test 01: Leavers' Access

> Fictional bank. Lab simulation. The data is made up, and the problems were planted in it. One person played every role.

**Control:** AC-10, access is removed on time | **Risk:** R10 | **Tester:** Lanre Oluokun, Technology Risk Officer (lab role) | **Test date:** 2026-12-22 | **Status:** Draft, not reviewed | **Version:** 0.1

## The answer

**The control failed.** 3 of 8 leavers (38%) kept access to core banking after their last day. The target is zero. One of the three accounts was used after the person left.

## What was tested

- **Rule:** when someone resigns, access is off by the end of their last working day.
- **Period:** October 1 to December 21, 2026.
- **Who:** all 8 leavers on the HR list. No sample was needed.
- **How:** HR's last day was compared with the date the account was turned off and the date of the last login.

## What was found

| ID | Job | Last day | Turned off | Days late | Used after leaving? |
|---|---|---|---|---|---|
| E-103 | Teller | Oct 30 | Still active Dec 21 | 52 so far | No |
| E-105 | Wire clerk | Nov 13 | Nov 18 | 5 | **Yes, Nov 16** |
| E-107 | Accounts clerk | Dec 4 | Dec 7 | 3 | No |

Days are calendar days. The other 5 leavers passed.

- **Most urgent: E-103.** The account still works. Turn it off today.
- **Most serious: E-105.** Someone used it after the clerk left, and the job can start wires.

## What was checked on E-105

| Check | Result |
|---|---|
| Every transaction the ID started, verified or executed, Nov 13 to 18 | None |
| Where the login came from | A main office computer, Nov 16, 8:52 a.m. |
| Who logged in | **Not known yet** |

## Why it happened

The offboarding process is broken. HR tells IT by email, by hand. The email came late for E-105 and E-107, and never came for E-103. Nothing noticed that it was missing.

## What must change

| # | Action | Owner | By |
|---|---|---|---|
| 1 | Turn off E-103 and check it for activity since Oct 30 | Head of IT | Same day |
| 2 | Save the logs, find out who used E-105, and tell the CISO | Head of IT | Same day |
| 3 | Automate offboarding: when HR records a last day, the system turns the account off by itself | Head of IT, with HR | 2027-02-26 |
| 4 | Start the daily user access audit, to catch any account the automation misses | Head of IT | 2027-02-26 |

## How we will know it is fixed

Test every leaver in the first full quarter after the automation goes live. The target is 0 late.

## What this test does not prove

- It covers core banking only. Email, wires and other systems were not tested.
- It trusts the HR list. A leaver missing from the list would not be found.
- Wire users who resign must lose wire rights on the day they give notice. HR's list has no notice date, so this was not tested.

## Evidence

- `data/hr-leavers-q4-2026.csv`
- `data/core-banking-accounts-2026-12-21.csv`
