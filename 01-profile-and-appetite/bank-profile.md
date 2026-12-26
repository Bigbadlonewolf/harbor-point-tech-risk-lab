# Bank Profile

> Fictional bank. Lab simulation. All figures are invented.

**Owner:** Lanre Oluokun, Technology Risk Officer (lab role) | **Version:** 0.1 draft | **Date:** 2026-12-21

## The bank

Harbor Point Community Bank is about 40 years old. It serves Brooklyn and Staten Island through 6 branches and about 180 staff. Its main office is in Brooklyn. It is a New York state-chartered bank. NYDFS is its state regulator and the FDIC is its federal regulator.

## The numbers

| Item | Amount |
|---|---|
| Total assets | $1.2B |
| Loans | $1.1B |
| Cash, securities and other | $400M |
| Total liabilities | $1.365B |
| Deposits | $1.25B |
| Borrowings and other | $115M |
| Equity | $135M (9% of assets) |
| Non-performing loans | $3.3M (0.3% of loans) |
| Gross annual revenue | $85M |

## What the bank must protect

| Asset | Why it matters |
|---|---|
| Core banking system (run by a vendor) | Holds every account and balance |
| Wire system | Moves money out of the bank |
| Online and mobile banking | How customers reach their money and send wires. The bank does not offer instant payments |
| Customer data | Protected by law |
| Admin accounts | Control everything above |

## If the main office is lost

There is no backup site today. This is the plan:

| Need | Where |
|---|---|
| Systems and data | Warm site in the cloud, in a region well away from New York. Data copied every 15 minutes or less |
| Staff | Work from home, or a rented recovery office in Manhattan outside the flood zones |
| Core banking | The vendor recovers it, by contract |

## Where NYDFS 500 puts this bank

- **Covered in full.** With 180 staff, $85M revenue and $1.2B assets, it is too large for the small-business exemption (500.19(a)).
- **Not Class A.** That needs $20M or more in New York revenue, plus over 2,000 staff or over $1B in revenue.

## Why this work started

The 2026 NYDFS exam found two problems:

1. Weak access controls.
2. An out-of-date risk assessment.

The next annual filing is due April 15, 2027. It covers calendar year 2026.
