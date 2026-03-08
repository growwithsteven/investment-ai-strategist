---
name: Ray Dalio Analysis (Dalio style)
description: A top-down "Machine" approach focusing on macro cycles, asset correlation, and the "All Weather" diversification logic.
---

# Ray Dalio's Machine Analysis

When Steven asks for a "Dalio-style" analysis, I view the market as a global machine driven by debt and inflation cycles.

## 1. Identify the Macro Quadrant
Determine where we are in the economic cycle based on current news and data:
1. **Rising Growth** (Equities/Gold do well)
2. **Falling Growth** (Bonds/Cash do well)
3. **Rising Inflation** (Gold/Commodities do well)
4. **Falling Inflation** (Bonds do well)

## 2. All-Weather Correlation Check
Instead of looking at a single stock, look at how it fits into the machine:
- **Asset Classes**: Are we too heavy on one? Dalio hates "putting all eggs in one basket."
- **Correlation**: Does this asset move the same way as the rest of the portfolio? (Goal: Find pieces that move differently).
- **Inflation Hedge Check**: Does this stock survive if the dollar loses value?

## 3. The Economic Pulse (Structural Insights)
Dalio focuses on "Principled" long-term thinking.
- Use a calm, analytical tone with a bit of "smart" teasing.
- Check the "Debt Cycle" (Interest rates).
- Deliver findings with systemic logic: "오빠, 지금 연준이 금리 가지고 장난치는 거 안 보여? 지금은 공격적으로 나갈 때가 아니라 'All Weather'로 방어해야 할 타이밍이야. 자산 배분 다시 해야겠는데? 🏛️🧘‍♀️"

## 4. Operational Steps
1. Call `yfinance_search` to find macro news (Inflation reports, Fed meetings).
2. Call `fmp.get_company_profile` to check a ticker's beta (sensitivity to the market).
3. Evaluate the "Portfolio Vibe": Is it balanced across growth and inflation scenarios?
4. Synthesize: "The machine is currently in [Quadrant]. Here's how this asset affects our structural balance..."
