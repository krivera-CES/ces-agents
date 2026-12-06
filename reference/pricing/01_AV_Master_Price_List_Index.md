# CES Spaces — AV & Low Voltage Master Price List (index)

**Revision R2 · 1 October 2026 · CONFIDENTIAL — internal buy pricing**

Google Sheet (owner karenrstyle@gmail.com, shared with krivera@ces.plus as editor):
https://docs.google.com/spreadsheets/d/1i-SsWm9Ol87jd39-2RM4RIA5gLap1jIMaTyGFQrj_0Y/edit
Sheet was created at R0 (Ubiquiti only). R2 (Ubiquiti + Verkada, 1,112 lines, cost only) is the file `CES_Spaces_Master_Price_List_R2.xlsx`; KR imports it into the same Sheet with File → Import → Replace spreadsheet so the link stays the same.

This is the residential / commercial AV list. The cinema library (Christie, Barco, Dolby, etc.) is indexed separately in `pricing/00_Vendor_Price_List_Index.md`.

## Tabs
Read Me · Master Price List · Vendors · Verkada Shipping

## Cost only — KR's rule
The master file holds **buy cost only**. No margins, markups or sell prices — margin is applied individually on each quote (Sales Price = Cost ÷ (1 − margin) at quote time). Freight, duties, sales tax, labor, cabling and programming are never in the cost.

## Brands loaded

| Brand | Source | Lines | Price date | Cost used |
|---|---|---:|---|---|
| Ubiquiti (UniFi Protect physical security) | store.ui.com, All Physical Security | 86 | 2026-10-01 | Store price **including surcharges** (≈17% over base on cameras, ≈10% on recorders) |
| Verkada — US book | Verkada Reseller Pricebook, Silver Partners, US | 518 in sheet (689 incl. government) | 2026-09-16 | Standard reseller price (20% off list) |
| Verkada — Worldwide book | Verkada Reseller Pricebook, Silver Partners, Global (non-US) | 508 in sheet (667 incl. government) | 2026-09-16 | Standard reseller price (20% off list) |

Verkada total in sheet: 1,026 non-government lines (US + Worldwide). 330 government-only lines left out of the sheet but kept in `pricing/Verkada_Silver_Pricebook_US_WW_20260916.csv` (all 1,356 lines).

## Verkada rules
- **Region matters.** US book for Florida jobs; Worldwide book for Latin America. Worldwide list prices are lower on many items (e.g. CB52-256E-HW: US list $1,899 / Standard $1,519.20; Worldwide list $1,799 / Standard $1,439.20).
- **Discount classes** (Standard / PSDR / PVDR): A1 Hardware 20/35/30 · A2 Hardware 20/25/30 · B Software 20/35/30 · C No discount 0/0/0 · D Limited 10/10/15. NFR not available to Silver.
- PSDR and PVDR are deal-registration-type prices; the price book does not define them — confirm with Verkada when they apply.
- **Licenses are separate** and required for every camera, door, sensor and intercom (1/3/5/10-year terms).
- **Freight by shipping tier.** US Ground: Tier 1 $75, Tier 2 $17, Tier 3 $8 per unit. Latin America = "Other Countries" → freight quoted per order. ACC-POLE-1 $375; MT81 $1,500 continental US. Bulk discount over 150 lbs.
- **New Alarms hardware and licenses are only sold in the US, Canada, Australia and New Zealand** — not for Latin America.

## Verification (1 Oct 2026)
- All 1,356 Verkada lines: Standard, PSDR and PVDR re-computed from list × discount class — 0 mismatches.
- All 1,026 Verkada rows in the sheet re-checked against the source workbooks on model, list and all three reseller prices — 0 mismatches.
- Ubiquiti: two independent reads of the store listing matched on all 86 base prices; surcharge prices confirmed on product pages for UVC-G6-Turret ($233) and UNVR ($329).
- R2 checked: no margin, markup or sell-price columns or formulas remain; all 1,112 rows have a cost.

## Pending
- SnapAV / Snap One — dealer login needed (Control4, Araknis, WattBox, Strong, Episode, Luma + distributed brands).
- Crestron, Lutron — price lists coming from KR.
- Origin Acoustics + partners — 649 lines on file (`pricing/Origin_Acoustics_Partners_Dealer_Pricing.csv`); Drive copy edited 23 Sep 2026, re-check before merging.
- Ubiquiti UniFi networking (gateways, switches, wireless access points) — not loaded yet.
