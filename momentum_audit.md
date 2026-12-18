# Momentum Scan Performance Audit — 2026-12-18

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 309. With forward data: 287.

Setup proxies are DERIVED (no native label in momentum_scan):
- **TIGHT**: RS≥85 AND dist10 in [-2%, +4%] — same filter as momentum_tight
- **EXTENDED**: dist10 > +5% — already run, late entry
- **PULLBACK**: RS≥85 AND dist10 < -2%
- **EARLY**: RS≥85 AND dist10 in (+4%, +5%]
- **WATCH**: RS≥85 but doesn't fit cleanly
- **BELOW85**: RS<85 (passes momentum criteria but low RS)

## Performance by Setup Proxy

| Setup | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| EXTENDED | 191 | 36.6% | -3.51% | 24.1% | -10.48% | 18.8% | -18.66% |
| TIGHT | 68 | 42.6% | -2.2% | 25.0% | -10.68% | 17.6% | -16.98% |
| BELOW85 | 14 | 21.4% | -5.15% | 14.3% | -13.04% | 7.1% | -20.95% |
| EARLY | 12 | 58.3% | 1.71% | 50.0% | -0.1% | 25.0% | -7.53% |
| PULLBACK | 2 | 50.0% | 0.74% | 50.0% | -2.72% | 0.0% | -21.89% |

## Performance by RS Bucket

| RS | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 95+ | 208 | 40.9% | -2.61% | 26.4% | -10.08% | 17.8% | -18.74% |
| <85 | 36 | 25.0% | -5.16% | 19.4% | -10.66% | 8.3% | -22.32% |
| 90-94 | 23 | 39.1% | -3.54% | 34.8% | -10.01% | 21.7% | -11.99% |
| 85-89 | 20 | 35.0% | -3.0% | 10.0% | -10.39% | 35.0% | -8.4% |

## Performance by dist10 Bucket

| dist10 zone | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tight (-2..0) | 7 | 28.6% | -5.04% | 28.6% | -5.0% | 28.6% | -19.12% |
| lifted (0..+5) | 85 | 43.5% | -1.61% | 27.1% | -9.95% | 15.3% | -16.49% |
| extended (>+5) | 191 | 36.6% | -3.51% | 24.1% | -10.48% | 18.8% | -18.66% |
| pullback (-5..-2) | 4 | 25.0% | -6.84% | 25.0% | -8.67% | 25.0% | -11.71% |

## Performance by 1M Momentum Bucket

| 1M% | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 20-29% | 134 | 33.6% | -3.33% | 20.1% | -10.74% | 13.4% | -20.3% |
| 30-49% | 114 | 44.7% | -1.74% | 29.8% | -9.01% | 18.4% | -16.11% |
| 50+% | 39 | 35.9% | -5.76% | 28.2% | -11.58% | 33.3% | -15.1% |

## Top 12 Sectors (by 20d avg)

| Sector | N | 20d Win% | 20d Avg% |
|---|---:|---:|---:|
| Consumer Services | 1 | 0.0% | -2.92% |
| Health Technology | 73 | 47.9% | -3.74% |
| Industrial Services | 10 | 0.0% | -8.9% |
| Process Industries | 1 | 0.0% | -12.28% |
| Health Services | 1 | 0.0% | -13.3% |
| Technology Services | 68 | 13.2% | -19.49% |
| Electronic Technology | 116 | 6.9% | -25.27% |
| Finance | 15 | 0.0% | -28.09% |
| Producer Manufacturing | 2 | 0.0% | -38.65% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| NTSK | 09-28 | TIGHT | 93.1 | +33.9% | 17.85 | 25.21 | +41.2% |
| IOVA | 09-21 | EXTENDED | 99.5 | +42.4% | 10.19 | 14.21 | +39.5% |
| NTSK | 09-25 | EXTENDED | 94.2 | +31.7% | 17.67 | 24.28 | +37.4% |
| MRNA | 09-23 | EXTENDED | 99.9 | +37.1% | 182.11 | 245.81 | +35.0% |
| MRNA | 09-22 | EXTENDED | 99.9 | +29.9% | 182.56 | 242.08 | +32.6% |
| MRNA | 09-21 | EARLY | 99.8 | +32.8% | 172.94 | 226.89 | +31.2% |
| IOVA | 09-24 | EARLY | 99.6 | +26.1% | 10.80 | 14.14 | +30.9% |
| IOVA | 09-25 | EXTENDED | 99.7 | +32.4% | 11.00 | 14.09 | +28.1% |
| IOVA | 09-28 | EXTENDED | 99.7 | +31.9% | 10.99 | 13.78 | +25.4% |
| MRNA | 10-06 | EXTENDED | 99.8 | +32.3% | 187.46 | 228.44 | +21.9% |

## Bottom 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| XRPN | 10-05 | EXTENDED | 99.7 | +274.7% | 38.65 | 11.70 | -69.7% |
| QMCO | 10-05 | EXTENDED | 99.8 | +43.5% | 34.01 | 16.73 | -50.8% |
| AEHR | 10-05 | EXTENDED | 98.8 | +37.3% | 104.40 | 51.47 | -50.7% |
| AEHR | 10-02 | TIGHT | 98.9 | +30.4% | 107.21 | 54.89 | -48.8% |
| INTC | 10-05 | TIGHT | 98.5 | +34.3% | 116.19 | 59.97 | -48.4% |
| QMCO | 10-06 | EXTENDED | 99.7 | +39.0% | 33.47 | 17.67 | -47.2% |
| QMCO | 10-02 | EXTENDED | 99.8 | +33.7% | 34.50 | 18.27 | -47.0% |
| INTC | 10-06 | TIGHT | 97.5 | +25.7% | 112.50 | 60.55 | -46.2% |
| FCEL | 10-06 | EXTENDED | 95.1 | +24.4% | 20.65 | 11.21 | -45.7% |
| RIOT | 09-24 | EXTENDED | 83.7 | +23.3% | 23.48 | 12.89 | -45.1% |

## Suggested Rules (placeholder — finalize after reading the data)

- [FILL: which setup proxy to prioritize]
- [FILL: RS threshold]
- [FILL: dist10 zone preference]
- [FILL: 1M momentum threshold]
