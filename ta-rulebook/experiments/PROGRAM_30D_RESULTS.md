# 30-day program: results (2026-11-04 → 2026-12-04)

Pre-registered in [`PLAN_30D.md`](../PLAN_30D.md) before any forward data existed. Nothing in this file moved a verdict bar, changed a frozen rule, or was judged on days before it was registered.

## 1. What was frozen

| Layer | Frozen at | Run for 30 days |
|---|---|---|
| Daily rules (RULEBOOK §1–§11) | v2.2 logic | nightly paper journal of 98 stocks with automatic grading |
| Intraday rules (RULEBOOK §12) | the 9 rules of `intraday_bt.py` + the buy-SPY control | every window (xx:35–xx:55, hours 9–15) replayed nightly on 5-minute bars; $1,000 per trade, 2.5 bps per side |
| One forward-only hypothesis | R2L, the long side of R2 | same replay, from Nov 4 only |

## 2. Data covered

- **Intraday:** 22 finished trading days (Nov 4 – Dec 4; Nov 26 Thanksgiving closed), 20,135 simulated trades (11 rules), no missed day. The replay's one known gap in fidelity: the two volume-based rules (VWAP trend, opening range) use final volume, while a live run sees provisional volume (iteration #77).
- **Daily rulebook:** journal from Oct 30; 10-day outcomes matured for 15 call dates (1,470 calls); 20-day outcomes for 5 dates (490 calls); 60-day outcomes **not yet** (first mature about Jan 28 2027).
- **Demo week (Nov 2–6, simulated book):** see `demo/WEEK_SUMMARY.md`.

## 3. Intraday forward results (22 days)

Net of 5 bps round-trip cost; t is date-clustered. Verdict classes as pre-registered.

| Rule | Days | Trades | Gross bps | Net bps | t gross | t net | 60-day backtest net | Verdict |
|---|---|---|---|---|---|---|---|---|
| R3 opening range | 22 | 472 | +6.5 | +1.5 | +1.74 | +0.09 | −6.0 | NO EDGE |
| R1 VWAP trend | 22 | 7,000 | +3.1 | −1.9 | +1.46 | −0.53 | −5.0 | NO EDGE |
| R7 SPY lead-lag | 18 | 1,372 | +4.4 | −0.6 | +1.21 | −0.38 | +18.3 (2 days) | TOO EARLY (fires rarely; 18 of 20 days) |
| R8 RSI 25/75 | 22 | 1,799 | +3.8 | −1.3 | +0.99 | +0.25 | −5.2 | NO EDGE |
| R5 momentum since open | 22 | 1,510 | +1.1 | −3.9 | +0.27 | −1.31 | −3.8 | NO EDGE |
| Buy-SPY control | 22 | 150 | −0.7 | −5.7 | −0.19 | −1.90 | −5.1 | NO EDGE |
| R9 EMA 9/21 cross | 22 | 1,607 | −0.5 | −5.5 | −0.27 | −3.28 | −3.9 | NO EDGE |
| R2 sharp-move reversal | 22 | 471 | +0.2 | −4.8 | −0.31 | −1.70 | −4.4 | NO EDGE |
| R2L buy sharp drops | 22 | 187 | −4.8 | −9.8 | −1.21 | −1.75 | n/a | NO EDGE |
| R6 same-time-of-day | 22 | 5,712 | −2.6 | −7.6 | −1.55 | −4.25 | −4.2 | NO EDGE |
| R4 last-half-hour momentum | 21 | 42 | −11.2 | −16.2 | −2.83 | −4.09 | −6.1 | NO EDGE |

Pooled over the nine pre-registered rules and the buy-SPY control: **+1.1 bps gross, −3.9 bps net per trade, −$7,781 on 20,135 $1,000 trades; 4 of 22 days positive; day-clustered net t = −4.0.** No rule was a CANDIDATE, so no rule continues to the 40-day bar.

How the early signs behaved: after 8 days VWAP trend had gross t 3.3, the opening range and SPY lead-lag looked positive net; by 22 days all three were at or below zero net. Early highs among 11 rules are what chance produces, and the pre-registered bars (≥ 20 days) existed for that reason.

## 4. Daily rulebook: 10-day crash odds (15 call dates, 1,470 calls, still provisional)

| Class | Realized ≥10% drop in 10 days | Stated | Mean 10-day excess vs SPY |
|---|---|---|---|
| BULLISH | 9.2% | 4.0% | +1.1% |
| NO_SIGNAL | 19.3% | 7.2% | +0.8% |
| BEARISH | 39.8% | 12.7% | +0.3% |

- **The class ordering held on every one of the 15 dates** (BEARISH minus BULLISH hit-rate +31 points on average, positive on 15 of 15). Dates share overlapping windows and one market episode, so 15 is not 15 independent tests, but the ordering is what the rulebook claims.
- **The stated levels were too low in every class, about 2–3×,** in a month where realized rates ran 18–37% before easing (7% for the Nov 19 calls). One drawdown month cannot revise odds estimated on 2000–2019; it is the main open item.
- **20-day excess vs SPY (5 dates, 490 calls):** BULLISH +1.1%, NO_SIGNAL +1.7%, BEARISH +2.2%. This is the unfavourable direction for the labels but across 5 overlapping dates; consistent with the rulebook's standing statement that the labels are risk classes, not return forecasts.
- **60-day odds:** not matured.

## 5. What changed in the rulebook, and why

- **No rule, threshold or class changed:** nothing reached a pre-registered bar, and the gates (PLAN §5) forbid changes without one.
- **Text and measured numbers updated** (RULEBOOK §11/§12, the changelog, the log): the 22-day intraday result, the 15-date calibration with its caveats.
- **Corrections made during the program** (all in the iteration log): the "126 of 126 parity" claim (#77), a writer bug that corrupted the demo's `trades.csv` and froze the demo report and dashboard for two days (#80), the dashboard counting live days toward the forward verdict (#81), and calibration "verdicts" on a single date (#84, now provisional below 20 dates).

## 6. What did not work

- The hourly live trader lost 2 of 10 windows to a worker restart; the nightly replay replaced it (and cannot miss one).
- The replay is not the same as live for volume-based rules (provisional volume), so VWAP and opening-range numbers are optimistic readings of what an agent sees in real time.
- No Alpaca keys were present in the scheduled environment, so the demo week stayed simulated.
- 4 of 20 demo-week runs left no trace, and the scheduled task reported success while the demo exports were failing. Nothing in the daily task checks its own outputs.
- No new hypothesis was added: no result suggested one beyond what had been tested.

## 7. Open questions

1. Are the stated crash odds too low in general, or only in a drawdown month? Needs ≥ 20 call dates, ideally spanning a calm month too; the 60-day odds mature from about Jan 28.
2. Do BEARISH names rebound faster over 20 days? (+2.2% vs SPY on 5 dates; needs many more.)
3. Does any intraday rule survive on mid-cap names or with lower costs? Untested here; large caps with 5 bps round trip only.
4. R7 (SPY lead-lag) has too few days (18) for a verdict; it resolves itself at 20 days in the nightly report.

## 8. Recommended next steps

1. **Keep the nightly daily-rulebook journal running** through at least Feb 2027: it is the only source of 60-day calibration and costs two minutes a night.
2. **Intraday:** no rule earned the 40-day extension. The nightly replay can stop once R7 reaches 20 days (about a week); keep the code and ledger as the research record.
3. **Before trusting any scheduled run again:** make the task exit non-zero on any exception, so a failed report or export cannot read as success.
4. **If a broker-connected demo is wanted,** add `ALPACA_API_KEY_ID` and `ALPACA_API_SECRET_KEY` in the environment settings (newly generated keys) before a pre-open run.
5. **Agent behaviour stays as in RULEBOOK §12:** no intraday trade signals; daily verdict and risk context only.
