# Privacy Assessment: Data Loss Prevention on Staff Computers

> Fictional bank. Lab simulation.

**Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **System:** DLP, rule AC-17 | **Risk:** R18 | **Status:** Draft, not approved | **Version:** 0.2 | **Date:** 2026-12-24

## The answer

Use the software, with limits. It stops customer data leaking, but it also watches about 180 employees who cannot easily refuse. It records only blocked customer data, two people must agree before anyone opens a copy, and copies are deleted after 90 days.

This uses the format of a Data Protection Impact Assessment. We are not aware of a New York law that requires one here. The bank does it because the software monitors its own staff.

## What it does

It checks what leaves every bank computer, in the office and at home, by email, website and AI tool. It blocks customer data going to a place the bank has not approved. It does not run on personal devices.

## Decisions

| Question | Decision | Why |
|---|---|---|
| What is blocked? | Social Security numbers, account numbers, credit reports and customer lists. Names and addresses only when they appear with one of these | A name alone is in almost every email. Blocking it would stop normal work |
| What is left out? | Medical data | The bank rarely holds it for customers. The rule would mostly catch staff's own messages |
| What is recorded? | Only the blocked item | An investigator needs to see what almost leaked. The bank has no reason to read anything else |
| Who can open a copy? | One trained security person, after Compliance approves each request | One person alone could read a colleague's messages out of curiosity or a grudge |
| How long are copies kept? | 90 days. Compliance can approve longer, in writing, for one open investigation | Long enough to investigate. A larger store of Social Security numbers is a bigger target for a thief |

The log of who, when and which rule has no message content. It is kept for 5 years.

## How it could harm staff

| Harm | How we prevent it | What is left |
|---|---|---|
| The software captures a private message | Only blocked customer data is recorded | Low |
| Someone snoops on a colleague | Two people approve every opening. Every opening is logged and checked monthly | Low |
| A manager uses it to watch complaints or union activity | Managers have no access. Rules can only look for customer data. The CISO and Compliance must both approve a rule change | Low |
| An honest mistake is treated as theft | Security reports what happened. HR and Legal decide on intent and discipline. The employee is heard first | Medium |
| A thief steals the saved copies | Encryption, MFA, and deletion after 90 days | Medium |

If the alert is about a security person or someone in Compliance, the Head of Legal decides who reviews it.

## What staff are told

- Written notice before the software is switched on, and signed by new staff when they join. New York Civil Rights Law 52-c requires this.
- The notice is posted where staff can see it.
- It says what is checked, what is recorded, who can see it and for how long.

## Before it goes live

| # | Action | Owner | By |
|---|---|---|---|
| 1 | Legal approves the staff notice | Head of Legal | 2027-02-26 |
| 2 | Watch-only for 30 days. Count false alarms and fix the rules | CISO | 2027-03-31 |
| 3 | Test that a copy cannot be opened with one approval, and is deleted at 90 days | Technology Risk Officer | 2027-04-30 |

## Not decided yet

- No staff have been asked for their views.
- The vendor has not been chosen. A vendor that can see the copies needs its own review.

Review this every year, or when the rules change.
