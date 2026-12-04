# Paper-trading scoreboard (rulebook v2.3)

Journal: 2450 verdicts, 25 trading days (2026-10-30 → 2026-12-04), 98 symbols. Updated 2026-12-04 23:24 UTC.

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
| BULLISH | 371 | 15 | 9.2% | 4.0% | NO (provisional, 15 dates) | +1.12% |
| NO_SIGNAL | 616 | 15 | 19.3% | 7.2% | NO (provisional, 15 dates) | +0.77% |
| BEARISH | 483 | 15 | 39.8% | 12.7% | NO (provisional, 15 dates) | +0.28% |

## 20-day excess return vs SPY by class (expected ≈ 0: the rulebook claims risk, not alpha)

| Class | n | mean | median | share beating SPY |
|---|---|---|---|---|
| BULLISH | 113 | +1.14% | +1.42% | 59% |
| NO_SIGNAL | 219 | +1.72% | +2.74% | 70% |
| BEARISH | 158 | +2.17% | +1.61% | 60% |

## Latest verdicts (2026-12-04)

| Symbol | Signal | Row | Health | Timing | Risk | Earnings ≤10d | Warnings |
|---|---|---|---|---|---|---|---|
| NASDAQ:APP | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:AVGO | BEARISH | D2 | BROKEN | NORMAL | HIGH | True | E1: earnings in 3 trading days - short-term crash risk ~2-3x higher (P(>=10% drop in 10d)  |
| NASDAQ:BKNG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:CEG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:COIN | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:DASH | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:GOOGL | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:HOOD | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:INTC | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:META | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:MRVL | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:MU | BEARISH | D2 | BROKEN | NORMAL | HIGH | True | E1: earnings in 9 trading days - short-term crash risk ~2-3x higher (P(>=10% drop in 10d)  |
| NASDAQ:NFLX | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:NVDA | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:PEP | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:SNDK | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:TMUS | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:AZO | BEARISH | D2 | BROKEN | NORMAL | HIGH | True | E1: earnings in 2 trading days - short-term crash risk ~2-3x higher (P(>=10% drop in 10d)  |
| NYSE:BA | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:BAC | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:BE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CAT | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CBRE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CRH | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:ETN | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:FCX | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:GEV | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:GS | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:MLM | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NKE | BEARISH | D2 | BROKEN | NORMAL | HIGH | True | E1: earnings in 9 trading days - short-term crash risk ~2-3x higher (P(>=10% drop in 10d)  |
| NYSE:PCG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:PLD | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:SLB | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:T | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:TJX | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:UBER | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:VRT | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:VST | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:AAPL | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:AMGN | BULLISH | D3 | HEALTHY | NORMAL | LOW | False | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NASDAQ:COST | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | True | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NASDAQ:LIN | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:MDLZ | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:MRNA | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | False |  |
| NASDAQ:WMT | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:ABBV | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:AMT | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:BRK.B | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:CVX | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:DUK | BULLISH | D3 | HEALTHY | NORMAL | LOW | False | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NYSE:ECL | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:JNJ | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:KO | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:LLY | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:MA | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:MO | BULLISH | D3 | HEALTHY | NORMAL | LOW | False | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NYSE:MRK | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:PFE | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:PG | BULLISH | D3 | HEALTHY | NORMAL | LOW | False | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NYSE:PM | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:TGT | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | False | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NYSE:TMO | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:V | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:AEP | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:AMD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:AMZN | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:EQIX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:EXC | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:MSFT | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:TSLA | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:XEL | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:C | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:CF | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:COP | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:DIS | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:DLR | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:GE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:HD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:JPM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:MCD | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:MPC | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:NEE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:NEM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:NUE | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:O | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:OXY | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:PSX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:RTX | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:SHW | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:SO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:UNH | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VLO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VMRK | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VTR | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VZ | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:WELL | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:WMB | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:XOM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |

## Data integrity (TradingView cross-checks): 8 checks, max |diff| 0.000%, last 2026-10-30
