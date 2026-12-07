# Paper-trading scoreboard (rulebook v2.3)

Journal: 2548 verdicts, 26 trading days (2026-10-30 → 2026-12-07), 98 symbols. Updated 2026-12-07 23:24 UTC.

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
| BULLISH | 391 | 16 | 8.7% | 4.0% | NO (provisional, 16 dates) | +1.32% |
| NO_SIGNAL | 656 | 16 | 18.4% | 7.2% | NO (provisional, 16 dates) | +0.93% |
| BEARISH | 521 | 16 | 38.2% | 12.7% | NO (provisional, 16 dates) | +0.30% |

## 20-day excess return vs SPY by class (expected ≈ 0: the rulebook claims risk, not alpha)

| Class | n | mean | median | share beating SPY |
|---|---|---|---|---|
| BULLISH | 139 | +1.39% | +1.68% | 62% |
| NO_SIGNAL | 257 | +1.88% | +3.01% | 72% |
| BEARISH | 192 | +1.72% | +1.59% | 59% |

## Latest verdicts (2026-12-07)

| Symbol | Signal | Row | Health | Timing | Risk | Earnings ≤10d | Warnings |
|---|---|---|---|---|---|---|---|
| NASDAQ:APP | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:AVGO | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:BKNG | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:CEG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:COIN | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:GOOGL | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:HOOD | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:INTC | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:MRVL | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:MU | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:NFLX | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:NVDA | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:PEP | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:SNDK | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:TMUS | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:TSLA | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:BA | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:BAC | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:BE | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:CAT | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:CBRE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CRH | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:ETN | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:FCX | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:GEV | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:GS | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:MLM | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NKE | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:PCG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:PLD | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:SLB | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:T | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:TJX | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:UBER | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:VRT | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:VST | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:AAPL | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NASDAQ:AMGN | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NASDAQ:COST | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NASDAQ:LIN | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NASDAQ:MDLZ | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:MRNA | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | nan |  |
| NASDAQ:WMT | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:ABBV | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:AMT | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:BRK.B | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:CVX | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:DUK | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:ECL | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:JNJ | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:KO | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:LLY | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:MA | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NYSE:MO | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:MRK | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:NUE | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:PFE | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:TGT | BULLISH | D3 | HEALTHY | NORMAL | LOW | False | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NYSE:TMO | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:V | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NASDAQ:AEP | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:AMD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:AMZN | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:DASH | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:EQIX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:EXC | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:META | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:MSFT | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:XEL | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:AZO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | True | E1: earnings in 1 trading days - short-term crash risk ~2-3x higher (P(>=10% drop in 10d)  |
| NYSE:C | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:CF | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:COP | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:DIS | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:DLR | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:GE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:HD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:JPM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:MCD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:MPC | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:NEE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:NEM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:O | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:OXY | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:PG | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | nan |  |
| NYSE:PM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:PSX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:RTX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:SHW | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:SO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:UNH | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:VLO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:VMRK | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VTR | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VZ | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | nan |  |
| NYSE:WELL | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:WMB | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:XOM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |

## Data integrity (TradingView cross-checks): 8 checks, max |diff| 0.000%, last 2026-10-30
