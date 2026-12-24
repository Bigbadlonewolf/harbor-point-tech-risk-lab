# Daily User Access Audit Policy

> Fictional bank. Lab simulation.

**Owner:** CISO (fictional) | **Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Approver:** Board of Directors, every year | **Status:** Draft, not approved | **Version:** 0.2 | **Date:** 2026-12-24

**Sits under:** Access Control Policy, rule AC-13

## Purpose

This check catches staff who change jobs and keep their old access (privilege creep), and leavers whose access was never removed.

## How it works

Every working day, a script compares three lists:

1. **HR list:** who works here, and in what job.
2. **Role matrix:** what access each job should have.
3. **Live accounts:** what access each person has today.

If all three match, nothing happens. If they don't, the script raises an exception and a person deals with it.

## The rules

| # | Rule | NYDFS 500 | NIST 800-53 |
|---|---|---|---|
| UA-01 | The check runs every working day on core banking, wires, the general ledger and admin accounts. | 500.7(a)(4) | AC-2 |
| UA-02 | Every job has an approved list of access in the role matrix. | 500.7(a)(1) | AC-6 |
| UA-03 | Access outside the role matrix is an exception. | 500.7(a)(1) | AC-6 |
| UA-04 | Every exception has an owner and a deadline. | 500.7(a)(4) | AC-2 |
| UA-05 | No one closes an exception on their own account. | 500.7(a)(1) | AC-5 |
| UA-06 | Business owners review the role matrix every year, and when a job changes. | 500.7(a)(4) | AC-2 |
| UA-07 | If the check does not run, IT tells the CISO the same day. | 500.7(a)(4) | AC-2 |
| UA-08 | Daily results are kept for 5 years. | 500.17(b)(3) | AU-11 |

## What it looks for, and how fast we fix it

| Exception | Action | Deadline |
|---|---|---|
| One person can create and approve the same wire | Remove one right. Tell the CISO | Same day |
| Someone who left still has access | Turn it off. Check if it was used | Same day |
| Admin access that was never approved | Turn it off. Tell the CISO | Same day |
| Someone moved job and kept old access | Remove the old access | Same day |
| Any other access outside the role matrix | Manager approves it in writing, or IT removes it | 2 working days |
| Account with no owner | Turn it off | 2 working days |
| Account not used for 60 days | Turn it off | 5 working days |

Extra access a manager approves has an end date, 90 days at most. The script flags it again when it ends. Admin access is different: it ends after 4 hours at most (AC-20).

## Role matrix (sample)

| Job | Open accounts | Create wire | Approve wire | Post to ledger | Reconcile ledger | Manage users |
|---|---|---|---|---|---|---|
| Teller | No | No | No | No | No | No |
| Branch banker | Yes | No | No | No | No | No |
| Wire clerk | No | **Yes** | No | No | No | No |
| Wire supervisor | No | No | **Yes** | No | No | No |
| Accountant | No | No | No | **Yes** | No | No |
| Finance controller | No | No | No | No | **Yes** | No |
| IT admin | No | No | No | No | No | **Yes** |

## Who does what

| Role | Job |
|---|---|
| HR | Updates the staff list the same day a job changes |
| IT | Runs the check and removes access |
| Managers | Approve or reject extra access |
| CISO | Gets same-day alerts and a monthly summary |
| Technology Risk Officer | Checks a sample every month, including IT's own accounts |

## How we measure it

| Measure | Target |
|---|---|
| Working days the check ran | 100% |
| Exceptions closed on time | 100% |
| Staff with access outside the role matrix and no approval | 0 past deadline |

## What this does not replace

Managers still review access every quarter or every year (AC-06, AC-07). The daily check finds access that breaks the role matrix. It cannot tell if the matrix itself is wrong.
