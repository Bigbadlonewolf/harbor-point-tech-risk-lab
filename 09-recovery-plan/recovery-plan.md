# Business Continuity and Disaster Recovery Plan

> Fictional bank. Lab simulation.

**Owner:** Chief Operating Officer (COO) (fictional) | **Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Approver:** Board of Directors, every year | **Status:** Draft, not approved, not tested | **Version:** 0.2 | **Date:** 2026-12-24

## Purpose

This plan says how the bank keeps serving customers when the core system is down or the main office is closed. NYDFS 500.16(a)(2) requires it.

## Who can start the plan

1. The CEO.
2. If the CEO cannot be reached in 15 minutes, the COO.
3. If neither can be reached, the CISO.

Whoever starts it writes down the time and tells the other two. IT, Compliance and PR are told next.

## Plan A: the core system is down

The bank needs core banking back in 4 hours. The longest it can bear is under 24 hours. Branches move to paper after 1 hour.

### What tellers do

| Customer wants to | Answer | Rule |
|---|---|---|
| Take out cash | Yes, up to $500 a day | **Only at the branch where the account was opened. No exceptions.** The manager checks last night's balance list |
| Pay in cash | Yes | Two staff count it. The customer gets a numbered receipt. It reaches the account when the system is back |
| Pay in a check | Yes | No cash is paid against it |
| Open an account | Take the form and ID only | The account opens after the identity and sanctions checks. If a document is missing, the customer is asked to come back |
| Know their balance | No | The list is from last night and may be wrong |
| Send a wire | No | The bank cannot check the balance |

- Every form is numbered and signed by two staff.
- ATMs are capped at $200 per customer per day for the whole bank.
- Account details are never sent by text.

**Why withdrawals stay at the home branch:** branches cannot see each other's paper forms. Without this rule, a customer could take $500 at every branch.

### Before the bank goes back to normal

1. Enter all withdrawals first, in every branch.
2. Then enter deposits.
3. One person enters each form. A different person checks it.
4. Put the forms in number order. Find any missing number.
5. Match the cash in the drawer to the forms.
6. Lift the ATM cap and the home-branch rule **only when every branch has entered every form.**
7. Refund any overdraft fee the outage caused.

**Why withdrawals go first:** until they are entered, the system shows money that is already gone, and the customer could take it again.

### If it lasts longer

At 4 hours, the CEO is told and PR informs customers. At 8 hours, the CEO decides whether branches stay open.

## Plan B: the main office is closed

**Not ready yet.** The Manhattan office is not rented.

Branches and systems still work. Staff will move to 20 desks in a rented Manhattan office, or work from home.

| Order | Team | Where | Why |
|---|---|---|---|
| 1 | IT | Manhattan and home | Nobody else can work until logins and laptops do |
| 2 | Wires | **Manhattan only. Never at home** | Wires are time-critical, and they move money. At home, no one sees who is using the laptop |
| 3 | Customer service | Home | Customers will call |
| 4 | Accounts and compliance | Home | They have daily deadlines |
| 5 | HR | Home | Can wait a few days |

- Wires stop until both the person who creates a wire and the person who approves it are at a desk in Manhattan.
- Work from home is on bank laptops only, with MFA.
- Managers call every team member on the first day to check they are safe.

## Who must be told

| Who | By |
|---|---|
| Staff | Their manager, by phone |
| Customers and media | PR, after Legal and the CISO approve the words |
| NYDFS and FDIC | Compliance, if Legal decides a notice is due |
| Critical vendors | Head of IT |

## Testing

| Test | How often | First by |
|---|---|---|
| Paper mode in every branch | Every year | 2027-02-26 |
| Restore from backup | Every year | 2027-02-26 |
| Wires team works from Manhattan for a day | Every year | 2027-05-31 |
| Call the CEO, COO and CISO outside office hours | Every 6 months | 2027-05-31 |

Every branch and team keeps a paper copy of this plan and a phone list.

## What is not decided yet

- Three things NYDFS requires in this plan are missing: a list of essential data and staff, how backups are made and stored offsite, and a list of vendors the bank cannot recover without.
- How fast each other system must come back. Only core banking has a target.
- The Manhattan office is not rented, and the backup cloud site is not built.
- Whether the ATM network can set the $200 cap within an hour.
- Nobody has tested any of this.
