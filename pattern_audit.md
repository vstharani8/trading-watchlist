# Pattern Performance Audit — 2026-12-28

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 200. With forward data: 200.

> Each scan appearance is treated as an independent entry signal. Tickers appearing
> on consecutive days are NOT deduped — pattern repeat-ability is part of the answer.

## Performance by Setup Type

| Setup | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 📐 Tight | 115 | 34.0% | -2.05% | 17.0% | -9.06% | 31.0% | -6.96% |
| 🌀 Coil | 59 | 55.4% | 0.18% | 51.8% | -3.51% | 42.9% | -3.65% |
| 📍 Near | 26 | 36.0% | -1.07% | 36.0% | -5.03% | 44.0% | -3.75% |

## Performance by Tier

| Tier | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tier2 | 111 | 32.7% | -2.31% | 23.5% | -7.96% | 33.7% | -6.69% |
| tier1 | 89 | 50.6% | 0.06% | 38.6% | -5.4% | 39.8% | -4.08% |

## Performance by RS Bucket

| RS Bucket | N | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|
| 95+ | 112 | 23.3% | -8.3% | 30.1% | -8.38% |
| 90-94 | 50 | 45.7% | -4.04% | 43.5% | -2.34% |
| 85-89 | 38 | 31.2% | -5.84% | 46.9% | -0.72% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|
| REPL | 10-06 | 📐 Tight | 96.4 | 13.25 | 20.65 | +55.9% |
| NTSK | 09-30 | 📍 Near | 90.5 | 17.44 | 26.52 | +52.1% |
| NTSK | 10-01 | 📍 Near | 90.3 | 17.85 | 26.19 | +46.7% |
| TENB | 10-01 | 🌀 Coil | 88.9 | 36.11 | 51.78 | +43.4% |
| TENB | 10-02 | 🌀 Coil | 88.7 | 36.85 | 50.75 | +37.7% |
| NTSK | 10-02 | 📍 Near | 91.2 | 17.75 | 24.30 | +36.9% |
| REPL | 10-02 | 📐 Tight | 97.3 | 13.07 | 17.61 | +34.7% |
| TENB | 09-30 | 🌀 Coil | 87.0 | 36.39 | 48.72 | +33.9% |
| REPL | 10-01 | 📐 Tight | 97.1 | 13.45 | 17.39 | +29.3% |
| TENB | 10-05 | 🌀 Coil | 89.4 | 38.51 | 47.45 | +23.2% |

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
