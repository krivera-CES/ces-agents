# BUONOCORE RESIDENCE — AV / LOW-VOLTAGE TAKEOFF
## Redline Draft R0 — for CES Plus technical team review

| | |
|---|---|
| **Project** | Buonocore Residence — 2-Story Residence + detached Pool House/Cabana |
| **Address** | 10952 Monte Rosa Drive, Palm Beach Gardens, FL 33412 |
| **Legal** | Panther National at Avenir, POD 14, Lot 37 |
| **Client** | Greg & Jaime Buonocore |
| **GC** | Jason — new partnership, first job together |
| **Architect** | Borrero Architecture — Alejandro Borrero, AIA (AA26002653) |
| **Interior Design** | Alacasa Design Studio, Boca Raton (561-843-3495) |
| **Landscape** | Cala Design Studio — Christopher Cabezas, RLA 6667347 |
| **MEP Engineer** | UCE Design — Gilbert J. Navas Pineda, PE, FL Lic. 104282 |
| **Prepared by** | CES Plus — senior AV/LV estimator (standing in for technical team) |
| **Date** | 28 August 2026 |
| **Status** | REDLINE DRAFT — every quantity below is either traced to a sheet or tagged as an assumption. Nothing has been carried over from any other CES Plus job. |

### Tagging convention used throughout

| Tag | Meaning |
|---|---|
| `‹ASSUMPTION›` | Inferred by CES Plus because the drawings do not say |
| `‹CHECK›` | Something in the drawings that looks wrong, contradictory, or internally inconsistent |
| `‹PRICE NEEDED›` | Quantity is solid; CES buy price not in my hands |
| **Traced** | Counted or read directly off a named sheet |

---

# ⚠️ STOP — READ THIS BEFORE ANYTHING ELSE

## 1. There is only ONE house in this document set.

The brief says "both houses" and asks for a House A vs House B comparison. **The drawings do not support that.** Every sheet in all nine PDFs — architectural, structural, civil, electrical, mechanical, plumbing, landscape, survey, and the interior-design set — carries the same title block: *2 STORY RESIDENCE, 10952 Monte Rosa Dr, Palm Beach Gardens, FL 33412, Client: Greg & Jaime Buonocore.* One address. One lot. One legal description (POD 14, Lot 37). One survey.

The only second structure anywhere in the set is the **detached Pool House / Cabana** (208 sf under air, 52 sf pool storage, 316 sf covered deck) on the same lot, on the same permit.

**What this means for you, Karen:** either (a) a second house exists on another lot and its drawing set was never sent, or (b) "both houses" is a mis-carry from a different job. I have not guessed a second floor plan. Step 7 below is delivered as *Main Residence vs Pool House/Cabana*, which is the only two-structure reading these sheets support, and I have flagged what changes if a genuine second residence turns up.

## 2. The location in the brief is wrong.

Brief says **Miami**. Every sheet says **Palm Beach Gardens, FL 33412** — Panther National at Avenir, which is ~70 miles north of Miami, in Palm Beach County, not Miami-Dade. `‹CHECK›` This matters for permitting jurisdiction, low-voltage licensing reciprocity, travel/per-diem in the labor build-up, and impact-rating/NOA requirements. **Do not price Miami-Dade NOA logistics or Miami travel on this job until confirmed.**

## 3. There is no AV or low-voltage design in this set. At all.

This is the finding that governs the entire estimate. I verified it three ways — visual review of every plan sheet, text-layer extraction across all sheets, and symbol-legend cross-reference:

| System | Legend symbol exists? | Devices actually placed on a plan? |
|---|---|---|
| Speaker (`SP`) | **Yes** — on A2.3 arch RCP legend, E3.0 electrical legend, ID-1E interior legend | **NO — zero.** Text extraction returns exactly one `SP` token per sheet, and in every case its coordinates land inside the legend block, not the plan |
| Keypad (`KP`) | Yes | **YES — 17 placed** (see §3 below). Traced. |
| TV outlet | Yes | **YES — 10 placed** on E2.0/E2.1. Traced. |
| Data / ethernet drop | Yes (`LV ETHERNET OUTLET +18" AFF`) | **Only as the companion triangle beside the 10 TV outlets.** No standalone data drops anywhere. |
| WAP / access point | No symbol in any legend | **NO — zero** |
| CCTV camera | No symbol in any legend | **NO — zero** |
| Video doorbell / gate / access | Only a `DOOR BELL PUSH BUTTON` and `CHIME` symbol in the E2.0 legend | Not located on any plan |
| Motorized shades | **No symbol, no schedule, no locations** — but two dedicated breakers exist (see §5) | **NO — zero located** |
| Rack / head-end | Room **103 "A/V"** exists and is named on A2.0A, A2.0B, E2.0, ID-1E, ID-1R | Room exists; nothing is drawn inside it except LCA/LCB/LCC |

**Consequence:** roughly 70% of the CES Plus scope below is a *CES Plus proposal*, not a takeoff. I have kept those two categories rigorously separate. Where a number is traced to a sheet I say which sheet. Where it is a proposal I tag it `‹ASSUMPTION›`. Do not let this document be read by the GC as if the whole BOM came off the drawings.

## 4. The drawings specify a competitor's lighting-control platform.

Three sheets — architectural RCP **A2.3**, and interior-design sheets **ID-1E / ID-2E** — carry the legend entry:

> **"WALL SWITCH ON CONTROL 4 LIGHTING SYSTEM"**

and that symbol is used on the plans. The CES Plus standard stack is Crestron. This is the single largest commercial decision on the job and it needs to be resolved before any BOM is priced. See Risk Register R-01 and GC Question 1.

---

# STEP 0 — DRAWING INVENTORY

## 0.1 Files received

### Round 1 — attached to the conversation (8 files)

| # | File | Discipline | Sheets | Sheet size | Issue / rev date |
|---|---|---|---|---|---|
| 1 | 10952 MONTE ROSA DR – ARCHITECTURE – PERMIT SET 26-08-26.pdf | Architectural | 44 | 24″ × 36″ | ISSUE FOR PERMIT **8/26/2026** |
| 2 | 10952 MONTE ROSA DR – ELECTRICAL – PERMIT SET 26-08-26.pdf | Electrical | 6 | 36″ × 24″ | PERMIT SET **8/11/2026** (title blocks dated 6/12/2026) `‹CHECK›` |
| 3 | 10952 MONTE ROSA DR – MECHANICAL – PERMIT SET 26-08-26.pdf | Mechanical | 3 | 36″ × 24″ | PERMIT SET **8/11/2026** (title blocks 6/12/2026) `‹CHECK›` |
| 4 | 10952 MONTE ROSA DR – PLUMBING – PERMIT SET 26-08-26.pdf | Plumbing | 9 | 36″ × 24″ | PERMIT SET 8/11/2026 |
| 5 | 10952 MONTE ROSA DR – CIVIL – PERMIT SET 26-08-26.pdf | Civil | 4 | 24″ × 36″ | mod. 8/7/2026 |
| 6 | 10952 MONTE ROSA DR – LANDSCAPE – PERMIT SET 26-08-26.pdf | Landscape | 6 | 24″ × 36″ | 07/24/2026, sealed 8/27/2026 |
| 7 | 10952 MONTE ROSA DR – STRUCTURAL – PERMIT SET 26-08-26.pdf | Structural | 10 | 36″ × 24″ | 8/26–8/27/2026 |
| 8 | Buonocore Survey 07-2026.pdf | Survey | 19 | 8.5″ × 11″ | 7/17/2026 |

### Round 2 — from the connected `Desktop/Buonocore` folder (added mid-review)

| # | File | Discipline | Sheets | Sheet size | Issue / rev date |
|---|---|---|---|---|---|
| 9 | BOUNOCORE_IDSET100_07152026.pdf | **Interior Design** | **29** | 30″ × 42″ | **"REVIEW SET" / "VALUED ENGINEERED SET"**, rev block reads **07/22/2025** `‹CHECK›`, file dated 07/15/2026 |
| 10 | BUONOCORE_BUILDERBOOK_071526.pdf | ID specifications | 40 | Letter | 7/15/2026 |
| 11 | Renderings/Exterior (15 JPG) + ID Renderings (18 files + CAMS.zip) | Visual reference | — | — | 7/5/2026 and 7/22/2026 |

**The ID set is the single most important document for our scope and it was not in the original attachment.** It contains the keypad locations, the ceiling finishes, and the 85″ TV recess detail. Everything in this draft that touches keypads, ceiling type, or TV size comes from it.

## 0.2 Architectural sheet index (traced from A0.1, drawing list)

| Sheet | Title | In PDF? |
|---|---|---|
| A0.0 | Cover / site location | ✅ p1 |
| A0.1 | Drawing index / general notes | ✅ p2 |
| A1.0 | Site plan (incl. **Building Areas table**) | ✅ p3 |
| A1.1 | Partial site plan / driveway plan | ✅ p4 |
| A2.0 | First floor plan — **dimensions**, 3/16″=1′-0″ | ✅ p5 |
| A2.0A | First floor plan — **notes / room names**, west half | ✅ p6 |
| A2.0B | First floor plan — notes, **east half (pool/cabana)** | ✅ p7 |
| A2.1 | Second floor plan — dimensions | ✅ p8 |
| A2.1A | Second floor plan — notes / room names | ✅ p9 |
| A2.1B | Second floor plan — notes + **DOOR & WINDOW SCHEDULES** | ✅ p10 |
| A2.1C | Second floor plan — supplemental | ✅ p11 |
| A2.2 | Roof plan | ✅ p12 |
| A2.3 | **First floor RCP** — dimensions, notes, **legend incl. SPEAKER / KEY PAD / TV JACK** | ✅ p13 |
| A2.3A / A2.3B | RCP details | ✅ p14, p15 |
| A2.4 | **Second floor RCP** | ✅ p16 |
| A3.0–A3.3 | Exterior elevations | ✅ p17–20 |
| A4.0–A4.4 | Building sections | ✅ p21–26 |
| A5.0–A5.7 | Wall sections / details | ✅ p27–34 |
| A6.0–A6.5 | Details, stone patterns | ✅ p35–40 |
| A7.0–A7.3 | Details / roofing | ✅ p41–44 |

The A0.1 index also lists an **ID-series** (ID.1F, ID.2F, ID.1R, ID.2R, ID.1E, ID.2E, ID.1T, ID.2T). Those are the Alacasa sheets — **not in the architectural PDF**, now supplied separately as file #9.

## 0.3 Electrical sheet index (traced)

| Sheet | Title | Content that matters to us |
|---|---|---|
| E1.0 | Notes, legends, panel schedules, riser diagram | **MDP + Panels A, AC, B, C, D, P.** Riser shows **LCA / LCB / LCC located in Room 103 – A/V RM.** 600A service, 48 kW generator + ATS |
| E2.0 | 1st floor **power** plan, 3/16″ (labelled "POWER PLAN SECOND FLOOR" in the plan title `‹CHECK›`) | **6 TV outlets**, LCA/LCB/LCC wall locations, 2× motorized SCREEN outlets on Covered Porch 110 |
| E2.1 | 2nd floor power plan | **4 TV outlets** |
| E3.0 | 1st floor **lighting** plan (plan titled "WATER PLAN FIRST FLOOR" `‹CHECK›`) | Fixture legend incl. SP / KP / WL / LA symbols; **9 × `LA` landscape uplights placed** |
| E3.1 | 2nd floor lighting plan (plan titled "WATER PLAN…" `‹CHECK›`) | Fixtures only |
| E4.0 | **Schedules** | ★ **LIGHTING CONTROL LOAD SCHEDULES LCA / LCB / LCC** + LO-VOLTAGE XFORMER SCHEDULE (X20/X21/X22). This is the backbone of the entire dimming-channel reconciliation. |

## 0.4 Other disciplines

| Set | Sheets | AV-relevant content |
|---|---|---|
| Mechanical | M1.0 (notes/legends/**equipment schedules**), M2.0 (1st fl plan), M3.0 (2nd fl plan) | HP-1…HP-7 + AHU-1…AHU-7; MAU-CU1/CU2 + MAU-AHU; DH-1 dehumidifier. **M2.0 keynote 7 explicitly waits on us** (see §5) |
| Plumbing | P1.0–P9.0 | No AV content |
| Civil | C-series, 4 sheets | Drainage/paving — relevant only to exterior conduit routing |
| Landscape | L-1.0 Hardscape · L-2.0 / L-2.1 Planting · L-3.0 Notes & details · L-4.0 / L-4.1 Plant images | **No landscape lighting plan. No irrigation plan.** Hardscape gives pool 47′-0″ × 33′-6″, spa, sun shelf, sunken fire pit, cabana & sauna, outdoor shower, covered seating |
| Structural | S-series, 10 sheets | Needed later for blocking/penetration coordination; not taken off here |
| Survey | 19 pp | Lot geometry, elevations, lake at rear |
| ID set | 29 sheets | **ID-1E / ID-2E supplemental lighting & power = keypad locations. ID-1R / ID-2R = RCPs and ceiling finishes. ID-5 = 85″ TV recess. ID-13 = bedwall elevations + master ceiling height.** |
| Builder Book | 40 pp | Paint, millwork (**T&G ceilings: Palm City Millwork 1×6 D-grade pine, stain grade**), appliances, plumbing fixtures. **Zero AV, zero window-treatment content.** |

## 0.5 Completeness assessment

### Which house has a complete set?

**Not applicable — there is one house.** Its set is *complete for permit* and *incomplete for an AV takeoff*. Specifically:

| Normally required for takeoff | Present? | Notes |
|---|---|---|
| Reflected ceiling plans | ✅ | A2.3 / A2.3A / A2.3B / A2.4 (arch) **and** ID-1R / ID-2R (interior). Ceiling *finishes* shown; **ceiling heights are not annotated on the RCPs** — I derived them from sections |
| Lighting plans | ✅ | E3.0 / E3.1 + ID-1E / ID-2E |
| Panel schedules | ✅ | E1.0 — MDP, A, AC, B, C, D, P |
| **Lighting-control load schedules** | ✅ ★ | E4.0 — LCA / LCB / LCC. Unusually good. This is the best data in the whole set for us |
| Window schedule | ⚠️ Partial | A2.1B lists **26 types (A, A1, B…Y)** with sizes — **but no quantities and no per-opening tag list.** Openings are tagged on the plans; the tags are vectorised outlines and cannot be machine-counted |
| Door schedule | ⚠️ Partial | A2.1B, 13 exterior + 12 interior types. Same problem — types, not counts |
| Sections | ✅ | A4.0–A4.4 |
| Site plan | ✅ | A1.0 / A1.1 + L-1.0 hardscape + survey |
| **AV / low-voltage plan** | ❌ **ABSENT** | Does not exist in any discipline |
| **Landscape lighting plan** | ❌ **ABSENT** | Only 9 `LA` uplights on E3.0 + 3 transformers on E4.0 |
| **Window treatment / shade schedule** | ❌ **ABSENT** | Two shade breakers exist; no locations, no count, no spec |
| **Security / CCTV plan** | ❌ **ABSENT** | One 20A "SECURITY SYSTEM" breaker exists; no devices |

### Are the sheets scaled and dimensioned well enough to take off lengths?

**Partly. My honest answer:**

- **Yes for room dimensions and device locations.** A2.0 and A2.1 are fully dimensioned at 3/16″ = 1′-0″. E2.0/E2.1/E3.0/E3.1 and ID-1E/ID-2E are at the same 3/16″ scale with a scaled architectural background. Device positions can be scaled reliably. Overall building envelope reads approximately **102′-4″ × 103′-0″** off the A2.0 dimension strings.
- **No for cable footage.** Cable length depends on the *routing* — riser locations, sleeve positions, structural beam depths, whether we run above the T&G ceiling or in the second-floor plenum. None of that is drawn. **Every cable quantity in §3(g) is an estimate built from a stated run-length formula, not a scaled take-off.** I have shown the formula so your team can argue with it rather than with a round number.
- **Ceiling heights are not on the RCPs.** I derived them from section A4.0 datums and ID-13 elevations. Flagged accordingly.
- **Window/door quantities cannot be automated.** The plan tags are outlined vector graphics; text extraction returns nothing. Counting them is a manual sheet-by-sheet exercise your team should do before shades are priced.

### Can any structure not be taken off at all?

The **Pool House / Cabana** *can* be taken off — it is fully drawn on A2.0B, E2.0, M2.0 and ID-1E — but it is small and simple (208 sf under air: Changing Rm 116, Cabana bath 117, P-STO 118, Sauna 119, plus Covered Porch 115).

**A second residence, if one exists, cannot be taken off. No drawing of it was provided. I have not invented one.**

---

# STEP 1 — ROOM SCHEDULE

## 1.1 Building areas — as published by the architect (A1.0, traced)

| Category | 1st Floor | 2nd Floor | Pool House | Other | **Total** |
|---|---:|---:|---:|---:|---:|
| **Under air** | 4,727 sf | 2,211 sf | 208 sf | — | **7,146 sf** |
| Pool storage | — | — | 52 sf | — | 52 sf |
| Garages | 1,523 sf | — | — | — | 1,523 sf |
| Covered entry | 256 sf | — | — | — | 256 sf |
| Covered terrace (2nd fl) | — | 528 sf | — | — | 528 sf |
| Covered deck | 1,034 sf | — | — | — | 1,034 sf |
| Pool house covered deck | — | — | 316 sf | — | 316 sf |
| **GROSS AREA** | | | | | **10,855 sf** |
| Open terrace | — | 560 sf | — | — | 560 sf |
| Fire pit | — | — | — | 100 sf | 100 sf |
| *"Other areas total" as printed* | | | | | *393 sf* `‹CHECK›` |

`‹CHECK›` **Arithmetic error on A1.0.** Open Terrace 560 + Fire Pit 100 = 660 sf, but the sheet prints "Total Area 393 ft²". Not our problem to fix, but it tells you the area table has not been proofread — treat every area on it as needing verification before you use it in a $/sf allocation.

`‹CHECK›` **Conditioned-area disagreement between disciplines.** Architect A1.0 says **7,146 sf under air**. Electrical E1.0 panel MDP says **"Area under A/C in Sq. Ft. = 8,049.0"**. That is a **903 sf / 12.6% gap**. If you ever quote AV on a $/sf basis, which number you pick moves the price by 12.6%. Ask the engineer which is right.

Site area 21,933 sf · lot coverage provided 29.7% · Flood Zone X · fire sprinkler system by separate permit (A1.0).

## 1.2 FIRST FLOOR room schedule

Room numbers below are the architect's own numbers from A2.0A and A2.0B. **Every line item later in this document references these numbers.** Areas marked *scaled* were derived from the 3/16″ plan and dimension strings — treat as ±5%.

| # | Room | Approx. area | Ceiling type & height | Int / Ext | Glazing | Notes |
|---|---|---:|---|---|---|---|
| 100 | Vestibule | ~120 sf *scaled* | Drywall, ~11′-0″ `‹ASSUMPTION›` | Interior | FD Entry (2)3′-0″×9′-0″ | **1 keypad traced (ID-1E)**; open above to 2nd fl |
| 101 | Stair | ~150 sf *scaled* | Open to 2nd floor, ~25′-6″ to B.O. conc. frame | Interior | Tall fixed glazing (type J 4′-0″×11′-0″ / type W 2′-6″×11′-0″) | Open-riser steel + glass rail, 5/8″ temp clear glass (Builder Book). LCA ckt 116/117/121 |
| 102 | 2-Car Garage | **~696 sf** (29′-10″ × 23′-4″, dimensioned A2.0) | Exposed / drywall, **9′-0″** (T.O. garage floor −0′-6″) | Interior (unconditioned) | (2) 18′-0″×9′-0″ OVHD | 22″×36″ attic access w/ pc. light above |
| 103 | **A/V ROOM** ★ | not dimensioned legibly at review resolution — **FIELD VERIFY** | Drywall `‹ASSUMPTION›` | Interior | None | **HEAD-END. Contains LCA, LCB, LCC** (E1.0 riser + E2.0 plan). Adjacent to A/C 104. Served by AHU-4 |
| 104 | A/C | ~60 sf *scaled* | Drywall | Interior | None | AHU-3, AHU-4 |
| 105 | Master Bath | ~340 sf *scaled* | Drywall + tile, ~11′-0″ `‹ASSUMPTION›` | Interior | Types C / V (9′-0″–9′-3″ H fixed) | **2 keypads traced (ID-1E)**. LCC ckts 301–314 = **14 channels in this one room** |
| 106 | Hers (WIC) | ~150 sf *scaled* | Drywall | Interior | None | |
| 107 | **M. BR (Primary Bedroom)** | ~510 sf *scaled* (27′-6″ × 22′-2″ per ID-13) | **T&G stained wood plank**, **+11′-2″ / +11′-6″** (traced ID-13) | Interior | Sliders type 11 (16′-10″×9′-6″) + fixed | **TV-1 traced (E2.0, ckt A-29, + data)**. Cove lighting LCC 316/317 |
| 108 | Powder | ~55 sf *scaled* | Drywall | Interior | None | **1 keypad traced (ID-1E)**. LCB 205–208 |
| 109 | His (WIC) | ~190 sf *scaled* | Drywall | Interior | None | |
| 110 | **Covered Porch** | part of 1,034 sf covered deck | **T&G stained cypress/pine**, ~11′-0″ | **Exterior, covered** | Open to pool deck | **TV-2 traced (E2.0, B-28, +72″ AFF)**. **2× motorized SCREEN outlets traced (B-28)**. 2× ceiling fans (LCB 201/202, MOTOR SPEED). 1 keypad traced |
| 111 | Spa | — | Open sky | Exterior | — | Pool/spa by others |
| 112 | Sunken Fire Pit | 100 sf | Open sky | Exterior | — | L-1.0: **"1″ reveal for concealed lighting under bench (typ.)"**; fire-pit fixture TBD |
| 113 | Pool | 47′-0″ × 33′-6″ (L-1.0) | Open sky | Exterior | — | **Pool lights = LCC ckt 335, 500 W** |
| 114 | Sun Shelf | ~9′-0″ × 17′-0″ | Open sky | Exterior | — | |
| 115 | Covered Porch (pool house) | 316 sf | Wood/exposed `‹ASSUMPTION›` | **Exterior, covered** | Open | **TV-6 traced (E2.0, D-15, +72″ AFF)**. Ceiling fan |
| 116 | Changing Rm | ~90 sf *scaled* | Drywall | Interior (cond.) | Small fixed | LCB 209/210 |
| 117 | Cabana (bath) | ~80 sf *scaled* | Drywall/tile | Interior (cond.) | — | **1 keypad traced (ID-1E)** |
| 118 | P-STO (pool storage) | **52 sf** (A1.0) | — | Interior (uncond.) | — | Candidate secondary LV enclosure location `‹ASSUMPTION›` |
| 119 | Sauna | ~60 sf *scaled* | Wood | Interior | — | 4.5 kW sauna heater, ckt D-5/7 |
| 121 | **Living** | ~600 sf *scaled* | **T&G stained wood plank**, ~11′-0″–12′-0″ (B.O. frame +12′-0″, A4.0) | Interior | Sliders type 5 (18′-8″×11′-0″, 4-track pocket) / type 6 (20′-0″×11′-0″, 4-track pocket) | **TV-3 traced — 85″ in a 5″-deep recess (ID-5)**. Cove LCA 104. Open to Keeping 123 |
| 122 | **Dining Rm** | ~300 sf *scaled* | **T&G stained wood plank** | Interior | Fixed + slider | Cove LCA 111, pendants LCA 112 |
| 122 | **Wine Rm** `‹CHECK›` | ~90 sf *scaled* | Drywall | Interior | None | **DUPLICATE ROOM NUMBER — Dining Rm and Wine Rm are both tagged 122 on A2.0A.** LCA 118 (cabinet strip) + 119 (recessed) |
| 123 | **Keeping Rm** | ~500 sf *scaled* | **T&G stained wood plank** | Interior | Sliders | **TV-4 traced — 85″ in a 5″-deep recess, opposite face of the same fireplace wall (ID-5)**. 98″ Smart Water Vapor Fireplace (Bio Flame) in the wall between |
| 124 | Keeping Kitchen | ~260 sf *scaled* | Drywall | Interior | Slider to summer kitchen | LCA 120 strip |
| 125 | Pantry | ~110 sf *scaled* | Drywall | Interior | None | |
| 126 | **Kitchen** | ~420 sf *scaled* | Drywall | Interior | Fixed | LCA 106/107/108/109/110 = **5 channels** |
| 127 | 2-Car Garage | ~700 sf *scaled* | Drywall, 9′-0″ | Interior (uncond.) | (2) 18′-0″×9′-0″ OVHD | Panels B, C, MUA-CU1/CU2. **EV Charger #2** |
| 128 | Scullery | ~180 sf *scaled* | Drywall | Interior | Small fixed | |
| 129 | Mud Rm | ~150 sf *scaled* | Drywall | Interior | — | Dog crate niche |
| 130 | Laundry | ~180 sf *scaled* | Drywall | Interior | — | Washer/dryer + steam |
| 131 | WC | ~35 sf *scaled* | Drywall | Interior | — | |
| 132 | Bath Rm | ~110 sf *scaled* | Drywall/tile | Interior | Small fixed | |
| 133 | **Jr Suite** | ~330 sf *scaled* | Drywall `‹ASSUMPTION›` | Interior | Slider + fixed | **TV-5 traced (E2.0, B-27, +72″ AFF)** |
| — | Outdoor Shower | ~50 sf | Open | Exterior | — | ID-15 elevation exists |
| — | Summer Kitchen | in covered deck | Covered | Exterior | — | Egg, griddle, grill, pizza oven, UC ref, UC ice maker (E2.0 / A1.1) |
| — | Pool Equipment yard | — | Open | Exterior | — | S. side, adjacent Garage 127 |

**Room 120 is not used / not visible on the sheets provided.**

### First floor totals
- **Under air: 4,727 sf** (A1.0, traced)
- Garages: 1,523 sf · Covered entry 256 sf · Covered deck 1,034 sf · Pool house covered deck 316 sf
- **Occupiable conditioned rooms on floor 1: 26** (100, 103, 104, 105, 106, 107, 108, 109, 116, 117, 118, 119, 121, 122-Dining, 122-Wine, 123, 124, 125, 126, 128, 129, 130, 131, 132, 133, + Stair 101)

## 1.3 SECOND FLOOR room schedule

Traced from A2.1A / A2.1B / E2.1 / ID-2E.

| # | Room | Approx. area | Ceiling type & height | Int / Ext | Glazing | Notes |
|---|---|---:|---|---|---|---|
| 201 | **Lounge** | ~420 sf *scaled* | Drywall, **~9′-6″** (T.O. 2nd fl +14′-0″ → B.O. conc. frame +23′-6″, A4.0) | Interior | Slider to terrace 206 | **TV-8 traced (E2.1, C-6, +72″ AFF)**. LCB 221. **1 keypad traced (ID-2E)** |
| 202 | Bath Room | ~130 sf *scaled* | Drywall/tile, ~9′-6″ | Interior | Small fixed | LCB 212/213/214/215 |
| 203 | Laundry | ~90 sf *scaled* | Drywall | Interior | — | Washer/dryer C-13, C-15/17 |
| 204 | **Bed Room** | ~300 sf *scaled* | Drywall, ~9′-6″ | Interior | Fixed + casement | **TV-7 traced (E2.1, C-15/17, +72″ AFF)** |
| 205 | WIC | ~70 sf *scaled* | Drywall | Interior | — | |
| 206 | Covered Terrace | **528 sf** (A1.0) | Exposed/wood | **Exterior, covered** | Open | No devices shown. Prime outdoor-audio candidate |
| 207 | **Office** | ~300 sf *scaled* | Drywall, ~9′-6″ | Interior | Fixed | **NO TV outlet shown.** LCB 222/223/224 (recessed + 2 LED strip) |
| 208 | Open Terrace | part of 560 sf | Open sky | Exterior | — | |
| 209 | A/C | ~120 sf *scaled* | Drywall | Interior | — | AHU-2, AHU-6, AHU-7 |
| 210 | Bath Room | ~120 sf *scaled* | Drywall/tile | Interior | Small fixed | LCB 216/217/218/219 |
| 211 | WIC | ~70 sf *scaled* | Drywall | Interior | — | |
| 212 | **Bed Room** | ~320 sf *scaled* | Drywall, ~9′-6″ | Interior | Fixed | **TV-9 traced (E2.1, C-4, +72″ AFF)**. LCB 225. **1 keypad traced (ID-2E)** |
| 213 | Open Terrace | part of 560 sf | Open sky | Exterior | — | |
| 214 | Bath Room | ~110 sf *scaled* | Drywall/tile | Interior | Small fixed | |
| 215 | WIC | ~70 sf *scaled* | Drywall | Interior | — | |
| 216 | **Bed Room** | ~320 sf *scaled* | Drywall, ~9′-6″ | Interior | Fixed | **TV-10 traced (E2.1, C-3, +72″ AFF)**. LCB 226. **1 keypad traced (ID-2E)** |

### Second floor totals
- **Under air: 2,211 sf** (A1.0, traced)
- Covered terrace 528 sf · Open terrace 560 sf
- **Occupiable conditioned rooms on floor 2: 14**

## 1.4 Ceiling heights — how I got them (this is not on the RCPs)

The RCPs (A2.3, A2.4, ID-1R, ID-2R) show *ceiling finish and layout* but **carry no height annotations**. I derived heights from section **A4.0** datums:

| Datum (A4.0) | Elevation |
|---|---|
| T.O. Garage Floor | −0′-6″ |
| Finish Floor (1st) | 0′-0″ |
| **B.O. Frame (1st fl opening head)** | **+12′-0″** |
| **T.O. 2nd Floor / T.O. Frame** | **+14′-0″** |
| **B.O. Conc. Frame (2nd fl)** | **+23′-6″** |
| T.O. Conc. Frame | +25′-6″ |
| T.O. Parapet | +28′-0″ / +28′-6″ |

Cross-checked against the door schedule (A2.1B): 1st-floor sliders **11′-0″ high**, 2nd-floor sliders **9′-6″ high**; and against ID-13, which annotates the **primary bedroom ceiling at +11′-2″ / +11′-6″**.

**Working values:** 1st floor finished ceiling **11′-0″ to 12′-0″**; garage **9′-0″**; 2nd floor **~9′-6″**; stair volume **~25′-6″**. All tagged `‹ASSUMPTION›` for any room not named on ID-13.

**This matters commercially:** at 11′-0″–12′-0″ ceilings, every in-ceiling speaker, camera, WAP and shade pocket needs a lift or scaffold, not a 6′ ladder. That is a labor multiplier, and it is built into §4.

## 1.5 Ceiling finishes — the constraint nobody has priced yet

From ID-1R, A2.3 and the Builder Book:

| Rooms | Ceiling | Consequence for us |
|---|---|---|
| **Living 121, Keeping 123, Dining 122, M.BR 107, Covered Porches 110/115** | **Tongue-and-groove stained wood plank** (Palm City Millwork 1×6, D-grade pine, stain grade — Builder Book p8; called "T&G Cypress stained" on A2.3) | **These are the five most important audio rooms in the house and all five have a wood ceiling.** In-ceiling speakers require cutting finished stain-grade T&G — the millworker will resist, the ID will resist, and the cut cannot be patched. See Risk R-04 |
| All other rooms | Smooth, flat white paint on drywall (ID-1R note 1) | Standard |
| Wet areas | Tile ceiling in places (A2.3 legend) | Standard, but confirm backing |
| Coves | "All LED coves 4″ minimum" (ID-1R note 3) | Cove depth may accept a linear speaker; worth exploring as the T&G workaround |

---

# STEP 2 — SCOPE MATRIX

## 2.1 How to read this matrix

- **INC** = Included in CES Plus base scope
- **OPT** = Optional upgrade (priced separately, not in base)
- **N/A** = Not applicable
- **Bold + ★** = the drawings actually show a device here (traced). Everything else in the matrix is a **CES Plus proposal** `‹ASSUMPTION›`.

**Systems:** 1 Lighting control · 2 Motorized shades · 3 Distributed audio · 4 Media/surround · 5 Video distribution + TV · 6 Network · 7 CCTV · 8 Access control · 9 Climate · 10 Structured cabling / rack

## 2.2 FIRST FLOOR

| # | Room | 1 Ltg | 2 Shade | 3 Audio | 4 Media | 5 Video/TV | 6 Net | 7 CCTV | 8 Access | 9 Climate | 10 Backbone |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 100 | Vestibule | **INC ★** | N/A | INC | N/A | N/A | INC | **INC** (front door) | **INC** (doorbell + lock) | N/A | INC |
| 101 | Stair | INC | OPT (11′ glass) | INC | N/A | N/A | INC (WAP) | N/A | N/A | N/A | INC |
| 102 | Garage 2-car | INC | N/A | OPT | N/A | N/A | INC | **INC** (exterior) | **INC** (GDO ctrl) | N/A | INC |
| **103** | **A/V ROOM** | **INC ★** | N/A | INC (head-end) | N/A | INC (head-end) | INC (core) | N/A | N/A | **CHECK** | **★ RACK / HEAD-END** |
| 104 | A/C | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | INC | N/A |
| 105 | Master Bath | **INC ★★** | OPT | INC | N/A | OPT (mirror TV) | INC | N/A | N/A | INC | INC |
| 106 | Hers WIC | INC | N/A | OPT | N/A | N/A | INC | N/A | N/A | N/A | INC |
| 107 | **M. BR** | **INC ★** | **INC** | INC | N/A | **INC ★** | INC | N/A | N/A | INC | INC |
| 108 | Powder | **INC ★** | N/A | OPT | N/A | N/A | N/A | N/A | N/A | N/A | INC |
| 109 | His WIC | INC | N/A | OPT | N/A | N/A | INC | N/A | N/A | N/A | INC |
| 110 | **Covered Porch** | **INC ★** | **INC ★** (Fenetex screens) | **INC** | OPT | **INC ★** | INC (outdoor WAP) | **INC** | N/A | N/A | INC |
| 111 | Spa | INC | N/A | (Z-pool) | N/A | N/A | N/A | INC | N/A | N/A | INC |
| 112 | Sunken Fire Pit | **INC ★** (bench reveal) | N/A | (Z-pool) | N/A | N/A | N/A | N/A | N/A | N/A | INC |
| 113 | Pool | **INC ★** (LCC 335) | N/A | (Z-pool) | N/A | N/A | N/A | **INC** | N/A | N/A | INC |
| 114 | Sun Shelf | INC | N/A | (Z-pool) | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| 115 | **Covered Porch (PH)** | INC | N/A | **INC** | N/A | **INC ★** | INC | INC | N/A | N/A | INC |
| 116 | Changing Rm | **INC ★** | N/A | INC | N/A | N/A | INC | N/A | N/A | INC | INC |
| 117 | **Cabana** | **INC ★** | N/A | OPT | N/A | N/A | N/A | N/A | N/A | INC | INC |
| 118 | P-STO | INC | N/A | N/A | N/A | N/A | INC | N/A | N/A | N/A | **INC (satellite enclosure)** |
| 119 | Sauna | N/A | N/A | OPT (sauna-rated) | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| 121 | **Living** | **INC ★** | **INC** (20′ + 18′-8″ sliders) | **INC** | **OPT (surround)** | **INC ★ 85″** | INC | N/A | N/A | INC | INC |
| 122 | **Dining Rm** | **INC ★** | **INC** | **INC** | N/A | N/A | INC | N/A | N/A | INC | INC |
| 122 | Wine Rm | **INC ★** | N/A | OPT | N/A | N/A | INC | N/A | N/A | **OPT (wine climate)** | INC |
| 123 | **Keeping Rm** | **INC ★** | **INC** | **INC** | **OPT (surround)** | **INC ★ 85″** | INC | N/A | N/A | INC | INC |
| 124 | Keeping Kitchen | **INC ★** | INC | **INC** | N/A | OPT | INC | N/A | N/A | INC | INC |
| 125 | Pantry | INC | N/A | OPT | N/A | N/A | N/A | N/A | N/A | N/A | INC |
| 126 | **Kitchen** | **INC ★** | INC | **INC** | N/A | OPT (UC TV) | INC | N/A | N/A | INC | INC |
| 127 | Garage 2-car | INC | N/A | OPT | N/A | N/A | INC | **INC** | **INC** (GDO ctrl) | N/A | INC |
| 128 | Scullery | INC | N/A | OPT | N/A | N/A | INC | N/A | N/A | INC | INC |
| 129 | Mud Rm | INC | N/A | **INC** | N/A | N/A | INC | N/A | **OPT** (side door) | INC | INC |
| 130 | Laundry | INC | N/A | **INC** | N/A | N/A | INC | N/A | N/A | INC | INC |
| 131 | WC | INC | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| 132 | Bath Rm | INC | N/A | OPT | N/A | N/A | N/A | N/A | N/A | INC | INC |
| 133 | **Jr Suite** | INC | **INC** | **INC** | N/A | **INC ★** | INC | N/A | N/A | INC | INC |
| — | Summer Kitchen | **INC ★** | N/A | (Z-porch) | N/A | OPT | INC | N/A | N/A | N/A | INC |
| — | Outdoor Shower | **INC ★** | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| — | Motor court / drive | **INC ★** (9 LA) | N/A | **OPT** | N/A | N/A | N/A | **INC ×2** | **INC** (gate/intercom) | N/A | INC |

## 2.3 SECOND FLOOR

| # | Room | 1 Ltg | 2 Shade | 3 Audio | 4 Media | 5 Video/TV | 6 Net | 7 CCTV | 8 Access | 9 Climate | 10 Backbone |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 201 | **Lounge** | **INC ★** | **INC** | **INC** | **OPT (surround)** | **INC ★** | INC | N/A | N/A | INC | INC |
| 202 | Bath Room | **INC ★** | OPT | OPT | N/A | N/A | N/A | N/A | N/A | INC | INC |
| 203 | Laundry | INC | N/A | OPT | N/A | N/A | INC | N/A | N/A | INC | INC |
| 204 | **Bed Room** | **INC ★** | **INC** | **INC** | N/A | **INC ★** | INC | N/A | N/A | INC | INC |
| 205 | WIC | INC | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| 206 | **Covered Terrace** | **INC ★** | **OPT** (screens) | **INC** | N/A | **OPT** | INC (outdoor WAP) | INC | N/A | N/A | INC |
| 207 | **Office** | **INC ★** | **INC** | **INC** | N/A | **OPT — no TV outlet shown** | **INC (2× drops)** | N/A | N/A | INC | INC |
| 208 | Open Terrace | **INC ★** | N/A | OPT | N/A | N/A | N/A | OPT | N/A | N/A | INC |
| 209 | A/C | N/A | N/A | N/A | N/A | N/A | **INC (2nd fl sub-switch)** | N/A | N/A | INC | **INC (satellite enclosure)** |
| 210 | Bath Room | **INC ★** | OPT | OPT | N/A | N/A | N/A | N/A | N/A | INC | INC |
| 211 | WIC | INC | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| 212 | **Bed Room** | **INC ★** | **INC** | **INC** | N/A | **INC ★** | INC | N/A | N/A | INC | INC |
| 213 | Open Terrace | INC | N/A | OPT | N/A | N/A | N/A | OPT | N/A | N/A | INC |
| 214 | Bath Room | INC | OPT | OPT | N/A | N/A | N/A | N/A | N/A | INC | INC |
| 215 | WIC | INC | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| 216 | **Bed Room** | **INC ★** | **INC** | **INC** | N/A | **INC ★** | INC | N/A | N/A | INC | INC |

## 2.4 Scope-matrix notes you must not skip

1. **Head-end is fixed by the drawings.** Room **103 "A/V"** is named by the architect, by the engineer (E1.0 riser: *"LCA / LCB / LCC — 103 A/V RM"*, each fed 3#6 AWG CU THWN + 1#8 GND in 1″ PVC), and by the interior designer (ID-1E). We do not get to pick a different location without a coordination change. **A/C 104 is directly adjacent** and Room 103 is served by **AHU-4**.
2. **`‹CHECK›` Feeder conflict.** E1.0 riser shows **3#6 CU in 1″ PVC** to each LC enclosure; the Panel A schedule shows each LC enclosure on a **40/2 breaker with #8**. #6 and #8 are not the same conductor. One of the two is wrong. Raise with the EE — it affects whether the electrician has to re-pull.
3. **`‹CHECK›` M2.0 Mechanical Keynote 7 is addressed to us:** *"AHU-4 unit cooling capacity shall be verified once LV/AV/lighting control equipment in the room is selected."* **The mechanical engineer is waiting on a heat-load number from CES Plus for Room 103.** This is a live, dated obligation. If we do not issue it, AHU-4 gets sized wrong and the rack room runs hot. See GC Question 3.
4. **Media room / surround: there is no media room in this house.** No room is labelled theatre, media, or cinema. The realistic surround candidates are **Living 121** and **Keeping 123** (each with an 85″ recessed display) and **Lounge 201**. All three are OPT, not INC, until the client speaks.
5. **Climate is not our supply.** M1.0 requires *"programmable electronic thermostat for all AC systems,"* 7-day type, mounted 48″ AFF. **7 systems = 7 thermostats**, plus 1 humidistat for DH-1 and a BACnet controller for MAU-1. Base scope = **integration and Cresnet/IP wiring only**; thermostat supply is the mechanical contractor's unless the GC says otherwise. See GC Question 5.

---

# STEP 3 — QUANTITY TAKEOFF

> **Read this first.** Section 3(c) — the dimming-channel reconciliation — is a **real takeoff**, traced line by line to E4.0 and arithmetically verified against the sheet's own totals. Sections 3(d) through 3(g) — audio, network, video, cable — are **CES Plus proposals**, because no speaker, WAP, camera, or data drop exists in the document set. The TV locations in 3(f) and the keypad locations in 3(b) *are* traced. Do not blur the two.

## 3(a) Summary by manufacturer

| Manufacturer | Lines | Units | Cost | % of equipment |
|---|---:|---:|---|---|
| Crestron (processor, dimming, fan speed, keypads, audio dist., enclosures, Cresnet) | 12 | 132 | `‹PRICE NEEDED›` | — |
| Origin Acoustics (interior speakers) | 3 | 30 | `‹PRICE NEEDED›` | — |
| Coastal Source (outdoor / landscape audio) | 4 | 19 | `‹PRICE NEEDED›` | — |
| Ubiquiti (network, CCTV, access) | 9 | 34 | `‹PRICE NEEDED›` | — |
| AVPro Edge (HDMI distribution) | 3 | 13 | `‹PRICE NEEDED›` | — |
| Anthem (media processing) | 1 | 1 (OPT) | `‹PRICE NEEDED›` | — |
| Strong / Wirepath (racks, mounts, cable) | 11 | — | `‹PRICE NEEDED›` | — |
| Shades — manufacturer TBD | 0 | **0 — cannot quantify** | `‹PRICE NEEDED›` | — |
| **TOTAL** | **43** | | `‹PRICE NEEDED›` | **100%** |

**Percentages cannot be calculated without buy prices.** I have deliberately left them blank rather than invent them. Once your purchasing team drops the buy sheet in, this table recomputes in one pass.

## 3(b) Crestron volume table

Since there is one house, the "House A / House B" columns are replaced with **Main Residence / Pool House** so the table still tells you where the units go.

| Part | Description | Main Res. | Pool House | **Total** | Unit cost | Extended |
|---|---|---:|---:|---:|---|---|
| **CP4-R** | 4-Series control processor, rack | 1 | 0 | **1** | `‹PRICE NEEDED›` | |
| **CLX-2DIMU8** | 8-ch universal dimmer module | 8 | 1 | **9** | `‹PRICE NEEDED›` | |
| **CLX-2DIMFLV8** | 8-ch 0-10V dimmer module | **0 or up to 5** `‹CHECK›` | 0 | **TBD** | `‹PRICE NEEDED›` | |
| **CLX-1FANU4** *(or equiv. 4-ch fan speed)* | Fan-speed control module | 2 | 1 | **3** | `‹PRICE NEEDED›` | |
| **CAEN** enclosure | Lighting-control enclosure | 3 *(matches LCA/LCB/LCC)* | 1 | **4** `‹CHECK›` | `‹PRICE NEEDED›` | |
| **HZ2-KPCN** | Horizon keypad, Cresnet | **16** | **1** | **17** | `‹PRICE NEEDED›` | |
| **DM-NAX-8ZSA** | 8-zone amplified audio | 2 | 0 | **2** | `‹PRICE NEEDED›` | |
| **DM-NAX-4ZSA** | 4-zone amplified audio | 1 | 0 | **1** | `‹PRICE NEEDED›` | |
| **DM-NAX-8ZSA** *(spare-zone upgrade)* | OPT — see 3(d) | 1 (OPT) | 0 | **1 OPT** | `‹PRICE NEEDED›` | |
| **TSW-1070** | 10″ wall touchscreen | 2 | 0 | **2** | `‹PRICE NEEDED›` | |
| **Cresnet** | 4-cond. control bus, 1,000 ft | 3 | 1 | **4 boxes** | `‹PRICE NEEDED›` | |
| **CLW-EXPPAK / power supplies** | Cresnet power | 3 | 1 | **4** | `‹PRICE NEEDED›` | |

### Keypad count — how the 17 was derived (TRACED, not assumed)

The keypad symbol on ID-1E / ID-2E carries a machine-readable `KP` label. I extracted every text token from both sheets with its coordinates and filtered on `KP`:

| Sheet | `KP` tokens found | In the legend block? | **Keypads placed on plan** |
|---|---:|---|---:|
| ID-1E (1st floor supplemental lighting/power) | 14 | 0 — the ID legend has **no** "KEY PAD" row; all 14 land inside the plan area | **14** |
| ID-2E (2nd floor) | 3 | 0 | **3** |
| | | | **17 total** |

Cross-check by eye at high magnification confirmed keypads at: **Vestibule 100** (1), **Master Bath 105** (2), **Powder 108** (1), **Living 121 / Dining 122 entry wall** (1, a 5-gang cluster: `$$$ $ $`), **Covered Porch 110** (1), **Cabana 117** (1). The remaining 8 on ID-1E and 3 on ID-2E are placed at room entries but I have not assigned each one to a room number at review resolution — **your team should do a one-hour verification pass on ID-1E/ID-2E and lock the room assignment.** `‹CHECK›`

Also traced from ID-1E/ID-2E: **38 three-way and 10 four-way switch subscripts** (26+7 on the 1st floor, 12+3 on the 2nd). Multi-way switching disappears entirely on a keypad system — that is a **credit to the electrician** and an argument for our platform. Raise it with Jason.

## 3(c) ★ CONTROL CHANNEL CAPACITY CHECK — the number that must reconcile

**Source: E4.0, "Lighting Control Load Schedule: LCA / LCB / LCC." Transcribed line by line. Arithmetic verified — my transcription of each schedule sums to the sheet's own printed total, so the transcription is correct.**

### LCA — 23 active channels, 1,634 W (printed total 1,634 W ✅)

| Ckt | W | Type | Serves |
|---:|---:|---|---|
| 101 | 77 | LED DIM | Living & Keeping Rm recessed |
| 102 | 60 | LED DIM | Keeping Rm pendant |
| 103 | 96 | LED DIM | 1st fl art lights |
| 104 | 160 | LED DIM | Living Rm cove |
| 105 | 180 | LED DIM | Recessed hall |
| 106 | 72 | LED DIM | Recessed kitchen |
| 107 | 60 | LED DIM | Kitchen undercabinet |
| 108 | 90 | LED DIM | Kitchen pendant |
| 109 | 48 | LED DIM | Recessed kitchen |
| 110 | 36 | LED DIM | Recessed kitchen |
| 111 | 80 | LED DIM | Dining cove |
| 112 | 90 | LED DIM | Pendant dining |
| 113 | 50 | LED DIM | Recessed dining |
| 114 | 50 | LED DIM | Recessed dining |
| 115 | 100 | LED DIM | Entry |
| 116 | 40 | LED DIM | Stairs |
| 117 | 30 | LED DIM | Recessed stairs |
| 118 | 40 | STRIP LIGHT | Wine room cabinet |
| 119 | 48 | LED DIM | Wine room recessed |
| 120 | 50 | STRIP LIGHT | Keeping kitchen LED |
| 121 | 50 | STRIP LIGHT | LED stair |
| 122 | 50 | STRIP LIGHT | LED fireplace |
| 123 | 77 | LED DIM | Living & Keeping Rm recessed |
| 124–150 | — | — | **RESERVED (27 positions)** |

### LCB — 32 active channels, 2,735 W (printed total 2,735 W ✅)

| Ckt | W | Type | Serves |
|---:|---:|---|---|
| 201 | 200 | **MOTOR SPEED** | Covered porch ceiling fan |
| 202 | 200 | **MOTOR SPEED** | Covered porch ceiling fan |
| 203 | 250 | LED DIM | Recessed covered porch |
| 204 | 60 | LED DIM | Pool area lights |
| 205 | 20 | LED DIM | Recessed powder |
| 206 | 45 | LED DIM | Pendant powder |
| 207 | 100 | **MOTOR SPEED** | Exhaust fan powder |
| 208 | 50 | STRIP LIGHT | Cabinet powder |
| 209 | 40 | LED DIM | Recessed changing rm |
| 210 | 50 | LED DIM | Cabinet changing rm |
| 211 | 150 | LED DIM | Pendant lights |
| 212 | 20 | LED DIM | 2nd fl bathroom shower |
| 213 | 50 | LED DIM | 2nd fl bathroom recessed |
| 214 | 100 | **MOTOR SPEED** | Exhaust fan |
| 215 | 60 | LED DIM | 2nd fl bath cabinet & mirror |
| 216 | 20 | LED DIM | 2nd fl bathroom shower |
| 217 | 50 | LED DIM | 2nd fl bathroom recessed |
| 218 | 100 | **MOTOR SPEED** | Exhaust fan |
| 219 | 60 | LED DIM | 2nd fl bath cabinet & mirror |
| 220 | 100 | LED DIM | 2nd fl corridor |
| 221 | 120 | LED DIM | Recessed Lounge 201 |
| 222 | 120 | LED DIM | Recessed Office 207 |
| 223 | 50 | STRIP LIGHT | LED office |
| 224 | 50 | STRIP LIGHT | LED office |
| 225 | 120 | LED DIM | Recessed Bedroom 212 |
| 226 | 120 | LED DIM | Recessed Bedroom 216 |
| 227 | 40 | LED DIM | Recessed bedroom |
| 228 | 160 | LED DIM | Recessed exterior |
| 229 | 100 | **MOTOR SPEED** | Exterior fans |
| 230 | 40 | LED DIM | Exterior wall sconce |
| 231 | 40 | LED DIM | Exterior wall sconce |
| 232 | 50 | STRIP LIGHT | LED foyer |
| 233–256 | — | — | **RESERVED (24 positions)** |

### LCC — 22 active channels, 1,460 W (printed total 1,460 W ✅)

| Ckt | W | Type | Serves |
|---:|---:|---|---|
| 301 | 84 | LED DIM | Recessed Master Bath 105 |
| 302 | 20 | LED DIM | Recessed M.Bath toilet |
| 303 | 20 | LED DIM | Recessed M.Bath toilet |
| 304 | 100 | LED DIM | Pendant Master Bath |
| 305 | 40 | LED DIM | Recessed M.Bath shower |
| 306 | 50 | LED DIM | Make-up M.Bath |
| 307 | 80 | LED DIM | Cabinet M.Bath toilet |
| 308 | 50 | **MOTOR SPEED** | Exhaust fan M.Bath |
| 309 | 50 | **MOTOR SPEED** | Exhaust fan M.Bath |
| 310 | 40 | LED DIM | Mirror Master Bath |
| 311 | 40 | LED DIM | Mirror Master Bath |
| 312 | 40 | LED DIM | Mirror Master Bath |
| 313 | 20 | LED DIM | Recessed M.Bath shower |
| 314 | 20 | LED DIM | Cabinet M.Bath toilet |
| 315 | 72 | LED DIM | Recessed M. Bedroom 107 |
| 316 | 120 | LED DIM | M. Bedroom cove |
| 317 | 20 | LED DIM | M. Bedroom hall cove |
| 318 | 20 | LED DIM | M. Bedroom recessed |
| 319–326 | — | *(LED DIM rows, blank)* | **blank / unassigned (8)** `‹CHECK›` |
| 327–330 | — | — | RESERVED (4) |
| **331** | 26 | **MAG XFORMER DIM** | **"X20" landscape lights** |
| **332** | 26 | **MAG XFORMER DIM** | **"X21" landscape lights** |
| **333** | 22 | **MAG XFORMER DIM** | **"X22" landscape lights** |
| 334 | — | — | RESERVED |
| **335** | **500** | LED DIM | **Pool lights** |

### THE RECONCILIATION

| Load type on E4.0 | LCA | LCB | LCC | **Total channels** | Crestron module that handles it |
|---|---:|---:|---:|---:|---|
| LED DIM (phase-dimmed / ELV) | 19 | 22 | 17 | **58** | CLX-2DIMU8 |
| STRIP LIGHT (LED tape) | 4 | 4 | 0 | **8** | CLX-2DIMU8 or CLX-2DIMFLV8 — **depends on driver type** |
| MAG XFORMER DIM (landscape MLV) | 0 | 0 | 3 | **3** | CLX-2DIMU8 (MLV-capable) |
| **MOTOR SPEED (fans)** | 0 | 6 | 2 | **8** | **NOT a dimmer. Requires a fan-speed module.** |
| **ACTIVE CHANNELS** | **23** | **32** | **22** | **77** | |
| Reserved / blank positions | 27 | 24 | 13 | **64** | |
| **TOTAL PANEL POSITIONS SHOWN** | **50** | **56** | **35** | **141** | |

**Connected load: 1,634 + 2,735 + 1,460 = 5,829 W across three enclosures.**

### 🔴 THIS DOES NOT RECONCILE. HERE ARE BOTH NUMBERS, LOUDLY.

> **The engineer's schedule shows 77 active control channels.**
> **A CES Plus dimming-module build sized only on the ACTIVE channels needs 9 × CLX-2DIMU8 (72 ch) + 3 × 4-ch fan module (12 ch) = 84 channels.**
> **A CES Plus build sized on the FULL PANEL POSITIONS the engineer drew needs 141 channels — that is 18 × CLX-2DIMU8 plus fan modules.**
>
> **The delta between those two builds is 9 dimming modules — roughly DOUBLE the Crestron dimming hardware.** At list, that is the single largest swing in this estimate. `‹PRICE NEEDED›`

Three sub-issues inside that headline, each of which independently moves money:

1. **Fan speed is not dimming.** Eight channels on E4.0 are typed `MOTOR SPEED` (six exhaust fans and ceiling fans on LCB, two master-bath exhaust fans on LCC). **A CLX-2DIMU8 will not drive them** — a phase dimmer on a fan motor is a warranty and noise problem. They need a dedicated fan-speed module (4 ch each → **3 modules**). If your team sized this job by dividing 77 by 8, the fan channels are silently wrong. **This is exactly the kind of thing that gets found at commissioning, not at bid.**

2. **Driver type is unstated.** E4.0 says `LED DIM` and `STRIP LIGHT` but never says whether the drivers are **forward-phase, reverse-phase, ELV, or 0-10V**. The 8 STRIP LIGHT channels and several cove channels (LCA 104/111, LCC 316/317) are almost certainly constant-voltage LED tape, which in this class of house is usually **0-10V** — and 0-10V needs **CLX-2DIMFLV8**, not CLX-2DIMU8, plus a separate control conductor the electrician has not been told to pull. `‹CHECK›` **Until the fixture package is issued with driver cut sheets, the split between CLX-2DIMU8 and CLX-2DIMFLV8 cannot be fixed.** I have carried 9 × CLX-2DIMU8 as the base and flagged up to 5 of them as convertible.

3. **Three enclosures, not one.** The engineer drew **three** separate lighting-control enclosures (LCA, LCB, LCC), each with its own 40/2 feed, all in Room 103. A Crestron build would normally consolidate. Whether we mirror his three enclosures (safer for the permit, more expensive) or consolidate (cheaper, requires an EE revision) is a decision, not a given. I have carried **3 CAEN enclosures for the main house + 1 for the pool house = 4**. `‹CHECK›`

**Additionally:** the **8 blank `LED DIM` rows at LCC 319–326** have a type but no watts and no "serves" text. Either they are placeholders the EE forgot to fill in, or they are real loads that got value-engineered out. Ask. `‹CHECK›`

**And a scope boundary:** the 3 `MAG XFORMER DIM` channels feed transformers **X20 / X21 / X22** on the E4.0 "LO-VOLTAGE XFORMER SCHEDULE" — a schedule whose **VOLTS, LOAD KW, DRIVER KW, LOCATION and CATALOG NUMBER columns are entirely blank**. `‹CHECK›` Only **9 `LA` landscape uplights** are actually placed (all on E3.0, none on E3.1). The landscape set contains **no lighting plan at all**. So the landscape lighting design does not exist — but it is already wired into our dimming panel. That gap will land on somebody, and on a first job with this GC it will land on us unless we fence it now.

## 3(d) Audio zone schedule

**`‹ASSUMPTION›` — ZERO speakers appear anywhere in the document set.** Every line below is a CES Plus proposal built from room use, ceiling type and the covered-deck geometry. Nothing here is traced.

| Zone | Room(s) | Speaker qty & model | Amp channel | Status |
|---:|---|---|---|---|
| Z1 | **Living 121** | 4 × Origin Acoustics in-ceiling **‹T&G WOOD CEILING — see R-04›** | NAX-A 1 | INC |
| Z2 | **Keeping Rm 123** | 4 × Origin in-ceiling **‹T&G WOOD›** | NAX-A 2 | INC |
| Z3 | **Dining Rm 122** | 2 × Origin in-ceiling **‹T&G WOOD›** | NAX-A 3 | INC |
| Z4 | Kitchen 126 | 2 × Origin in-ceiling | NAX-A 4 | INC |
| Z5 | Keeping Kitchen 124 | 2 × Origin in-ceiling | NAX-A 5 | INC |
| Z6 | Vestibule 100 + Stair 101 | 2 × Origin in-ceiling | NAX-A 6 | INC |
| Z7 | **M. BR 107** | 2 × Origin in-ceiling **‹T&G WOOD›** | NAX-A 7 | INC |
| Z8 | Master Bath 105 | 2 × Origin in-ceiling | NAX-A 8 | INC |
| Z9 | Jr Suite 133 | 2 × Origin in-ceiling | NAX-B 1 | INC |
| Z10 | Mud 129 + Laundry 130 | 2 × Origin in-ceiling | NAX-B 2 | INC |
| Z11 | Lounge 201 | 2 × Origin in-ceiling | NAX-B 3 | INC |
| Z12 | Office 207 | 2 × Origin in-ceiling | NAX-B 4 | INC |
| Z13 | Bed Room 204 | 2 × Origin in-ceiling | NAX-B 5 | INC |
| Z14 | Bed Room 212 | 2 × Origin in-ceiling | NAX-B 6 | INC |
| Z15 | Bed Room 216 | 2 × Origin in-ceiling | NAX-B 7 | INC |
| Z16 | **Covered Porch 110** (1,034 sf covered deck) | 4 × Coastal Source outdoor | NAX-B 8 | INC |
| Z17 | **Pool deck / Sun Shelf 114 / Fire Pit 112** | 4 × Coastal Source bollard + 1 × in-ground sub | NAX-C 1 (+ sub ch) | INC |
| Z18 | **Covered Porch 115 / Cabana** | 2 × Coastal Source outdoor | NAX-C 2 | INC |
| Z19 | Summer Kitchen | 2 × Coastal Source outdoor | NAX-C 3 | INC |
| Z20 | Covered Terrace 206 (2nd fl) | 2 × Coastal Source outdoor | NAX-C 4 | INC |
| Z21 | Front entry / motor court | 2 × Coastal Source | — | **OPT** |
| Z22 | Wine Rm 122 | 2 × Origin in-ceiling | — | **OPT** |
| Z23 | Garage 102 / 127 | 2 × Origin per bay | — | **OPT** |
| Z24 | Sauna 119 | 2 × sauna-rated | — | **OPT** |

### Amplified zones purchased vs zones in use — the upgrade opportunity

| | Zones |
|---|---:|
| **Amplified zones PURCHASED** — 2 × DM-NAX-8ZSA + 1 × DM-NAX-4ZSA | **20** |
| **Zones IN USE at base scope** (Z1–Z20) | **20** |
| **SPARE amplified zones at base scope** | **0** |

**★ Call this out to the client, hard.** At base scope the audio system is **exactly full — zero spare zones.** Every one of the four OPT zones (Wine Room, garages, entry, sauna) requires **new amplifier hardware**, not just speakers, because there is no spare channel to land them on.

Two options, and the second is the one to sell:

| Option | Hardware | Amplified zones | Spare | Comment |
|---|---|---:|---:|---|
| **A — exact fit (base)** | 2 × 8ZSA + 1 × 4ZSA | 20 | **0** | Cheapest today. Any later addition = a truck roll, a new amp, a rack rework, and a second programming visit |
| **B — headroom build (recommend)** | **3 × 8ZSA** | **24** | **4** | Costs one 4-zone delta over Option A. Buys the client **four pre-paid zones** — Wine Room, both garages, and front entry — that can be turned on later with speakers and wire only |

**Option B is a pre-paid upgrade, and it is the cleanest margin on this job**: the amplifier is bought once, at bid, with no mobilization attached. When the client later says "can we get music in the wine room," Option A costs us a rework and costs them a change order; Option B costs a pair of speakers and a programming line. **Recommend Option B in the proposal and show Option A as the value-engineered alternate.**

**Subwoofers:** the Coastal Source in-ground sub on Z17 needs a **dedicated amplifier channel** not counted in the 20/24 above. `‹ASSUMPTION›` — carried as 1 additional channel.

## 3(e) Network

### Drop count by room — `‹ASSUMPTION›` for everything except the 10 TV-companion drops

| Location (room #) | Drops | Rationale |
|---|---:|---|
| **TV locations ×10** (107, 110, 115, 121, 123, 133, 201, 204, 212, 216) | **20** | 2 per display — 1 display + 1 source/streamer. The data triangle beside each TV outlet on E2.0/E2.1 is **traced**; the *second* drop is our standard `‹ASSUMPTION›` |
| Office 207 | 2 | Desk. **No TV outlet shown here — the drawings give Office 207 no low-voltage at all** |
| WAP locations ×7 | 7 | See below |
| Camera locations ×11 | 11 | PoE, see below |
| Keypad/touchscreen ×2 (TSW-1070) | 2 | Wall touchscreens |
| Thermostat ×7 | 7 | If IP thermostats are used; 0 if Cresnet `‹CHECK›` |
| Video doorbell + gate/intercom | 2 | Vestibule 100 + motor court |
| Access control readers ×3 | 3 | Front door, mud-room side door, cabana |
| Garage door controllers ×2 | 2 | Rooms 102, 127 |
| Pool/spa equipment controller | 1 | Pool equipment yard |
| Landscape lighting controller | 1 | Ties X20/X21/X22 back |
| Printer / misc / spare | 4 | |
| **TOTAL DROPS** | **62** | |

### Switch ports with 25% spare

| | Ports |
|---|---:|
| Active drops | 62 |
| Uplinks / SFP / inter-switch | 4 |
| **Subtotal active** | **66** |
| **+25% spare** | **17** |
| **TOTAL PORTS REQUIRED** | **83** |

**Proposed switch build:**
- **UDM-Pro** ×1 — Room 103 (gateway/controller)
- **USW-Pro-Max-48-PoE** ×1 — Room 103 (48 ports)
- **USW-Pro-Max-24-PoE** ×1 — Room 209 (2nd-floor A/C room; 24 ports, shortens every 2nd-floor run by ~60 ft)
- **USW-Pro-Max-16-PoE** ×1 — P-STO 118 (pool house; 16 ports, avoids 10 individual 200 ft runs to the cabana)
- **Total ports: 88.** 62 active + 26 spare = **29% spare, meets the 25% requirement.**

`‹CHECK›` The 3-switch topology assumes we get a **satellite enclosure in Room 209 and in P-STO 118** and that both get a home-run fiber or Cat6A trunk. Neither is drawn. If the GC will not give us those two closets, the topology collapses to a single 96-port core in Room 103 and the cable estimate in 3(g) rises by roughly **2,400 ft**.

### WAP count with coverage rationale — 7

| # | Location | Model | Rationale |
|---:|---|---|---|
| 1 | Vestibule 100 / Stair 101 ceiling | U6/U7 In-Wall or ceiling | Covers entry, stair volume, and bleeds into Living. Stair is a 25′-6″ open volume so one AP covers both floors here |
| 2 | Hall between 105/107 and 121 | U6/U7 | Master suite (105/106/107/108/109) — **CMU + drywall-on-metal-stud partitions** per the A2.1B wall legend, which attenuates hard |
| 3 | Kitchen 126 / Keeping 123 ceiling | U6/U7 | Covers the whole east living wing incl. 124 |
| 4 | Jr Suite 133 / Laundry 130 hall | U6/U7 | South wing — 128/129/130/131/132/133 |
| 5 | 2nd fl corridor near 209 | U6/U7 | Covers 201/202/203/204/205 |
| 6 | 2nd fl corridor near 212/216 | U6/U7 | Covers 207/210/211/212/214/215/216 |
| 7 | Covered Porch 110 soffit | **U6 Mesh / outdoor-rated** | Pool deck, spa, fire pit, summer kitchen, sun shelf |

**Coverage rationale in plain terms:** 7,146 sf under air across two floors plus ~1,878 sf of covered exterior. That is ~1,020 sf per AP indoors, which is deliberately conservative — because the **wall legend on A2.1B shows CMU exterior walls and drywall on metal studs internally**, and metal studs plus CMU are the two worst things for 5/6 GHz propagation in a Florida house. A 1,500 sf/AP rule would work in wood frame; it will not work here.

`‹ASSUMPTION›` — **an 8th AP for the Cabana/Pool House (116/117) should be added** if the client wants Wi-Fi calling at the pool house. Carried as OPT.

### Camera count with sightline rationale — 11

Lot: **175′ frontage × 130.8′ depth**, lake at the rear (survey + L-1.0). Building sits centrally with motor court west (Monte Rosa Drive) and pool/lake east.

| # | Location | Model | Sightline rationale |
|---:|---|---|---|
| 1 | Front entry / Vestibule 100 | G6 Turret | Faces the (2) 3′-0″×9′-0″ entry doors |
| 2 | Motor court north | G6 Turret | Covers Garage 102 apron + north driveway leg |
| 3 | Motor court south | G6 Turret | Covers Garage 127 apron + south driveway leg |
| 4 | North side yard | G6 Turret | 175′ property line — blind corridor between house and north line |
| 5 | South side yard | G6 Turret | Covers pool equipment yard + generator + AC pads (theft target) |
| 6 | Covered Porch 110 — north end | G6 Turret | Pool deck north half, spa 111, sun shelf 114 |
| 7 | Covered Porch 110 — south end | G6 Turret | Pool deck south half, fire pit 112, summer kitchen |
| 8 | Pool House 115 soffit | G6 Turret | Looks back west at the pool and the rear of the main house — **covers the drowning-risk sightline the house cannot see** |
| 9 | Rear / lake elevation | G6 Turret | East property line, 130.8′ to the lake — the unfenced approach |
| 10 | Mud Rm 129 side door | G6 Turret | Secondary entry, the one that actually gets used |
| 11 | Cabana / Sauna approach | G6 Turret | Covers 116/117/119 entries and the outdoor shower |

`‹ASSUMPTION›` — all 11. **Zero cameras appear on any sheet.** Camera count is the single easiest thing for a client to cut or double; expect it to move.

**Access control (Ubiquiti UA):** 3 readers (front entry, mud-room side door, cabana), 1 × G4 doorbell at Vestibule 100, 1 × gate/intercom at the motor court `‹ASSUMPTION› — no gate is drawn on L-1.0 or A1.0; verify Panther National has a lot-level gate at all.`

## 3(f) Video — TV locations, mounts, extenders, sources

### TV locations — TRACED, 10 total

Every one of these was read directly off an electrical power plan. The circuit number is the engineer's.

| TV # | Room | Sheet | Circuit | Height | Int/Ext | Size (where stated) |
|---:|---|---|---|---|---|---|
| TV-1 | **M. BR 107** | E2.0 | A-29 | not noted | Interior | `‹ASSUMPTION›` 75″ |
| TV-2 | **Covered Porch 110** | E2.0 | B-28 | **+72″ AFF** | **EXTERIOR (covered)** | `‹ASSUMPTION›` 75″ outdoor-rated |
| TV-3 | **Living 121** (fireplace wall, north face) | E2.0 | B-12 | **+72″ AFF** | Interior | **85″ — TRACED, ID-5: "5″ RECESS FOR 85″ TV"** |
| TV-4 | **Keeping Rm 123** (fireplace wall, south face) | E2.0 | B-25 | **+72″ AFF** | Interior | **85″ — TRACED, ID-5** |
| TV-5 | **Jr Suite 133** | E2.0 | B-27 | **+72″ AFF** | Interior | `‹ASSUMPTION›` 65″ |
| TV-6 | **Covered Porch 115 (pool house)** | E2.0 | D-15 | **+72″ AFF** | **EXTERIOR (covered)** | `‹ASSUMPTION›` 65″ outdoor-rated |
| TV-7 | **Bed Room 204** | E2.1 | C-15/17 | **+72″ AFF** | Interior | `‹ASSUMPTION›` 65″ |
| TV-8 | **Lounge 201** | E2.1 | C-6 | **+72″ AFF** | Interior | `‹ASSUMPTION›` 75″ |
| TV-9 | **Bed Room 212** | E2.1 | C-4 | **+72″ AFF** | Interior | `‹ASSUMPTION›` 65″ |
| TV-10 | **Bed Room 216** | E2.1 | C-3 | **+72″ AFF** | Interior | `‹ASSUMPTION›` 65″ |

**Not given a TV outlet by the engineer, and worth questioning:** Office 207, Dining 122, Wine Rm 122, Kitchen 126, Master Bath 105, Bath 202, Cabana 117, Covered Terrace 206 (2nd floor). Of these, **Office 207 and Covered Terrace 206 are the two most likely to come back as change orders.**

### ★ The 85″ / 5″ recess detail — read this before ordering mounts

ID-5 "Fireplace Elevations" dimensions a **5″-deep recess for an 85″ TV on BOTH faces of the Living/Keeping fireplace wall**, with a **98″ Bio Flame Smart Water Vapor Fireplace** in the same wall between them. The Builder Book calls it *"TV WALL (BOTH SIDES) – CT2."*

Consequences, all of which cost money if missed:
- **5″ is not much.** After a 85″ panel (~2.5–3″ with a slim mount) you have almost nothing left. **A tilting or articulating mount will not fit.** This is a flush/low-profile mount, and the mount must be selected *before* the millworker builds the recess, not after.
- **No source equipment fits behind the TV.** Every source for TV-3 and TV-4 must be in the rack in Room 103, over HDBaseT/AVoIP. That is what drives the AVPro Edge count below.
- **Two 85″ displays back to back with a water-vapor fireplace between them** means heat, humidity and a shared blocking detail. The structural backing for two 85″ panels on one partition needs the structural engineer's eye, and the fireplace's water vapor needs a moisture break. **This is a coordination item with the GC, the millworker and the fireplace vendor, and it is exactly the kind of thing that gets missed on a first job together.** See R-06.

### Mounts, extenders, sources

| Item | Qty | Notes |
|---|---:|---|
| Flush/low-profile mount, 85″ rated (**5″ recess constraint**) | 2 | TV-3, TV-4 — model must be confirmed against the ID recess before millwork |
| Standard fixed mount, 65–75″ | 6 | TV-1, 5, 7, 8, 9, 10 |
| **Outdoor-rated mount, corrosion-resistant** | 2 | TV-2, TV-6 — coastal/salt environment |
| AVPro Edge matrix (size TBD by source count) | 1 | Room 103 |
| AVPro Edge HDBaseT/AVoIP transmitters | `‹PRICE NEEDED›` | 1 per source |
| **AVPro Edge receivers** | **10** | 1 per display |
| Sources (streamers / cable boxes / AppleTV) | `‹ASSUMPTION›` 4 | **Client has not specified any source. This is a direct question.** |
| **TV supply** | **0** | **‹CHECK› — NOBODY has been assigned to supply the televisions.** The ID set draws recesses; the electrical set gives outlets; no schedule names a TV. See GC Question 2 |

**Media / surround (OPT):** Anthem MRX ×1 for **Living 121 or Lounge 201**, with 5.1 or 5.1.2 in-ceiling. Not in base scope — there is no media room in this house and the client has not asked. Carried as a single OPT line so it can be turned on in one move.

## 3(g) Cable estimate — with the run-length logic, not a round number

### Geometry the estimate is built on (traced)

- Main house envelope ≈ **102′-4″ × 103′-0″** (A2.0 dimension strings)
- **Head-end is Room 103**, in the **north-west quadrant** near Garage 102 — i.e. **not central**. That is bad for cable and I have priced it accordingly.
- Floor-to-floor **14′-0″** (A4.0 T.O. 2nd floor)
- Pool house is across the pool deck: **~150–200 ft** from Room 103 with no straight interior path

### The formula I used (argue with this, not with the total)

```
Run length = horizontal path from Room 103  +  vertical rise  +  service loop + termination slack
```

| Destination group | Horizontal | Vertical | Slack | **Avg run** |
|---|---:|---:|---:|---:|
| 1st floor, west wing (100–109, 121, 122) | 55 ft | 12 ft | 15 ft | **82 ft** |
| 1st floor, east/south wing (123–133, 110) | 95 ft | 12 ft | 15 ft | **122 ft** |
| 2nd floor (201–216) — **via a Room 209 satellite** | 60 ft | 26 ft | 15 ft | **101 ft** |
| Pool house (115–119) — **via a P-STO 118 satellite** | 175 ft | 8 ft | 15 ft | **198 ft** |
| Exterior/site (cameras, landscape, gate) | 110 ft | 8 ft | 15 ft | **133 ft** |

Because 1st-floor ceilings are **11′-0″–12′-0″** and the plenum above the T&G rooms is shallow, I have added a flat **10% routing inefficiency** on top of every figure — cable does not go diagonally through beams.

### Cat6 (Wirepath / equivalent, 1,000 ft boxes)

| Destination group | Drops | Avg run | Subtotal |
|---|---:|---:|---:|
| 1st fl west | 14 | 82 ft | 1,148 ft |
| 1st fl east/south | 20 | 122 ft | 2,440 ft |
| 2nd floor | 16 | 101 ft | 1,616 ft |
| Pool house | 6 | 198 ft | 1,188 ft |
| Exterior / site | 6 | 133 ft | 798 ft |
| **Subtotal** | **62** | | **7,190 ft** |
| **+10% routing inefficiency** | | | **719 ft** |
| **+ inter-switch trunks** (103→209, 103→118, redundant pair each) | 4 | ~180 ft | **720 ft** |
| **TOTAL Cat6** | | | **≈ 8,629 ft** |
| **BOXES (1,000 ft)** | | | **9 boxes** |

### Speaker wire (16/2 and 14/4)

| Zone group | Zones | Spk pairs | Avg run | Subtotal |
|---|---:|---:|---:|---:|
| 1st fl interior (Z1–Z8, Z10) | 9 | 11 | 105 ft | 1,155 ft |
| 2nd fl interior (Z11–Z15) | 5 | 5 | 101 ft | 505 ft |
| Jr Suite (Z9) | 1 | 1 | 122 ft | 122 ft |
| Exterior — porch/terrace (Z16, Z20) | 2 | 3 | 133 ft | 399 ft |
| **Exterior — pool deck / cabana / summer kitchen (Z17, Z18, Z19)** — **direct-burial, in conduit** | 3 | 5 | 198 ft | 990 ft |
| **Subtotal** | **20** | **25** | | **3,171 ft** |
| **+10%** | | | | **317 ft** |
| **TOTAL speaker wire** | | | | **≈ 3,488 ft** |
| **BOXES** — 3 × 500 ft 16/2 interior, 2 × 500 ft **direct-burial** for Coastal Source, 2 × 500 ft 14/4 | | | | **7 boxes** |

**`‹CHECK›`** Coastal Source uses a proprietary connectorised burial cable system. If we hold to the CES standard stack, **substitute Coastal Source cable and connectors for the generic direct-burial figure above** — it is not the same buy and it is not the same labor.

### Cresnet (4-conductor control bus)

| Item | Qty | Avg run | Subtotal |
|---|---:|---:|---:|
| **Keypads (17, traced)** | 17 | 95 ft | 1,615 ft |
| Touchscreens | 2 | 95 ft | 190 ft |
| Thermostats (if Cresnet rather than IP) `‹CHECK›` | 7 | 100 ft | 700 ft |
| Shade motors — **count unknown, see below** | ? | ? | **cannot estimate** |
| **Subtotal (excl. shades)** | | | **2,505 ft** |
| **+10%** | | | **251 ft** |
| **TOTAL Cresnet (excl. shades)** | | | **≈ 2,756 ft** |
| **BOXES (1,000 ft)** | | | **3 boxes** |

### 🔴 Shades — I cannot give you a quantity, and here is exactly why

The electrical engineer **has** anticipated motorized shades. Panel B carries two dedicated breakers, traced off E1.0:

| Circuit | Description | Breaker | Conductor |
|---|---|---|---|
| Panel B ckt 3 | **"2ND FL MOT. SHADES"** | 20/1 | #12 |
| Panel B (right side) | **"1ST FL. M. SHADES"** | 15/1 | #14 |

Plus a separate **"OUTDOOR SCREEN"** 20A circuit feeding **2 motorized screen outlets on Covered Porch 110** (E2.0, ckt B-28) — the Fenetex bug/hurricane screen system called out on A2.1B.

**But:** no shade appears on any plan; no window-treatment schedule exists in the architectural set, the ID set, or the Builder Book; and the A2.1B **window schedule lists 26 types with sizes but no quantities**, while the opening tags on the plans are vectorised graphics that cannot be machine-counted.

**Therefore the shade count for this house is genuinely unknown, and I will not invent it.** What I can tell you about the *character* of the shade scope, from the schedules that do exist:

| Opening type | Size | Where it matters |
|---|---|---|
| Door type 6 | **20′-0″ × 11′-0″, 4-track sliding/pocket** | Living 121 — a single 20 ft shade, or coupled motors |
| Door type 5 | **18′-8″ × 11′-0″, 4-track sliding/pocket** | Living/Keeping |
| Door type 11 | 16′-10″ × 9′-6″, 2-track | M. BR 107 |
| Door type 9 | 13′-6″ × 11′-0″, 3-track | |
| Window type J | 4′-0″ × **11′-0″ H** | Stair — 11 ft drop |
| Window type W | 2′-6″ × **11′-0″ H** | Stair |
| Window type L | 2′-6″ × **10′-0″ H** | |
| Windows A, B, C, V | **9′-0″–9′-3″ H** | Throughout |

**Two 11-ft-tall, 18-to-20-ft-wide shades are not standard product.** They are coupled-motor or oversize-tube assemblies with a real lead time and a real price. **A one-line shade allowance on this job will be wrong by a large multiple in either direction.** The only defensible path is: **your team spends an hour counting tagged openings on A2.0/A2.0A/A2.0B/A2.1A/A2.1B, we issue that count to the client, and we price from the count.** I have flagged this as the #1 dollars-at-risk assumption in Step 5.

---

# STEP 4 — LABOR & SERVICE

**Rates:** CES Plus labor rates and burden are not in my hands. Every rate below is `‹PRICE NEEDED›`. **What I have given you instead is the crew-day count and the basis, so the number can be argued and defended rather than accepted.**

**Because there is one house, "per house" collapses to one column.** Where a line would have been split across two houses, I have said so.

| Line | Basis | Quantity | Rate | Extended |
|---|---|---:|---|---|
| **Shop Drawings** | Fixed engineering deliverable: rack elevation, single-line, **17-keypad engraving schedule**, **channel-by-channel LCA/LCB/LCC load map**, low-voltage plan overlay (**which does not exist and we are effectively authoring**), conduit & back-box request to the EE | **6 engineer-days** | `‹PRICE NEEDED›` | |
| **Permits** | See analysis below | **1 low-voltage permit** | `‹PRICE NEEDED›` | |
| **Pre-Wiring** | 62 data drops + 25 speaker pairs + 17 keypads + 2 touchscreens + 11 cameras + shades (TBD) ≈ **~120 terminations**, at 11′-0″–12′-0″ ceilings requiring lift/scaffold, across 2 floors + a detached structure | **2 techs × 12 days = 24 tech-days** | `‹PRICE NEEDED›` | |
| **Technician Installation (trim & final)** | Device trim, rack build, speaker install (**+2 days contingency for the T&G wood-ceiling rooms**), display mounting incl. 2 recessed 85″, camera aiming, outdoor equipment | **2 techs × 10 days = 20 tech-days** | `‹PRICE NEEDED›` | |
| **Programming** | **77 lighting channels** + 17 keypads + 20 audio zones + 10 video endpoints + 11 cameras + 7 thermostats + access + shades. Lighting alone is ~3 days at this channel count | **8 programmer-days** | `‹PRICE NEEDED›` | |
| **Accessories & Parts** | Back boxes, mud rings, plates, connectors, blocking hardware, conduit fittings, terminations, labels | **8% of equipment** `‹ASSUMPTION›` | `‹PRICE NEEDED›` | |
| **Shipping** | Freight + inside delivery. Coastal Source and Crestron ship separately; Coastal Source burial hardware is heavy | **3% of equipment** `‹ASSUMPTION›` | `‹PRICE NEEDED›` | |
| **Mobilizations** | Rough-in (1) + pre-trim/verification (1) + trim (1) + commissioning/client walk (1) | **4 mobilizations** | `‹PRICE NEEDED›` | |
| **Travel / per diem** | **Palm Beach Gardens, not Miami.** From a Miami-based crew that is ~70 miles / 1.5 hr each way — either per diem and lodging, or ~3 hrs/day of paid windshield time across ~44 crew-days | **`‹CHECK›` — depends on crew origin** | `‹PRICE NEEDED›` | |

**Total field labor: ~44 tech-days + 8 programmer-days + 6 engineer-days = 58 labor days.**

## 4.1 "Two houses under one GC contract — one permit line or two?"

**On the evidence: one permit, one mobilization, because there is one house.**

But the question deserves a real answer for the general case, because it is the right question and it will come up again with Jason:

| Question | Answer for THIS job | The general rule |
|---|---|---|
| **Permit — one or two?** | **One.** One address (10952 Monte Rosa Dr), one legal description (POD 14, Lot 37), one folio, one permit set. The pool house is on the same permit as the main house | Permits are issued **per address/folio, not per contract.** Two houses on two lots = **two permits, two applications, two fees, two inspection cycles**, even under one GC contract and one client. Never quote one permit line for two addresses |
| **Mobilization — can they share?** | Yes — the main house and pool house share every mobilization. **The pool house adds no mobilization; it adds ~2 days inside the existing ones** | Two houses **on the same street** can share a mobilization if and only if their rough-in windows overlap. If House B is 6–10 weeks behind House A, they **cannot** share — you get two full mobilization cycles, and that is typically 20–30% more field labor than a naive "two houses, so double it" estimate would suggest |
| **Inspections** | One low-voltage rough inspection + one final | Two addresses = two of each, and they will not be on the same day |

**The commercial point for Jason:** on a *real* two-house job, the savings are in **procurement (one PO, one freight event), programming (one system authored, cloned and re-tuned), and shop drawings (one drawing set, revised)** — **not** in permits, and only conditionally in mobilization. Anyone who tells you two houses cost 1.6× one house is assuming a schedule overlap nobody has committed to. Quantified in Step 7.

---

# STEP 5 — ASSUMPTIONS, FLAGS AND RISK

## 5.1 Consolidated assumption table — ranked by dollars at risk

| Rank | Assumption | If it is wrong | Dollars at risk |
|---:|---|---|---|
| **1** | **`‹ASSUMPTION›` Lighting-control platform is Crestron** | A2.3, ID-1E and ID-2E all specify **"WALL SWITCH ON CONTROL 4 LIGHTING SYSTEM."** If the client or ID has already committed to Control4, the **entire Crestron lighting, keypad and processor package is out** — 9 dimming modules, 3 fan modules, 4 enclosures, 17 keypads, the CP4-R, and the programming that goes with it | **★★★★★ — the largest single number in this estimate** |
| **2** | **`‹ASSUMPTION›` We build to the 77 ACTIVE channels on E4.0, not the 141 panel positions drawn** | 64 reserved/blank positions. If the client expects the panels populated as drawn, **dimming hardware roughly doubles** (9 → 18 × CLX-2DIMU8) | **★★★★★** |
| **3** | **`‹ASSUMPTION›` Shade count — I have NOT assumed one, because I refuse to invent it** | Two 11′-tall × 18′-8″/20′-0″ openings plus ~26 window types. A generic allowance will be wrong by a large multiple. Oversize/coupled-motor assemblies carry both price and lead-time exposure | **★★★★★ — unbounded until counted** |
| **4** | **`‹ASSUMPTION›` LED drivers are phase-dimmable (CLX-2DIMU8)** | If the cove/strip loads are **0-10V**, up to 5 modules become **CLX-2DIMFLV8** *and* the electrician must pull a control conductor he has not been told to pull. Late discovery = re-pull in a finished ceiling | **★★★★** |
| **5** | **`‹ASSUMPTION›` Conduit and back boxes are the electrician's scope** | Nothing in the E-set assigns low-voltage pathways to anyone. If they land on us, that is conduit, sleeves, back boxes and core drilling for ~120 device locations, in CMU | **★★★★** |
| **6** | **`‹ASSUMPTION›` TVs are supplied by the client, not CES Plus** | 10 displays including **two 85″** and **two outdoor-rated**. If supply flips to us, equipment cost jumps materially and we take the warranty and the damage risk | **★★★★** |
| **7** | **`‹ASSUMPTION›` In-ceiling speakers may be cut into the T&G stained wood ceilings** in Living 121, Keeping 123, Dining 122, M.BR 107 and the covered porches | If the ID or millworker refuses, those 5 zones need a redesign — in-wall, invisible/plaster-in, cove-mounted linear, or soffit. **That is the 5 highest-value audio rooms in the house** | **★★★★** |
| **8** | **`‹ASSUMPTION›` Camera count = 11** | No camera is drawn anywhere. Easiest line for a client to halve or double | **★★★** |
| **9** | **`‹ASSUMPTION›` Satellite enclosures are available in Room 209 and P-STO 118** | If refused, single-core topology adds **~2,400 ft of Cat6** plus the labor to pull it | **★★★** |
| **10** | **`‹ASSUMPTION›` Data drops = 2 per TV** | Only the TV-companion triangle is traced. 1 vs 2 per TV = ±10 drops ≈ ±1,000 ft cable + terminations | **★★** |
| **11** | **`‹ASSUMPTION›` Thermostats supplied by the mechanical contractor; we integrate only** | 7 systems. If supply flips to us, add 7 thermostats + a humidistat + BACnet gateway | **★★** |
| **12** | **`‹ASSUMPTION›` Ceiling heights 11′-0″–12′-0″ (1st) / 9′-6″ (2nd)** — derived from A4.0 datums, not annotated on any RCP | Affects lift/scaffold days across ~44 crew-days | **★★** |
| **13** | **`‹ASSUMPTION›` Room 103 is large enough for the rack PLUS LCA/LCB/LCC** | Its dimensions were not legible at review resolution. Three lighting enclosures plus a full AV rack plus service clearance is a lot for a small closet | **★★** |
| **14** | **`‹ASSUMPTION›` Crew travels from Miami** — brief says Miami, drawings say Palm Beach Gardens | ~70 mi each way × ~44 crew-days = lodging/per diem or ~130 hrs of paid travel | **★★** |
| **15** | **`‹ASSUMPTION›` Landscape lighting is NOT CES Plus scope** | 3 dimming channels already feed X20/X21/X22. No landscape lighting plan exists. If it drifts to us we inherit an undesigned system already wired to our panel | **★★** |

## 5.2 Risk register

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| **R-01** | **Platform conflict: drawings specify Control4; CES standard is Crestron** | Total re-scope of lighting, keypads, processor and programming. Also a relationship risk — the ID has already drawn a competitor's product into a sealed permit set | **Resolve in writing before any pricing is issued.** Put it to the client and the ID as GC Question 1 / Client Question 1. If Crestron wins, issue a written notice that A2.3 / ID-1E / ID-2E legends must be revised — do not let a Control4 legend survive into the as-builts |
| **R-02** | **Conduit and back-box scope gap with the electrical vendor** | ~120 low-voltage device locations, 17 keypad boxes, 3 lighting enclosures, exterior burial runs to the pool house, and CMU walls that need sleeves. **No sheet assigns any of it.** Discovered late = core-drilling finished CMU and chasing finished drywall | Issue a **written LV pathway request to the EE and to Jason before the electrician's rough-in**, listing every back box by room number, size and height. Get it back marked up and signed. **On a first job with a new GC this is the single most likely place to lose money, because there is no relationship precedent for who eats it** |
| **R-03** | **TV supply responsibility undefined** | 10 displays, 2 of them 85″, 2 of them outdoor-rated. ID-5 draws the recess; nobody is named as supplier | Settle in the contract, not in a meeting. If client-supplied: get make/model **before** we buy the 2 recessed mounts, since the 5″ recess makes the mount panel-specific |
| **R-04** | **Ceiling access vs speaker placement — T&G wood ceilings in the five best audio rooms** | Living 121, Keeping 123, Dining 122, M.BR 107 and the covered porches are all stain-grade T&G. Cutting them is irreversible and the millworker will refuse to warranty the result. Refusal after rough-in = 5 zones redesigned with the wire already in the wrong place | **Get the speaker cut-out locations approved by the ID and the millworker in writing at shop-drawing stage**, before the T&G goes up. Offer three fallbacks now: (a) cut-in with millworker-supplied matching trim rings, (b) in-wall at the perimeter, (c) linear drivers concealed in the 4″-minimum LED coves that ID-1R already specifies. **Price fallback (a) as base and hold (b)/(c) ready** |
| **R-05** | **Rough-in window vs GC schedule** | Our pre-wire must land after framing/CMU and before drywall and before the T&G ceiling. Permit set issued **8/26/2026**; construction start not stated anywhere. Two of our rough-in surfaces (T&G ceiling and the fireplace TV wall) close **earlier** than normal drywall | Get Jason's CPM schedule with **the T&G ceiling install date and the fireplace-wall close-in date called out separately** from generic drywall. Those are two hard dates that will not appear on a normal schedule and will be missed if we do not ask |
| **R-06** | **The two-sided 85″ fireplace wall** | 5″ recess, two 85″ panels back to back, a 98″ water-vapor fireplace between them, on one partition. Mount selection, structural backing, heat and moisture all interact. Fully coordinated by nobody today | Convene a **single coordination meeting** with GC, millworker, fireplace vendor and structural before the wall is framed. Deliver our mount cut sheet and required blocking at that meeting. **Do not let this be resolved by email** |
| **R-07** | **Outdoor equipment environmental rating** | 2 exterior TVs, 4+ outdoor speaker positions, in-ground subwoofer, 8 exterior cameras, 1 outdoor WAP, exterior keypad at Covered Porch 110 — all in a **coastal South Florida** environment with a lake at the rear and a pool immediately adjacent. Salt, humidity and UV kill non-rated gear inside two seasons | Specify outdoor-rated at every exterior position with no exceptions (Coastal Source is already the standard for exactly this reason). **Confirm the exterior keypad on Covered Porch 110 is a weather-rated variant — HZ2-KPCN is an interior part.** Add a written exclusion for corrosion on any client-supplied outdoor display |
| **R-08** | **★ First job with this GC — undefined demarcation on pathways and blocking** | Everything above compounds because there is no precedent for how Jason splits scope. Blocking for 10 TVs (two of them 85″), 25 speaker pairs in a wood ceiling, 11 cameras and 17 keypads is either his carpenter's or ours, and nobody has said which | **Get a written demarcation matrix signed before mobilization.** One page, three columns — CES supplies / GC supplies / GC installs — covering: conduit, sleeves, back boxes, blocking, coring, patching, painting after our trim, lift and scaffold supply, site power, secure storage, and who pays for damage to our gear before final. **This is the cheapest risk to close and the most expensive to leave open** |
| **R-09** | **Landscape lighting is designed by nobody but already wired to our panel** | LCC ckts 331/332/333 feed transformers X20/X21/X22. The transformer schedule is **blank in every column**. The landscape set has no lighting plan. 9 uplights on E3.0 is not a design | Write the exclusion now, in the proposal: *"Landscape lighting fixtures, transformers, and low-voltage landscape wiring are excluded. CES Plus provides three dimmed control channels at LCC 331–333 only."* Then offer the design as a paid upgrade |
| **R-10** | **Room 103 thermal load — the mechanical engineer is waiting on us** | M2.0 keynote 7: *"AHU-4 cooling capacity shall be verified once LV/AV/lighting control equipment in the room is selected."* If we do not issue a heat load, AHU-4 gets sized on a guess and the rack room overheats. **This is a dated obligation already recorded on a sealed sheet** | **Issue a BTU/hr heat-load letter for Room 103 to UCE Design within 2 weeks of award.** Include rack, 3 lighting enclosures, network switch and amplifiers at worst case. This is a small task that protects us completely — and if we skip it and the room runs hot, the keynote makes it our fault |
| **R-11** | **Documentation errors suggest the set has not been proofread** | Wrong plan titles on 4 electrical sheets ("WATER PLAN" on lighting plans; "POWER PLAN SECOND FLOOR" on a first-floor plan); "SECOND FLOOR" on the first-floor ID RCP; duplicate room number 122; area-table arithmetic error; 903 sf conditioned-area disagreement; #6 vs #8 feeder conflict; ID set rev-dated 07/22/**2025** | Treat every sheet as needing verification. **Do not build a fixed-price BOM off this set without an RFI round.** Log all of the above as a single consolidated RFI — one document, numbered, so the answers come back as a record |

---

# STEP 6 — WHAT YOU MUST ASK

## 6.1 Questions for JASON (the GC) — ordered by dollars

| # | Question | Dollar consequence |
|---:|---|---|
| **1** | **Has the lighting-control platform been committed?** A2.3, ID-1E and ID-2E all say *"wall switch on Control 4 lighting system."* Is that a live decision or legacy legend text? | **Determines whether the entire Crestron lighting package (9 dimming modules, 3 fan modules, 4 enclosures, 17 keypads, CP4-R, and ~3 days of lighting programming) is in or out.** Largest single number in the estimate |
| **2** | **Who supplies the ten televisions?** Including the two 85″ recessed and the two outdoor-rated | Full display package in or out of our equipment number, plus warranty and breakage exposure. Also gates our mount selection — the 5″ recess on ID-5 makes the mount panel-specific |
| **3** | **Who provides low-voltage conduit, sleeves and back boxes — and will you sign a demarcation matrix before mobilization?** No sheet assigns any of it | ~120 device locations, 17 keypad boxes, 3 enclosures and exterior burial to the pool house. **Also carries the Room 103 heat-load letter** the mechanical engineer is waiting on (M2.0 keynote 7) — we owe you that within 2 weeks of award |
| **4** | **Give me the T&G ceiling install date and the fireplace-wall close-in date as separate line items on the CPM.** Not "drywall" | Missing either date turns pre-wire into demolition. These two surfaces close earlier than normal drywall and will not appear on a standard schedule |
| **5** | **Do we get lockable satellite closets in Room 209 (2nd fl A/C) and P-STO 118 (pool house)?** | Yes: 3-switch topology as estimated. No: single-core topology, **+~2,400 ft Cat6** plus the labor to pull it |
| **6** | **Confirm who supplies the seven thermostats, the DH-1 humidistat and the MAU BACnet controller.** M1.0 requires 7-day programmable at 48″ AFF for all AC systems | 7 thermostats + humidistat + gateway in or out of our BOM; also determines Cresnet vs IP, which changes the drop count by 7 |
| **7** | **What is the motorized-shade scope, and who is counting the openings?** Your electrician already has two dedicated shade breakers and an outdoor-screen circuit — so someone has assumed shades. There is no shade schedule anywhere | **Unbounded.** Two openings are 11′-0″ tall × 18′-8″/20′-0″ wide — oversize/coupled-motor assemblies with long lead times. A generic allowance will be wrong by a large multiple |
| **8** | **Is there a second residence?** The brief says two houses; every sheet says one. If yes, send the set | Doubles the job, or does not. Also determines permits (**two addresses = two permits, always**) and whether mobilizations can be shared — see Step 7 |
| **9** | **Is the project in Palm Beach Gardens or Miami?** Brief says Miami; every sheet says Palm Beach Gardens 33412 | Permitting jurisdiction, licensing, and ~70 miles each way of travel/per diem across ~44 crew-days |

## 6.2 Questions for the CLIENT (Greg & Jaime Buonocore) — ordered by dollars

| # | Question | Dollar consequence |
|---:|---|---|
| **1** | **Crestron or Control4?** Your interior designer's drawings currently specify Control4 keypads. CES Plus builds on Crestron. This needs one decision from you | Determines the entire lighting-control and keypad package and the platform every other system integrates with for the life of the house |
| **2** | **Do you want your lighting panels built out to full drawn capacity, or only the 77 circuits currently designed?** Your engineer drew 141 panel positions and used 77 | **Roughly doubles or halves the dimming hardware.** Building the spare capacity now is far cheaper than adding a module to a live panel in year three |
| **3** | **Windows: motorized shades, and where?** Two of your openings are 20 ft and 18 ft 8 in wide by 11 ft tall — those are custom assemblies with long lead times, and they need a decision early, not late | Largest unquantified line in the estimate. Also has the longest lead time of anything on the job — a late yes can hold up your certificate of occupancy |
| **4** | **Your Living and Keeping rooms, Dining room, Primary bedroom and covered porches all have stained tongue-and-groove wood ceilings. In-ceiling speakers mean cutting into that finished wood. Are you comfortable with that, or would you rather we use in-wall, invisible plaster-in, or speakers concealed in the LED coves?** | Affects the five best audio rooms in the house. Invisible/plaster-in is a premium product; cove-concealed changes the wiring path entirely. **This decision must be made before the ceiling goes up, not after** |
| **5** | **Do you want surround sound anywhere?** There is no dedicated media room in the plan. The natural candidates are the Living room, the Keeping room (each with an 85″ display), and the upstairs Lounge | Anthem processor + in-ceiling height/surround channels + additional programming, per room |
| **6** | **How many security cameras, and what do you want to see?** No cameras are on the drawings. My proposal is 11, covering both driveway approaches, all four sides, the pool deck from two angles, and the lake frontage | Direct linear cost per camera plus PoE ports and cable. **The pool-deck and lake-side cameras cover sightlines the house itself cannot see** — worth keeping even if the count comes down |
| **7** | **Music outside — how far into the garden do you want it to reach?** Base scope covers the covered porch, pool deck, cabana, summer kitchen and upper terrace. Front entry, motor court and garden are extra | Each additional exterior zone needs an amplifier channel. **See #8 — buy the headroom once and this becomes speakers-and-wire later instead of a rack rebuild** |
| **8** | **Would you like four spare amplified audio zones pre-paid now?** At base scope the system is exactly full — 20 zones purchased, 20 in use, zero spare. One additional 8-zone amplifier buys four spare zones for a fraction of what adding them later costs | **Pre-paid upgrade.** Later additions without it mean a new amplifier, a rack rework, a return visit and a second programming session — several times the cost of buying the headroom at bid |
| **9** | **Do you want a wine-room climate and cellar-monitoring tie-in?** Your wine room (currently sharing room number 122 with the dining room on the drawings) has cabinet and recessed lighting on the control system but no environmental monitoring | Small line; high perceived value; easy add while the walls are open and effectively impossible afterwards |

---

# STEP 7 — MAIN RESIDENCE vs POOL HOUSE / CABANA

**This is not the comparison the brief asked for.** The brief asked for House A vs House B. **There is no House B.** What follows is the only two-structure comparison these drawings support: the **Main Residence** against the **detached Pool House / Cabana**, both on Lot 37, both on the same permit.

## 7.1 Side by side

| Metric | Main Residence | Pool House / Cabana | Source |
|---|---:|---:|---|
| **Area under air** | **6,938 sf** (4,727 + 2,211) | **208 sf** | A1.0, traced |
| Covered exterior | 1,818 sf (entry 256 + terrace 528 + deck 1,034) | 316 sf | A1.0 |
| Garage / storage | 1,523 sf | 52 sf | A1.0 |
| **Room count (occupiable)** | **40** (26 first + 14 second) | **4** (116, 117, 118, 119) | A2.0A/B, A2.1A |
| **Dimming channels** | **74** of 77 | **3** `‹ASSUMPTION›` — cabana lighting is inside LCB 209/210 and is not separated on E4.0 | E4.0, traced |
| **Keypads** | **16** | **1** | ID-1E/2E, traced |
| **Audio zones** | 17 (Z1–Z16, Z19, Z20) | 1 (Z18) + shares Z17 pool deck | CES proposal |
| **Amplified zones in use** | 18 | 2 | CES proposal |
| **Data drops** | ~56 | ~6 | CES proposal |
| **TV locations** | **9** | **1** (TV-6, Covered Porch 115) | E2.0/E2.1, traced |
| **Cameras** | 9 | 2 | CES proposal |
| **WAPs** | 6 | 1 (OPT) | CES proposal |
| **Switches** | 2 (Rm 103 core, Rm 209 satellite) | 1 (P-STO 118) | CES proposal |
| **Equipment subtotal** | `‹PRICE NEEDED›` | `‹PRICE NEEDED›` | |
| **Labor subtotal** | ~42 tech-days | ~2 tech-days | Step 4 |

**Read the ratio, not the sizes.** The pool house is **3% of the conditioned area** but carries **10% of the TV locations, 6% of the keypads and 18% of the cameras** — because it is a *destination*, not a back-of-house. It also carries the **longest cable runs in the job (~198 ft average)** and the only underground work. **It is disproportionately expensive per square foot and should be shown to the client as its own line, not buried in a whole-house number.**

## 7.2 Where procurement, programming and mobilization actually share — and what that is worth

| Shared item | How it shares | Worth |
|---|---|---|
| **Procurement** | One PO, one freight event, one receiving. Coastal Source and Crestron both ship once | Avoided second freight and second receiving cycle. **Real but modest** |
| **Programming** | One Crestron program covers both structures — one processor, one project file, one commissioning session. **The pool house adds ~0.5 programmer-days, not 8** | ~7.5 programmer-days avoided vs. programming a genuinely separate system |
| **Mobilization** | **Fully shared.** Same site, same access, same schedule. The pool house adds ~2 tech-days *inside* the existing 4 mobilizations | **~1 full mobilization avoided** |
| **Shop drawings** | One set covers both | ~2 engineer-days avoided |
| **Permit** | **One permit — one address, one folio.** The pool house is on the main permit | One permit fee and one inspection cycle avoided |
| **Head-end** | Room 103 serves both. The pool house takes a switch and speaker/video endpoints, no second processor, no second audio matrix | A second processor, matrix and rack avoided |

**Quantify it as ~1 mobilization + ~7.5 programmer-days + ~2 engineer-days + 1 permit cycle + one head-end.** `‹PRICE NEEDED›` — apply your rates.

## 7.3 Where the pool house *destroys* labor repetition

Be honest with yourself about this before you price it as "just a small building":

1. **It is detached, across a pool deck.** Every cable is an **underground burial run, in conduit, coordinated with the civil and hardscape trades**, on a completely different schedule from the interior rough-in. **That is a separate mobilization risk even though the mobilization is nominally shared** — if the pool deck is poured before our conduit is in, we are done.
2. **Average run ~198 ft vs ~101 ft** for the main house. Nearly **double the cable per drop** and no repetition benefit at all.
3. **The pool-deck audio zone (Z17) is entirely exterior, in-ground.** Coastal Source burial hardware, direct-burial connectorised cable, trenching coordination. **Nothing about it repeats anything done inside the house.**
4. **It needs its own switch and its own small enclosure** in P-STO 118. That is a second rack build, a second termination session and a second commissioning point — for four rooms.
5. **Sauna 119 is a genuinely hostile environment** for any electronics. If the client wants audio in there it is a specialty product, not a repeat of anything else on the job.

## 7.4 If a second residence does exist

Then this entire document is **one half of the deliverable**, and:

- **Two permits, always.** Two addresses, two folios, two applications, two fee schedules, two inspection cycles. Never quote one.
- **Mobilization sharing is conditional on schedule overlap.** If House B's rough-in is more than ~3 weeks behind House A's, they cannot share, and you get two full 4-mobilization cycles.
- **Programming is where the real saving is.** One program authored and cloned is roughly **1.3×**, not 2×.
- **Procurement is the second saving:** one PO, volume break, one freight event.
- **A realistic two-house multiplier is ~1.7× a single house**, not 2× — *provided the schedules overlap.* If they do not, it is closer to **1.9×**.
- **Send me the drawings and I will do the same analysis. I will not estimate a house I have not seen.**

---

# EXECUTIVE SUMMARY — ONE PAGE

## What was reviewed
Nine PDF sets (149 sheets) covering architecture, structure, civil, electrical, mechanical, plumbing, landscape and survey for **10952 Monte Rosa Drive, Palm Beach Gardens FL 33412** — the Buonocore Residence at Panther National — plus a **29-sheet Alacasa interior-design set and 40-page Builder Book** supplied mid-review from the connected project folder.

## Three things that change the shape of this bid

1. **There is one house, not two.** Every sheet in every discipline carries the same address, the same lot, the same client. The only second structure is a 208 sf pool house on the same permit. No second residence was drawn and I have not invented one.
2. **There is no AV or low-voltage design.** No speakers, no WAPs, no cameras, no data drops, no shade locations, no rack layout — anywhere in 149 sheets. What *does* exist and is genuinely excellent is the engineer's **lighting-control load schedule (E4.0)**, plus **17 keypad locations** and **10 TV outlets** that I traced device by device. Everything else in the BOM is a CES Plus proposal and is tagged as one.
3. **The drawings specify a competitor.** Three sheets — A2.3, ID-1E, ID-2E — carry the legend *"wall switch on Control 4 lighting system."* Until that is resolved, the largest package in the estimate is not ours.

## Numbers

| | |
|---|---|
| **Total equipment** | `‹PRICE NEEDED›` — 43 BOM lines, quantities firm except shades |
| **Total labor** | **58 labor days** — 44 tech-days + 8 programmer-days + 6 engineer-days, across **4 mobilizations**. Rates `‹PRICE NEEDED›` |
| **Per structure** | Main residence ~42 tech-days · Pool house ~2 tech-days |
| **Combined** | One permit · one head-end (Room 103) · one program · one mobilization cycle |

**Traced quantities you can rely on:** 77 active lighting-control channels · 141 total panel positions drawn · 17 keypads · 10 TV locations (2 of them 85″ in a 5″ recess, 2 of them exterior) · 7 HVAC systems · 3 lighting-control enclosures in Room 103 · 9 landscape uplights · 3 landscape transformers · 2 motorized-shade circuits · 2 outdoor screen outlets · 1 security-system circuit.

**Proposed quantities (no drawing basis):** 20 audio zones · 62 data drops · 88 switch ports · 7 WAPs · 11 cameras · ~8,629 ft Cat6 · ~3,488 ft speaker wire · ~2,756 ft Cresnet.

## The three numbers most likely to change

1. **The dimming-module count — 9 modules or 18.** The engineer drew **141 panel positions** and energised **77**. Building to the active count needs 9 × CLX-2DIMU8 + 3 fan modules; building to the drawn capacity needs 18. **Separately, 8 of those channels are fan-speed, not dimming** — a phase dimmer will not drive them, and any estimate that divided 77 by 8 has already got this wrong. **Single largest swing in the estimate.**
2. **The motorized-shade package — currently zero, and I will not guess.** Two dedicated shade breakers exist on Panel B, so shades are anticipated by someone. No schedule, no locations, no count exists anywhere. Two openings are **11′-0″ tall × 18′-8″ and 20′-0″ wide** — coupled-motor assemblies with long lead times. **A one-line allowance will be wrong by a large multiple.** Count the tagged openings before quoting.
3. **The lighting-control platform itself.** If Control4 is a live client commitment rather than legacy legend text, the Crestron dimming, keypad, processor and programming package leaves the bid entirely. **This is a yes/no question with the largest dollar consequence on the job, and it should be answered before anything is priced.**

## What I need before this becomes a quote

Buy prices for every `‹PRICE NEEDED›` line · the platform decision (Crestron or Control4) · a counted shade schedule · the demarcation matrix signed by Jason · and confirmation of whether a second house exists.

**And one thing we owe out, regardless:** the mechanical engineer has recorded a note on sealed sheet M2.0 — *"AHU-4 cooling capacity shall be verified once LV/AV/lighting control equipment in the room is selected."* **He is waiting on a heat-load number from us for Room 103.** It costs an hour to produce and it protects us completely. Issue it within two weeks of award.

---

*Prepared as a redline draft for CES Plus technical review. Nothing in this document has been carried over from any other CES Plus project. Every quantity is either traced to a named sheet or tagged as a CES Plus assumption. No pricing has been invented.*
