# Change Management Policy

> Fictional bank. Lab simulation.

**Owner:** CISO (fictional) | **Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Approver:** Board of Directors, every year | **Status:** Draft, not approved | **Version:** 0.1 | **Date:** 2026-12-22

## Purpose

This policy sets how a change to a bank system is approved, tested and released. It answers [Control Test 03](../05-control-tests/test-03-system-changes.md), where 5 of 8 changes failed.

A change is anything that alters a bank system: an update, a patch, new code or a new setting.

## The rules

| # | Rule | NYDFS 500 | NIST 800-53 |
|---|---|---|---|
| CH-01 | Every change is logged before work starts. | 500.3(f), (i) | CM-3 |
| CH-02 | A normal change is approved in writing before it goes live. | 500.3(f), (i) | CM-3 |
| CH-03 | An emergency change can go live first. It is approved within 2 business days. | 500.3(f), (i) | CM-3 |
| CH-04 | The person who built a change does not approve or release it. The release tool blocks it. | 500.7(a)(1) | AC-5, CM-5 |
| CH-05 | Every change is tested before it goes live, and the result is kept. | 500.3(i), 500.8(a) | CM-3(2), CM-4 |
| CH-06 | Every change has a written way to undo it. | 500.3(f), (i) | CM-3 |
| CH-07 | Developers cannot release to live systems. | 500.7(a)(1) | AC-6, CM-5 |

## Who approves

| Change | Approver | Backup |
|---|---|---|
| Core banking or wires | Head of IT **and** Chief Operating Officer (COO) | CISO |
| Everything else | Head of IT | CISO |

An emergency is an outage, an attack, or a security fix that cannot wait.

## If a change breaks the rules

1. Save the code and logs.
2. Undo the change, unless it fixes a security hole. The person who made it does not undo it.
3. Check what was done in the system while it was live.
4. Tell the CISO the same day if it touched core banking or wires.

## How we measure it

| Measure | Target |
|---|---|
| Changes live with no approval | 0 |
| Changes built and released by the same person | 0 |
| Emergency changes approved within 2 business days | 100% |
| Changes with a test result on file | 100% |
