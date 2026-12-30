# Momentum Scan Performance Audit — 2026-12-30

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 315. With forward data: 315.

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
| EXTENDED | 190 | 46.7% | -1.34% | 48.4% | -4.76% | 49.5% | -6.61% |
| TIGHT | 91 | 43.8% | -1.5% | 36.0% | -5.78% | 37.1% | -7.52% |
| EARLY | 19 | 50.0% | -0.32% | 50.0% | -2.14% | 50.0% | -1.89% |
| BELOW85 | 8 | 0.0% | -10.02% | 0.0% | -16.33% | 14.3% | -21.01% |
| PULLBACK | 7 | 0.0% | -3.71% | 0.0% | -4.54% | 0.0% | -4.54% |

## Performance by RS Bucket

| RS | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 95+ | 244 | 45.1% | -1.06% | 45.9% | -4.38% | 46.8% | -6.38% |
| 90-94 | 35 | 47.1% | -2.26% | 44.1% | -5.99% | 41.2% | -6.11% |
| <85 | 18 | 17.6% | -6.96% | 11.8% | -12.17% | 17.6% | -15.84% |
| 85-89 | 18 | 50.0% | -1.85% | 27.8% | -7.24% | 38.9% | -6.55% |

## Performance by dist10 Bucket

| dist10 zone | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tight (-2..0) | 14 | 21.4% | -4.15% | 7.1% | -5.48% | 14.3% | -8.45% |
| lifted (0..+5) | 102 | 45.9% | -1.25% | 40.8% | -5.73% | 40.8% | -7.44% |
| extended (>+5) | 190 | 46.7% | -1.34% | 48.4% | -4.76% | 49.5% | -6.61% |
| pullback (-5..-2) | 8 | 0.0% | -6.77% | 0.0% | -6.99% | 14.3% | -3.25% |
| deep-pb (<-5) | 1 | 0.0% | -3.65% | 0.0% | -7.54% | 0.0% | -7.54% |

## Performance by 1M Momentum Bucket

| 1M% | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 20-29% | 130 | 43.7% | -1.27% | 39.7% | -5.55% | 42.9% | -7.25% |
| 30-49% | 117 | 45.0% | -1.89% | 46.8% | -5.59% | 45.9% | -7.21% |
| 50+% | 68 | 43.1% | -1.62% | 41.5% | -3.71% | 43.1% | -5.63% |

## Top 12 Sectors (by 20d avg)

| Sector | N | 20d Win% | 20d Avg% |
|---|---:|---:|---:|
| Technology Services | 132 | 76.0% | 2.84% |
| Commercial Services | 3 | 100.0% | 0.62% |
| Consumer Services | 5 | 40.0% | 0.12% |
| Retail Trade | 1 | 0.0% | -4.45% |
| Health Technology | 86 | 21.4% | -7.16% |
| Industrial Services | 4 | 0.0% | -8.13% |
| Producer Manufacturing | 7 | 33.3% | -13.3% |
| Health Services | 1 | 0.0% | -13.3% |
| Electronic Technology | 71 | 19.1% | -22.21% |
| Finance | 5 | 0.0% | -39.05% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| RPD | 12-23 | TIGHT | 97.7 | +27.8% | 19.19 | 23.90 | +24.5% |
| NLST | 12-18 | EXTENDED | 99.8 | +29.1% | 5.43 | 6.68 | +23.0% |
| MRNA | 10-06 | EXTENDED | 99.8 | +32.3% | 187.46 | 228.44 | +21.9% |
| CAI | 10-06 | TIGHT | 90.3 | +22.1% | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | TIGHT | 90.9 | +27.3% | 18.42 | 22.00 | +19.4% |
| RPD | 12-22 | EXTENDED | 98.4 | +36.5% | 20.19 | 23.90 | +18.4% |
| RBRK | 12-20 | EXTENDED | 95.5 | +28.5% | 139.40 | 164.62 | +18.1% |
| RBRK | 12-21 | EXTENDED | 96.1 | +24.7% | 139.40 | 164.62 | +18.1% |
| RBRK | 12-22 | EXTENDED | 96.5 | +25.6% | 140.37 | 164.62 | +17.3% |
| MRNA | 10-02 | TIGHT | 99.8 | +34.7% | 190.01 | 221.72 | +16.7% |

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
