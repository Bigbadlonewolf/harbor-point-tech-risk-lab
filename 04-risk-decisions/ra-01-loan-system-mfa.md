# Risk Acceptance RA-01: Loan system without MFA

> Fictional bank. Lab simulation.

**Risk:** R17 | **Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Status:** Draft, not signed | **Version:** 0.1 | **Date:** 2026-12-21 | **Expires:** 2027-12-20

## The decision we need

Accept this risk until December 20, 2027, on one condition: all access to the loan system goes through a gateway that requires MFA.

## The problem

The old loan system cannot use MFA. A stolen password is enough to get in. The system holds customer loan data. Its replacement is 12 months away.

## The choices

| Choice | Result |
|---|---|
| Turn the system off now | Lending stops. Not realistic |
| Do nothing | Breaks NYDFS 500.12 and our own rule AC-04 |
| **Put an MFA gateway in front of it** | **Chosen.** Every person passes MFA before they reach the system |
| Allow only certain office computers | Not chosen. It proves which computer it is, not which person |

## The stand-in control

1. Everyone uses the gateway: staff, admins and the vendor. No exceptions.
2. The gateway asks for MFA at every login.
3. The network blocks every other way in. Without this, people can go around the gateway.
4. The gateway logs who got in and when. IT reviews the log every week.

**Live by:** January 29, 2027. **The acceptance starts only when a test shows the direct way in is blocked.**

## The score

| | Likelihood | Impact | Score |
|---|---|---|---|
| Today | 3 | 3 | 9 Medium |
| With the gateway | 2 | 3 | 6 Medium |
| New system in place | 1 | 3 | 3 Low |

## What is still at risk

- A thief who beats MFA can still get in.
- If the gateway fails, staff cannot reach the loan system. They use paper forms until it is back.
- The old system may stop getting security fixes. IT checks every month.

## Effect on the NYDFS filing

This gap was open during 2026, and no CISO approval was on file. It must be listed in the Acknowledgment of Noncompliance due April 15, 2027.

## This acceptance ends early if

- The gateway is bypassed or turned off.
- The system is breached.
- The replacement slips past December 20, 2027. The risk then comes back for a new decision.

## Sign-off

| Role | Why they sign | Name | Date |
|---|---|---|---|
| Head of Lending | Owns the risk | Not signed | |
| Technology Risk Officer | Needed for a Medium risk | Not signed | |
| CISO | NYDFS 500.12(b) needs written approval of a control in place of MFA | Not signed | |
