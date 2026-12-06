# 4037 El Prado Blvd ("4037 Park Avenue") — Low Voltage Takeoff R0

12 October 2026 · internal · source: email "Fwd: 4037 Park Avenue" (Patrick Teets → Alex Younger, 8 Oct 2026), three PDFs

## Source files
| File | What it is | Date |
|---|---|---|
| 250407_4037 EL PRADO BLVD_LV_NM.pdf | Low-voltage device layout by Maxicon LV on Pacheco Architecture sheets A-2 / A-3 | Architect sheets 11-10-2024; PDF 7 Apr 2025 |
| 250407_4037 EL PRADO BLVD_HV_NM.pdf | Lighting plan L-1.0 / L-2.0 with Maxicon keypad locations | PDF 2 Apr 2025 |
| 250407_4037 EL PRADO BLVD_NM.pdf | Lutron panel wiring report, 10 sheets — header reads "9310 SW 70TH AVE - AMES RESIDENCE" | — |

## Device counts (from the Maxicon legend tables)
| Device | 1st floor | 2nd floor | Total |
|---|---:|---:|---:|
| Security cameras | 12 | 0 | 12 |
| Internet service entry point | 1 | 0 | 1 |
| Intercom | 1 | 0 | 1 |
| Junction box | 2 | 0 | 2 |
| Equipment rack | 1 | 0 | 1 |
| "SCB" (definition not on sheet) | 1 | 0 | 1 |
| Shade power panel | 1 | 0 | 1 |
| Shade drop, single (X1) | 11 | 4 | 15 |
| Shade drop, double (X2) | 0 | 9 | 9 |
| Sound bar | 1 | 1 | 2 |
| In-ceiling speakers | 8 | 4 | 12 |
| Subwoofer | 1 | 0 | 1 |
| Touch panel | 1 | 1 | 2 |
| Television locations | 3 | 5 | 8 |
| Wireless access points | 4 | 2 | 6 |
| Lighting keypads | 20 | 23 | 43 |

Shade motors if X2 = two motors: 11 + 4 + (9 × 2) = 33. Shade drops: 15 + 9 = 24.
Power-over-Ethernet devices: 12 cameras + 6 access points + 2 touch panels + 1 intercom = 21.
First-floor architectural text shows 4 television labels (guest bedroom, staff room, family room "above", covered terrace) against 3 in the legend — to confirm.

## Lutron wiring report (Ames Residence header)
| Panel | Model | Modules | Zones used / outputs | Watts |
|---|---|---:|---:|---:|
| 001 | PD8-65A-120L3-20 | 8 × LQSE-4A5-120-D | 32 / 32 | 6,072 |
| 002 | PD8-65A-120L3-20 | 8 × LQSE-4A5-120-D | 32 / 32 | 5,616 |
| 003 | PD8-65A-120L3-20 | 4 × 4A5, 1 × 4T5, 3 × 4S8 | 30 / 32 | 5,952 |
| 004 | PD6-42T-DV | 2 × LQSE-4S8-120-D | 5 / 8 | 1,440 |
| Total | | 26 | 99 / 104 | 19,080 |

Module totals: 20 × 4A5 (80 dimmed, all used) · 1 × 4T5 (2 of 4 used, fans) · 5 × 4S8 (17 of 20 used). 80 + 2 + 17 = 99.
Panel watt checks recomputed from module subtotals; all four match the report.
Open: address and room names differ from Prado; panel 004 has no assignment; fans on the 0–10 volt module.

## CES reference sell prices that apply (pricing/CES_Past_Quote_Sell_Prices.csv)
| Item | Qty | Unit sell | Line | Source |
|---|---:|---:|---:|---|
| Ubiquiti UDM-Pro-Max gateway | 1 | 750 | 750 | #257 |
| Ubiquiti U7-Pro-XGS access point | 6 | 370 | 2,220 | #257 |
| Ubiquiti G5 Turret Ultra camera | 12 | 170 | 2,040 | #257 |
| 2N IP Verso 2.0 intercom (main unit only) | 1 | 2,800 | 2,800 | #282 |
| Origin PC60 in-ceiling pair | 6 | 450 | 2,700 | #257 |
| Origin ProA1200.2 amplifier | 1 | 2,800 | 2,800 | #257 |
| Strong ceiling/wall mount | 8 | 400 | 3,200 | #257 |
| Strong 21U rack | 1 | 1,100 | 1,100 | #257 |
| SurgeX 3000 VA UPS | 1 | 2,200 | 2,200 | #257 |
| Ubiquiti USP-PDU-Pro | 1 | 350 | 350 | #257 |
| Crestron MC4-R processor (reference) | 1 | 1,000 | 1,000 | #257 |
| Partial subtotal | | | 21,160 | |

Camera margin check: $151 cost (with surcharges) ÷ (1 − 0.30) = $215.71 per camera; 12 × 215.71 = $2,588.57 vs $2,040 at the #257 price.

Not priced (no CES cost file): Lutron keypads, panels and modules; shades and motors; touch panels; sound bars, left-center-right speakers, subwoofer; televisions; 24-port PoE switch; network recorder; labor.
