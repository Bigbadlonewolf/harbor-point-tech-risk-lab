# Vendor Risk Policy

> Fictional bank. Lab simulation.

**Owner:** CISO (fictional) | **Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Approver:** Board of Directors, every year | **Status:** Draft, not approved | **Version:** 0.3 | **Date:** 2026-12-22

## Purpose

This policy sets the security terms vendors must meet. The bank stays responsible to its regulators for work a vendor does.

## Vendor tiers

| Tier | What it means | Example | Reviewed |
|---|---|---|---|
| Critical | The bank stops without it, or it holds a large amount of customer data | Core processor, AI wire fraud system | Every year |
| Important | It holds some customer data, or connects to bank systems | Payroll provider | Every 2 years |
| Low | No customer data and no connection | Office supplies | At renewal |

## The rules

| # | Rule | NYDFS 500 | NIST 800-53 |
|---|---|---|---|
| VR-01 | The bank keeps one list of all vendors, with a tier and an owner for each. | 500.11(a)(1) | SR-6 |
| VR-02 | No contract is signed until the risk review is done. | 500.11(a)(3) | SR-6 |
| VR-03 | Critical vendors give the bank an independent audit report (SOC 2 Type II or equal) every year. The bank reads it and records the problems. | 500.11(a)(3), (a)(4) | SA-9, SR-6 |
| VR-04 | Vendors use MFA to reach bank systems or customer data. | 500.11(b)(1) | IA-2 |
| VR-05 | Vendors encrypt customer data when it is stored and when it is sent. | 500.11(b)(2) | SC-8, SC-28 |
| VR-06 | Vendors report incidents on time. See the table below. | 500.11(b)(3) | IR-6, SR-8 |
| VR-07 | Vendors state in the contract that their security meets the bank's minimum rules. | 500.11(b)(4) | SA-9 |
| VR-08 | Vendors get only the access they need. It ends when the contract ends. | 500.7(a)(1) | AC-6, PS-7 |
| VR-09 | Every critical vendor has an exit plan. | None. Bank internal control | CP-2 |

## When a critical vendor must tell the bank

| Event | Deadline |
|---|---|
| Security incident that affects the bank or its data | As soon as possible, 24 hours at most |
| Outage of a critical service | As soon as possible, 1 hour at most |

The clock starts when the vendor finds the problem. The vendor contacts a named person at the bank, with a named backup.

**Why outages are faster:** the bank's own limits are 1 hour to tell the CISO and 4 hours to restore core banking.

## When the bank must tell its regulators

| Regulator | Deadline |
|---|---|
| FDIC | 36 hours after the bank decides it is a notification incident |
| NYDFS | 72 hours after the bank decides a cybersecurity incident has occurred |

The Head of Legal, or his named deputy, makes that decision without delay, using the CISO's facts, and records the time. Compliance sends the notice. See the Incident Response Policy (IR-09).

## What every critical vendor contract must have

- Incident and outage deadlines
- MFA and encryption
- The bank's right to audit
- Core banking restored within 4 hours, with 15 minutes of data lost at most
- Rules for the vendor's own vendors
- Return and deletion of bank data at the end

## If a vendor will not agree

Record it as a risk. Score it. Follow the risk acceptance table in the Risk Appetite Statement.

## How we measure it

| Measure | Target |
|---|---|
| Critical vendors reviewed in the last 12 months | 100% |
| Critical contracts with the 24-hour and 1-hour deadlines | 100% |
| Vendor incidents reported on time | 100% |
| Vendor accounts still active after the contract ended | 0 |

## Sources

- [23 NYCRR 500](https://www.dfs.ny.gov/cybersecurity/23-NYCRR-Part-500), sections 500.11 and 500.17
- [FDIC incident notification rule](https://www.fdic.gov/news/financial-institution-letters/2022/fil22012.html), 12 CFR 304 Subpart C
