# Access Control Policy

> Fictional bank. Lab simulation.

**Owner:** CISO (fictional) | **Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Approver:** Board of Directors, every year | **Status:** Draft, not approved | **Version:** 0.4 | **Date:** 2026-12-24

## Purpose

This policy sets who can use the bank's systems, what they can do, and when their access ends. It answers the 2026 NYDFS exam finding on weak access controls.

## Who it covers

All staff, contractors and vendors. All bank systems, including those run by vendors.

## The rules

| # | Rule | NYDFS 500 | NIST 800-53 |
|---|---|---|---|
| AC-01 | Every wire started by staff, at any amount, needs one initiator and a different verifier (approver). No employee can do both on the same wire. The system must block it. | 500.7(a)(1) | AC-5 |
| AC-02 | Staff get only the access their job needs. Their manager approves it in writing. | 500.7(a)(1) | AC-2, AC-6 |
| AC-03 | No one approves their own access. | 500.7(a)(1) | AC-5 |
| AC-04 | Everyone uses MFA on every bank system. | 500.12(a) | IA-2 |
| AC-05 | Admin access is used only for admin work. | 500.7(a)(2), (a)(3) | AC-6 |
| AC-06 | Admin and wire access is reviewed every quarter. | 500.7(a)(4) | AC-2 |
| AC-07 | All other access is reviewed every year. | 500.7(a)(4) | AC-2 |
| AC-08 | Access that is no longer needed is removed within 5 working days of the review. | 500.7(a)(4) | AC-2 |
| AC-09 | When someone changes job, old access is removed on the day they move. | 500.7(a)(1) | PS-5 |
| AC-10 | When someone leaves, access is removed on time. See the table below. | 500.7(a)(6) | PS-4 |
| AC-11 | Remote control tools are off unless IT has approved and secured them. | 500.7(a)(5) | AC-17 |
| AC-12 | Passwords follow the bank's written password standard. | 500.7(b) | IA-5 |
| AC-13 | User access is checked against job role every working day. See the Daily User Access Audit Policy. | 500.7(a)(4) | AC-2, AC-6 |
| AC-14 | A wire over $5,000 started by staff is not released until the customer confirms it. See the table below. | None. Bank internal control | AC-3 |
| AC-15 | Wires go out only from 8 a.m. to 6 p.m. on business days, and are scored for fraud first. See the Wire Fraud Monitoring Policy. | 500.14(a)(1) | AC-3, SI-4 |
| AC-16 | Staff rotate to a different role inside their department every 6 months. The old access is removed the same day (AC-09). | 500.7(a)(1) | AC-5, AT-3 |
| AC-17 | Every bank computer runs data loss prevention (DLP). It blocks customer data going to unapproved websites, AI tools and email. | 500.14(a)(1) | SC-7, SI-4 |
| AC-18 | Every transaction posted by staff is called over by 10 a.m. the next business day. | None. Bank internal control | AC-5, AU-6 |
| AC-19 | No shared accounts. Every person uses their own login. The one exception is the sealed emergency account below. | 500.7(a)(1) | IA-2, AC-2 |
| AC-20 | No one has admin access all the time. A user asks for it, someone else approves it, and it ends by itself after 4 hours at most. Everything done in that time is logged. | 500.7(a)(2), (a)(3) | AC-2, AC-6 |

**Law or bank rule?** The law says staff get only the access their job needs. It does not say two people must handle every wire. The two-person rule (AC-01) is the bank's own way to meet it.

## Admin access for a limited time (AC-20)

This is called just-in-time (JIT) access. **It is not set up yet.**

- **Why:** a stolen login is worth much less if it has no admin access most of the time.
- **Longer jobs:** the user asks again, and someone approves again.
- **Keeping it running:** the JIT system has a backup copy, tested regularly.
- **If both fail:** the bank has one sealed emergency account. Without it, nobody could get in to fix the problem.

**The emergency account:**

1. It is used only when JIT is down.
2. Two people must open it together.
3. Any login alerts the CISO at once.
4. The password is changed after every use, and the use is reviewed.

## Daily call-over (AC-18)

Call-over means checking each transaction in the system against its source document. Some US banks call it daily transaction review.

- **What:** every wire, cash and ledger entry staff posted the day before.
- **Sort:** group the tickets by the ID of the person who processed them, in number order. A gap in the numbers means a ticket is missing.
- **Share:** give the groups out at random across all trained staff. No one calls over their own ID, and no one knows in advance whose work they will get.
- **Register:** each person signs to take a group and signs again to return it.
- **Who:** someone who did not initiate, verify or review that transaction.
- **Check:** amount, account, payee, date, signatures and, for wires over $5,000, proof the customer confirmed.
- **If something does not match:** tell the branch manager at once. For a wire, tell the Chief Operating Officer (COO) at once so the bank can ask for the money back.
- **Re-check:** a supervisor picks a random sample of finished call-overs and checks them again.
- **Record:** the checker signs and dates the list. The bank keeps it for 5 years.

Call-over finds a problem after it happens. It does not stop it.

## Role rotation (AC-16)

- The person leaving a role writes or updates the runbook before they move.
- They work side by side with the new person for 2 weeks. They keep no old access after the move.
- No one moves straight from creating wires to approving them. They do another role first.
- A role that needs a special skill can skip a rotation if a trained backup is named. The CISO approves it.

## Data loss prevention (AC-17)

- It covers every bank computer, in the office and at home.
- It looks for account numbers, Social Security numbers, credit reports and customer lists. A name or address counts only when it appears with one of these.
- It records only the blocked item. A trained security person can open it after Compliance approves. It is deleted after 90 days, unless Compliance approves longer in writing for an open investigation.
- The [privacy assessment](../06-privacy/dlp-privacy-assessment.md) explains these limits.
- It runs in watch-only mode for 30 days. Then it blocks.
- Staff are told in writing that the bank monitors their computers.
- Staff get one approved AI tool, so they do not need the public ones.

## Confirming a wire over $5,000 started by staff

Wires a customer starts in the app follow the Wire Fraud Monitoring Policy.

The verifier confirms with the customer and records how, when and by whom.

| Method | Accepted? |
|---|---|
| Phone call to the number already on file | Yes |
| Customer comes to a branch with valid photo ID | Yes |
| Email | Only together with one of the two above |

Never use a phone number that came with the wire request.

## When someone leaves

| Who | Access is removed |
|---|---|
| Anyone the bank fires or lays off | Before they are told |
| Admin or wire user, when the bank ends the job | Before they are told |
| Admin or wire user who resigns | Admin and wire rights: the same day they give notice. Everything else: end of last working day |
| Everyone else who resigns | End of last working day |

HR gives IT the time of the meeting in advance. IT confirms to HR in writing that access is off before the meeting starts.

## Exceptions

- **AC-01:** no exceptions. Zero tolerance.
- **AC-04 for admin accounts:** no exceptions. Zero tolerance.
- **AC-04 for everyone else:** only if the CISO approves an equal or stronger control in writing. Reviewed every year.
- **All other rules:** follow the risk acceptance table in the Risk Appetite Statement.

## Who does what

| Role | Job |
|---|---|
| Managers | Approve and review their team's access |
| HR | Tells IT about joiners, movers and leavers |
| IT | Gives and removes access |
| CISO | Owns this policy. Reports results to the board |
| Technology Risk Officer | Tests the rules |

## How we measure it

| Measure | Target |
|---|---|
| Employees who can both create and approve the same wire | 0 |
| Admin accounts without MFA | 0 |
| Leavers whose access was removed on time | 100% |
| Quarterly reviews finished on time | 100% |
| Daily call-overs finished by 10 a.m. | 100% |
