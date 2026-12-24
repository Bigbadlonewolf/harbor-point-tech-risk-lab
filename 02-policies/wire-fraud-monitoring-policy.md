# Wire Fraud Monitoring Policy

> Fictional bank. Lab simulation.

**Owner:** Chief Operating Officer (COO) (fictional) | **Author:** Lanre Oluokun, Technology Risk Officer (lab role) | **Approver:** Board of Directors, every year | **Status:** Draft, not approved | **Version:** 0.3 | **Date:** 2026-12-24

**Sits under:** Access Control Policy, rule AC-15

## Purpose

This policy sets how the bank checks wires for fraud before they leave. Once a wire is sent, the bank can only ask for the money back.

## How it works

**Not live yet.** The bank has not bought the AI system. It is due by June 30, 2027. This page describes how it will work.

1. **Time lock.** Wires go out only from 8 a.m. to 6 p.m. on business days. Requests made at other times wait.
2. **AI score.** Every wire gets a fraud score before it goes.
3. **Hold.** A high score holds the wire.
4. **Human review.** A trained reviewer releases or rejects it.
5. **Alarm.** Signs of an attack go to the COO or the Regional Head of Operations, whoever is on call, day or night.

Harbor Point will buy the AI system from a vendor. It will not build it.

## Wires customers start in the app

Staff do not check every app wire. MFA and the AI score do that job. Only odd-looking wires are held.

| Wire | What happens |
|---|---|
| Up to $2,500 in any 24 hours | Customer logs in with MFA. It goes |
| Over $2,500 in any 24 hours, no higher limit | The app blocks it. The customer can send it at a branch |
| Over $2,500 in any 24 hours, with a higher limit | MFA again, on a screen that shows the amount and the payee. It goes |
| High AI score, any amount | Held. The fraud reviewer calls the number on file |
| Phone number, password or device changed in the last 72 hours | Held. If the phone number changed, the reviewer calls the old number or asks for photo ID at a branch |

- The fraud reviewer works in central operations, not in a branch.
- The customer agreement says the bank can hold a wire to check it.
- **What can still go wrong:** a thief who beats MFA and looks normal to the AI will get through. This is risk R19.

## Asking for a higher limit

The limit counts all app wires in any 24 hours, not each wire.

1. The customer asks at a branch, in person, with photo ID. Not in the app and not by phone.
2. The customer signs the higher limit form.
3. The new limit starts after 24 hours. The most it can be is $10,000 in any 24 hours.
4. The bank tells the customer by letter and by text to the number on file.
5. The bank reviews every higher limit once a year.

**The form says the customer:**

- Asked for the higher limit and understands the risk.
- Agrees to the bank's security steps for app wires.
- Is responsible for wires they send themselves, including to a wrong person.
- Will tell the bank at once if their phone or login is lost or stolen.
- Keeps every right the law gives them.

**The form does not say** the customer pays for every loss. New York law (UCC 4-A-204) does not let the bank sign away its duty to refund wires it cannot hold the customer to. Legal approves the form before it is used.

## What the AI looks for

- A new payee
- An amount that is unusual for the customer
- An odd time or place
- Many wires in a short time
- Payee details changed just before sending

## The rules

| # | Rule | NYDFS 500 | NIST 800-53 |
|---|---|---|---|
| WF-01 | The system blocks any wire outside 8 a.m. to 6 p.m. on business days. | None. Bank internal control | AC-3 |
| WF-02 | Every wire is scored before it goes. | 500.14(a)(1) | SI-4 |
| WF-03 | The AI can hold a wire. It can never release one. | None. Bank internal control | AC-3 |
| WF-04 | The reviewer is not the initiator or the verifier of that wire. | 500.7(a)(1) | AC-5 |
| WF-05 | The reviewer writes down the reason for every decision. | 500.6 | AU-6 |
| WF-06 | If the AI is down, a human reviews every wire before it goes. | None. Bank internal control | SI-17 |
| WF-07 | Only the COO and the CISO together can change the time lock or the hold score. | 500.7(a)(1) | AC-5, CM-3 |
| WF-08 | App wires follow the table above. | 500.12, 500.14(a)(1) | IA-2, SI-4 |

## What sets off the alarm

| Event | Who is told |
|---|---|
| Staff try to release a wire outside hours | COO or Regional Head of Operations, whoever is on call, at once |
| 5 or more high scores within 30 minutes | COO or Regional Head of Operations, whoever is on call, at once |
| The AI system stops working | IT and the COO, at once |

The person on call then follows the Incident Response Policy and can stop all wires.

## What the vendor must do

The vendor is **critical** under the Vendor Risk Policy. The contract also says the vendor must:

- Show the reasons behind each score.
- Let the bank test the system on its own past wires before it goes live.
- Tell the bank before it changes the model.
- Not train on the bank's customer data without written permission.

## Checking the AI and the people

Every month, the Technology Risk Officer checks:

- A sample of wires the AI passed. Did it miss fraud?
- A sample of holds. Were there too many false alarms?
- A sample of reviewer decisions. Did the reviewer give a real reason?

## How we measure it

| Measure | Target |
|---|---|
| Wires sent outside hours | 0 |
| Held wires reviewed the same business day | 100% |
| Held wires released with no written reason | 0 |
| Fraud the AI missed | Reported to the board every quarter |

## Not covered here

Anti-money-laundering monitoring (NYDFS Part 504). It is not written yet.
