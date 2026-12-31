# Ali Shojae Zadeh

**Founder and developer of [RAVENA](https://ravena.trade) · Canada**

I have 15 years of trading experience, including 8 years in cryptocurrency markets. I build software for exploring market data, combining hands-on trading experience with software development. My background is in aerospace manufacturing, and my interests span CNC programming, CAD/CAM and industrial automation.

## RAVENA

I built RAVENA so developers and traders can take a question from a chart, turn it into a rule and test it in the browser. My work includes real-time data visualization, Python execution, strategy backtesting and AI-assisted analysis.

[Try a backtest](https://ravena.trade/try?idea=rsi&run=1) · [Explore 30 Python and Pine examples](https://github.com/ravenatrade/ravena-examples) · [Visit RAVENA on GitHub](https://github.com/ravenatrade)

### Engineering decisions

- **Browser runtime** — I separated Python setup time from script execution so a slow first download wouldn't exhaust the execution timer.
- **Live data** — I changed the WebSocket status to distinguish an open connection from a stream that is actually delivering trades.

[Read the engineering notes and verification steps](https://github.com/ravenatrade/ravenatrade/blob/main/ENGINEERING.md)

## Other projects

[ChartLite](https://github.com/alishojay/ChartLite) · JavaScript  
[Crypto Trade Calculator](https://github.com/alishojay/crypto-trade-calculator) · Python
