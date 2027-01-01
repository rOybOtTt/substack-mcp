# Paper-trading scoreboard (rulebook v2.3)

Journal: 4214 verdicts, 43 trading days (2026-10-30 → 2026-12-31), 98 symbols. Updated 2027-01-01 23:24 UTC.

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
| BULLISH | 792 | 33 | 7.1% | 4.0% | NO | +0.05% |
| NO_SIGNAL | 1272 | 33 | 14.5% | 7.2% | NO | +0.35% |
| BEARISH | 1170 | 33 | 23.3% | 12.7% | NO | +0.87% |

## 20-day excess return vs SPY by class (expected ≈ 0: the rulebook claims risk, not alpha)

| Class | n | mean | median | share beating SPY |
|---|---|---|---|---|
| BULLISH | 551 | +0.97% | +1.19% | 58% |
| NO_SIGNAL | 923 | +0.74% | +1.49% | 57% |
| BEARISH | 780 | +2.00% | +1.04% | 57% |

## Latest verdicts (2026-12-31)

| Symbol | Signal | Row | Health | Timing | Risk | Earnings ≤10d | Warnings |
|---|---|---|---|---|---|---|---|
| NASDAQ:AEP | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:BKNG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:CEG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:COIN | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:DASH | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:EXC | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:GOOGL | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:HOOD | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:INTC | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:MRVL | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:MU | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:NFLX | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:NVDA | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:SNDK | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:TMUS | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:AZO | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:BA | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:BAC | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:BE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CAT | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CBRE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:CRH | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:DLR | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:ETN | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:FCX | BEARISH | D2 | BROKEN | EXTENDED | HIGH | False |  |
| NYSE:GEV | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:GS | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:HD | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NEE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NEM | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:NKE | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:O | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:OXY | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:PCG | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:PLD | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:SLB | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:TJX | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:UBER | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:VRT | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NYSE:VST | BEARISH | D2 | BROKEN | NORMAL | HIGH | False |  |
| NASDAQ:AAPL | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NASDAQ:AMD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | HIGH | False |  |
| NASDAQ:AMGN | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NASDAQ:AMZN | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NASDAQ:APP | NO_SIGNAL | D6 | NEUTRAL | NORMAL | HIGH | False |  |
| NASDAQ:AVGO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | HIGH | False |  |
| NASDAQ:COST | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NASDAQ:EQIX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:LIN | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NASDAQ:MDLZ | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NASDAQ:META | NO_SIGNAL | D5 | HEALTHY | PULLBACK | NORMAL | False |  |
| NASDAQ:MRNA | NO_SIGNAL | D5 | HEALTHY | NORMAL | HIGH | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NASDAQ:MSFT | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:PEP | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:TSLA | NO_SIGNAL | D6 | NEUTRAL | NORMAL | HIGH | False |  |
| NASDAQ:WMT | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NASDAQ:XEL | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:ABBV | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:AMT | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:BRK.B | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:C | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | True | E1: earnings in 10 trading days - short-term crash risk ~2-3x higher (P(>=10% drop in 10d) |
| NYSE:CF | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:COP | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NYSE:CVX | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NYSE:DIS | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NYSE:DUK | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:ECL | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:GE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:JNJ | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:JPM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | True | E1: earnings in 10 trading days - short-term crash risk ~2-3x higher (P(>=10% drop in 10d) |
| NYSE:KO | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:LLY | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:MA | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NYSE:MCD | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:MLM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:MO | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:MPC | NO_SIGNAL | D6 | NEUTRAL | NORMAL | HIGH | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NYSE:MRK | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:NUE | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NYSE:PFE | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:PG | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:PM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:PSX | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NYSE:RTX | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:SHW | NO_SIGNAL | D5 | HEALTHY | PULLBACK | NORMAL | False |  |
| NYSE:SO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:T | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:TGT | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:TMO | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NYSE:UNH | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:V | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:VLO | NO_SIGNAL | D6 | NEUTRAL | NORMAL | HIGH | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NYSE:VMRK | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:VTR | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:VZ | NO_SIGNAL | D4 | HEALTHY | EXTENDED | NORMAL | False | A1: strong relative-strength leader while the index is below its 10-month SMA - momentum-c |
| NYSE:WELL | NO_SIGNAL | D5 | HEALTHY | NORMAL | NORMAL | False |  |
| NYSE:WMB | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |
| NYSE:XOM | NO_SIGNAL | D6 | NEUTRAL | NORMAL | NORMAL | False |  |

## Data integrity (TradingView cross-checks): 59 checks, max |diff| 0.000%, last 2026-12-31
