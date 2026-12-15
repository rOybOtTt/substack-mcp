# Paper-trading scoreboard (rulebook v2.3)

Journal: 3136 verdicts, 32 trading days (2026-10-30 → 2026-12-15), 98 symbols. Updated 2026-12-15 23:24 UTC.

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
| BULLISH | 525 | 22 | 7.0% | 4.0% | NO | +1.38% |
| NO_SIGNAL | 888 | 22 | 16.6% | 7.2% | NO | +0.87% |
| BEARISH | 743 | 22 | 30.7% | 12.7% | NO | +0.72% |

## 20-day excess return vs SPY by class (expected ≈ 0: the rulebook claims risk, not alpha)

| Class | n | mean | median | share beating SPY |
|---|---|---|---|---|
| BULLISH | 300 | +2.05% | +2.62% | 68% |
| NO_SIGNAL | 498 | +1.67% | +2.87% | 70% |
| BEARISH | 378 | +1.01% | +0.78% | 55% |

## Latest verdicts (2026-12-15)

| Symbol | Signal | Row | Health | Timing | Risk | Earnings ≤10d | Warnings |
|---|---|---|---|---|---|---|---|
| NASDAQ:APP | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:AVGO | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:BKNG | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:CEG | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:COIN | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:DASH | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:GOOGL | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:HOOD | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:INTC | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:MRVL | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:NFLX | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:NVDA | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:PEP | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:SNDK | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:TMUS | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NASDAQ:TSLA | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:AZO | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:BA | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:BAC | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:BE | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:C | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:CAT | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:CBRE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CRH | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:DLR | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:ETN | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:FCX | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:GEV | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:GS | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:MLM | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NEE | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:NEM | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:NKE | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:O | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:PCG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:PLD | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:SLB | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:T | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:TJX | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:UBER | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:VRT | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:VST | BEARISH | D2 | BROKEN | NORMAL | HIGH | nan |  |
| NYSE:WMB | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:AAPL | BULLISH | D3 | HEALTHY | PULLBACK | LOW | nan |  |
| NASDAQ:AMGN | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NASDAQ:COST | BULLISH | D3 | HEALTHY | PULLBACK | LOW | nan |  |
| NASDAQ:MDLZ | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NASDAQ:WMT | BULLISH | D3 | HEALTHY | PULLBACK | LOW | nan |  |
| NYSE:ABBV | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:AMT | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:BRK.B | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:DIS | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:DUK | BULLISH | D3 | HEALTHY | PULLBACK | LOW | False |  |
| NYSE:ECL | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:KO | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:LLY | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:MA | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:MO | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:PG | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:TMO | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:V | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NYSE:VMRK | BULLISH | D3 | HEALTHY | NORMAL | LOW | False |  |
| NYSE:WELL | BULLISH | D3 | HEALTHY | NORMAL | LOW | nan |  |
| NASDAQ:AEP | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:AMD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:AMZN | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:EQIX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:EXC | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:LIN | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:META | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:MRNA | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:MSFT | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:MU | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NASDAQ:XEL | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:CF | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:COP | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:CVX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:GE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:HD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:JNJ | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:JPM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:MCD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:MPC | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:MRK | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:NUE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:OXY | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:PFE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:PM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:PSX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:RTX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:SHW | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:SO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:TGT | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:UNH | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:VLO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:VTR | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VZ | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |
| NYSE:XOM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | nan |  |

## Data integrity (TradingView cross-checks): 8 checks, max |diff| 0.000%, last 2026-10-30
