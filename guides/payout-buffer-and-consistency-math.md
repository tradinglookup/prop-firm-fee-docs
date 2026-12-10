# Payout Buffer and Consistency Math

Verified data snapshot: **2026-12-08**.

Passing an evaluation does not mean every dollar of funded profit is immediately withdrawable. Most prop firms enforce consistency ratios, minimum winning-day counts, and per-request payout caps.

## Consistency Rule Formula

When a firm sets a maximum single-day share (for example, 30%, 40%, or 50%), your required total profit scales up if one outlier day exceeds that ratio:

```text
Required Total Profit = Largest Single-Day Profit / Max Allowed Single-Day Share
```

Example: A $2,000 single-day gain under a 40% consistency rule requires `$2,000 / 0.40 = $5,000` in total cumulative profit before the rule is satisfied.

## Verified Consistency Thresholds

| Firm | Account Scope | Max Single-Day Share | Applies At | Verified Date |
| :--- | :--- | ---: | :--- | :--- |
| Alpha Futures | Zero account | 40% | payout | 2026-12-08 |
| Aqua Futures | Flex challenge | 50% | evaluation | 2026-12-08 |
| DayTraders.com | Evaluation | 50% | evaluation | 2026-12-08 |
| DayTraders.com | PRO | 30% | funded | 2026-12-08 |
| FundedNext Futures | Flex challenge | 40% | evaluation | 2026-12-08 |
| Lucid Trading | LucidFlex evaluation | 40% | evaluation | 2026-10-19 |
| MyFundedFutures | Evaluation | 50% | evaluation | 2026-12-08 |
| Phidias | Fundamental and Premium funded | 30% | funded | 2026-12-08 |
| The Trading Pit (futures) | Instant | 20% | funded | 2026-12-08 |
| Topstep | Express Funded (consistency path) | 40% | payout | 2026-12-08 |

## Verified Payout Splits and Request Parameters

| Firm | Account Scope | Profit Split | Min Winning Days | Min Payout | Verified Date |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Alpha Futures | Standard account | 90% | 5 | $500.00 | 2026-12-08 |
| Alpha Futures | Zero account | 90% | 5 | $200.00 | 2026-12-08 |
| Aqua Futures | Flex funded | 90% | 5 | Not stated | 2026-12-08 |
| DayTraders.com | Sim funded | 100% | Not stated | Not stated | 2026-12-08 |
| Earn2Trade | LiveSim (Rise payout, non-US) | Not stated | Not stated | $100.00 | 2026-12-08 |
| FundedNext Futures | Flex | 95% | Not stated | Not stated | 2026-12-08 |
| Lucid Trading | LucidFlex funded | 90% | 5 | $500.00 | 2026-12-08 |
| MyFundedFutures | Builder sim funded (not Pro) | 80% | Not stated | Not stated | 2026-12-08 |
| MyFundedFutures | Rapid sim funded | 90% | Not stated | $500.00 | 2026-12-08 |
| OneUp Trader | Funded | 90% | Not stated | $1,000.00 | 2026-12-08 |

Info and education only, not financial advice.
