# Harbor Point Community Bank: Technology Risk Lab

> Fictional bank. Lab simulation. All data is made up, and the problems in the test data were planted. One person, Lanre Oluokun, played every role. No document has been approved or signed.

Harbor Point is a New York bank with 6 branches, about 180 staff and $1.5B in assets. Its 2026 NYDFS exam found weak access controls and an out-of-date risk assessment. This repo sets the bank's rules, ranks its risks and tests its controls.

**Short on time? Read the [board report](08-board-report/board-report.md).**

![Heat map of the 20 technology risks today: 18 high, 2 medium, none critical](images/risk-heat-map.png)

## Findings so far

- **The bank cannot certify NYDFS compliance for 2026.** It met 2 of 16 sections, partly met 7 and did not meet 7. It must file an Acknowledgment of Noncompliance by April 15, 2027. [Gap assessment](07-gap-assessment/nydfs-500-gap-assessment.md)
- **20 technology risks:** 18 high, 2 medium. Each has an owner, a decision and a due date.
- **Leavers keep access.** 3 of 8 still had access to core banking after their last day. One account was used after the person left. [Test 01](05-control-tests/test-01-leaver-access.md)
- **One person can send a wire alone.** A supervisor created and approved 3 wires, all just under the $5,000 confirmation limit. [Test 02](05-control-tests/test-02-wire-two-person-rule.md)
- **System changes go live without checks.** 5 of 8 broke a rule. One developer changed the wire system with no approval. [Test 03](05-control-tests/test-03-system-changes.md)
- **Critical patches are late.** Only 2 of 6 critical findings were fixed on time. A flaw on the wire system was still open after 25 days. [Test 04](05-control-tests/test-04-patch-deadlines.md)
- **The core banking vendor is too slow to recover.** The bank needs 4 hours. The vendor promises 8, and its last test took 11. The risk acceptance is on hold until the vendor passes a new test. [RA-02](04-risk-decisions/ra-02-core-processor-recovery.md)

## Follow one risk

One employee can create and approve the same wire.

1. [Risk appetite](01-profile-and-appetite/risk-appetite.md): zero tolerance.
2. [Access control policy](02-policies/access-control-policy.md): rule AC-01 requires two people.
3. [Risk register](03-risk-register/risk-register.md): R01, score 15, high.
4. [Test 02](05-control-tests/test-02-wire-two-person-rule.md): the control failed.
5. Fix: a system block, due January 29, 2027.

## Contents

| Folder | What is in it |
|---|---|
| [01-profile-and-appetite](01-profile-and-appetite) | Bank profile, risk appetite, business impact analysis |
| [02-policies](02-policies) | Access control, daily access audit, vendor risk, vulnerability management, incident response, wire fraud monitoring, change management |
| [03-risk-register](03-risk-register) | 20 risks, as a page and as a CSV |
| [04-risk-decisions](04-risk-decisions) | Two risk acceptance memos and a vendor review |
| [05-control-tests](05-control-tests) | Four control tests with their data |
| [06-privacy](06-privacy) | Privacy assessment of the software that monitors staff computers |
| [07-gap-assessment](07-gap-assessment) | NYDFS 500, section by section, with a fix plan |
| [08-board-report](08-board-report) | One-page report to the board, with three decisions |
| [09-recovery-plan](09-recovery-plan) | What the bank does if the core system fails or the main office closes |
| [10-dollar-estimates](10-dollar-estimates) | What three of the top risks could cost each year |
| [11-internal-audit](11-internal-audit) | Who checks the bank, the branch audit, and mistakes found in these files |
| [12-vendor-side-case](12-vendor-side-case) | A separate fictional SaaS firm: the leaver risk, seen from the vendor's side |
| [FRAMEWORK.md](FRAMEWORK.md) | Frameworks, method and scoring |

## Not done yet

- Board approval. Every document is a draft
- A real branch audit. Only the plan is written
- Retests after the fixes
- Anti-money-laundering monitoring (NYDFS Part 504)
