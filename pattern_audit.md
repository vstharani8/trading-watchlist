# Pattern Performance Audit — 2026-12-30

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 182. With forward data: 182.

> Each scan appearance is treated as an independent entry signal. Tickers appearing
> on consecutive days are NOT deduped — pattern repeat-ability is part of the answer.

## Performance by Setup Type

| Setup | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 📐 Tight | 111 | 37.3% | -1.33% | 30.4% | -5.83% | 38.2% | -4.93% |
| 🌀 Coil | 50 | 64.6% | 0.76% | 62.5% | -1.86% | 60.4% | -2.19% |
| 📍 Near | 21 | 28.6% | -0.77% | 33.3% | -3.58% | 33.3% | -6.17% |

## Performance by Tier

| Tier | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tier2 | 104 | 34.7% | -1.53% | 34.7% | -4.82% | 38.8% | -5.42% |
| tier1 | 78 | 56.2% | 0.47% | 46.6% | -3.93% | 50.7% | -2.83% |

## Performance by RS Bucket

| RS Bucket | N | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|
| 95+ | 100 | 37.9% | -5.39% | 42.1% | -6.08% |
| 90-94 | 51 | 53.2% | -2.35% | 53.2% | -1.91% |
| 85-89 | 31 | 24.1% | -4.72% | 34.5% | -2.44% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|
| REPL | 10-06 | 📐 Tight | 96.4 | 13.25 | 20.65 | +55.9% |
| TENB | 10-02 | 🌀 Coil | 88.7 | 36.85 | 50.75 | +37.7% |
| NTSK | 10-02 | 📍 Near | 91.2 | 17.75 | 24.30 | +36.9% |
| REPL | 10-02 | 📐 Tight | 97.3 | 13.07 | 17.61 | +34.7% |
| RBRK | 12-18 | 🌀 Coil | 93.6 | 131.25 | 164.62 | +25.4% |
| RPD | 12-23 | 📍 Near | 97.7 | 19.19 | 23.90 | +24.5% |
| TENB | 10-05 | 🌀 Coil | 89.4 | 38.51 | 47.45 | +23.2% |
| CAI | 10-06 | 📐 Tight | 90.3 | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | 📐 Tight | 90.9 | 18.42 | 22.00 | +19.4% |
| TENB | 10-06 | 📐 Tight | 88.0 | 39.47 | 47.03 | +19.1% |

## Bottom 10 — 20d Returns

| Ticker | Date | Setup | RS | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|
| INTC | 10-05 | 📍 Near | 98.5 | 116.19 | 59.97 | -48.4% |
| INTC | 10-06 | 📍 Near | 97.5 | 112.50 | 60.55 | -46.2% |
| FCEL | 10-06 | 🌀 Coil | 95.1 | 20.65 | 11.21 | -45.7% |
| FCEL | 10-05 | 🌀 Coil | 95.3 | 18.07 | 10.50 | -41.9% |
| NBIS | 10-06 | 📐 Tight | 93.2 | 249.87 | 151.64 | -39.3% |
| NBIS | 10-05 | 📐 Tight | 95.7 | 232.57 | 141.39 | -39.2% |
| TTMI | 10-06 | 📐 Tight | 89.2 | 132.71 | 81.63 | -38.5% |
| COHR | 10-02 | 🌀 Coil | 94.7 | 337.04 | 210.32 | -37.6% |
| SNDK | 10-05 | 📐 Tight | 99.9 | 213.02 | 134.38 | -36.9% |
| ALAB | 10-05 | 📍 Near | 96.9 | 362.34 | 229.67 | -36.6% |

## Suggested Rules (placeholder — finalize after reading the data)

- [FILL: which setup type to prioritize]
- [FILL: RS threshold]
- [FILL: dist10 zone preference]
- [FILL: tier preference]
