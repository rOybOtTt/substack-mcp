# Intraday forward test (replay) - 20 trading days (2026-11-04 to 2026-12-02)

Rules frozen at RULEBOOK v2.3 plus the forward-only hypothesis R2L. $1,000 per trade, 2.5 bps per side, windows xx:35-xx:55
(hours 9-15). Verdict bars (PLAN_30D.md): CANDIDATE = >= 20 days, gross t >= 2 and net mean > 0; PASS = >= 40 days, net t >= 3
and both halves positive. Fewer than 20 days is TOO EARLY, whatever the numbers look like.

| Rule | Days | Trades | Gross bps | Net bps | t gross | t net | Hit rate | P&L | 60-day backtest net | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| R3_orb | 20 | 439 | +7.23 | +2.23 | +1.89 | +0.36 | 46% | +98 | -6.02 | NO EDGE |
| R1_vwap_trend | 20 | 6,426 | +3.72 | -1.28 | +1.63 | -0.22 | 43% | -824 | -4.99 | NO EDGE |
| R7_lead_lag | 17 | 1,329 | +4.74 | -0.26 | +1.33 | -0.20 | 44% | -34 | +18.31 | TOO EARLY |
| R8_rsi | 20 | 1,630 | +2.75 | -2.25 | +0.84 | +0.16 | 50% | -367 | -5.20 | NO EDGE |
| R5_xs_momentum | 20 | 1,370 | +1.46 | -3.54 | +0.35 | -1.17 | 45% | -485 | -3.82 | NO EDGE |
| R9_ema_cross | 20 | 1,462 | -0.18 | -5.18 | -0.08 | -2.83 | 40% | -757 | -3.90 | NO EDGE |
| C0_spy_long | 20 | 136 | -0.94 | -5.94 | -0.23 | -1.79 | 40% | -81 | -5.10 | NO EDGE |
| R2_reversal | 20 | 462 | +0.29 | -4.71 | -0.25 | -1.51 | 47% | -218 | -4.43 | NO EDGE |
| R2L_reversal_long | 20 | 182 | -4.65 | -9.65 | -1.08 | -1.57 | 46% | -176 | n/a | NO EDGE |
| R6_periodicity | 20 | 5,180 | -2.68 | -7.68 | -1.45 | -3.90 | 44% | -3,980 | -4.21 | NO EDGE |
| R4_mkt_momentum | 19 | 38 | -11.26 | -16.26 | -2.57 | -3.72 | 26% | -62 | -6.10 | TOO EARLY |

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
| 2026-12-01 | 772 | -5.09 | -393 |
| 2026-12-02 | 817 | -5.05 | -413 |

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
