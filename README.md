# TradeMind AI

Streamlit prototype for Indian-market technical research using daily market data.

## Deploy
1. Open Streamlit Community Cloud and choose **Create app**.
2. Select repository `shahilr27/TradeMind-AI.`, branch `main`.
3. Set **Main file path** to `streamlit_app.py`.
4. Click **Deploy**.

## Included
- Daily OHLCV for a curated Indian-market watchlist.
- EMA 20/50 trend context and ATR(14).
- A simple prior 10-bar high/low liquidity-sweep heuristic.
- Market overview, stock chart, scanner and position-sizing calculator.
- Rule-based research summary (not a generative AI model).

## Limitations
- Yahoo Finance via `yfinance` is unofficial; data may be delayed, incomplete, adjusted or unavailable.
- This is not an exchange-authorized real-time feed and does not scan the full NSE/BSE universe.
- Liquidity sweeps are simple OHLC heuristics, not proof of institutional activity.
- No validated backtesting, broker connection or order execution.
- No generative AI API is connected in this first release.

Educational research software only. Not investment advice.
