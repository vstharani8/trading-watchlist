# Momentum Scan Performance Audit — 2026-12-24

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 342. With forward data: 342.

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
| EXTENDED | 213 | 49.8% | -2.55% | 38.8% | -8.65% | 41.3% | -10.99% |
| TIGHT | 101 | 43.6% | -1.49% | 29.8% | -7.82% | 33.0% | -9.78% |
| EARLY | 14 | 30.8% | -1.88% | 23.1% | -4.57% | 23.1% | -4.08% |
| BELOW85 | 9 | 22.2% | -5.12% | 11.1% | -12.67% | 11.1% | -19.37% |
| PULLBACK | 5 | 60.0% | -0.02% | 40.0% | -2.24% | 40.0% | -5.33% |

## Performance by RS Bucket

| RS | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 95+ | 267 | 47.4% | -2.21% | 36.3% | -8.27% | 38.2% | -10.99% |
| 90-94 | 35 | 54.5% | -1.39% | 42.4% | -6.54% | 39.4% | -6.48% |
| 85-89 | 22 | 42.9% | -2.17% | 23.8% | -8.38% | 47.6% | -4.98% |
| <85 | 18 | 23.5% | -4.51% | 11.8% | -11.18% | 5.9% | -17.92% |

## Performance by dist10 Bucket

| dist10 zone | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tight (-2..0) | 14 | 23.1% | -1.92% | 23.1% | -2.71% | 38.5% | -4.96% |
| lifted (0..+5) | 108 | 43.6% | -1.55% | 28.7% | -8.35% | 28.7% | -10.69% |
| extended (>+5) | 213 | 49.8% | -2.55% | 38.8% | -8.65% | 41.3% | -10.99% |
| pullback (-5..-2) | 6 | 50.0% | -4.75% | 33.3% | -6.67% | 50.0% | -4.88% |
| deep-pb (<-5) | 1 | 0.0% | -0.44% | 0.0% | -0.44% | 0.0% | -0.44% |

## Performance by 1M Momentum Bucket

| 1M% | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 20-29% | 143 | 42.5% | -2.27% | 27.6% | -8.81% | 31.3% | -11.45% |
| 30-49% | 134 | 52.0% | -1.51% | 39.4% | -8.21% | 39.4% | -10.68% |
| 50+% | 65 | 44.3% | -3.72% | 41.0% | -7.11% | 45.9% | -8.06% |

## Top 12 Sectors (by 20d avg)

| Sector | N | 20d Win% | 20d Avg% |
|---|---:|---:|---:|
| Consumer Services | 5 | 75.0% | 4.59% |
| Commercial Services | 3 | 100.0% | 2.2% |
| Technology Services | 114 | 56.3% | -3.68% |
| Health Technology | 102 | 40.8% | -4.36% |
| Industrial Services | 8 | 0.0% | -6.63% |
| Health Services | 1 | 0.0% | -13.3% |
| Electronic Technology | 98 | 16.8% | -23.49% |
| Finance | 8 | 0.0% | -28.29% |
| Producer Manufacturing | 3 | 0.0% | -38.65% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| NTSK | 09-28 | TIGHT | 93.1 | +33.9% | 17.85 | 25.21 | +41.2% |
| IOVA | 09-28 | EXTENDED | 99.7 | +31.9% | 10.99 | 13.78 | +25.4% |
| MRNA | 10-06 | EXTENDED | 99.8 | +32.3% | 187.46 | 228.44 | +21.9% |
| GRAL | 10-01 | EXTENDED | 98.9 | +77.4% | 132.56 | 158.92 | +19.9% |
| CAI | 10-06 | TIGHT | 90.3 | +22.1% | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | TIGHT | 90.9 | +27.3% | 18.42 | 22.00 | +19.4% |
| RBRK | 09-28 | TIGHT | 95.5 | +21.0% | 113.09 | 133.40 | +18.0% |
| MRNA | 10-01 | EARLY | 99.8 | +43.6% | 188.94 | 222.76 | +17.9% |
| MRNA | 10-02 | TIGHT | 99.8 | +34.7% | 190.01 | 221.72 | +16.7% |
| RPD | 12-23 | TIGHT | 97.7 | +27.8% | 19.19 | 21.83 | +13.8% |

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
