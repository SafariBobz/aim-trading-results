# Buy-the-dip and hammer candle back-test (paper only)

Run 2026-12-01. Prices 2025-07-29 to 2026-11-30, 805 liquid-enough AIM and FTSE 250 shares (EODHD daily). Signal decided at a close, bought at the next open, sold at the close 5, 10 or 20 trading days later. Net = after round-trip costs (AIM 1.46%, FTSE 250 1.96%). Excess = before costs, minus the average share over the same days. One signal per share per 10 trading days.

| Signal | Days held | Trades | Distinct dates | Mean net % | 95% range of mean | Median net % | % winners | Mean excess % | Median excess % |
|---|---|---|---|---|---|---|---|---|---|
| hammer_after_fall | 5 | 224 | 125 | -2.11 | -3.02 to -1.21 | -2.67 | 34% | -0.17 | -0.77 |
| hammer_after_fall | 10 | 221 | 120 | -1.95 | -3.20 to -0.71 | -2.41 | 40% | +0.08 | -0.45 |
| hammer_after_fall | 20 | 217 | 118 | -0.06 | -1.82 to +1.69 | -0.21 | 48% | +0.68 | -0.14 |
| big_drop | 5 | 304 | 166 | -1.44 | -2.54 to -0.33 | -2.13 | 39% | +0.30 | -0.10 |
| big_drop | 10 | 297 | 164 | -1.97 | -3.44 to -0.51 | -2.10 | 41% | -0.33 | -0.37 |
| big_drop | 20 | 289 | 160 | -0.77 | -3.15 to +1.62 | -3.02 | 40% | +0.10 | -1.24 |
| drop_then_hammer | 5 | 36 | 34 | -2.43 | -4.71 to -0.15 | -2.61 | 33% | -0.72 | -0.63 |
| drop_then_hammer | 10 | 37 | 35 | -3.53 | -6.73 to -0.34 | -4.66 | 32% | -1.90 | -1.63 |
| drop_then_hammer | 20 | 34 | 32 | -1.79 | -7.82 to +4.24 | -2.70 | 44% | -1.72 | -1.46 |
| any_hammer | 5 | 5825 | 288 | -1.73 | -1.88 to -1.58 | -1.76 | 29% | +0.02 | -0.10 |
| any_hammer | 10 | 5773 | 283 | -1.63 | -1.85 to -1.41 | -1.83 | 35% | +0.05 | -0.16 |
| any_hammer | 20 | 5573 | 274 | -1.25 | -1.55 to -0.94 | -1.48 | 40% | +0.05 | -0.24 |

## By market (10-day hold)

| Signal | Market | Trades | Mean net % | Median net % | % winners | Mean excess % |
|---|---|---|---|---|---|---|
| hammer_after_fall | AIM | 148 | -2.15 | -3.48 | 37% | -0.15 |
| hammer_after_fall | FTSE 250 | 73 | -1.56 | -0.76 | 45% | +0.54 |
| big_drop | AIM | 194 | -1.83 | -1.61 | 44% | -0.55 |
| big_drop | FTSE 250 | 103 | -2.25 | -2.69 | 36% | +0.07 |
| drop_then_hammer | AIM | 29 | -4.31 | -5.81 | 28% | -2.80 |
| drop_then_hammer | FTSE 250 | 8 | -0.70 | -0.18 | 50% | +1.35 |
| any_hammer | AIM | 2304 | -1.77 | -2.27 | 35% | -0.32 |
| any_hammer | FTSE 250 | 3469 | -1.53 | -1.65 | 35% | +0.30 |

Notes: any_hammer is every hammer candle regardless of what came before (a baseline for the shape alone). Unadjusted prices: a dividend paid during a holding period shows as a small loss. Days with 3x jumps are dropped as bad data.
