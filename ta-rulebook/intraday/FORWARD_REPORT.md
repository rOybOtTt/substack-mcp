# Intraday forward test (replay) - 22 trading days (2026-11-04 to 2026-12-04)

Rules frozen at RULEBOOK v2.3 plus the forward-only hypothesis R2L. $1,000 per trade, 2.5 bps per side, windows xx:35-xx:55
(hours 9-15). Verdict bars (PLAN_30D.md): CANDIDATE = >= 20 days, gross t >= 2 and net mean > 0; PASS = >= 40 days, net t >= 3
and both halves positive. Fewer than 20 days is TOO EARLY, whatever the numbers look like.

| Rule | Days | Trades | Gross bps | Net bps | t gross | t net | Hit rate | P&L | 60-day backtest net | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| R3_orb | 22 | 472 | +6.46 | +1.46 | +1.74 | +0.09 | 46% | +69 | -6.02 | NO EDGE |
| R1_vwap_trend | 22 | 7,000 | +3.07 | -1.93 | +1.46 | -0.53 | 42% | -1,353 | -4.99 | NO EDGE |
| R7_lead_lag | 18 | 1,372 | +4.43 | -0.57 | +1.21 | -0.38 | 43% | -79 | +18.31 | TOO EARLY |
| R8_rsi | 22 | 1,799 | +3.75 | -1.25 | +0.99 | +0.25 | 50% | -224 | -5.20 | NO EDGE |
| R5_xs_momentum | 22 | 1,510 | +1.13 | -3.87 | +0.27 | -1.31 | 46% | -585 | -3.82 | NO EDGE |
| C0_spy_long | 22 | 150 | -0.73 | -5.73 | -0.19 | -1.90 | 39% | -86 | -5.10 | NO EDGE |
| R9_ema_cross | 22 | 1,607 | -0.48 | -5.48 | -0.27 | -3.28 | 40% | -880 | -3.90 | NO EDGE |
| R2_reversal | 22 | 471 | +0.22 | -4.78 | -0.31 | -1.70 | 46% | -225 | -4.43 | NO EDGE |
| R2L_reversal_long | 22 | 187 | -4.80 | -9.80 | -1.21 | -1.75 | 45% | -183 | n/a | NO EDGE |
| R6_periodicity | 22 | 5,712 | -2.62 | -7.62 | -1.55 | -4.25 | 43% | -4,351 | -4.21 | NO EDGE |
| R4_mkt_momentum | 21 | 42 | -11.17 | -16.17 | -2.83 | -4.09 | 24% | -68 | -6.10 | NO EDGE |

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
