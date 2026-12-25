# Paper-trading scoreboard (rulebook v2.3)

Journal: 3822 verdicts, 39 trading days (2026-10-30 → 2026-12-24), 98 symbols. Updated 2026-12-25 23:24 UTC.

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
| BULLISH | 703 | 29 | 8.0% | 4.0% | NO | +0.32% |
| NO_SIGNAL | 1133 | 29 | 16.0% | 7.2% | NO | +0.33% |
| BEARISH | 1006 | 29 | 26.9% | 12.7% | NO | +0.99% |

## 20-day excess return vs SPY by class (expected ≈ 0: the rulebook claims risk, not alpha)

| Class | n | mean | median | share beating SPY |
|---|---|---|---|---|
| BULLISH | 452 | +1.13% | +1.47% | 60% |
| NO_SIGNAL | 775 | +0.86% | +1.75% | 60% |
| BEARISH | 635 | +2.32% | +1.49% | 58% |

## Latest verdicts (2026-12-24)

| Symbol | Signal | Row | Health | Timing | Risk | Earnings ≤10d | Warnings |
|---|---|---|---|---|---|---|---|
| NASDAQ:AEP | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NASDAQ:BKNG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:COIN | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NASDAQ:DASH | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:EXC | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:GOOGL | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:HOOD | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NASDAQ:INTC | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:MRVL | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:MU | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:NFLX | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NASDAQ:NVDA | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:SNDK | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:TMUS | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NYSE:AZO | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:BA | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:BAC | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:BE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CAT | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CRH | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:DLR | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:ETN | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:FCX | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:GEV | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:GS | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NEE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NEM | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NKE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:PCG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:PLD | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NYSE:SLB | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NYSE:TJX | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:UBER | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NYSE:VRT | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:AAPL | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:AMGN | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:COST | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:MDLZ | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:META | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | False |  |
| NASDAQ:MRNA | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:ECL | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:JNJ | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:KO | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:LLY | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:MO | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:NUE | BULLISH | D3 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:PG | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:TMO | BULLISH | D3 | HEALTHY | NORMAL | LOW | False | A3: close is the 52-week closing high - prefer a pullback entry over buying the breakout b |
| NASDAQ:AMD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:AMZN | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NASDAQ:APP | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NASDAQ:AVGO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:CEG | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:EQIX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:LIN | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NASDAQ:MSFT | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NASDAQ:PEP | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:TSLA | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:WMT | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:XEL | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:ABBV | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:AMT | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:BRK.B | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:C | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:CBRE | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:CF | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:COP | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:CVX | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:DIS | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:DUK | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:GE | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:HD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:JPM | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:MA | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:MCD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:MLM | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:MPC | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:MRK | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:O | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:OXY | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:PFE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:PM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:PSX | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:RTX | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:SHW | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:SO | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:T | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |
| NYSE:TGT | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:UNH | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:V | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:VLO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VMRK | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:VST | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VTR | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:VZ | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:WELL | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False |  |
| NYSE:WMB | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:XOM | NO_SIGNAL | D6 | NEUTRAL | EXTENDED | NORMAL | False |  |

## Data integrity (TradingView cross-checks): 32 checks, max |diff| 0.000%, last 2026-12-24
