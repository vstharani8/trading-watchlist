# Momentum Scan Performance Audit — 2026-12-23

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 345. With forward data: 345.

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
| EXTENDED | 217 | 45.1% | -2.84% | 32.1% | -9.46% | 33.7% | -12.97% |
| TIGHT | 97 | 38.6% | -2.15% | 21.7% | -9.48% | 24.1% | -12.72% |
| EARLY | 14 | 50.0% | -3.21% | 25.0% | -8.06% | 25.0% | -10.97% |
| BELOW85 | 11 | 18.2% | -5.41% | 9.1% | -13.94% | 9.1% | -20.4% |
| PULLBACK | 6 | 50.0% | 0.45% | 50.0% | -1.28% | 25.0% | -10.87% |

## Performance by RS Bucket

| RS | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 95+ | 267 | 42.4% | -2.7% | 28.4% | -9.65% | 29.3% | -14.0% |
| 90-94 | 35 | 55.2% | -1.77% | 44.8% | -6.99% | 41.4% | -6.07% |
| 85-89 | 22 | 38.1% | -3.01% | 19.0% | -9.54% | 42.9% | -6.32% |
| <85 | 21 | 30.0% | -3.87% | 15.0% | -11.07% | 5.0% | -19.98% |

## Performance by dist10 Bucket

| dist10 zone | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tight (-2..0) | 14 | 22.2% | -3.53% | 11.1% | -5.01% | 33.3% | -11.61% |
| lifted (0..+5) | 106 | 39.6% | -2.23% | 22.0% | -10.22% | 20.9% | -13.85% |
| extended (>+5) | 217 | 45.1% | -2.84% | 32.1% | -9.46% | 33.7% | -12.97% |
| pullback (-5..-2) | 7 | 40.0% | -5.27% | 40.0% | -6.74% | 40.0% | -9.17% |
| deep-pb (<-5) | 1 | 0.0% | -0.67% | 0.0% | -0.67% | 0.0% | -0.67% |

## Performance by 1M Momentum Bucket

| 1M% | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 20-29% | 146 | 38.2% | -2.77% | 20.3% | -10.41% | 22.0% | -15.28% |
| 30-49% | 136 | 46.7% | -1.99% | 32.8% | -9.08% | 32.0% | -12.39% |
| 50+% | 63 | 42.6% | -4.2% | 37.0% | -8.27% | 42.6% | -9.68% |

## Top 12 Sectors (by 20d avg)

| Sector | N | 20d Win% | 20d Avg% |
|---|---:|---:|---:|
| Consumer Services | 4 | 50.0% | 1.94% |
| Commercial Services | 3 | 100.0% | 1.67% |
| Health Technology | 103 | 43.2% | -4.83% |
| Technology Services | 111 | 42.0% | -7.11% |
| Industrial Services | 9 | 0.0% | -7.81% |
| Health Services | 1 | 0.0% | -13.3% |
| Electronic Technology | 103 | 11.2% | -25.02% |
| Finance | 9 | 0.0% | -28.66% |
| Producer Manufacturing | 2 | 0.0% | -38.65% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| NTSK | 09-28 | TIGHT | 93.1 | +33.9% | 17.85 | 25.21 | +41.2% |
| NTSK | 09-25 | EXTENDED | 94.2 | +31.7% | 17.67 | 24.28 | +37.4% |
| IOVA | 09-25 | EXTENDED | 99.7 | +32.4% | 11.00 | 14.09 | +28.1% |
| IOVA | 09-28 | EXTENDED | 99.7 | +31.9% | 10.99 | 13.78 | +25.4% |
| MRNA | 10-06 | EXTENDED | 99.8 | +32.3% | 187.46 | 228.44 | +21.9% |
| GRAL | 10-01 | EXTENDED | 98.9 | +77.4% | 132.56 | 158.92 | +19.9% |
| CAI | 10-06 | TIGHT | 90.3 | +22.1% | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | TIGHT | 90.9 | +27.3% | 18.42 | 22.00 | +19.4% |
| RBRK | 09-28 | TIGHT | 95.5 | +21.0% | 113.09 | 133.40 | +18.0% |
| MRNA | 10-01 | EARLY | 99.8 | +43.6% | 188.94 | 222.76 | +17.9% |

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
| INTC | 10-02 | TIGHT | 98.7 | +38.2% | 119.33 | 65.76 | -44.9% |

## Suggested Rules (placeholder — finalize after reading the data)

- [FILL: which setup proxy to prioritize]
- [FILL: RS threshold]
- [FILL: dist10 zone preference]
- [FILL: 1M momentum threshold]
