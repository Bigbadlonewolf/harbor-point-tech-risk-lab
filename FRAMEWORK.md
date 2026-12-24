# Frameworks and Method

> Fictional bank. Lab simulation.

**Author:** Lanre Oluokun | **Version:** 0.3 | **Date:** 2026-12-24

## Frameworks

| Framework | Used for |
|---|---|
| 23 NYCRR 500 (NYDFS) | The law the bank must follow. It wins if another framework disagrees |
| NIST CSF 2.0 | Organizing the program |
| NIST IR 8286 Rev. 1 | Writing and reporting risks |
| NIST SP 800-53 Rev. 5 | Control detail and testing |
| FAIR | Dollar estimates for three top risks |

## Method

1. Set the rules: bank profile, risk appetite, business impact analysis, policies.
2. Find the risks: risk register.
3. Decide on each risk: mitigate, transfer, accept or avoid.
4. Test the controls and record what failed.
5. Measure the gaps against NYDFS 500.
6. Report to the board on one page.

## Scoring

Likelihood (1-5) x Impact (1-5) = 1 to 25. Each risk is scored before controls, today, and after the fix. The [risk appetite statement](01-profile-and-appetite/risk-appetite.md) defines each score and who can accept it.

## Document rules

- Every document has an owner or author, a date and a version.
- Every risk has an owner, a decision and a due date.
- The NYDFS column shows which section a rule supports. The exact rule, such as a deadline, is often the bank's own choice.
- A control counts as working only when there is evidence.

## Sources

- [23 NYCRR 500](https://www.dfs.ny.gov/cybersecurity/23-NYCRR-Part-500)
- [NYDFS annual filing](https://www.dfs.ny.gov/cybersecurity/submissions)
- [NIST IR 8286 Rev. 1](https://csrc.nist.gov/pubs/ir/8286/r1/final)
