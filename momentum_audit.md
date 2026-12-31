# Momentum Scan Performance Audit — 2026-12-31

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 297. With forward data: 297.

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
| EXTENDED | 183 | 44.4% | -1.33% | 43.3% | -4.1% | 42.7% | -6.03% |
| TIGHT | 81 | 41.8% | -1.37% | 35.4% | -3.78% | 36.7% | -5.4% |
| EARLY | 19 | 50.0% | -0.87% | 50.0% | -1.93% | 50.0% | -2.51% |
| BELOW85 | 7 | 0.0% | -9.87% | 0.0% | -15.38% | 0.0% | -20.74% |
| PULLBACK | 7 | 14.3% | -2.82% | 14.3% | -3.94% | 14.3% | -3.94% |

## Performance by RS Bucket

| RS | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 95+ | 230 | 43.2% | -1.02% | 43.7% | -3.19% | 43.2% | -5.26% |
| 90-94 | 34 | 50.0% | -1.86% | 44.1% | -5.08% | 41.2% | -5.28% |
| 85-89 | 17 | 47.1% | -2.2% | 17.6% | -7.17% | 29.4% | -7.06% |
| <85 | 16 | 6.7% | -7.54% | 0.0% | -12.06% | 0.0% | -15.31% |

## Performance by dist10 Bucket

| dist10 zone | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tight (-2..0) | 15 | 21.4% | -3.98% | 7.1% | -5.21% | 14.3% | -8.19% |
| lifted (0..+5) | 91 | 44.3% | -1.24% | 40.9% | -3.75% | 40.9% | -5.41% |
| extended (>+5) | 183 | 44.4% | -1.33% | 43.3% | -4.1% | 42.7% | -6.03% |
| pullback (-5..-2) | 7 | 14.3% | -4.96% | 14.3% | -5.9% | 14.3% | -3.48% |
| deep-pb (<-5) | 1 | 0.0% | -3.65% | 0.0% | -9.27% | 0.0% | -9.27% |

## Performance by 1M Momentum Bucket

| 1M% | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 20-29% | 123 | 43.7% | -1.03% | 37.8% | -4.3% | 39.5% | -6.18% |
| 30-49% | 108 | 42.5% | -1.8% | 41.5% | -4.34% | 40.6% | -5.83% |
| 50+% | 66 | 39.7% | -2.0% | 41.3% | -3.35% | 39.7% | -5.45% |

## Top 12 Sectors (by 20d avg)

| Sector | N | 20d Win% | 20d Avg% |
|---|---:|---:|---:|
| Technology Services | 134 | 75.8% | 2.96% |
| Commercial Services | 3 | 33.3% | -0.91% |
| Consumer Services | 5 | 20.0% | -2.57% |
| Retail Trade | 1 | 0.0% | -5.93% |
| Health Technology | 77 | 14.3% | -7.18% |
| Industrial Services | 3 | 0.0% | -9.23% |
| Health Services | 1 | 0.0% | -13.3% |
| Producer Manufacturing | 8 | 0.0% | -14.47% |
| Electronic Technology | 61 | 8.5% | -20.17% |
| Finance | 4 | 0.0% | -42.29% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| MRNA | 10-06 | EXTENDED | 99.8 | +32.3% | 187.46 | 228.44 | +21.9% |
| RPD | 12-23 | TIGHT | 97.7 | +27.8% | 19.19 | 23.23 | +21.1% |
| RBRK | 12-20 | EXTENDED | 95.5 | +28.5% | 139.40 | 167.97 | +20.5% |
| RBRK | 12-21 | EXTENDED | 96.1 | +24.7% | 139.40 | 167.97 | +20.5% |
| RBRK | 12-22 | EXTENDED | 96.5 | +25.6% | 140.37 | 167.97 | +19.7% |
| CAI | 10-06 | TIGHT | 90.3 | +22.1% | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | TIGHT | 90.9 | +27.3% | 18.42 | 22.00 | +19.4% |
| NLST | 12-18 | EXTENDED | 99.8 | +29.1% | 5.43 | 6.48 | +19.3% |
| RBRK | 12-23 | EXTENDED | 96.5 | +23.4% | 141.25 | 167.97 | +18.9% |
| RBRK | 12-24 | EXTENDED | 96.8 | +28.1% | 142.82 | 167.97 | +17.6% |

## Bottom 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| XRPN | 10-05 | EXTENDED | 99.7 | +274.7% | 38.65 | 11.70 | -69.7% |
| QMCO | 10-05 | EXTENDED | 99.8 | +43.5% | 34.01 | 16.73 | -50.8% |
| AEHR | 10-05 | EXTENDED | 98.8 | +37.3% | 104.40 | 51.47 | -50.7% |
| INTC | 10-05 | TIGHT | 98.5 | +34.3% | 116.19 | 59.97 | -48.4% |
| QMCO | 10-06 | EXTENDED | 99.7 | +39.0% | 33.47 | 17.67 | -47.2% |
| INTC | 10-06 | TIGHT | 97.5 | +25.7% | 112.50 | 60.55 | -46.2% |
| FCEL | 10-06 | EXTENDED | 95.1 | +24.4% | 20.65 | 11.21 | -45.7% |
| AXTI | 10-05 | EXTENDED | 100.0 | +52.3% | 86.66 | 48.20 | -44.4% |
| IOVA | 10-05 | EXTENDED | 99.9 | +71.1% | 14.15 | 8.02 | -43.3% |
| FCEL | 10-05 | EXTENDED | 95.3 | +20.7% | 18.07 | 10.50 | -41.9% |

## Suggested Rules (placeholder — finalize after reading the data)

- [FILL: which setup proxy to prioritize]
- [FILL: RS threshold]
- [FILL: dist10 zone preference]
- [FILL: 1M momentum threshold]
