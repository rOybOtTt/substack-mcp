# Intraday forward test (replay) - 18 trading days (2026-11-04 to 2026-11-30)

Rules frozen at RULEBOOK v2.3 plus the forward-only hypothesis R2L. $1,000 per trade, 2.5 bps per side, windows xx:35-xx:55
(hours 9-15). Verdict bars (PLAN_30D.md): CANDIDATE = >= 20 days, gross t >= 2 and net mean > 0; PASS = >= 40 days, net t >= 3
and both halves positive. Fewer than 20 days is TOO EARLY, whatever the numbers look like.

| Rule | Days | Trades | Gross bps | Net bps | t gross | t net | Hit rate | P&L | 60-day backtest net | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| R3_orb | 18 | 412 | +7.01 | +2.01 | +1.66 | +0.27 | 46% | +83 | -6.02 | TOO EARLY |
| R1_vwap_trend | 18 | 5,869 | +3.70 | -1.30 | +1.48 | -0.20 | 43% | -765 | -4.99 | TOO EARLY |
| R7_lead_lag | 16 | 1,306 | +4.86 | -0.14 | +1.36 | -0.08 | 44% | -19 | +18.31 | TOO EARLY |
| R8_rsi | 18 | 1,486 | +2.50 | -2.50 | +0.78 | +0.17 | 50% | -371 | -5.20 | TOO EARLY |
| R5_xs_momentum | 18 | 1,230 | +1.47 | -3.53 | +0.30 | -1.06 | 46% | -435 | -3.82 | TOO EARLY |
| R2_reversal | 18 | 457 | +0.25 | -4.75 | -0.37 | -1.51 | 46% | -217 | -4.43 | TOO EARLY |
| R9_ema_cross | 18 | 1,321 | -0.64 | -5.64 | -0.49 | -3.29 | 41% | -745 | -3.90 | TOO EARLY |
| C0_spy_long | 18 | 122 | -2.10 | -7.10 | -0.53 | -1.97 | 37% | -87 | -5.10 | TOO EARLY |
| R6_periodicity | 18 | 4,648 | -2.08 | -7.08 | -1.09 | -3.36 | 44% | -3,290 | -4.21 | TOO EARLY |
| R2L_reversal_long | 18 | 180 | -4.79 | -9.79 | -1.17 | -1.62 | 46% | -176 | n/a | TOO EARLY |
| R4_mkt_momentum | 17 | 34 | -12.27 | -17.27 | -2.54 | -3.57 | 26% | -59 | -6.10 | TOO EARLY |

## By day

| Day | Trades | Mean net bps | P&L |
|---|---|---|---|
| 2026-11-04 | 1118 | -2.92 | -327 |
| 2026-11-05 | 1172 | -4.93 | -578 |
| 2026-11-06 | 1008 | +5.58 | +563 |
| 2026-11-09 | 1000 | -8.80 | -880 |
| 2026-11-10 | 790 | +0.88 | +70 |
| 2026-11-11 | 843 | -4.08 | -344 |
| 2026-11-12 | 927 | -2.21 | -205 |
| 2026-11-13 | 834 | -5.40 | -450 |
| 2026-11-16 | 976 | -10.22 | -998 |
| 2026-11-17 | 989 | +6.57 | +650 |
| 2026-11-18 | 992 | -4.78 | -474 |
| 2026-11-19 | 1019 | -3.28 | -334 |
| 2026-11-20 | 1121 | +1.76 | +197 |
| 2026-11-23 | 1026 | -12.01 | -1,232 |
| 2026-11-24 | 969 | -9.18 | -889 |
| 2026-11-25 | 1017 | -1.15 | -117 |
| 2026-11-27 | 472 | -5.51 | -260 |
| 2026-11-30 | 792 | -5.94 | -471 |

## Rules

- **R1_vwap_trend**: Close above VWAP, EMA9 > EMA21, 30-min return > 0, SPY above its VWAP -> long (mirror short)
- **R2_reversal**: 15-min return vs SPY beyond 2.5 sigma -> fade it (liquidity provision)
- **R3_orb**: Fresh break of the 9:30-10:00 opening range with relative volume > 1.2 -> trade the break
- **R4_mkt_momentum**: SPY/QQQ 15:35-15:55 in the direction of the prior-close -> 10:00 move (Gao et al. 2018)
- **R5_xs_momentum**: At xx:35 long the 5 strongest / short the 5 weakest stocks since the open (vs SPY)
- **R6_periodicity**: At xx:35 long top / short bottom quintile of the same window's average return over the past 10 days (Heston-Korajczyk-Sadka)
- **R7_lead_lag**: SPY moved > 0.25% in 10 min and the stock lagged (< 30% of SPY's move) -> catch-up trade
- **R8_rsi**: RSI(14) on 5-min bars < 25 -> long, > 75 -> short (retail TA)
- **R9_ema_cross**: EMA9 crosses EMA21 on the last 5-min bar -> trade the cross (retail TA)
- **C0_spy_long**: Control: always long SPY in every window
- **R2L_reversal_long**: R2 restricted to its long side (buy sharp drops vs SPY): forward-only hypothesis from the backtest
