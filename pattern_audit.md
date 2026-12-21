# Pattern Performance Audit — 2026-12-21

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 238. With forward data: 238.

> Each scan appearance is treated as an independent entry signal. Tickers appearing
> on consecutive days are NOT deduped — pattern repeat-ability is part of the answer.

## Performance by Setup Type

| Setup | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 📐 Tight | 130 | 54.0% | 0.17% | 30.1% | -7.16% | 36.3% | -9.04% |
| 🌀 Coil | 80 | 57.4% | 0.88% | 48.5% | -2.75% | 32.4% | -7.59% |
| 📍 Near | 28 | 45.8% | -0.19% | 37.5% | -6.29% | 25.0% | -11.77% |

## Performance by Tier

| Tier | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tier2 | 129 | 51.4% | -0.34% | 33.9% | -7.26% | 31.2% | -11.9% |
| tier1 | 109 | 57.3% | 1.16% | 40.6% | -3.71% | 36.5% | -5.44% |

## Performance by RS Bucket

| RS Bucket | N | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|
| 95+ | 131 | 30.6% | -7.39% | 24.3% | -13.4% |
| 90-94 | 60 | 51.9% | -3.25% | 42.3% | -5.97% |
| 85-89 | 47 | 35.7% | -3.77% | 47.6% | -0.53% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|
| REPL | 10-06 | 📐 Tight | 96.4 | 13.25 | 20.65 | +55.9% |
| FIGS | 09-28 | 📐 Tight | 85.1 | 13.62 | 20.83 | +52.9% |
| NTSK | 09-30 | 📍 Near | 90.5 | 17.44 | 26.52 | +52.1% |
| NTSK | 10-01 | 📍 Near | 90.3 | 17.85 | 26.19 | +46.7% |
| FIGS | 09-29 | 📐 Tight | 88.7 | 14.06 | 20.48 | +45.7% |
| TENB | 10-01 | 🌀 Coil | 88.9 | 36.11 | 51.78 | +43.4% |
| TENB | 10-02 | 🌀 Coil | 88.7 | 36.85 | 50.75 | +37.7% |
| NTSK | 10-02 | 📍 Near | 91.2 | 17.75 | 24.30 | +36.9% |
| REPL | 10-02 | 📐 Tight | 97.3 | 13.07 | 17.61 | +34.7% |
| TENB | 09-30 | 🌀 Coil | 87.0 | 36.39 | 48.72 | +33.9% |

## Bottom 10 — 20d Returns

| Ticker | Date | Setup | RS | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|
| INTC | 10-05 | 📍 Near | 98.5 | 116.19 | 59.97 | -48.4% |
| INTC | 10-06 | 📍 Near | 97.5 | 112.50 | 60.55 | -46.2% |
| FCEL | 10-06 | 🌀 Coil | 95.1 | 20.65 | 11.21 | -45.7% |
| AEHR | 09-24 | 🌀 Coil | 98.1 | 97.42 | 55.65 | -42.9% |
| AEHR | 09-28 | 📐 Tight | 98.6 | 98.49 | 56.60 | -42.5% |
| FCEL | 10-05 | 🌀 Coil | 95.3 | 18.07 | 10.50 | -41.9% |
| NBIS | 10-06 | 📐 Tight | 93.2 | 249.87 | 151.64 | -39.3% |
| NBIS | 10-05 | 📐 Tight | 95.7 | 232.57 | 141.39 | -39.2% |
| TTMI | 10-06 | 📐 Tight | 89.2 | 132.71 | 81.63 | -38.5% |
| COHR | 10-02 | 🌀 Coil | 94.7 | 337.04 | 210.32 | -37.6% |

## Suggested Rules (placeholder — finalize after reading the data)

- [FILL: which setup type to prioritize]
- [FILL: RS threshold]
- [FILL: dist10 zone preference]
- [FILL: tier preference]
