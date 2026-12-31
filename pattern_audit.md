# Pattern Performance Audit — 2026-12-31

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 171. With forward data: 171.

> Each scan appearance is treated as an independent entry signal. Tickers appearing
> on consecutive days are NOT deduped — pattern repeat-ability is part of the answer.

## Performance by Setup Type

| Setup | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 📐 Tight | 104 | 35.1% | -1.85% | 34.0% | -4.11% | 39.2% | -3.74% |
| 🌀 Coil | 47 | 62.2% | 0.38% | 57.8% | -1.37% | 55.6% | -2.3% |
| 📍 Near | 20 | 25.0% | -1.98% | 30.0% | -4.81% | 30.0% | -9.03% |

## Performance by Tier

| Tier | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tier2 | 96 | 34.0% | -1.96% | 35.1% | -3.84% | 39.4% | -4.57% |
| tier1 | 75 | 51.5% | -0.25% | 47.1% | -2.89% | 47.1% | -3.19% |

## Performance by RS Bucket

| RS Bucket | N | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|
| 95+ | 93 | 42.0% | -3.91% | 44.3% | -5.11% |
| 90-94 | 48 | 51.1% | -1.19% | 48.9% | -1.63% |
| 85-89 | 30 | 17.2% | -5.49% | 27.6% | -4.28% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|
| REPL | 10-06 | 📐 Tight | 96.4 | 13.25 | 20.65 | +55.9% |
| RBRK | 12-18 | 🌀 Coil | 93.6 | 131.25 | 167.97 | +28.0% |
| TENB | 10-05 | 🌀 Coil | 89.4 | 38.51 | 47.45 | +23.2% |
| RPD | 12-23 | 📍 Near | 97.7 | 19.19 | 23.23 | +21.1% |
| CAI | 10-06 | 📐 Tight | 90.3 | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | 📐 Tight | 90.9 | 18.42 | 22.00 | +19.4% |
| TENB | 10-06 | 📐 Tight | 88.0 | 39.47 | 47.03 | +19.1% |
| RPD | 12-18 | 📍 Near | 97.9 | 20.34 | 23.23 | +14.2% |
| OKTA | 12-18 | 🌀 Coil | 97.3 | 223.88 | 248.97 | +11.2% |
| NTSK | 10-06 | 📐 Tight | 88.9 | 19.64 | 21.84 | +11.2% |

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
| SNDK | 10-05 | 📐 Tight | 99.9 | 213.02 | 134.38 | -36.9% |
| ALAB | 10-05 | 📍 Near | 96.9 | 362.34 | 229.67 | -36.6% |
| CIEN | 10-06 | 📐 Tight | 88.2 | 443.65 | 300.08 | -32.4% |

## Suggested Rules (placeholder — finalize after reading the data)

- [FILL: which setup type to prioritize]
- [FILL: RS threshold]
- [FILL: dist10 zone preference]
- [FILL: tier preference]
