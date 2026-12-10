# True Cost to Funded

Verified data snapshot: **2026-12-08**.

Headline evaluation fees rarely represent the full outlay required to trade a funded prop account. Many futures evaluations charge a separate activation fee once the trader passes, and monthly subscriptions rebill if the evaluation takes longer than 30 days.

## Core Formula

```text
True Cost to Funded = (Headline Evaluation Fee x Months to Pass) + Activation Fee + (Reset Fees x Resets)
```

For a clean single-pass baseline (one evaluation cycle, zero resets):

```text
Baseline True Cost = Headline Evaluation Fee + Activation Fee
```

## Verified Examples Where Activation Fees Increase Total Cost

| Firm | Plan | Account Size | Headline Fee | Activation Fee | Baseline True Cost | Activation Share | Billing | Verified Date |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | :--- | :--- |
| Apex Trader Funding | Intraday Trail 25K | $25K | $167.00 | $115.00 | $282.00 | 41% | One-time | 2026-10-19 |
| Bulenox | Qualification 100K | $100K | $215.00 | $248.00 | $463.00 | 54% | One-off (access valid 30 days) | 2026-12-08 |
| Earn2Trade | Gauntlet Mini 50K | $50K | $170.00 | $139.00 | $309.00 | 45% | Monthly | 2026-12-08 |
| Elite Trader Funding | 50K evaluation (firm's cost-calculator default) | $50K | $167.00 | $157.00 | $324.00 | 48% | Monthly | 2026-12-08 |
| DayTraders.com | 25K EOD evaluation | $25K | $80.00 | $5.00 | $85.00 | 6% | Monthly (rebills at the original price every 30 days) or Lifetime (one payment), buyer chooses | 2026-12-08 |
| Purdia Capital | 100k EOD Evaluation | $100K | $299.00 | $130.00 | $429.00 | 30% | Monthly (price shown 'for the first month') | 2026-11-13 |
| BluSky Trading | Launch 50K | $50K | $59.00 | $99.00 | $158.00 | 63% | Monthly | 2026-12-08 |
| Legends Trading | Apprentice 100K | $100K | $225.00 | $149.00 | $374.00 | 40% | Monthly | 2026-12-08 |
| Shark Futures | LITE | $25K | $53.00 | $67.00 | $120.00 | 56% | One-off (its terms add a 5% convenience fee at checkout) | 2026-12-06 |
| FunderPro Futures | Mid-Level | $50K | $89.00 | $129.00 | $218.00 | 59% | Monthly (renews every 30 days until passed or cancelled) | 2026-12-08 |

## Practical Takeaways

- Compare **Baseline True Cost** rather than the headline sticker price alone.
- On monthly subscriptions, passing in month two doubles the evaluation component before the activation fee is even due.
- Always verify whether the activation fee is a one-time payment or a recurring funded-stage data fee.

Info and education only, not financial advice.
