# Paper-trading scoreboard (rulebook v2.3)

Journal: 2254 verdicts, 23 trading days (2026-10-30 → 2026-12-02), 98 symbols. Updated 2026-12-02 23:24 UTC.

Each call is graded once its window has passed (entry = next open). 'Expected' is the rulebook's
stated probability; 'calibrated?' tests realized vs expected at 95% (binomial). The test treats calls as
independent, but calls from one date share one market path: a verdict rests on 20+ distinct call
dates, and fewer than that is shown as 'provisional'.

## ≥20% drawdown within 60 days

| Class | matured calls | call dates | realized | expected | calibrated? | mean excess vs SPY |
|---|---|---|---|---|---|---|
| BULLISH | 0 | 0 | – | – | – | – |
| NO_SIGNAL | 0 | 0 | – | – | – | – |
| BEARISH | 0 | 0 | – | – | – | – |

## ≥10% drop within 10 days

| Class | matured calls | call dates | realized | expected | calibrated? | mean excess vs SPY |
|---|---|---|---|---|---|---|
| BULLISH | 326 | 13 | 9.8% | 4.0% | NO (provisional, 13 dates) | +1.12% |
| NO_SIGNAL | 535 | 13 | 21.1% | 7.2% | NO (provisional, 13 dates) | +0.60% |
| BEARISH | 406 | 13 | 40.6% | 12.7% | NO (provisional, 13 dates) | +0.22% |

## 20-day excess return vs SPY by class (expected ≈ 0: the rulebook claims risk, not alpha)

| Class | n | mean | median | share beating SPY |
|---|---|---|---|---|
| BULLISH | 74 | +0.72% | +0.80% | 54% |
| NO_SIGNAL | 125 | +1.45% | +3.10% | 69% |
| BEARISH | 92 | +3.36% | +1.32% | 60% |

## Latest verdicts (2026-12-02)

| Symbol | Signal | Row | Health | Timing | Risk | Earnings ≤10d | Warnings |
|---|---|---|---|---|---|---|---|
| NASDAQ:APP | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:AVGO | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:BKNG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:CEG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:COIN | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:DASH | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NASDAQ:GOOGL | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:HOOD | BEARISH | D2 | BROKEN | EXTENDED | HIGH | nan |  |
| NASDAQ:INTC | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:MRVL | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:MU | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:NFLX | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:NVDA | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:PEP | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:SNDK | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:TMUS | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:AZO | BEARISH | D2 | BROKEN | NORMAL | HIGH | True | E1: earnings in 4 trading days - short-term crash risk ~2-3x higher (P(>=10% drop in 10d)  |
| NYSE:BA | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:BAC | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:CAT | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:CBRE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CRH | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:ETN | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:FCX | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:GEV | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:GS | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:MLM | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NEM | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NKE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:O | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:PCG | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NYSE:PLD | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:T | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:TJX | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:UBER | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:VRT | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:VST | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NASDAQ:AAPL | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NASDAQ:AMGN | BULLISH | D3 | HEALTHY | NORMAL | LOW | False | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NASDAQ:AMZN | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | nan |  |
| NASDAQ:COST | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NASDAQ:LIN | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:MDLZ | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:MRNA | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | nan |  |
| NASDAQ:WMT | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:ABBV | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:AMT | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:BRK.B | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:CVX | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:ECL | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:JNJ | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:KO | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:LLY | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:MA | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:MO | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:MRK | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | nan |  |
| NYSE:NUE | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:PFE | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:PG | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NYSE:TGT | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | False | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NYSE:TMO | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:V | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:WELL | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:AEP | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:AMD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:EQIX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:EXC | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:META | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:MSFT | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:TSLA | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:XEL | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:BE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:C | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:CF | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:COP | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:DIS | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:DLR | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:DUK | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:GE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:HD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:JPM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:MCD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:MPC | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:NEE | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:OXY | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:PM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:PSX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:RTX | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:SHW | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:SLB | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:SO | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:UNH | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:VLO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VMRK | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VTR | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VZ | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:WMB | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:XOM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |

## Data integrity (TradingView cross-checks): 8 checks, max |diff| 0.000%, last 2026-10-30
