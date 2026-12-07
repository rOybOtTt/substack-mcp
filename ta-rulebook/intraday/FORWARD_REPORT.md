# Intraday forward test (replay) - 23 trading days (2026-11-04 to 2026-12-07)

Rules frozen at RULEBOOK v2.3 plus the forward-only hypothesis R2L. $1,000 per trade, 2.5 bps per side, windows xx:35-xx:55
(hours 9-15). Verdict bars (PLAN_30D.md): CANDIDATE = >= 20 days, gross t >= 2 and net mean > 0; PASS = >= 40 days, net t >= 3
and both halves positive. Fewer than 20 days is TOO EARLY, whatever the numbers look like.

| Rule | Days | Trades | Gross bps | Net bps | t gross | t net | Hit rate | P&L | 60-day backtest net | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| R3_orb | 23 | 490 | +6.59 | +1.59 | +1.89 | +0.17 | 46% | +78 | -6.02 | NO EDGE |
| R1_vwap_trend | 23 | 7,337 | +2.87 | -2.13 | +1.44 | -0.64 | 42% | -1,562 | -4.99 | NO EDGE |
| R7_lead_lag | 18 | 1,372 | +4.43 | -0.57 | +1.21 | -0.38 | 43% | -79 | +18.31 | TOO EARLY |
| R8_rsi | 23 | 1,885 | +4.31 | -0.69 | +1.10 | +0.33 | 51% | -131 | -5.20 | NO EDGE |
| R5_xs_momentum | 23 | 1,580 | +0.64 | -4.36 | +0.12 | -1.51 | 46% | -690 | -3.82 | NO EDGE |
| C0_spy_long | 23 | 157 | -0.71 | -5.71 | -0.20 | -1.99 | 39% | -90 | -5.10 | NO EDGE |
| R2_reversal | 23 | 479 | +0.19 | -4.81 | -0.34 | -1.78 | 46% | -230 | -4.43 | NO EDGE |
| R9_ema_cross | 23 | 1,706 | -0.67 | -5.67 | -0.38 | -3.51 | 39% | -967 | -3.90 | NO EDGE |
| R6_periodicity | 23 | 5,978 | -2.43 | -7.43 | -1.50 | -4.31 | 44% | -4,442 | -4.21 | NO EDGE |
| R2L_reversal_long | 23 | 189 | -5.73 | -10.73 | -1.55 | -2.07 | 45% | -203 | n/a | NO EDGE |
| R4_mkt_momentum | 22 | 44 | -11.29 | -16.29 | -2.99 | -4.32 | 23% | -72 | -6.10 | NO EDGE |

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
| 2026-12-03 | 746 | -4.77 | -355 |
| 2026-12-04 | 922 | -7.85 | -724 |
| 2026-12-07 | 895 | -4.71 | -422 |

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
