# ZIGGURAT — Equipment Takeoff / Bill of Materials
**Source:** Google Sheet "Ziggurat" (apipe@ces.plus), read 12 Aug 2026
**Basis:** SO-00959 **Option 1** (the recommended option) + Ziggurat **PH-A** + **PH-B** + **PH-C**
**Reconciliation:** line-level cost ties exactly to the source — $191,540 + $84,380 + $30,435 + $36,890 = **$343,245**

---

## 1. Totals

| | Line items | Units | Cost |
|---|---:|---:|---:|
| **Equipment** | 108 | **549** | **$188,545.00** |
| **Labor & service** | 25 | — | **$154,700.00** |
| **TOTAL** | 133 | 549 | **$343,245.00** |

**Equipment is 54.9% of cost; labor is 45.1%.**

### What this does *not* cover

The workbook contains a takeoff for **one SO-00959 package and three penthouses. Nothing else.** There is no equipment list anywhere for public areas, retail, standard apartment units or amenities — and no plans or unit schedule have been received, so those cannot be quantified yet.

---

## 2. By manufacturer — the purchase-order view

| Manufacturer | Lines | Units | Cost | % of equip |
|---|---:|---:|---:|---:|
| **Crestron** | 47 | **339** | **$118,145.00** | **62.7%** |
| Coastal Source | 5 | 6 | $18,850.00 | 10.0% |
| Origin Acoustics | 19 | 87 | $16,856.00 | 8.9% |
| Ubiquiti | 17 | 66 | $9,554.00 | 5.1% |
| Anthem | 2 | 2 | $5,199.00 | 2.8% |
| Wirepath (SnapAV) | 4 | 16 | $4,175.00 | 2.2% |
| JBL / Harman | 1 | 1 | $4,000.00 | 2.1% |
| Cable / generic | 1 | 12 | $3,600.00 | 1.9% |
| Da-Lite | 1 | 1 | $2,800.00 | 1.5% |
| AVPro Edge | 3 | 8 | $1,758.00 | 0.9% |
| Epson | 1 | 1 | $1,600.00 | 0.8% |
| Strong (SnapAV) | 2 | 3 | $1,368.00 | 0.7% |
| Generic | 5 | 7 | $640.00 | 0.3% |
| **TOTAL** | **108** | **549** | **$188,545.00** | |

**Crestron is 62.7% of equipment spend across 339 units.** Their lead time and deposit schedule set the critical path for the whole programme. Six units of Coastal Source are the second-largest line at $18,850 — the highest cost-per-unit items in the job.

---

## 3. Crestron — the volume lines

| Part | SO-00959 | PH-A | PH-B | PH-C | **Total** | Unit cost | Extended |
|---|---:|---:|---:|---:|---:|---:|---:|
| **HZ2-KPCN-W** keypad | 30 | 28 | 15 | 30 | **103** | $195 | $20,085.00 |
| **HZ2-BTNS-1-W** engraved buttons | 30 | 28 | 15 | 30 | **103** | $50 | $5,150.00 |
| **CLX-2DIMU8** universal dimmer (8ch) | 7 | 10 | 6 | 8 | **31** | $790 | $24,490.00 |
| CLT-2DIMU8 terminal block | 7 | 10 | 6 | 8 | **31** | $45 | $1,395.00 |
| **CLX-2DIMFLV8** 0–10V dimmer (8ch) | 8 | — | — | — | **8** | $610 | $4,880.00 |
| CLT-2DIMFLV8 terminal block | 8 | — | — | — | **8** | $45 | $360.00 |
| CLX-4HSW4 switch module (4ch) | 2 | — | — | — | **2** | $440 | $880.00 |
| CLT-4HSW4 terminal block | 2 | — | — | — | **2** | $45 | $90.00 |
| **CP4-R** processor | 1 | 1 | 1 | 1 | **4** | $1,195 | $4,780.00 |
| CAEN-BLOCK-CENCN-2-POE | 2 | 1 | 1 | 1 | **5** | $365 | $1,825.00 |
| CAEN-7X2 enclosure | 1 | 1 | — | 1 | **3** | ⚠️ $500 / $600 | $1,700.00 |
| CAEN-7X1 enclosure | 1 | — | 1 | — | **2** | ⚠️ $450 / $500 | $950.00 |
| DIN-PWS60 power supply | 2 | 1 | 1 | 1 | **5** | $130 | $650.00 |
| DIN-DLI | 1 | — | — | — | **1** | $280 | $280.00 |
| CRESNET-NP-WH-SP1000 cable | 5 | 6 | 4 | 6 | **21** | $305 | $6,405.00 |
| CRESNET-HP-NP-TL-SP1000 cable | 5 | — | — | — | **5** | $935 | $4,675.00 |
| **DM-NAX-8ZSA** 8-zone amp | 1 | 2 | — | — | **3** | $3,985 | $11,955.00 |
| DM-NAX-4ZSP 4-zone amp | 1 | — | — | — | **1** | $1,595 | $1,595.00 |
| **Shades & Track** (lump sum) | 1 | — | — | — | **1** | $26,000 | $26,000.00 |
| | | | | | | **Crestron total** | **$118,145.00** |

### Control channel capacity — worth checking against the electrical load schedule

| Module | Qty | Channels each | Total channels |
|---|---:|---:|---:|
| CLX-2DIMU8 (universal dimming) | 31 | 8 | 248 |
| CLX-2DIMFLV8 (0–10V) | 8 | 8 | 64 |
| CLX-4HSW4 (switched) | 2 | 4 | 8 |
| | | **TOTAL** | **320 controlled circuits** |

| Package | Keypads | Dim modules | Channels |
|---|---:|---:|---:|
| SO-00959 | 30 | 17 | 136 |
| PH-A | 28 | 10 | 80 |
| PH-B | 15 | 6 | 48 |
| PH-C | 30 | 8 | 64 |

`‹CHECK›` PH-C has **30 keypads driving only 64 channels** — twice the keypads of PH-B for a third more channels. Either PH-C has an unusually heavy scene/keypad layout, or a quantity was copied across. Verify against the lighting plan before ordering 103 keypads.

---

## 4. Audio — 87 Origin units plus the high-value lines

| Part | SO-00959 | PH-A | **Total** | Unit | Extended |
|---|---:|---:|---:|---:|---:|
| Origin Blends602-1 in-wall/ceiling | 4 | 31 | **35** | $350 | $12,250.00 |
| Origin "BLENDS Placeholder" (framing) | — | 37 | **37** | $40 | $1,480.00 ⚠️ |
| Origin D63 | 7 | — | **7** | $113 | $791.00 |
| Origin D65EX (balcony) | — | 4 | **4** | $190 | $760.00 |
| Origin Blends800 Sub | — | 2 | **2** | $400 | $800.00 ⚠️ |
| Origin Blends800Sub-1 | 1 | — | **1** | $345 | $345.00 ⚠️ |
| Origin SUBV10P | 1 | — | **1** | $430 | $430.00 |
| **Coastal Source AP1013-BG** | 1 | — | **1** | $8,200 | $8,200.00 |
| Coastal Source AUDIOKIT1 | 1 | — | **1** | $3,000 | $3,000.00 |
| Coastal Source CRS1K | 1 | — | **1** | $2,500 | $2,500.00 |
| Coastal Source EB103W6.5-8BN | 2 | — | **2** | $2,000 | $4,000.00 |
| Coastal Source B10SW8BN | 1 | — | **1** | $1,150 | $1,150.00 |
| JBL L100 Classic (pair) | 1 | — | **1** | $4,000 | $4,000.00 |
| Anthem MRX 540 8K | 1 | — | **1** | $1,899 | $1,899.00 |
| Anthem MRX 740 (7.2.4) | — | 1 | **1** | $3,300 | $3,300.00 |
| 14-ga 2-cond plenum speaker wire 500ft | — | 12 | **12** | $300 | $3,600.00 |
| Wirepath SP-144-DB-500-BLK | 4 | — | **4** | $386 | $1,544.00 |
| Wirepath SP-144-500-BLK | 3 | — | **3** | $352 | $1,056.00 |

### PH-A zone schedule (the only unit with audio actually assigned to rooms)

| Zone | Room | Speakers |
|---|---|---|
| Z1 | Bedroom 1 | 2 × Blends602-1 |
| Z2 | Bedroom 2 | 2 × Blends602-1 |
| Z3 | Bedroom 3 | 2 × Blends602-1 |
| Z4 | Kitchen | 4 × Blends602-1 |
| Z5 | Dining Room | 4 × Blends602-1 |
| Z6 | Master Bedroom | 2 × Blends602-1 |
| Z7 | Master Bathroom | 2 × Blends602-1 |
| Z8 | Master Walk-in Closet | 2 × Blends602-1 |
| Z9 | Balcony 1 | 2 × D65EX |
| Z10 | Balcony 2 | 2 × D65EX |
| — | Media Room | 11 × Blends602-1 + 2 × Blends800 Sub, Anthem MRX 740 7.2.4 |

**2 × DM-NAX-8ZSA = 16 amplified zones, against 10 in use. Six zones of amplification are already bought and paid for** — that's a ready-made buyer upgrade where the only added cost is speakers and wire.

---

## 5. Network / CCTV / access — Ubiquiti, 66 units

| Part | Qty | Unit | Extended |
|---|---:|---:|---:|
| UDM-Pro-Max (gateway) | 1 | $599 | $599.00 |
| USW-Pro-Max-48-PoE (48-port switch) | 1 | $1,299 | $1,299.00 |
| UVC-G6-Turret-W camera | 10 | $200 | $2,000.00 |
| UVC-G6-Turret-W **LPR** camera | 2 | $200 | $400.00 |
| UACC-HDD-E-16TB (storage) | 2 | $540 | $1,080.00 |
| U6-IW in-wall access point | 6 | $180 | $1,080.00 |
| U7-Pro-XG access point | 3 | $200 | $600.00 |
| U7-Pro-Outdoor access point | 2 | $280 | $560.00 ⚠️ *"VERIFICAR"* |
| UA-G3-SK-Gate (access reader kit) | 1 | $800 | $800.00 |
| UA-BUTTON | 2 | $40 | $80.00 |
| UVC-G4-DOORBELL-PRO-POE-KIT | 1 | $380 | $380.00 |
| UACC-CHIME-POE | 1 | $80 | $80.00 |
| USP-PDU-Pro | 1 | $280 | $280.00 |
| UACC-Keystone-Jack-C6A | 5 | $39 | $195.00 |
| U-Cable-Patch-1M-RJ45 | 25 | $2 | $50.00 |
| UACC-Rack-Panel-Patch-Blank-24 | 2 | $29 | $58.00 |
| UACC-DAC-SFP10-1M | 1 | $13 | $13.00 |
| **Wirepath NST-CAT6-1000 (Cat6 boxes)** | **9** | $175 | $1,575.00 |
| **TOTAL** | **66** | | **$9,554.00** |

**11 access points total** (6 in-wall, 3 XG, 2 outdoor), **12 cameras** (10 standard + 2 LPR), and **9,000 ft of Cat6** across 9 boxes. One 48-port switch — which is another signal that SO-00959 is a residence-scale package, not a building.

---

## 6. Video

| Part | Qty | Unit | Extended |
|---|---:|---:|---:|
| Da-Lite 88531LS 119" screen | 1 | $2,800 | $2,800.00 |
| Epson Home Cinema 3800 projector | 1 | $1,600 | $1,600.00 |
| Electric projector lift, ceiling mount | 1 | $400 | $400.00 |
| Strong SM-VM-ART1-IW-16-L TV mount | 2 | $284 | $568.00 |
| AVPro Edge AC-AEX-KIT | 6 | $158 | $948.00 |
| AVPro Edge AC-EX70-UHD-ARC | 1 | $400 | $400.00 |
| AVPro 10Gbps HDBaseT ARC extender (PH-A) | 1 | $410 | $410.00 |
| Strong SR-FS-SYSTEM-DC-21U rack | 1 | $800 | $800.00 |

Only **2 TV mounts** in the entire takeoff. If TVs are expected in bedrooms and living areas beyond the media room, mounts and extenders are short.

---

## 7. Labor & service

| Line | SO-00959 | PH-A | PH-B | PH-C | **Total** |
|---|---:|---:|---:|---:|---:|
| Technician — Installation | $30,000 | $9,000 | $5,000 | $5,000 | **$49,000** |
| Pre Wiring | $30,000 | $9,000 | $4,000 | $4,000 | **$47,000** |
| Permits | $5,000 | $8,000 | $4,000 | $4,000 | **$21,000** |
| Programming | $10,000 | $3,000 | $2,000 | $2,000 | **$17,000** |
| Accessories & Parts | $3,000 | $3,500 | $1,500 | $2,000 | **$10,000** |
| Shipping | $3,000 | $2,000 | $1,000 | $1,000 | **$7,000** |
| Shop Drawings | $800 | $1,300 | $800 | $800 | **$3,700** |
| **TOTAL** | **$81,800** | **$35,800** | **$18,300** | **$18,800** | **$154,700** |

`‹CHECK›` **Permits total $21,000 across four packages in the same building.** If these are four scopes in one structure, they are unlikely to need four separate permits. This is very likely double-counted — potentially $12,000–$16,000 of recoverable cost.

`‹CHECK›` **$10,000 of "Accessories & Parts"** is an unspecified allowance, spread across all four sheets. Itemise it or carry it explicitly as a contingency line so it isn't mistaken for defined scope.

---

## 8. Data quality — resolve before any PO is raised

| # | Finding | Evidence | Action |
|---|---|---|---|
| 1 | Unit-cost mismatch, **CAEN-7X2** | $600 on SO-00959 & PH-A, $500 on PH-C | Confirm the buy price |
| 2 | Unit-cost mismatch, **CAEN-7X1** | $450 on SO-00959, $500 on PH-B | Confirm the buy price |
| 3 | Same product, two names, two prices | Origin *Blends800Sub-1* $345 vs *Blends800 Sub* $400 | Confirm one SKU |
| 4 | **Placeholder part number** | 37 × "BLENDS Placeholder" @ $40 = $1,480 | Get the real Origin framing part number |
| 5 | **Supplier mis-tagged** | "Crestron Shades & Track" $26,000 is tagged supplier **UBIQUITI** | Fix the tag — this is 13.6% of SO-00959 cost |
| 6 | **Unbroken lump sum** | Shades & Track is one $26,000 line: no shade count, sizes, fabric or track lengths | Demand an itemised shade schedule |
| 7 | **Retail purchase channel** | Anthem MRX 540 tagged supplier "WEB"; manufacturer spelled "ANTHEN" | Confirm dealer channel — retail means no dealer margin and a consumer warranty |
| 8 | Unlabelled duplicate rows | SO-00959 Audio lists Blends602-1 twice (2+2), D63 twice (5+2), NST-CAT6 twice (4+5) | Assign a zone to each so the installer knows where they go |
| 9 | Open verification flag | Ubiquiti U7-Pro-Outdoor marked **"VERIFICAR"** (2 units, $560) | Close it |
| 10 | Keypad-to-channel ratio | PH-C: 30 keypads for 64 channels vs PH-B: 15 keypads for 48 | Verify against the lighting plan |
| 11 | Permits ×4 | $21,000 across four packages in one building | Almost certainly double-counted |
| 12 | **No audio in PH-B / PH-C** | Neither sheet contains a single speaker | Confirm lighting-only, or price the ~$81,000 of missing audio |
| 13 | **No takeoff at all** for public areas, retail, standard units, amenities | Nothing in the workbook | Blocked on plans and the unit schedule |

---

## 9. Option 2 — quantity differences only

Option 2 changes just two quantities against Option 1:

| Part | Option 1 | Option 2 | Cost effect |
|---|---:|---:|---:|
| AVPro Edge AC-AEX-KIT | 6 | 4 | −$316 |
| Ubiquiti UA-BUTTON | 2 | 1 | −$40 |
| | | **Total** | **−$356** |

Everything else in Option 2 is identical hardware at a different margin. It is **not** a different system — but it is also **not the same scope**, so it can't be presented as a like-for-like cheaper alternative.
