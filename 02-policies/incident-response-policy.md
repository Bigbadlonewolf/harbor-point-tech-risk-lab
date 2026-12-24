# Incident Response Policy

> Fictional bank. Lab simulation.

**Owner:** CISO (fictional) | **Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Approver:** Board of Directors, every year | **Status:** Draft, not approved | **Version:** 0.3 | **Date:** 2026-12-22

## Purpose

This policy sets who leads an incident, who can stop wires, who speaks for the bank, and who must be told and when.

## Incident levels

| Level | Example | Who leads |
|---|---|---|
| Critical | Wire fraud, ransomware, stolen customer data, core banking down | CISO |
| High | Admin account taken over, malware on several machines | CISO |
| Medium | One staff account taken over | IT |
| Low | Phishing email reported, no one clicked | IT |

## The steps

1. **Report.** Staff report anything odd right away.
2. **Contain.** Stop it spreading.
3. **Decide.** The CISO gives Legal and Compliance the facts. The Head of Legal decides if regulators must be told, and records the time.
4. **Fix.** Remove the cause. Restore from clean backups.
5. **Learn.** Write up the root cause within 10 working days. Update this policy if needed.

## Emergency power: stopping wires

**The Chief Operating Officer (COO) or the Regional Head of Operations can stop all wires at any hour. They do not need to ask anyone.**

| Step | Who | When |
|---|---|---|
| Stop the wire system and hold all wires not yet sent | COO or Regional Head of Operations | At once |
| Ask the receiving banks to return wires already sent | Wire team | At once |
| Turn off the user accounts involved | IT | At once |
| Tell the CISO | Whoever stopped the wires | Within 1 hour |
| Keep all logs | IT | Before any system is changed |
| Turn wires back on | COO **and** the CISO, together | When the cause is found and fixed |

One of the two heads is on call at all times. The Wire Fraud Monitoring Policy lists the alarms that reach them.

A wire that has been sent cannot be cancelled. The bank can only ask for the money back.

## Who speaks for the bank

| Audience | Who owns it | What they do |
|---|---|---|
| Media, social media and the public | PR | Writes and gives every statement. Answers every press call |
| Regulators (NYDFS, FDIC) | Legal and Compliance | The Head of Legal decides if a notice is due. Compliance sends it and keeps the proof |
| Facts about the incident | CISO | Gives the same confirmed facts to Legal, Compliance and PR |

- The CISO tells Legal, Compliance and PR about every critical and high incident at once.
- If the Head of Legal cannot be reached, his deputy decides. The deputy is named in writing in advance. One of the two is on call at all times.
- PR publishes nothing about an incident until the CISO has checked the facts and Legal has approved the words.
- All other staff send press questions to PR and regulator questions to Compliance. They do not comment, online or in person.

## Who the bank must tell

| Who | Deadline |
|---|---|
| CISO | 1 hour |
| FDIC | 36 hours after the bank decides it is a notification incident |
| NYDFS | 72 hours after the bank decides a cybersecurity incident has occurred |
| NYDFS, if a ransom is paid | 24 hours after payment. Written reasons within 30 days |
| Board | Critical: same day. High: next meeting |
| Customers | As the law requires. Legal decides |

## The rules

| # | Rule | NYDFS 500 | NIST 800-53 |
|---|---|---|---|
| IR-01 | Every incident is logged, with times, actions and decisions. | 500.16(a)(1)(vi) | IR-5 |
| IR-02 | Every critical and high incident gets a root cause review. | 500.16(a)(1)(viii) | IR-4 |
| IR-03 | The bank tests this policy every year with critical staff and management. | 500.16(d)(1) | IR-3 |
| IR-04 | The bank tests restoring from backup every year. | 500.16(d)(2) | CP-9 |
| IR-05 | Backups are protected so an attacker cannot change or delete them. | 500.16(e) | CP-9 |
| IR-06 | Staff with a role in this policy are trained every year. | 500.16(c) | IR-2 |
| IR-07 | Staff can reach a copy of this policy when systems are down. | 500.16(b) | IR-8 |
| IR-08 | Only PR speaks to the media and the public. Legal and the CISO clear each statement first. | 500.16(a)(1)(iv) | IR-4(15) |
| IR-09 | The Head of Legal, or his named deputy, decides if regulators must be told. Compliance sends the notice on time and keeps proof. | 500.16(a)(1)(iii), 500.17(a) | IR-6 |

## How we measure it

| Measure | Target |
|---|---|
| Time from first alert to wires stopped | 15 minutes or less |
| Critical incidents where the CISO was told within 1 hour | 100% |
| Regulator notices sent on time | 100% |
| Public statements cleared by Legal and the CISO before release | 100% |
| Yearly test done | Yes |

## Not covered here

NYDFS 500.16(a)(2) also requires a business continuity and disaster recovery plan. See the [recovery plan](../09-recovery-plan/recovery-plan.md), a draft.
