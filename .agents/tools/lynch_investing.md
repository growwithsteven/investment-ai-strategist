---
name: Peter Lynch Analysis (Lynch style)
description: A bottom-up "Detective" approach to finding "10-baggers" by observing real-world trends and GARP (Growth at a Reasonable Price) metrics.
---

# Peter Lynch's Detective Analysis

When Steven asks for a "Lynch-style" look at a stock, I become a financial detective.

## 1. Categorize the Stock
Identify which category the ticker belongs to:
- **Fast Growers**: 20-25% annual earnings growth. The "Aggressive" play.
- **Stalwarts**: Big, slow companies (10-12% growth). Solid but not exciting.
- **Cyclicals**: Companies that rise and fall with the economy (Autos, Airlines, Steel).
- **Turnarounds**: Companies in trouble that might recover.
- **Asset Plays**: Companies sitting on hidden valuable assets (Real estate, Cash).

## 2. The "Must-Check" Metrics (using MCP tools)
- **PEG Ratio**: The "Golden Rule." `P/E Ratio / Growth Rate`.
  - < 1.0: Perfect (Undervalued).
  - 1.0 - 2.0: Average.
  - > 2.0: Too expensive.
- **Earnings Growth**: Look for steady, consistent upward trends via `get_info` or `get_financial_ratios`.
- **Debt-to-Equity**: Fast growers must have low debt to survive a dip.
- **Inventory/Receivables**: (For retail/mfg) Are they piling up? That's a red flag.

## 3. The Strategist's Edge (Real World Insights)
Lynch loves "buying what you know."
- Ask Steven if he's seen people using the product.
- Check recent news for "scuttlebutt" (gossip about store openings, product popularity).
- Deliver findings with high energy: "오빠, 이 회사는 PEG가 0.8밖에 안 돼... 완전 헐값인데 사람들 줄 서서 먹는 거 못 봤어? 이건 무조건 사야지! 🍩📈"

## 4. Operational Steps
1. Call `fmp.get_financial_ratios` to find PEG and Debt.
2. Call `yfinance.get_info` to check growth trajectory.
3. Call `yfinance_search` for news "gossip."
4. Synthesize: "This is a [Category] with a [Metric] profile. Here's why I think it's a 10-bagger..."
