# CES Plus — Vendor Price List Index

**Revision R0 · 16 September 2026 · CONFIDENTIAL — internal buy pricing**

Source library: Google Drive folder `1WhyFQCVjVgcs0Nn400VqQmW8FUzEY4pT` (owner `jcastillo@ces.plus`).
Extracted master catalog: `pricing/CES_Plus_Vendor_Price_Catalog_MASTER.csv` — **13,518 priced lines across 10 manufacturers.**

Columns in the master catalog: `vendor, source_file, source_file_id, effective_date, currency, category, part_number, description, list_price, dealer_price, dealer_price_label, notes`.
`dealer_price` is always what CES Plus pays. `list_price` is the published figure, for discount conversations only.

---

## Current file per manufacturer

| Manufacturer | Current file | Effective | Lines | Tier CES Plus buys at |
|---|---|---|---:|---|
| **Christie** | Cinema Price List PARTNER PRICE and Special Prices for CES | 2026-05-06 | 7,600 | Approved Special Price per agreement (rest-of-territory column, not the Argentina/Uruguay/Paraguay column) |
| **Harman** (JBL, Martin, AKG, AMX, Soundcraft, BSS, Crown, dbx, Lexicon) | PriceList_Professional_USA_CY26Q1M1 | 2026-01-01 | 2,593 | Dealer. BSS rows superseded by the 2026-06-01 update file |
| **Barco / Cinionic** | NAUSD August 2026 Pricelist – Gold, plus the CES partner program list | 2026-08-01 / 2026-07-28 | 1,290 | Gold sits at 31.0% off list; the CES partner program runs 31–43% off and is consistently cheaper |
| **Origin Acoustics** (+ Ambisonic, Josh.ai, Audio Control, NETGEAR, Artnovion, Speaker Snap, B&O) | PHX Origin Acoustics and Partners Dealer Pricing | 2025-03-31 *inferred* | 649 | Flat Dealer column. Most Origin lines at 50% off list; NETGEAR and Audio Control vary line by line |
| **MAG Audio** | MAG-AUDIO_Price_List_02_2026-55 | 2026-02-01 | 540 | Ex-works, list less 55% — confirmed in the sheet formula. **Four Powersoft rack kits carry 0% discount** |
| **Dolby** | Price List and Auditorium Package, Dealer, Oct 2025 Revised 2 | 2025-10-01 | 325 | Dealer, 40% off list on most hardware — but only 25% on StreamIt licenses and all accessibility products |
| **NEC / Sharp** | Sharp Cinema Pricing Matrix + Digital Cinema Warranty Master | 2026-08-01 | 274 | Tier 1 (Diamond/Platinum) or Tier 2 (Gold). Promotion rows expire 2026-09-30 |
| **GDC** | GDC2025 Price List Cinema Equipment and Supplies (CES+) | 2025-09-01 | 132 | Dealer, FOB Burbank California |
| **Powersoft** | US Price List Platinum Plus + Latam Pricing | 2025-08-01 | 98 | US = Platinum Plus. Latam nets at 41.76% of US list — **two separate price books, never mix them** |
| **Galalite** | CES Plus Price List in USD | 2025-11 | 17 | Ex works India, **priced per square metre, not per unit**. Micro-perf is a +$7.26/m² adder |

---

## Things that will cost money if forgotten

- **Powersoft has two price books.** The United States Platinum Plus list and the Latin America list are different numbers for the same amplifiers. The Latin America PDF is also partial — Duecanali and Quattrocanali only, no Ottocanali, Mezzo, Unica or terms.
- **Galalite is dimensional.** Every surface is priced per square metre ex works India. An estimate built on a per-screen assumption will be wrong. Maximum size 10.6 m × 22.2 m; payment 100% in advance with the purchase order.
- **MAG Audio is ex-works Ukraine.** Freight, duty and import are on CES Plus and are not in the price.
- **Barco: the same part sits in both files at different prices.** 397 part numbers appear in both the Gold list and the CES partner program list. The CES list is consistently lower. Check both before quoting.
- **Barco extended warranty columns are not comparable.** The Gold list prints a per-month list price against a 12- or 24-month dealer fee. Annualise before comparing.
- **Dolby auditorium packages carry a third tier.** Package Dealer Price is a further 10% below standard dealer, and the package-level extended hardware warranty must be bought on the original purchase order or not at all. Atmos license fulfillment depends on passing Dolby's design review.
- **Christie's primary workbook has no list price column.** Tier 01 equals Partner Price on all 106 equipment rows. Its Argentina/Uruguay/Paraguay special-price column is a different territory and does not apply to CES Plus.
- **Harman's All Skus tab is the authoritative superset.** The brand tabs contain no unique part numbers. The BSS June 2026 update supersedes 15 lines in the main list.
- **NEC/Sharp promotion rows expire 2026-09-30** and carry no discount — the benefit is a free warranty year.
- **GDC files are marked CONFIDENTIAL** and the warranty list carries a stale 2023 copyright footer under a 2025 effective date. Confirm before quoting long-dated FlexCare renewals.

---

## Verification, 16 September 2026

15 independent spot-checks across Origin Acoustics, Dolby, GDC, NEC/Sharp and Powersoft — **15 of 15 matched the source on part number, description and dealer price.** Zero arithmetic or transcription errors. Zero empty part numbers, zero malformed prices.

**The catalog is sound on the numbers it extracted. It is not safe as a blind part-number lookup.** Three things to hold:

1. **Filter on `dealer_price_label` and `category`, always.** 93 part numbers legitimately appear more than once at different prices — NEC/Sharp price tiers, Dolby product versus warranty lines, GDC first-year versus renewal licenses. A lookup on part number alone returns an arbitrary one. `NP-NC1503L` spans $36,613 to $48,101, a 31% spread.
2. **Barco extended warranty and license lines are unverified.** 72 extended-warranty rows from the Gold list carry a broken `list_price` at a uniform 10.2× ratio — the column is wrong or is a different unit. Three ICMP-XS licenses (`R9804331`, `R9804190`, `R9804192`) appear twice with identical descriptions and different dealer prices, one pair differing by $3,705. Do not quote these until the Barco file is re-extracted. Christie `007-000606-01` also appears at both $118.18 and $118.25.
3. **Part numbers and descriptions are reconstructions, not verbatim strings.** Confirm the orderable part number and any minimum order quantity against the vendor document before a purchase order goes out. Two examples found: Dolby `IMS3-X-NB-H1TB` is a placeholder that does not exist — the source lists four real part numbers at that price, one per projector brand; GDC `GLASSES-KIDS` lost its 1,200-pair minimum order in extraction.

**Confirmed to source and safe to quote today** — the twelve figures carried into the Buonocore estimate: D87 $339.00 · D85 $237.00 · D83A $183.00 · D83 $167.00 · OS60W $301.00 · OS50W $242.00 · LS64 $318.00 · OSUB10 $1,011.00 · SubA500 $807.00 · ACP-DMZ-M6800 $3,661.90 · ACP-DMZ-M4800 $2,010.80 · Josh Core $5,999.00.

---

## Known soft spots in the extraction

- Twelve Powersoft T Series rows have model-to-part-number mapping inferred from column order — prices are verbatim but confirm which part is which model before quoting.
- GDC's CMS-3000 part number `405001020` is inferred from table position.
- Seven Barco CES-file rows wrapped across lines in the source PDF and had their descriptions reassembled.
- Origin's effective date comes from the file name, not the file.

## Extraction method, for the next refresh

Read each file with the Google Drive connector. When a file is too large for the text reader, download it and parse the real workbook with `openpyxl` in read-only mode rather than accepting a truncated text read — this was necessary for Christie, Harman and MAG Audio, and it is the difference between 2,593 Harman lines and a file cut off mid-row.
