# Trailing vs EOD Drawdown

Verified data snapshot: **2026-12-08**.

Two prop accounts with the same stated dollar loss limit can behave completely differently in live trading depending on when the trailing threshold updates.

## How the Two Models Differ

1. **Intraday Trailing Drawdown (Unrealized High-Water Mark):** The loss floor moves up tick-by-tick with open unrealized profit. If a trade runs +$1,200 in open profit and reverses to close at +$200, the drawdown floor has already moved up by $1,200, consuming $1,000 of remaining room.
2. **End-of-Day (EOD) Trailing Drawdown (Closed Balance):** The loss floor updates once per session after market close based on settled closed equity. Intraday open-trade pullbacks do not permanently ratchet the floor upward.
3. **Static Drawdown:** The loss floor remains fixed at the starting threshold regardless of account highs.

## Verified Drawdown Rules Across Prop Firms

| Firm | Plan Scope | Drawdown Mode | Lock Above Start | Verified Date |
| :--- | :--- | :--- | :--- | :--- |
| Alpha Futures | All plans | End-of-day (EOD) | $0.00 | 2026-12-08 |
| Aqua Futures | Futures | End-of-day (EOD) | See firm rulebook | 2026-12-08 |
| Bulenox | End-of-day option | End-of-day (EOD) | See firm rulebook | 2026-12-08 |
| Bulenox | Trailing option | Intraday trailing | See firm rulebook | 2026-12-08 |
| DayTraders.com | EOD evaluation | End-of-day (EOD) | See firm rulebook | 2026-12-08 |
| Earn2Trade | Evaluation and LiveSim | End-of-day (EOD) | See firm rulebook | 2026-12-08 |
| Elite Trader Funding | EOD plan | End-of-day (EOD) | See firm rulebook | 2026-12-08 |
| FundedNext Futures | Flex | End-of-day (EOD) | $100.00 | 2026-12-08 |
| Lucid Trading | LucidFlex | End-of-day (EOD) | $100.00 | 2026-10-19 |
| MyFundedFutures | Builder and Pro | End-of-day (EOD) | See firm rulebook | 2026-12-08 |
| MyFundedFutures | Rapid evaluation | End-of-day (EOD) | See firm rulebook | 2026-12-08 |
| MyFundedFutures | Rapid funded | Intraday trailing | See firm rulebook | 2026-12-08 |

## Risk Sizing Implication

On an intraday trailing account, your effective usable buffer equals the stated drawdown minus your largest unrealized giveback. Scaling out of open profit or tightening trailing stops matters far more under intraday rules than under EOD rules.

Info and education only, not financial advice.
