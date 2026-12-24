# Pattern Performance Audit — 2026-12-24

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 217. With forward data: 217.

> Each scan appearance is treated as an independent entry signal. Tickers appearing
> on consecutive days are NOT deduped — pattern repeat-ability is part of the answer.

## Performance by Setup Type

| Setup | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 📐 Tight | 123 | 43.7% | -0.77% | 26.1% | -7.41% | 36.1% | -6.88% |
| 🌀 Coil | 65 | 51.6% | 0.42% | 46.9% | -3.19% | 35.9% | -4.92% |
| 📍 Near | 29 | 51.7% | 0.87% | 44.8% | -4.09% | 44.8% | -4.57% |

## Performance by Tier

| Tier | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tier2 | 118 | 44.3% | -0.85% | 32.2% | -6.91% | 38.3% | -7.47% |
| tier1 | 99 | 50.5% | 0.61% | 38.1% | -4.23% | 36.1% | -4.19% |

## Performance by RS Bucket

| RS Bucket | N | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|
| 95+ | 126 | 31.7% | -6.94% | 31.7% | -9.17% |
| 90-94 | 55 | 42.6% | -3.98% | 38.9% | -4.27% |
| 85-89 | 36 | 34.3% | -3.88% | 54.3% | 2.67% |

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
| AEHR | 09-28 | 📐 Tight | 98.6 | 98.49 | 56.60 | -42.5% |
| FCEL | 10-05 | 🌀 Coil | 95.3 | 18.07 | 10.50 | -41.9% |
| NBIS | 10-06 | 📐 Tight | 93.2 | 249.87 | 151.64 | -39.3% |
| NBIS | 10-05 | 📐 Tight | 95.7 | 232.57 | 141.39 | -39.2% |
| TTMI | 10-06 | 📐 Tight | 89.2 | 132.71 | 81.63 | -38.5% |
| COHR | 10-02 | 🌀 Coil | 94.7 | 337.04 | 210.32 | -37.6% |
| SNDK | 10-05 | 📐 Tight | 99.9 | 213.02 | 134.38 | -36.9% |

## Suggested Rules (placeholder — finalize after reading the data)

- [FILL: which setup type to prioritize]
- [FILL: RS threshold]
- [FILL: dist10 zone preference]
- [FILL: tier preference]
