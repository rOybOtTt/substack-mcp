# Intraday forward test (replay) - 28 trading days (2026-11-04 to 2026-12-14)

Rules frozen at RULEBOOK v2.3 plus the forward-only hypothesis R2L. $1,000 per trade, 2.5 bps per side, windows xx:35-xx:55
(hours 9-15). Verdict bars (PLAN_30D.md): CANDIDATE = >= 20 days, gross t >= 2 and net mean > 0; PASS = >= 40 days, net t >= 3
and both halves positive. Fewer than 20 days is TOO EARLY, whatever the numbers look like.

| Rule | Days | Trades | Gross bps | Net bps | t gross | t net | Hit rate | P&L | 60-day backtest net | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| R3_orb | 28 | 589 | +6.84 | +1.84 | +2.16 | +0.38 | 46% | +108 | -6.02 | CANDIDATE |
| R7_lead_lag | 22 | 1,577 | +3.70 | -1.30 | +1.39 | -0.39 | 42% | -206 | +18.31 | NO EDGE |
| R1_vwap_trend | 28 | 8,944 | +1.84 | -3.16 | +1.09 | -1.16 | 42% | -2,826 | -4.99 | NO EDGE |
| R8_rsi | 28 | 2,158 | +2.83 | -2.17 | +0.82 | -0.09 | 51% | -469 | -5.20 | NO EDGE |
| R5_xs_momentum | 28 | 1,930 | +1.52 | -3.48 | +0.49 | -1.40 | 46% | -671 | -3.82 | NO EDGE |
| C0_spy_long | 28 | 192 | -0.04 | -5.04 | +0.03 | -2.01 | 39% | -97 | -5.10 | NO EDGE |
| R9_ema_cross | 28 | 2,150 | -0.29 | -5.29 | -0.23 | -3.77 | 40% | -1,138 | -3.90 | NO EDGE |
| R2_reversal | 28 | 601 | +0.19 | -4.81 | -0.58 | -2.17 | 47% | -289 | -4.43 | NO EDGE |
| R6_periodicity | 28 | 7,308 | -1.01 | -6.01 | -0.77 | -3.90 | 44% | -4,392 | -4.21 | NO EDGE |
| R4_mkt_momentum | 27 | 54 | -6.30 | -11.30 | -1.26 | -2.26 | 28% | -61 | -6.10 | NO EDGE |
| R2L_reversal_long | 28 | 245 | -3.80 | -8.80 | -1.40 | -2.02 | 44% | -216 | n/a | NO EDGE |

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
| 2026-12-08 | 846 | -4.68 | -396 |
| 2026-12-09 | 913 | -8.06 | -736 |
| 2026-12-10 | 1005 | -4.20 | -422 |
| 2026-12-11 | 901 | -5.62 | -506 |
| 2026-12-14 | 866 | +2.20 | +190 |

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
