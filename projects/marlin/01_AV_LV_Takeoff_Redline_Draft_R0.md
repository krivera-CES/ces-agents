# 965 MARLIN DRIVE — AV / LOW-VOLTAGE TAKEOFF
## Redline Draft R0 — for CES Plus technical team review

| | |
|---|---|
| **Project** | 2-Story Custom Home — single residence, no detached structures |
| **Address** | 965 Marlin Drive, Jupiter, FL 33458 (Loxahatchee riverfront) |
| **Legal** | Portion of Sec. 36, Twp 40 S, Rge 42 E, Palm Beach County · N.W. corner of Lot 12, Plat of Marlin Ridge · Parcel 30-42-40-36-00-007-0080 · 17,611 sf / 0.4043 ac |
| **Client / Owner** | **Donald R. Perry, III** ("DON PERRY" on the arch. title block) / **Jacob Companies**, West Palm Beach |
| **GC** | Jason — same new partnership as Buonocore. **Second job together; demarcation matrix still unsigned.** |
| **Architect** | Borrero Architecture — Alejandro Borrero, AIA AR95217 (AA26002653) · Project No. **25048** |
| **MEP Engineer** | UCE Design — **Gilbert J. Navas Pineda, PE, FL Lic. 104282** · Project No. **24005** |
| **Structural** | Project Classic Structural Engineering, CA#29407 — Farid Abugattas, PE #72471 · Project No. **15852** |
| **Civil** | Florida Consulting Engineers — Zuhair M. Jalloul, PE #35416 · Project No. 052826 |
| **Landscape / Irrigation** | cala design studio — Christopher Cabezas, RLA 6667347 — **UNSEALED** |
| **Geotech** | Nutting Engineers of Florida — Christopher Gworek, PE #69947, 31 Mar 2026 |
| **Survey** | Landtec Surveying — Pablo Alvarez, PSM LS7274 (LB 8507) |
| **Prepared by** | CES Plus — senior AV/LV estimator (standing in for technical team) |
| **Date** | 28 August 2026 |
| **Status** | REDLINE DRAFT — every quantity below is either traced to a named sheet or tagged as an assumption. **Nothing has been carried over from Buonocore or any other CES Plus job.** |

### Tagging convention used throughout

| Tag | Meaning |
|---|---|
| `‹ASSUMPTION›` | Inferred by CES Plus because the drawings do not say |
| `‹CHECK›` | Something in the drawings that looks wrong, contradictory, or internally inconsistent |
| `‹PRICE NEEDED›` | Quantity is solid; CES buy price not in my hands |
| **Traced** | Counted or read directly off a named sheet |

---

# ⚠️ STOP — READ THIS BEFORE ANYTHING ELSE

## 1. Three disciplines disagree about where our head-end goes — and the architect doesn't know it exists.

This is the single most important finding on the job, and it is **worse than the Room 103 situation on Buonocore**, where at least all three consultants agreed on the room.

| Discipline | What it says | Sheet |
|---|---|---|
| **Structural** | Names a room **"AV"**, roughly **6′-10″ × 7′-4″**, sitting between MEDIA (north) and BEDROOM (south) and immediately west of a room it names **"ELEVATOR EQUIPMENT"**. The label appears on **structural sheets S1, S1.1, S2 and S2.1 — and nowhere in the 23-sheet architectural set** | **S1, S2** — traced at 400 dpi |
| **Electrical** | Shows an **"A/V EQUIPMENT"** wall niche with **two dedicated 20 A circuits, G-25 and G-27, 1.0 kVA each**, located in the **MUDROOM alcove**, immediately adjacent to **AC 110** (which contains **AHU-1 and AHU-2**) | **E1.0** — traced |
| **Electrical riser** | *"PROVIDE 1#6 AWG CU THWN IN 3/4″ PVC **TO A/V RACK GROUND BAR**"* and **(2) 1″ NMC w/ pull string** from the telecomm utility cabinet **to the A/V rack** and to the phone/CATV utility pole | **E5.0** — traced |
| **Architectural** | **Neither room exists.** The footprint the structural set labels "AV" is drawn on A2.0 as **BATHRM 106 with AC 107 immediately west** — a bathroom and a mechanical closet. There is no room named AV, no rack room, no equipment closet, and no elevator machine room anywhere in the 23-sheet architectural set. The A0.1 drawing list has no low-voltage discipline at all | **A2.0 / A2.1 / A0.1** |

**Two candidate head-end locations, ~35 ft apart, and they are not equivalent:**

- The **structural "AV" room** is roughly central, next to the stair and elevator, on the CIP first-floor deck. It is the better location by a wide margin — shorter runs to both floors, and a real room with four walls. **But the architect has drawn a bathroom and a mechanical closet there** (BATHRM 106 / AC 107, A2.0), so the structural set is almost certainly carrying a stale architectural background. `‹CHECK›`
- The **electrical "A/V EQUIPMENT" niche** is a wall recess in the mudroom, in the north-east corner, sharing a wall with **AC 110 and two air handlers**. It is off-centre, it is not a room, and it has **no dedicated cooling and no door**.

**Do not price a rack until this is resolved in writing.** The delta is roughly 1,200–1,800 ft of cable, plus the question of whether we are building a rack in a proper closet or a wall-mount enclosure in a mudroom. See GC Question 1 and Risk R-01.

## 2. The architect has formally handed our entire scope to "the owner" — in writing, twice.

Both reflected ceiling plans, **A2.5 and A2.6**, carry the identical note block:

> **COORDINATE USB OULETS [sic] WITH OWNER**
> **COORDINATE SPEAKER LOCATIONS WITH OWNER**
> **COORDINATE LOW VOLTAGE WITH OWNER**

That is the entire low-voltage design in this permit set. There is no AV sheet, no low-voltage riser, no symbol legend for speakers/cameras/data, and no AV discipline on the A0.1 drawing index. **Roughly 70 % of the BOM below is a CES Plus proposal, not a takeoff, and it is tagged as such throughout.**

Traced device counts do exist and are good — 10 TV outlets with companion data drops, 27 motorized-shade J-boxes, 5 motorized bug screens with a named manufacturer and motor, an alarm panel, a doorbell and chime, an elevator LV drop, and two dedicated A/V circuits. Everything else is ours to author.

## 3. The drawings describe a Lutron lighting-control system, then don't draw it.

**E3.0's Light Fixture Legend** carries three entries that are unmistakably Lutron:

> **"Architectural Non-Insert Wired *seeTouch* 6 Button with Raise/Lower Keypad, Low Voltage"** — *seeTouch* is a Lutron product name
> **"LIGHTING CONTROL FEED-THROUGH DIN RAIL POWER PANEL WITH 8 MODULES, W/ OPTIONAL LV COMPARTMENT, 59″ ENCLOSURE"** — this is a description of a Lutron HomeWorks QSX power panel
> **"MOTORIZED DRAPES CONTROL CABINET"**

and then qualifies all three with:

> **"LIGHTING CONTROL PANELS, DRAPES CONTROL AND KEYPADS TO BE SELECTED BY LIGHTING DESIGNER AND APPROVED BY OWNER."**

**But:** not one keypad, not one lighting-control panel and not one drapes cabinet is actually **placed** on E3.0 or E4.0. Both lighting plans are drawn with **conventional line-voltage wall switches — `$`, `$3` and `$4` throughout**. And **there is no lighting designer anywhere in the drawing list, the title blocks, or the consultant list.**

So the set describes a Lutron centralised system, attributes its selection to a consultant who does not exist on this job, and then draws a conventional switched house. This is the Marlin equivalent of Buonocore's *"wall switch on Control 4 lighting system"* conflict — with the added problem that **there is no lighting-control load schedule at all**. Buonocore's E4.0 LCA/LCB/LCC schedule was the best data in that whole set; **the equivalent sheet does not exist here.** The channel-by-channel reconciliation that anchored the Buonocore estimate cannot be performed on Marlin. See §3(c) for what I did instead.

## 4. The second-floor room numbers in the MEP set do not match the architectural set. At all.

The first floor matches perfectly (101–119). **The second floor is completely renumbered between disciplines**, and the MEP set uses numbers (220, 221) that do not exist on the architect's plan.

| Room | **Architect** (A2.2) | **MEP** (E2.0) |
|---|---:|---:|
| Master Bedroom | **216** | **214** |
| Master Bathroom | **213** | **210** |
| Hers closet | 214 | 211 |
| His closet | 215 | 212 |
| Loft | **207** | **201** |
| Gym | **208** | **204** |
| Sauna | 206 | 203 |
| Laundry | 212 | 209 |
| AC (by Sauna) | 205 | 202 |
| AC (by His) | 213 | 213 ✅ *(only match)* |
| Lin closet | 204 | 220 |
| Bedroom (S, by Gym) | 203 | 221 |
| Bedroom (NE) | 210 | 206 |
| Bedroom (SW) | 217 | 215 |
| Bathrm (E, by Gym) | 209 | 205 |
| Bathrm (by NE bedroom) | 211 | 208 |
| Bathrm (SW) | 219 | 217 |
| WIC (SW) | 218 | 216 |
| Bathrm (S mid) | 201 | 218 |
| WIC (S mid) | 202 | 219 |

**`‹CHECK›` Consequence for us:** any device schedule, keypad engraving schedule or shop drawing keyed to a second-floor room number will be wrong against one of the two sets. **This document uses the ARCHITECT's numbers throughout** and cites the MEP number in brackets where a device was traced off an electrical sheet. Raise it as an RFI and get one set corrected before shop drawings.

**On top of that there are two duplicate room numbers:**
- **109** is used twice on **A2.0** — **GARAGE 109** and **MUDROOM 109**
- **213** is used twice on **A2.2** — **MASTER BTHRM 213** and the **AC closet 213**

(A2.1 and A2.3 carry room *names* only, with no numbers, so the duplicates appear on the dimensioned sheets only. **The renumbering in the table above is on E2.0** — E4.0 labels rooms by name with no numbers at all.)

## 5. There is a Panel B on the plans and no Panel B in the set.

The plans tag circuits **B-1, B-5, B-6, B-7, B-13, B-19 and B-54** — B-6 and B-19 on **E1.0**, the rest on E3.0/E4.0 (full inventory from the text layer: B-19 ×4 and B-6 ×1 on E1.0; B-5 ×14 on E3.0; B-7 ×18, B-54 ×2, B-13 ×1, B-1 ×1 on E4.0). The E5.0 panel schedules contain only **G (200 A, 84 spaces)**, **A (400 A, 54 spaces)** and **P (125 A, 18 spaces)**, and the riser shows only those three. **`‹CHECK›` There is no Panel B schedule and no Panel B on the riser — yet "B-54" implies a panel with at least 54 spaces.**

Almost certainly the shade J-boxes tagged **B-5** and **B-7** should read **A-5** and **A-7**, because Panel A circuit 5 is *"MOTORIZED SHADES 1ST FL"* and circuit 7 is *"MOTORIZED SHADES 2ND FL"*. But **B-6, B-13, B-19 and B-54** do not map that way — Panel A ckt 6 is the elevator pit sump pump, not a mudroom ceiling receptacle; Panel A ckt 19 is a washer, not bathroom fixtures. This is the electrician's problem before it is ours — raise it in the consolidated RFI.

## 6. This is a pile-supported concrete building. If we miss the pour, we are done.

The whole first floor is a **structurally supported 7″/8″ cast-in-place concrete slab on 14″ auger-cast piles to 38–40 ft**. Exterior *and* interior walls are **grouted 8″ CMU on both floors**, with 9-gauge ladder joint reinforcement every second course and CIP concrete beams over every opening. S7 states plainly:

> **"NO PIPES OR CONDUITS ARE ALLOWED IN MASONRY CELLS CONTAINING A REINFORCING BAR."**
> **"NO STRUCTURAL MEMBER SHALL BE CUT, NOTCHED OR MODIFIED IN ANY WAY THAT COULD REDUCE ITS LOAD BEARING CAPACITY WITHOUT THE WRITTEN APPROVAL OF THIS OFFICE."**

**No slab opening, blockout, chase or low-voltage sleeve is drawn anywhere in the 15-sheet structural set.** That means our rough-in has **two distinct field visits, not one** — a **pre-pour / pre-grout sleeve-and-box visit** and a conventional rough-in. That is a real cost difference from Buonocore and it is built into §4.

Only two penetrations are pre-authorised: **8″ max OD horizontal sleeve through a grade beam** at mid-depth, middle third of span, 2′-0″ clear of any column (15/S6); and **3-7/8″ max OD vertical riser through a tie beam** with a 48″ beam jog (3/S10). Everything else is an RFI.

---

# STEP 0 — DRAWING INVENTORY

## 0.1 Files received (16 files, 138 sheets/pages)

| # | File | Discipline | Sheets | Sheet size | Issue / rev date | Sealed? |
|---|---|---|---:|---|---|---|
| 1 | 965 MARLIN — ARCHITECTURE — Permit Set 8·18·26 | Architectural | **23** | 36″×24″ | **ISSUE FOR PERMIT 08-17-26** | ✅ Borrero, digitally signed 2026.08.17 |
| 2 | 965 MARLIN — MEP — Permit Set 8·18·26 | Plumbing (P1.0–P6.0), Mechanical (M1.0–M3.0), Electrical (E1.0–E5.0) | **14** | 36″×24″ | **Permit Set 08/17/2026** (M1.0 title block dated 3/20/2026 `‹CHECK›`) | ✅ Navas Pineda PE 104282 |
| 3 | 965 MARLIN — STRUCTURE — Permit Set 8·18·26 | Structural S1–S11 | **15** | 36″×24″ | 08/11/2026 | ✅ Abugattas PE 72471, signed 2026.08.18 |
| 4 | 965 MARLIN — CIVIL Permit Set 8·18·26 | Civil C-1…C-4 | **4** | 24″×36″ | 05/28/2026, **Rev 1 8-11-26 "Site Plan Revision"** | ✅ Jalloul PE 35416 |
| 5 | Marlin — LANDSCAPE — **NOT SS** | Landscape L-1.0…L-4.0 | **4** | 24″×36″ | 06/01/2026 | ❌ **UNSEALED — empty seal circle, blank revision block** |
| 6 | 965 Marlin — Irrigation 06·01·2026 | Irrigation IR-1.0, IR-1.1 | **2** | 24″×36″ | 06/01/2026 | ❌ **UNSEALED**; sheets bound out of order |
| 7 | 26096110BLDR Elevation Certificate / Survey 07·22·26 | FEMA EC | 9 | letter | signed **11/05/2025** | ✅ Alvarez PSM LS7274 — **but for the EXISTING house** |
| 8 | GEOTECH — RES 965 MARLIN DR JUP PILES/PIERS | Geotechnical | 17 | letter | 03/31/2026 | ✅ Gworek PE 69947 |
| 9 | ENERGY CALCS | FL Form R405-2023 | 19 | letter | 08/12/2026 | EnergyGauge USA 8.0.00 |
| 10–13 | AHRI 2TON / 3TON / 4TON / MINI SPLIT | AHRI certificates | 4 | letter | — | — |
| 14–15 | FL19731_R4_II_DOC2 (**duplicate file, uploaded twice**) | FL Product Approval | 6 ea | — | — | — |
| 16 | FL19731_R4_AE_EVAL2 | FL Product Approval evaluation | 2 | letter | — | — |

**`‹CHECK›` `HVAC LOAD CALCS.pdf` was listed in the upload manifest but did not arrive on disk.** The Manual J / Manual S sizing that M1.0 and the R405 form both depend on is therefore **not in my hands.** Ask for it — it is the document that would tell us the room-by-room sensible loads, which is what a heat-load letter for the rack room has to be written against.

**`‹CHECK›` `FL19731_R4_II_DOC2.pdf` was uploaded twice, byte-identical.** No second product to review.

## 0.2 Architectural sheet index (verified against every title block)

| Sheet | Title | Relevance to us |
|---|---|---|
| A0.0 | Cover / site location | Client, address, seal |
| A0.1 | Drawing index / general notes | **Lists Structural, Civil (BY OTHERS), Landscaping (BY OTHERS), Architectural, Plumbing, Mechanical, Electrical. NO low-voltage / AV discipline.** |
| A1.0 | Site plan, project data, code & flood information | Building areas, lot coverage, FFE, flood zone |
| A2.0 / A2.1 | First floor plan — dimensioned / keynoted | Room names + numbers, Media riser, elevator |
| A2.2 / A2.3 | Second floor plan — dimensioned / keynoted | Room names + numbers |
| A2.4 | Roof plan | Pergola keynote X |
| **A2.5** | **First floor RCP** | ★ **Ceiling heights annotated. Ceiling materials A–H. 2 drapery pockets. 5 bug-screen cavities. The three "coordinate with owner" LV notes.** |
| **A2.6** | **Second floor RCP** | ★ **Ceiling heights annotated. 5 drapery pockets.** |
| A3.0 | Window schedule | 33 types, 85 units, **quantities given** |
| A3.1 | Door schedule | 11 exterior + 13 interior types, 50 leaves, **quantities given** |
| A4.0 / A4.1 | Exterior elevations | — |
| A5.0 / A5.1 | Building sections A-A…E-E | Vertical datums |
| A6.0 | Wall sections | **Bug screen keynotes 30/31/32** |
| **A7.1 / A7.2** | **Outdoor Living automatic screen detail + Phantom Screens manufacturer literature** | ★ **Basis of design: Phantom Executive motorized retractable screen, Somfy LT50 tubular motor, 5″ roller, 8¼″ min cavity** |
| A7.0, A7.3–A7.5 | Pergola details, misc. details, flashing | Two pergolas (master bedroom + courtyard), by others |

## 0.3 Electrical sheet index

| Sheet | Title | Content that matters to us |
|---|---|---|
| **E1.0** | **1st Floor Power Plan** + Power Legend, general notes, key notes 1–14 | ★ **5 TV outlets · A/V EQUIPMENT niche (G-25, G-27) · ALARM panel (G-29) · elevator controller + LV Ethernet outlet · doorbell + chime · GDO LV control · legend: LV Ethernet outlet, CATV/DATA distribution box, TV outlet, combination power-TV-media box, security alarm panel, SPD, buck-boost, Generac SM100/SM50** |
| **E2.0** | **2nd Floor Power Plan** | ★ **5 TV outlets** |
| **E3.0** | **1st Floor Lighting Plan** + Light Fixture Legend + key notes 1–2 | ★ **The Lutron seeTouch / DIN-rail panel / drapes-cabinet legend entries · landscape LV controller entry · 11 motorized-shade J-boxes (B-5) · conventional `$`/`$3` switching throughout** |
| **E4.0** | **2nd Floor Lighting Plan** | ★ **14 motorized-shade J-boxes (B-7) · 2 "FOR LED DRIVER" J-boxes** |
| **E5.0** | **Panel Schedules + Riser Diagram** | ★ **Panels G / A / P · 600 A service · 48 kW Generac + 200 A ATS · telecomm utility cabinet · (2) 1″ NMC w/ pull string to A/V rack and to phone/CATV pole · 1#6 CU THWN in 3/4″ PVC to A/V rack ground bar** |

**`‹CHECK›` There is no E-sheet for lighting control.** No load schedule, no channel schedule, no enclosure schedule, no transformer schedule. Buonocore had all four on one sheet.

## 0.4 Other disciplines — AV-relevant content

| Set | AV-relevant content |
|---|---|
| **Mechanical M1.0–M3.0** | Split Heat Pump Schedule **HP-1…HP-6 / AHU-1…AHU-6** (Trane) + **Mini Split HP-7 / AHU-7A,7B** (Mitsubishi MXZ-3C24NL + MSZ-GX12NL, 2 heads, both **in the garage**). **Note C: thermostats 7-day programmable, 48″ AFF. HP schedule note 9: programmable electronic thermostat for all AC systems. Note M: "ALL HVAC CONTROLS AND CONTROL WIRING SHALL BE PROVIDED BY THE MECHANICAL CONTRACTOR."** Note 8: factory coil coating for seacoast application. Fans EF-1/2/3 Panasonic. |
| **Structural S1–S11** | ★ **Rooms named "AV" and "ELEVATOR EQUIPMENT" (S1/S2) · 11 × "SHADE POCKET SEE ARCH" callouts (5 on S3 at T/+13′-4″ to +14′-0″, 6 on S4) · 14″ auger-cast piles · 7″/8″ CIP first floor · 30″ wood floor trusses @24″ o.c. + CIP slabs at 2nd floor · grouted 8″ CMU throughout · penetration rules · wood ceiling framing grid 4/S10 @24″ o.c.** |
| **Civil C-1…C-4** | Grading/paving/drainage, water + sewer to the ROW, propane tank, generator pad, 7 condenser pads, seawall/dock by others, **NO electrical service shown, NO telecom/CATV conduit shown, NO conduit to the street or utility pole** |
| **Landscape L-1.0…L-4.0** | **NO landscape lighting plan of any kind** — zero occurrences of light/luminaire/transformer/low-voltage across all four sheets. Trees to remain (50′-canopy strangler fig, slash pine), **existing mangroves to remain** at the NW shoreline, **160 Clusia @ 30″ o.c., 4′ ht, "full to base"** as a perimeter hedge. **UNSEALED.** |
| **Irrigation IR-1.0/1.1** | Rainbird ESP-Me controller **on the east wall of the GARAGE**, needs 120 VAC by others; rain sensor; 4 valves; **six 2″ Sch 40 PVC sleeves under the driveway/entry hardscape** — the only pre-planned hardscape crossings on the entire site. **No pump** (though E1.0 key note 8 says *"FOR IRRIGATION PUMP"* — `‹CHECK›`). **UNSEALED.** |
| **Survey / EC** | **This file contains no boundary survey** — it is the 8-page FEMA Elevation Certificate for the **existing house being demolished** (photos 10/27/2025). The only survey data is a background reproduction on the **unsealed** L-1.0. Lot 17,611 sf; Marlin Drive 50′ ROW; **10′ U.E. and 12′ U.E. easements**; *"PROPERTY CORNER IS THE EDGE OF WATER"*. |
| **Geotech** | Piles 14″Ø, 38–40 ft, 35 T. Groundwater 5.5 ft below existing grade. **Peat at 6–8 ft, 126 % moisture, 23 % organic.** ★ *"non-pile supported ancillary structures (driveways, walkways, etc.) **including underground utilities** should be designed to anticipate some potential settlement"* — **1 to 2 inches site-wide.** |
| **Energy R405** | Conditioned area **8,092 sf**, 5 bedrooms, **glazing 1,980.9 sf**, walls 7,030 sf exposed (**6,619 sf CMU + 411 sf steel-frame at the garage demising walls**), 7 heat-pump systems, ceiling 4,501 sf "single assembly, unvented", roof deck R-30. |

## 0.5 Completeness assessment

### Is the set scaled and dimensioned well enough to take off?

**Better than Buonocore in two specific ways, worse in two others.**

**Better:**
- **Ceiling heights ARE annotated on the RCPs.** A2.5 and A2.6 carry red `CH x′-y″` callouts room by room. On Buonocore I had to derive every height from section datums. Here I did not have to guess once. (I cross-checked them against A5.0/A5.1/A6.0 and they agree.)
- **Window and door schedules carry QUANTITIES per type.** A3.0 gives 33 types totalling **85 window units**; A3.1 gives 11 exterior door types (qty 1 each) and 13 interior types totalling **39 leaves**. On Buonocore the schedules gave types with no counts, which is why the shade quantity there was unbounded. **Here the glazing is fully counted.**

**Worse:**
- **The MEP text layer is almost entirely vectorised.** Buonocore's electrical sheets returned machine-readable `KP` tokens, which is how the 17-keypad count was proved. On Marlin, E1.0 returns 655 word tokens for a whole power plan and E5.0 returns 268 for four panel schedules. **Every count in this document was made by rendering the sheet at 250–300 dpi and reading it visually, tile by tile.** That is slower and it is why the shade count below carries a stated tolerance.
- **There is no lighting-control load schedule.** See §3(c).

### Cable footage
**Cannot be scaled — it is estimated from a stated run-length formula**, exactly as on Buonocore, and the formula is shown in §3(g) so your team can argue with the inputs rather than a round number. Routing here is materially harder than Buonocore because of CMU-with-rebar, CIP beams over every opening, and a CIP first-floor deck.

### What cannot be taken off at all
- **Landscape lighting** — no plan exists, yet two branch circuits (**A-30 REAR LANDSCAPE LIGHTING, A-32 FRONT LANDSCAPE LIGHTING**) are already energised for it.
- **The pool and spa** — "BY OTHERS", not dimensioned on any of the sixteen documents.
- **The dock and seawall** — "BY OTHERS". C-1 (rev 8-11-26) says the existing dock is to be removed and a new one built; L-2.0 and IR-1.0 (06/01/26) still show the existing dock and wood seawall. `‹CHECK›`
- **Any gate** — none is drawn anywhere, despite two runs of proposed 6′ fence.
- **New-building setbacks** — not dimensioned on the civil set, and C-1 disclaims itself for layout.

---

# STEP 1 — ROOM SCHEDULE

## 1.1 Building areas — and the four different numbers for "under air"

**A1.0 "Building Areas" table (traced):**

| Category | Area |
|---|---:|
| Under air — 1st floor | 3,736 sf |
| Under air — 2nd floor | 4,356 sf |
| **Under air — total** | **8,092 sf** |
| Covered porch | 682 sf |
| Garage | 1,099 sf |
| Terrace / balcony | 501 sf |
| **Other areas total** | **2,282 sf** |
| Site area | 17,611 sf |
| Max lot coverage (35 %) | 6,164 sf |
| Provided lot coverage | 5,585 sf (31.71 %) |

Arithmetic checks: 3,736 + 4,356 = 8,092 ✅ · 682 + 1,099 + 501 = 2,282 ✅ · 17,611 × 0.35 = 6,164 ✅ · 5,585 ÷ 17,611 = 31.71 % ✅

### 🔴 `‹CHECK›` FOUR different conditioned-area figures across the set

| Source | "Under air" | Delta vs 8,092 |
|---|---:|---:|
| **A1.0 Building Areas table** | **8,092 sf** | — |
| **A1.0 CODE INFORMATION block**, "ACTUAL BUILDING SQUARE FOOTAGE (UNDER AIR)" | **5,585 sf** | **−2,507 sf (−31 %)** |
| **E5.0 Panel G and Panel A schedules**, *"Area under AC in Sq. Ft. = 7103.0"* (Panel P does not carry the note) | **7,103 sf** | **−989 sf (−12.2 %)** |
| **Energy Form R405** (Block1 3,483 + Block2 4,609) | **8,092 sf** ✅ | 0 — **but the floor split differs by 253 sf** |

The 5,585 in the code block is obviously the *lot-coverage / footprint* number pasted into the wrong row (it is identical to "Provided Lot Coverage"). **Use 8,092 sf.** But be aware: **if you ever quote AV on a $/sf basis, picking the engineer's 7,103 instead of the architect's 8,092 moves the price by 12.2 %** — the same failure mode as Buonocore, where the gap was 12.6 %.

`‹CHECK›` A1.0 also conflicts with itself on the garage: the areas table says **1,099 sf**; the flood-vent note on the same sheet says *"GARAGE INTERIOR AREA: 998 SF"* with 1,000 sf of Smart Vent coverage. If 1,099 is right, the flood venting is short.

## 1.2 FIRST FLOOR room schedule

Room numbers are the architect's, from A2.0 / A2.1. Areas marked *scaled* were derived from the 3/16″ = 1′-0″ dimension strings — treat as ±5 %. **Ceiling heights are TRACED from the `CH` callouts on A2.5** (this is a real improvement over Buonocore).

| # | Room | Approx. size | Ceiling type & height (A2.5, traced) | Int / Ext | Traced LV devices |
|---|---|---|---|---|---|
| 101 | **FOYER** | 12′-0″ wide | Drywall · **CH 11′-6″** | Interior | **Door bell push button + CHIME** (key note 9). Chandelier G-14 |
| 102 | **LIVING** | 24′-7″ × 24′-0″ | Drywall / cove · **CH 11′-6″**, **OPEN TO ABOVE** | Interior | **TV-3 traced (E1.0, ckt G-9)** over the **electric fireplace (A-12, key note 7)**. Floor receptacles G-9 ×2 (key note 12) |
| 103 | BATHRM | 9′-6″ × 5′-4″ | Drywall/tile · CH 11′-6″ | Interior | — |
| 104 | WIC | 5′-3″ × 11′-0″ | Drywall · CH 11′-6″ | Interior | — |
| 105 | **BEDROOM** | 16′-4″ × 14′-7″ | Drywall · **CH 11′-0″** · **DRAPERY POCKET (E)** | Interior | **TV-4 traced (E1.0, G-68)**. **3 shade J-boxes** on E3.0 |
| 106 | BATHRM | 12′-9″ × 5′-6″ | Drywall/tile · CH 11′-6″ | Interior | — |
| 107 | AC | 3′-10″ × 4′-11″ | Drywall | Interior | AHU-3 |
| **108** | **MEDIA** ★ | **16′-4″ × 16′-7″** | **Dropped drywall (B) inside a lighting cove (D) · CH 10′-10″ inner / 11′-6″ perimeter** | Interior | **TV-2 traced (E1.0, G-22)** · **MEDIA ROOM RECEPTACLES G-22** · **MEDIA ROOM LGTS G-76** · framed riser (key note G) · 4 recessed downlights only · **single 2′-8″ door from the mudroom** |
| **109** | **GARAGE** `‹CHECK› dup` | 42′-4¾″ × 22′-6″ | Type X 5/8″ drywall · **CH 11′-6″** · R-30 | Interior (conditioned by minisplit) | **ALARM panel, ckt G-29 (key note 14)** · **ELEVATOR CONTROLLER A-35/37 + LV Ethernet outlet (key note 13)** · **EV charger A-31/33** · **Panels G and A** · **2 minisplit heads (key note 11)** · 48 kW generator, ATS, meter, disconnects outside the east wall |
| **109** | **MUDROOM** `‹CHECK› dup` | 11′-3″ × 7′-0″ | Dropped drywall · CH 9′-0″ | Interior | ★ **"A/V EQUIPMENT" niche — G-25 and G-27, 1.0 kVA each (E1.0)** |
| 110 | AC | 4′-0″ × 7′-1″ | Drywall | Interior | **AHU-1, AHU-2** — shares a wall with the A/V niche |
| 111 | BUTLER'S KITCHEN | 12′-4″ × 8′-2″ | Dropped drywall · CH 9′-0″ | Interior | — |
| 112 | **KITCHEN** | 15′-9″ wide | Dropped drywall (B) · **CH 10′-10″** | Interior | **1 shade J-box** (E3.0) |
| 113 | **DINING** (informal) | part of a 45′-3″ × 19′-7″ open run with 114 | Dropped drywall + **2 cove (D)** · CH 10′-10″ | Interior | — |
| 114 | **FAMILY** | 28′-5″ × 19′-7″ | Dropped drywall + cove · **CH 10′-10″ inner / 11′-6″** | Interior | **TV-1 traced (E1.0, G-32)** · **3 shade J-boxes** |
| 115 | CABANA BATHRM | 11′-0″ × 6′-4″ | Drywall/tile · CH 11′-6″ · R-30 | Interior (cond.) | — |
| 116 | **OUTDOOR KITCHEN** | counter 14′-8½″ × 3′-9″; island 7′-8″ × 3′-2″ | ★ **T&G CYPRESS (A)** · CH 11′-6″ | **Exterior, covered** | **1 shade J-box** · BBQ igniter A-36 · outdoor kitchen recepts A-38 · U/C ref G-69 |
| 117 | **OUTDOOR DINING** | with 118: 31′-3″ × 20′-11½″ | ★ **T&G CYPRESS (A)** · CH 11′-6″ | **Exterior, covered** | Ceiling fan B-5 · **bug screen bays** |
| 118 | **OUTDOOR LIVING** | (see 117) | ★ **T&G CYPRESS (A)** · CH 11′-6″ · **B.O. beam +10′-6″** | **Exterior, covered** | **TV-5 traced (E1.0, A-40)** · ceiling fan · **2 shade J-boxes** · **bug screen bays** |
| 119 | **DINING** (formal) | **20′-1″ × 15′-8″** | ★ **T&G CYPRESS (A)** interior · **CH 10′-10″ / 11′-3″** · **DRAPERY POCKET (E)** · **WINE WALL** | Interior | **3 shade J-boxes** · chandelier G-14 |
| — | Elevator shaft | **4′-8″ × 4′-9″ clear**, 7″ walls, 12″ pit | 1-hr rated UL-U415 | Interior | **Waupaca "Paca-Ryde", J-type rail, 1,000 lb** (key note HH). LVL rail backing 8/A7.4. **No room number on any sheet.** |
| — | Stair | — | 13′-0″ volume at the tower | Interior | STAIR/LIVING LIGHTS G-59 |
| — | Pool / spa / deck | pool deck EL 6.45–6.50 NAVD | open sky | Exterior | **"POOL BY OTHERS" — not dimensioned anywhere** |
| — | Pool equipment + gas heater | north of 116 | open | Exterior | Panel **P** (pool heater, recirc pump, feature pump, **pool lights provision**, steam generator, irrigation pump) |

**First-floor totals:** under air **3,736 sf** (A1.0) · garage 1,099 sf · covered porch 682 sf · **19 unique room numbers, 20 tags**

## 1.3 SECOND FLOOR room schedule

Architect's numbers (A2.2/A2.3); **MEP number in brackets** where different. Ceiling heights traced from A2.6.

| # | Room | Approx. size | Ceiling & height (A2.6, traced) | Traced LV devices |
|---|---|---|---|---|
| 201 [218] | BATHRM (S mid) | 9′-10″ × 5′-6″ | Drywall/tile · CH 10′-0″ | — |
| 202 [219] | WIC | 5′-4″ × 7′-1″ | CH 10′-0″ | — |
| **203** [221] | **BEDROOM** (S, by Gym) | 16′-4″ × 15′-5″ | Drywall · CH 10′-0″ / 10′-6″ · **DRAPERY POCKET (E)** | **TV-9 traced (E2.0, G-64)** · **3 shade J-boxes** |
| 204 [220] | LIN | 4′-11″ × 3′-10″ | CH 10′-0″ | — |
| 205 [202] | AC | 4′-11″ × 8′-0″ | — | AHU-? · **candidate 2nd-floor satellite enclosure** `‹ASSUMPTION›` |
| 206 [203] | SAUNA | ≈7′-1″ × 3′-5″ | Wood · hatch shown on A2.6 | — |
| **207** [201] | **LOFT** | 19′-7″ × 19′-0″ | Drywall · CH 10′-0″ / 9′-4″ soffit | **TV-10 traced (E2.0, G-80)** · loft recepts G-80 · corridor/loft lights G-78 |
| **208** [204] | **GYM** | 17′-0½″ × 20′-0″ | Drywall · CH 10′-0″ · **DRAPERY POCKET (E)** | **3 floor receptacles A-14/16/18 (key note 4) — described as "GYM EQUIPMENT" on the Panel A schedule, 1.20 kVA each; the words do not appear on the plan** · **1 shade J-box** · ★ **NO TV OUTLET DRAWN** |
| 209 [205] | BATHRM (E) | 13′-2½″ × 5′-7″ | Drywall/tile · CH 10′-6″ | — |
| **210** [206] | **BEDROOM** (NE) | 17′-2″ × 13′-6½″ | Drywall, **SLOPED CEILING — "PROVIDE CEMENT BOARD SHEATHING"** · **DRAPERY POCKET (E)** | **TV-7 traced (E2.0, G-62)** · **2 shade J-boxes** |
| 211 [208] | BATHRM | 12′-9″ × 9′-8″ | Drywall/tile · CH 10′-0″ | — |
| 212 [209] | LAUNDRY | ≈14′-0″ × 9′-10″ | Drywall · CH 10′-0″ | Washer A-21, dryer A-27/29 |
| **213** [210] | **MASTER BTHRM** `‹CHECK› dup` | 17′-11″ × 17′-2″ | Dropped drywall (B) + cove (D) · CH 10′-0″ | **Towel warmer A-9** · **STEAM GENERATOR closet** (P-9/11) |
| **213** [213] | AC closet `‹CHECK› dup` | 5′-9″ × 4′-5″ | CH 8′-0″ | — |
| 214 [211] | HERS closet | 20′-6″ × 8′-7″ | CH 10′-0″ | — |
| 215 [212] | HIS closet | 15′-10½″ × 8′-2″ | CH 10′-0″ · attic hatch | **"FOR LED DRIVER" J-box (E4.0)** |
| **216** [214] | **MASTER BEDROOM** | **21′-7″ × 20′-1″** | Drywall + cove · **CH 10′-0″ / 10′-8″ / 10′-9″** · **DRAPERY POCKET (E)** | **TV-6 traced (E2.0, G-60)** · **6 shade J-boxes — the highest concentration in the house** |
| **217** [215] | **BEDROOM** (SW) | 16′-0″ × 16′-8″ | Drywall · CH 10′-0″ / 10′-6″ · **DRAPERY POCKET (E)** | **TV-8 traced (E2.0, G-66)** · **3 shade J-boxes** |
| 218 [216] | WIC | 5′-4″ × 7′-3″ | CH 10′-0″ | — |
| 219 [217] | BATHRM (SW) | 10′-5″ × 5′-6″ | Drywall/tile · CH 10′-0″ | — |
| — | **2nd-floor terrace** (unnumbered) | ≈21′-2″ × 20′-6″, **501 sf** total balcony | Open, **aluminum pergola by others, T.O. +25′-8″** | Exterior fixture B-13 · **no shade J-box** |

**Second-floor totals:** under air **4,356 sf** (A1.0) · terrace/balcony 501 sf · **19 unique room numbers, 20 tags**

## 1.4 Ceiling heights — TRACED, not derived

| Level | Field height | Dropped / cove | Soffits | Special |
|---|---|---|---|---|
| **1st floor** | **11′-6″** | **10′-10″** (Media 108, Kitchen 112, Family 114, Dining 119) | **9′-0″** (Butler's 111, Mudroom, stair zone), **7′-0″** (arched soffit) | Bedroom 105 **11′-0″**; Garage **11′-6″**; Living 102 **open to above** |
| **Floor sandwich** | **2′-6″** (FF +0′-0″ → ceiling +11′-6″ → 2nd floor +14′-0″) | | | **30″ deep pre-engineered wood floor trusses @ 24″ o.c.** (S3) |
| **2nd floor** | **10′-0″** | **10′-6″ / 10′-8″ / 10′-9″** perimeter and cove | **9′-4″**, **8′-0″** (AC 213) | Stair tower **13′-0″**; Bedroom 210 **sloped** |

Cross-checked against A5.0 / A5.1 / A6.0 datums (T.O. finish floor ±0′-0″; B.O. ceiling / T.O. window +11′-6″; T.O. second floor **+14′-0″** — `‹CHECK›` drawn as **+13′-11½″** on Sections B-B and D-D; B.O. truss/ceiling +24′-0″; T.O. parapet +28′-4″ to +32′-0″).

**Commercially:** 11′-6″ first-floor ceilings mean a lift or scaffold for every in-ceiling device, exactly as at Buonocore. **The 2′-6″ floor sandwich is the good news** — 30″ open-web wood floor trusses at 24″ o.c. are freely routable after framing, which the CIP first-floor deck below is not.

## 1.5 Ceiling finishes — the constraint that has to be priced

From the A2.5 / A2.6 legend (identical on both sheets):

| Tag | Material | Where | Consequence for us |
|---|---|---|---|
| **A** | **T&G CYPRESS on exterior plywood** (interior: plywood need not be exterior grade — keynote 34/A6.0) | **Outdoor Kitchen 116, Outdoor Dining 117, Outdoor Living 118, and — interior — DINING 119** | **The formal dining room and all three covered outdoor rooms have a wood ceiling.** Same problem as Buonocore, smaller footprint. Cutting stain-grade T&G is irreversible. Sheet note: **"ALL LIGHTS ON WOOD CLNG. TO HAVE BLACK TRIM & INT."** — any speaker we cut in has to be black-trim, black-baffle too, or it will be rejected on sight |
| **B** | Dropped drywall ceiling | Media 108, Family 114, Dining 113, Kitchen 112, Butler's 111, Mudroom, Bedroom 105, Master Bthrm 213 | Standard |
| **C** | Stucco exterior soffit | Lanai perimeter, entry canopy, 2nd-floor soffits | **This is where exterior WAPs and cameras mount** |
| **D** | **Lighting cove**, min 4″ | Dining 113 ×2, Family 114, Media 108, Master Bthrm zone | ★ **The cove is the T&G workaround** — a linear driver concealed in a 4″ cove avoids cutting wood. Detail 4/A2.5 shows the extrusion |
| **E** | ★ **DRAPERY POCKET** — detail 3/A2.5, 8″ pocket, 5/8″ drywall over 3-5/8″ metal studs | **7 total: Dining 119, Bedroom 105 (1st fl); Master Bedroom 216, Bedroom 217, Bedroom 203, Bedroom 210, Gym 208 (2nd fl)** | **See §3(c) — this count does not agree with the electrical or the structural** |
| **F** | Butt-jointed stone cladding | Lanai columns | — |
| **G** | ★ **BUG SCREEN ROLLER ASSEMBLY CAVITY** | **5 bays — 3 on the south face and 2 on the west face of Outdoor Dining 117 / Outdoor Living 118** | See §3(f) |
| **H** | R-30 insulation | Garage 109, Cabana Bathrm 115, lanai roof | — |

`‹CHECK›` A2.5 and A2.6 each carry **two legends that both use the letters A, B and C** — the ceiling legend (A = wood, B = dropped drywall, C = stucco soffit) and the paint-colour legend (A = beige, B = charcoal grey, C = Benjamin Moore OC-152). Circled letters are ceiling, boxed letters are colour. The sheet never says so. **Easy to misread on a shop drawing.**

---

# STEP 2 — SCOPE MATRIX

## 2.1 How to read this matrix

- **INC** = included in CES Plus base scope · **OPT** = optional upgrade, priced separately · **N/A** = not applicable
- **Bold + ★** = the drawings actually show a device here (**traced**). Everything else is a **CES Plus proposal** `‹ASSUMPTION›`.

**Systems:** 1 Lighting control · 2 Motorized shades · 3 Distributed audio · 4 Media/surround · 5 Video + TV · 6 Network · 7 CCTV · 8 Access control · 9 Climate integration · 10 Structured cabling / rack

## 2.2 FIRST FLOOR

| # | Room | 1 Ltg | 2 Shade | 3 Audio | 4 Media | 5 Video | 6 Net | 7 CCTV | 8 Access | 9 Clim | 10 Backbone |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 101 | Foyer | INC | N/A | INC | N/A | N/A | INC (WAP) | **INC** | **INC ★** (doorbell/chime traced) | N/A | INC |
| 102 | **Living** | INC | OPT | **INC** | OPT | **INC ★** | INC | N/A | N/A | INC | INC |
| 103 | Bathrm | INC | N/A | OPT | N/A | N/A | N/A | N/A | N/A | N/A | INC |
| 104 | WIC | INC | N/A | OPT | N/A | N/A | N/A | N/A | N/A | N/A | INC |
| 105 | **Bedroom** | INC | **INC ★** | **INC** | N/A | **INC ★** | INC | N/A | N/A | INC | INC |
| 106 | Bathrm | INC | N/A | OPT | N/A | N/A | N/A | N/A | N/A | INC | INC |
| 107 | AC | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | INC | N/A |
| **108** | **MEDIA** ★ | INC | N/A | **INC** | **★ INC — dedicated surround** | **INC ★** | INC | N/A | N/A | **CHECK** | INC |
| **109** | **Garage** | INC | N/A | OPT | N/A | N/A | INC | **INC** | **INC ★** (GDO LV ctrl traced) | INC (minisplit) | **INC ★** (alarm panel + elevator ctrl traced) |
| **109** | **Mudroom** | INC | N/A | **INC** | N/A | N/A | INC | N/A | OPT (side door) | N/A | **★ CANDIDATE HEAD-END (E1.0)** |
| 110 | AC | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | INC | N/A |
| 111 | Butler's Kitchen | INC | N/A | **INC** | N/A | OPT | INC | N/A | N/A | INC | INC |
| 112 | **Kitchen** | INC | **INC ★** | **INC** | N/A | OPT (U/C TV) | INC | N/A | N/A | INC | INC |
| 113 | Dining (informal) | INC | INC | **INC** | N/A | N/A | INC | N/A | N/A | INC | INC |
| 114 | **Family** | INC | **INC ★** | **INC** | OPT | **INC ★** | INC (WAP) | N/A | N/A | INC | INC |
| 115 | Cabana Bathrm | INC | N/A | **INC** | N/A | N/A | N/A | N/A | N/A | INC | INC |
| 116 | **Outdoor Kitchen** | INC | **INC ★** | **INC** (Coastal Source) | N/A | OPT | INC | **INC** | N/A | N/A | INC |
| 117 | **Outdoor Dining** | INC | **INC ★** (5 Phantom screens) | **INC** | N/A | N/A | INC | INC | N/A | N/A | INC |
| 118 | **Outdoor Living** | INC | **INC ★** | **INC** | N/A | **INC ★** | INC (outdoor WAP) | **INC** | N/A | N/A | INC |
| 119 | **Dining (formal)** | INC | **INC ★** | **INC** ‹T&G WOOD› | N/A | N/A | INC | N/A | N/A | INC | INC |
| — | Elevator | N/A | N/A | N/A | N/A | N/A | **INC ★** (LV outlet traced) | N/A | N/A | N/A | INC |
| — | Pool / spa / deck | **INC ★** (pool lights, Panel P) | N/A | **INC** | N/A | N/A | N/A | **INC ×2** | N/A | N/A | INC |
| — | Motor court / drive | **INC ★** (A-1, A-32) | N/A | OPT | N/A | N/A | N/A | **INC ×3** | **OPT** — *no gate is drawn* | N/A | INC |
| — | **Dock / seawall** | OPT | N/A | **OPT ★★** | N/A | N/A | OPT (outdoor WAP) | **OPT** | N/A | N/A | **OPT — must be trenched before the seawall** |

## 2.3 SECOND FLOOR

| # (arch) | Room | 1 Ltg | 2 Shade | 3 Audio | 4 Media | 5 Video | 6 Net | 7 CCTV | 8 Access | 9 Clim | 10 Backbone |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 201 | Bathrm | INC | N/A | OPT | N/A | N/A | N/A | N/A | N/A | INC | INC |
| 202 | WIC | INC | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| **203** | **Bedroom** | INC | **INC ★** | **INC** | N/A | **INC ★** | INC | N/A | N/A | INC | INC |
| 204 | Lin | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| 205 | AC | N/A | N/A | N/A | N/A | N/A | **INC (2nd-fl switch)** | N/A | N/A | INC | **INC (satellite enclosure)** |
| 206 | Sauna | N/A | N/A | OPT (sauna-rated) | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| **207** | **Loft** | INC | INC | **INC** | OPT | **INC ★** | **INC (2 drops)** | N/A | N/A | INC | INC |
| **208** | **Gym** | INC | **INC ★** | **INC ×4** | N/A | **OPT — no TV outlet drawn** | **INC (2 drops)** | N/A | N/A | INC | INC |
| 209 | Bathrm | INC | N/A | OPT | N/A | N/A | N/A | N/A | N/A | INC | INC |
| **210** | **Bedroom** (sloped clg) | INC | **INC ★** | **INC** | N/A | **INC ★** | INC | N/A | N/A | INC | INC |
| 211 | Bathrm | INC | N/A | OPT | N/A | N/A | N/A | N/A | N/A | INC | INC |
| 212 | Laundry | INC | N/A | **OPT** | N/A | N/A | INC | N/A | N/A | INC | INC |
| **213** | **Master Bthrm** | INC | OPT | **INC** | N/A | OPT (mirror TV) | INC | N/A | N/A | INC | INC |
| 213 | AC closet | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | INC | N/A |
| 214 | Hers | INC | N/A | OPT | N/A | N/A | INC | N/A | N/A | N/A | INC |
| 215 | His | INC | N/A | OPT | N/A | N/A | INC | N/A | N/A | N/A | INC · **★ LED driver J-box traced** |
| **216** | **Master Bedroom** | INC | **INC ★ ×6** | **INC** | OPT | **INC ★** | INC (WAP) | N/A | N/A | INC | INC |
| **217** | **Bedroom** | INC | **INC ★** | **INC** | N/A | **INC ★** | INC | N/A | N/A | INC | INC |
| 218 | WIC | INC | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| 219 | Bathrm | INC | N/A | OPT | N/A | N/A | N/A | N/A | N/A | INC | INC |
| — | **Terrace / pergola** | INC | OPT | **INC** | N/A | OPT | INC (outdoor WAP) | OPT | N/A | N/A | INC |

## 2.4 Scope-matrix notes you must not skip

1. **The head-end is NOT fixed by the drawings** — three disciplines disagree (see the STOP section). This is the opposite of Buonocore, where Room 103 was named by all three consultants and the only argument was capacity.
2. **`‹CHECK›` The A/V niche shares a wall with two air handlers and has no cooling of its own.** Buonocore's M2.0 carried key note 7 obliging the mechanical engineer to size AHU-4 once our equipment was selected. **Marlin has no equivalent note.** Nobody has asked us for a heat load, and nobody has provided cooling for a rack. **We should issue an unsolicited heat-load letter anyway** — see R-10. It costs an hour and it is the cheapest protection on the job.
3. **The Media Room is an architectural shell.** A2.0/A2.1/A2.5 give it a riser (key note G: *"FRAMED PLATFORM. (2) LAYERS OF 3/4″ PLYWOOD ON METAL STUDS WITH DIAGONAL BRACING. REFER TO STRUCTURAL"*), a lighting cove, four downlights and one door. **There is no screen, no projector, no projector soffit, no seating, no equipment credenza, no rack, no speakers, no subwoofer location, no acoustic treatment and no isolation detail.** The riser height is not dimensioned anywhere. **Unlike Buonocore, this house HAS a media room — and every single element of it is ours.** That is the biggest upside on the job.
4. **Climate is cleanly excluded — this is better than Buonocore.** M1.0 note M: *"ALL HVAC CONTROLS AND CONTROL WIRING SHALL BE PROVIDED BY THE MECHANICAL CONTRACTOR."* HP schedule note 9 requires a programmable electronic thermostat for all AC systems. **Base scope = integration and IP/control wiring only; thermostat supply is not ours and the drawings say so.** 7 systems (HP-1…HP-6 + minisplit HP-7 with 2 heads).
5. **The Gym has no TV outlet.** Three floor receptacles for equipment (A-14/16/18), a drapery pocket, a shade J-box — and no display. That is a change order waiting to happen. Put it in the proposal as an OPT line now.

---

# STEP 3 — QUANTITY TAKEOFF

> **Read this first.** §3(b), §3(c) and §3(f) are **real takeoffs**, read device by device off named sheets at 250–300 dpi. §3(d), §3(e) and §3(g) — audio, network, cable — are **CES Plus proposals**, because no speaker, WAP, camera or standalone data drop exists in the document set. Do not blur the two.

## 3(a) Summary by manufacturer

| Manufacturer | Lines | Units | Cost | % of equipment |
|---|---:|---:|---|---|
| Crestron (processor, keypads, audio dist., touchscreens, enclosures, Cresnet) | 10 | 78 | `‹PRICE NEEDED›` | — |
| **Lighting control platform — PLATFORM UNDECIDED** (Crestron vs the Lutron HomeWorks the legend describes) | — | **TBD** | `‹PRICE NEEDED›` | — |
| Origin Acoustics (interior speakers) | 3 | 37 | `‹PRICE NEEDED›` | — |
| Coastal Source (outdoor / landscape audio) | 4 | 13 | `‹PRICE NEEDED›` | — |
| **Media room — surround loudspeakers + subs (Media 108)** | 3 | 13 | `‹PRICE NEEDED›` | — |
| Anthem (media processor + amplification, Media 108) | 2 | 2 | `‹PRICE NEEDED›` | — |
| Ubiquiti (network, CCTV, access) | 9 | 36 | `‹PRICE NEEDED›` | — |
| AVPro Edge (HDMI distribution) | 3 | 13 | `‹PRICE NEEDED›` | — |
| Shades — manufacturer TBD | 1 | **27 motors** | `‹PRICE NEEDED›` | — |
| **Phantom Screens (traced BOD) — Executive motorized retractable, Somfy LT50** | 1 | **5** | `‹PRICE NEEDED›` | — |
| Strong / Wirepath (racks, mounts, cable) | 12 | — | `‹PRICE NEEDED›` | — |
| **TOTAL** | **48** | | `‹PRICE NEEDED›` | **100 %** |

**Percentages are deliberately blank.** They cannot be calculated without buy prices and I will not invent them. Drop the buy sheet in and this recomputes in one pass.

## 3(b) Traced low-voltage devices — everything the drawings actually give us

| Device | Qty | Where | Sheet |
|---|---:|---|---|
| **TV outlet** (with companion ▲ LV Ethernet outlet at each) | **10** | 1st fl 5, 2nd fl 5 — see §3(f) | E1.0, E2.0 |
| **Dedicated "A/V EQUIPMENT" 20 A circuits, 1.0 kVA each** | **2** (G-25, G-27) | Mudroom alcove | E1.0 |
| **Security alarm panel** | **1** (G-29, 1.0 kVA) | Garage 109 — key note 14 | E1.0 |
| **Door bell push button** | 1 | Front entry | E1.0 |
| **Chime** | 1 | Foyer 101 — key note 9, *"connect to main entry push button"* | E1.0 |
| **Garage door opener LV control** | 1 | Garage — key note 5: *"provide (2) PVC conduit stub up with pull"* | E1.0 |
| **LV Ethernet outlet at the elevator controller** | 1 | Garage — key note 13 | E1.0 |
| **Motorized-shade J-boxes** | **27** (13 on E3.0, 14 on E4.0) — see §3(c) | throughout | E3.0, E4.0 |
| **"FOR LED DRIVER" J-boxes** | 2 | His 215 / AC zone | E4.0 |
| **Motorized bug screens** — Phantom Executive, Somfy LT50 | **5 bays** | Outdoor Dining 117 / Outdoor Living 118 | A2.5 (tag G), A6.0, A7.1, A7.2 |
| **Drapery pockets** | **7** | 2 × 1st fl, 5 × 2nd fl | A2.5, A2.6 (tag E) |
| **Structural "SHADE POCKET SEE ARCH"** | **11** (5 on S3, 6 on S4) | at T/+13′-4″ to +14′-0″ and at roof | S3, S4 |
| **Smoke / CO combo detectors** | placed throughout both floors (hexagon key note 1) | — | A2.5, A2.6, E3.0, E4.0 |
| **Telecomm utility cabinet with ground bar** | 1 | exterior wall | E5.0 riser |
| **(2) 1″ NMC with pull string** — to phone/CATV utility pole **and to the A/V rack** | 2 | — | E5.0 riser |
| **1#6 AWG CU THWN in 3/4″ PVC to A/V rack ground bar** | 1 | — | E5.0 riser note 3 |
| **Speakers · WAPs · cameras · standalone data drops · keypads · lighting-control panels · rack** | **ZERO** | — | **absent from all 138 sheets** |

### Electrical service and standby (traced, E5.0)

| Item | Value |
|---|---|
| Service | **600 A**, 120/240 V 1PH 3W, NEMA 3R, 65 kAIC service disconnect |
| Panel **G** | 200 A MLO, **84 spaces**, Siemens or equal, **located in GARAGE** |
| Panel **A** | **400 A** MLO per the schedule / **300 A MLO per the riser** `‹CHECK›` — the riser rates the panel itself, not just its 300 A upstream disconnect. **54 spaces**, GARAGE |
| Panel **P** | **125 A** per the schedule / **100 A MLO per the riser** `‹CHECK›` — again a panel-to-panel contradiction, separate from the 100 A upstream disconnect. 18 spaces, NEMA 3R, "SEE FLOOR PLAN" — **project no. on this schedule reads 2370.00, not 24005** `‹CHECK›` |
| Standby | **Generac Protector 48 kW LP**, 200 A CB, **ATS Generac XG04845 200 A**, 25 kAIC |
| Load management | **Generac SM100 (240 V 100 A) and SM50 (240 V 50 A) modules** — SM50s shed HP-1, HP-3, HP-4, HP-5 |
| Surge | **DITEK D100-120/2401, 100 kA/phase, Type 1** |

`‹CHECK›` **Panel B does not exist** — see the STOP section.

## 3(c) ★ THE SHADE RECONCILIATION — this is Marlin's version of Buonocore's channel count

Buonocore's biggest single unknown was the shade quantity: two dedicated breakers, zero locations, uncountable window tags. **Marlin is the opposite — the shades ARE located, three times, by three different consultants, and the three counts do not agree.**

### The three counts

| Source | What it counts | 1st floor | 2nd floor | **Total** |
|---|---|---:|---:|---:|
| **Electrical E3.0 / E4.0** | Motorized-shade J-boxes (hexagon key note 2, *"FOR MOTORIZED SHADES. COORDINATE MOUNTING LOCATION PRIOR TO ROUGH IN"*). 11 of the 13 on E3.0 are circuit-tagged **B-5**; **2 carry no circuit tag at all**. All 14 on E4.0 are tagged **B-7** | **13** | **14** | **27** |
| **Architectural A2.5 / A2.6** | **DRAPERY POCKETS** (ceiling legend tag **E**, detail 3/A2.5 — an **8″** pocket for a **single** track) | **2** | **5** | **7** |
| **Structural S3 / S4** | **"SHADE POCKET SEE ARCH"** callouts formed into the concrete beams at T/+13′-4″ to +14′-0″ and at the roof | **5** | **6** | **11** |

**`‹CHECK›` 27 versus 11 versus 7.** These cannot all be right.

**And two of the 27 carry no circuit tag whatsoever** — a hexagon-2 marker and a J-box at the Kitchen 112 / Dining 113 south wall, and another on the east wall of Bedroom 105. Those two are not fed by anything the engineer has scheduled. `‹CHECK›`

**My reading, and it needs confirming:**
- The architect's **7 pockets** are **drapery** pockets — the detail is dimensioned for a single drapery track, 8″ deep. They are almost certainly *not* the shade pockets.
- The structural **11 pockets** are the ones actually formed into the structure, and they were placed from an earlier architectural markup.
- The electrical **27 J-boxes** are the electrician's understanding of where motors go — and **16 of those 27 have no corresponding pocket in either the architectural or the structural set.**

**Sixteen shades with nowhere to live — and two of those sixteen have no power either.** That is either sixteen surface-mounted fascia shades in finished rooms, or sixteen pockets that have to be added to a concrete structure that is already detailed. **This is the single biggest coordination exposure on the job and it has to be closed before the second-floor beams are poured.**

### Electrical shade circuit capacity — a second, quieter problem

Panel A, traced:

| Circuit | Description | OCP | AWG | **kVA allowed** |
|---|---|---|---|---:|
| **A-5** | **MOTORIZED SHADES 1ST FL** | 20/1 | #12 | **0.50** |
| **A-7** | **MOTORIZED SHADES 2ND FL** | 20/1 | #12 | **0.50** |

> The engineer has allowed **500 W per floor**. At a typical **110 W** running draw per tubular shade motor, the traced count needs:
> **1st floor: 13 × 110 W = 1,430 W** against a 500 W allowance = **11.9 A** on a 20 A circuit
> **2nd floor: 14 × 110 W = 1,540 W** against a 500 W allowance = **12.8 A** on a 20 A circuit
>
> The circuits will not trip — 12.8 A fits in 20 A — but **the engineer sized the panel on roughly one third of the motors he drew.** On a whole-house "close everything" scene every motor runs at once. **Raise it in the RFI.** If the shade package grows (see the 27-vs-11-vs-7 problem above), the second-floor circuit runs out of room.

### The Phantom bug screens are a separate, fully-specified system — and nobody has powered them

**Traced from A7.1 / A7.2 (a whole sheet of Phantom Screens manufacturer literature pasted into the permit set):**

| Item | Value |
|---|---|
| Manufacturer / product | **Phantom Screens — Executive Motorized Retractable Screen** |
| Motor | **Somfy LT50 tubular motor** |
| Roller | **5″ roller assembly**, recessed side tracks |
| Minimum cavity | **8¼″ inside width** |
| Product size limit | **25 ft wide × 16 ft pull length** |
| Bays | **5 — three on the south face, two on the west face** of Outdoor Dining 117 / Outdoor Living 118 |
| Bay width | ≈ **6′-10″** each |
| Drop | ≈ **11′-10″** (roller at B.O. ceiling +11′-6″ to patio −0′-4″) |
| Head build-up | wood furring + (2) 3/4″ plywood + 5/8″ stucco over building paper; 18 ga metal studs @ 16″ o.c.; roller mounting angle 3⅛″ × 5½″ × 2″ |

> ★ **The Phantom cut sheet on A7.2 marks a "POSSIBLE LOCATION OF ELECTRICAL JUNCTION BOX" in the head cavity. There is no J-box drawn on E3.0 in that cavity, and no branch circuit named for the screens.** Five Somfy LT50 motors with no traced power. `‹CHECK›` — RFI it before the lanai beam is formed, because the cavity is cast into the structure.

## 3(d) Audio zone schedule

**`‹ASSUMPTION›` — ZERO speakers appear anywhere in 138 sheets.** Every line below is a CES Plus proposal built from room use, ceiling type and the lanai geometry. Nothing here is traced.

| Zone | Room(s) | Speakers | Amp channel | Status |
|---:|---|---|---|---|
| Z1 | **Living 102** (open to above, 11′-6″+) | 4 × Origin in-ceiling | NAX-A 1 | INC |
| Z2 | **Family 114** | 4 × Origin in-ceiling | NAX-A 2 | INC |
| Z3 | Dining 113 (informal) | 2 × Origin in-ceiling | NAX-A 3 | INC |
| Z4 | **Dining 119 (formal)** | 2 × Origin **‹T&G CYPRESS CEILING — see R-04›** | NAX-A 4 | INC |
| Z5 | Kitchen 112 | 2 × Origin in-ceiling | NAX-A 5 | INC |
| Z6 | Butler's Kitchen 111 | 2 × Origin in-ceiling | NAX-A 6 | INC |
| Z7 | Foyer 101 + Stair | 2 × Origin in-ceiling | NAX-A 7 | INC |
| Z8 | Mudroom 109 | 2 × Origin in-ceiling | NAX-A 8 | INC |
| Z9 | Bedroom 105 | 2 × Origin in-ceiling | NAX-B 1 | INC |
| Z10 | Cabana Bathrm 115 | 1 × single-stereo in-ceiling | NAX-B 2 | INC |
| Z11 | **Outdoor Kitchen 116** | 2 × Coastal Source **‹T&G CYPRESS›** | NAX-B 3 | INC |
| Z12 | **Outdoor Dining 117** | 2 × Coastal Source **‹T&G CYPRESS›** | NAX-B 4 | INC |
| Z13 | **Outdoor Living 118** | 2 × Coastal Source **‹T&G CYPRESS›** | NAX-B 5 | INC |
| Z14 | **Pool deck / spa / sun shelf** | 4 × Coastal Source bollard + 1 × in-ground sub | NAX-B 6 (+ sub ch) | INC |
| Z15 | Master Bedroom 216 | 2 × Origin in-ceiling | NAX-B 7 | INC |
| Z16 | Master Bthrm 213 | 2 × Origin in-ceiling | NAX-B 8 | INC |
| Z17 | Loft 207 | 2 × Origin in-ceiling | NAX-C 1 | INC |
| Z18 | **Gym 208** | **4 × Origin in-ceiling** (a gym needs even coverage at level) | NAX-C 2 | INC |
| Z19 | Bedroom 203 | 2 × Origin in-ceiling | NAX-C 3 | INC |
| Z20 | Bedroom 210 (sloped ceiling) | 2 × Origin in-ceiling | NAX-C 4 | INC |
| Z21 | Bedroom 217 | 2 × Origin in-ceiling | NAX-C 5 | INC |
| Z22 | 2nd-floor Terrace / pergola | 2 × Coastal Source | NAX-C 6 | INC |
| **—** | **MEDIA 108** | **Dedicated 7.2.4 — 11 loudspeakers + 2 subwoofers, on its own processor** | **Anthem, not NAX** | **INC — see below** |
| Z23 | Laundry 212 | 2 × Origin | — | **OPT** |
| Z24 | Sauna 206 | 2 × sauna-rated | — | **OPT** |
| Z25 | Garage 109 | 2 × Origin | — | **OPT** |
| Z26 | Front entry / motor court | 2 × Coastal Source | — | **OPT** |
| **Z27** | ★ **Dock / seawall** | 2 × Coastal Source, marine | — | **OPT — but see below** |

### Amplified zones purchased vs zones in use

| | Zones |
|---|---:|
| **Amplified zones PURCHASED** — 3 × DM-NAX-8ZSA | **24** |
| **Zones IN USE at base scope** (Z1–Z22) | **22** |
| **SPARE amplified zones at base scope** | **2** |

Marlin is not as tight as Buonocore (which came out at exactly zero spare), but **two spare zones does not cover the five optional zones above.** Turning on any three of Laundry / Sauna / Garage / Front entry / Dock requires a **fourth 8-zone amplifier**, not just speakers.

| Option | Hardware | Amplified zones | Spare | Comment |
|---|---|---:|---:|---|
| **A — base** | 3 × DM-NAX-8ZSA | 24 | **2** | Cheapest today. Covers exactly two of the five optional zones |
| **B — headroom (recommend)** | **4 × DM-NAX-8ZSA** | **32** | **10** | One 8-zone delta buys all five optional zones **plus five more**, pre-paid at bid with no mobilization attached |

**★ The specific reason to sell Option B on this job is the dock.** This is a Loxahatchee riverfront lot with a **new dock and a new concrete seawall, both "by others"** (C-1, rev 8-11-26). Dock audio, a dock camera and a dock WAP are the highest perceived-value additions on the property — and the conduit for all three has to be trenched **before the seawall cap is poured and before the pool deck goes in.** If we do not run that conduit during our exterior trench, the answer to "can we get music at the dock?" in year two is *"not without cutting your new seawall."*

**Put the dock conduit in the base scope as a spare pathway even if the client defers the equipment.** It is the cheapest line on this estimate and the most expensive to add later.

## 3(e) Network

### Drop count by room — `‹ASSUMPTION›` except the 10 TV-companion drops and the elevator drop

| Location | Drops | Rationale |
|---|---:|---|
| **TV locations ×10** (102, 108, 114, 105, 118, 216, 210, 217, 203, 207) | **20** | 2 per display — 1 display + 1 source/streamer. The ▲ beside each TV outlet on E1.0/E2.0 is **traced**; the second drop is our standard `‹ASSUMPTION›` |
| **Media 108 — additional** | **4** | Processor, projector/display control, source rack, spare. **The room has no equipment location drawn — this is the whole job** |
| Foyer 101 touchscreen | 1 | |
| Loft 207 touchscreen | 1 | |
| Loft 207 desk | 2 | |
| **Gym 208** | 2 | **No TV outlet is drawn here — see §2.4** |
| Doorbell / entry station | 1 | Traced doorbell push button |
| **Alarm panel (Garage 109)** | 1 | **Traced** (G-29) |
| **Elevator controller (Garage 109)** | 1 | **Traced ▲ LV Ethernet outlet** |
| Garage door opener controller | 1 | Traced GDO LV control |
| **Irrigation controller (garage east wall)** | 1 | Traced Rainbird ESP-Me, IR-1.0 |
| Pool equipment controller | 1 | Panel P is drawn; controller is not |
| WAP locations ×9 | 9 | see below |
| Camera locations ×12 | 12 | see below |
| Access-control readers ×3 | 3 | Front entry, mudroom side door, cabana |
| Thermostats ×7 | 7 | If IP; 0 if the mechanical contractor's own bus `‹CHECK›` |
| Spare / printer | 4 | |
| **TOTAL DROPS** | **71** | |

### Switch ports with 25 % spare

| | Ports |
|---|---:|
| Active drops | 71 |
| Uplinks / SFP / inter-switch | 4 |
| **Subtotal active** | **75** |
| **+25 % spare** | **19** |
| **TOTAL PORTS REQUIRED** | **94** |

**Proposed switch build**
- **UDM-Pro / UDM-SE ×1** — head-end (gateway + controller + NVR)
- **USW-Pro-Max-48-PoE ×1** — head-end (48 ports)
- **USW-Pro-Max-48-PoE ×1** — **2nd-floor satellite in AC 205 or Lin 204** (48 ports)
- **Total 96 ports · 71 active + 25 spare = 26 % spare** ✅ meets the 25 % rule

`‹CHECK›` The two-switch topology assumes we get a **lockable satellite enclosure on the second floor**. Neither closet is assigned to us. **If refused, the topology collapses to a single 96-port core and every second-floor drop home-runs — the cable estimate in §3(g) rises by roughly 1,800 ft** and the rack has to grow.

### WAP count with coverage rationale — 9

**This house is a concrete building.** Per the R405 envelope: **6,619 sf of 8″ CMU** exterior/demising wall plus **411 sf of steel-frame** (the garage demising walls), CIP concrete beams over every opening, and 9-gauge ladder joint reinforcement every second course on all exterior walls (S7). **CMU with continuous steel and concrete lintels is the worst practical case for 5/6 GHz propagation.**

| # | Location | Model | Rationale |
|---:|---|---|---|
| 1 | Foyer 101 / Living 102 ceiling | U6/U7 | Entry + the double-height Living volume; bleeds up the stair |
| 2 | Family 114 / Dining 113 | U6/U7 | The whole open west living run |
| 3 | Kitchen 112 / Butler's 111 / Mudroom | U6/U7 | Kitchen wing, and covers the A/V niche |
| 4 | Bedroom 105 / Media 108 wing | U6/U7 | The east bedroom + media wing behind a CMU demising wall |
| 5 | **Outdoor Living 118 soffit** | **U6/U7 outdoor-rated** | Lanai, pool deck, spa, outdoor kitchen |
| 6 | Master Bedroom 216 / Hers 214 / His 215 | U6/U7 | The master wing |
| 7 | Loft 207 centre | U6/U7 | Loft, stair head, Sauna, AC |
| 8 | Bedroom 203 / Gym 208 | U6/U7 | South-east 2nd-floor wing |
| 9 | Bedroom 217 / Bathrm 219 corridor | U6/U7 | South-west 2nd-floor wing |
| **10** | **Dock / seawall** | outdoor-rated | **OPT — but run the pathway now** |

**8,092 sf ÷ 9 APs = ~900 sf per AP indoors.** That is deliberately conservative and it is justified: a 1,500 sf/AP rule works in wood frame; it will not work in grouted CMU with reinforced concrete lintels. **The good news is vertical** — the interior second floor sits on **30″ open-web wood floor trusses**, not concrete, so floor-to-floor propagation is workable. The concrete decks on S3 are the terraces and the low roofs, not the interior floor.

### Camera count with sightline rationale — 12

Lot **17,611 sf**, roughly **100 ft wide × 155–216 ft deep**, Marlin Drive on the east, **Loxahatchee River on the west**. Side setbacks are 10 ft each and the S1 piling plan runs garden-wall piles right along the property line — **expect very short side-yard standoffs and wide-FOV lens selection.**

| # | Location | Sightline rationale |
|---:|---|---|
| 1 | Front entry (door 1, 6′-0″ double outswing) | The only pedestrian entry |
| 2 | Motor court north leg | North driveway apron |
| 3 | Motor court south leg | South driveway apron |
| 4 | Garage apron | The single **18′-0″ × 10′-0″** overhead door |
| 5 | North side yard | 10 ft corridor between house and line — blind |
| 6 | South side yard | Covers the **propane tank, the 48 kW generator, the meter/ATS bank and seven condensing units** — the highest-value theft targets on the site, all on the east/south |
| 7 | Pool deck, east half | Pool, spa, trench drain edge |
| 8 | Pool deck, west half | Pool toward the river |
| 9 | Outdoor Living 118 soffit | The lanai itself, and the pool from under cover |
| 10 | Rear / river elevation | The unfenced water approach |
| 11 | Seawall / dock landing | **The dock and seawall are new and by others — this is the approach nobody else covers** |
| 12 | Mudroom side door | The entry that actually gets used |

**★ Two landscape constraints that will decide camera placement, and they are traced:**
- **Existing mangroves to remain** along the north-west shoreline (L-1.0, L-2.0). Mangroves are state-regulated. **They will fully block the water-side sightline through that quadrant and cannot be trimmed.**
- **160 Small-Leaf Clusia at 30″ o.c., 4 ft high, "full to base"** are specified as a continuous perimeter hedge on both side lines and the front (L-2.0). **Within two seasons that is a solid visual wall.** Every perimeter camera must be mounted above ~7 ft or set inboard of the hedge line — and the planting beds sit directly over the 6′ fence lines and the platted 10′/12′ utility easements, which is exactly where perimeter conduit wants to go.
- Perimeter **Rainbird 5000-series rotors** ring the property (IR-1.0). **They will throw water at camera lenses.** Mount accordingly and expect washdown.

**Access control (Ubiquiti UA):** 3 readers (front entry, mudroom side door, cabana), 1 × G4 doorbell at the front entry. **`‹ASSUMPTION›` — no gate, gate operator or call box appears on ANY of the sixteen documents**, despite two runs of proposed 6′ fence on C-1/L-2.0/IR-1.0. If a gate is in the client's program it is undrawn by everyone. Carried as OPT.

## 3(f) Video — TV locations, mounts, extenders, sources

### TV locations — TRACED, 10 total

Every one read directly off an electrical power plan. Circuit numbers are the engineer's. **Every TV outlet has a companion ▲ LV Ethernet outlet.**

| TV # | Room (arch #) | Sheet | Circuit | Int/Ext | Size `‹ASSUMPTION›` |
|---:|---|---|---|---|---|
| TV-1 | **Family 114** — north wall | E1.0 | **G-32** | Interior | 75″ |
| TV-2 | **Media 108** — north wall | E1.0 | **G-22** | Interior | **See below — this is a projection room candidate, not a flat panel** |
| TV-3 | **Living 102** — over the electric fireplace (A-12) | E1.0 | **G-9** | Interior | 85″ |
| TV-4 | **Bedroom 105** *(E1.0 carries no room tag here; the number is the architect's, from A2.0)* | E1.0 | **G-68** | Interior | 65″ |
| TV-5 | **Outdoor Living 118** | E1.0 | **A-40** | **EXTERIOR (covered)** | 75″ outdoor-rated |
| TV-6 | **Master Bedroom 216** [MEP 214] | E2.0 | **G-60** | Interior | 75″ |
| TV-7 | **Bedroom 210** [MEP 206] | E2.0 | **G-62** | Interior | 65″ |
| TV-8 | **Bedroom 217** [MEP 215] | E2.0 | **G-66** | Interior | 65″ |
| TV-9 | **Bedroom 203** [MEP 221] | E2.0 | **G-64** | Interior | 65″ |
| TV-10 | **Loft 207** [MEP 201] | E2.0 | **G-80** | Interior | 75″ |

**Not given a TV outlet, and worth questioning:** **Gym 208**, Master Bthrm 213 (mirror TV), Dining 119, Kitchen 112, Outdoor Kitchen 116, the 2nd-floor terrace, and the dock. **Gym 208 and the terrace are the two most likely change orders.**

### ★ MEDIA 108 — the biggest single opportunity on this job

Buonocore had no media room. **Marlin has one, and it is a completely empty shell.**

| What the drawings give | Source |
|---|---|
| **16′-4″ × 16′-7″** clear, north-east corner, sharing its east wall with the garage | A2.0 |
| **A framed riser** — key note G: *"FRAMED PLATFORM. (2) LAYERS OF 3/4″ PLYWOOD ON METAL STUDS WITH DIAGONAL BRACING. REFER TO STRUCTURAL."* Positioned **9′-9″ from the north wall / 6′-10″ from the south wall**. **Height not dimensioned anywhere in the set** | A2.0, A2.1 |
| **Dropped drywall ceiling inside a lighting cove**, **CH 10′-10″** inner / 11′-6″ perimeter, per detail 4/A2.5 | A2.5 |
| **One 2′-8″ × 9′-0″ solid-core door**, from the mudroom | A3.1 door type 12 |
| Garage separation: one layer Type X 5/8″ drywall to the ceiling (key note A) | A2.1 |
| 4 recessed downlights, MEDIA ROOM LGTS **G-76** | A2.5, E5.0 |
| MEDIA ROOM RECEPTACLES **G-22**, one TV outlet + data | E1.0, E5.0 |
| **CONTINUOUS DRAFTSTOP** annotated at the west edge | A2.5 |

**What the drawings do NOT give — say this plainly to the client and to Jason:**
**No screen. No projector, projector mount, lift or ceiling recess. No projector soffit (the cove is decorative, not a masking soffit). No seating. No equipment credenza, rack, rack closet or equipment ventilation. No speakers or subwoofer locations. No acoustic treatment, no isolation detail — the walls are the same standard partitions as the rest of the house. No blocking called out for any AV device.**

**CES Plus proposal for Media 108 `‹ASSUMPTION›`:**

| Item | Qty | Notes |
|---|---:|---|
| **7.2.4 immersive layout** — LCR + 4 surround + 4 in-ceiling height + 2 subwoofers | **13 positions** | 16′-4″ × 16′-7″ at 10′-10″ supports 7.2.4 comfortably |
| Anthem AV processor + multichannel amplification | 2 | Rack-mounted at the head-end, **not** in the room — there is nowhere in the room to put it |
| Projector + motorized/fixed screen, or an 85–98″ flat panel | 1 | **Direct client question — see Client Q4** |
| Acoustic treatment allowance | — | **OPT.** Nothing is specified; the room shares a wall with the garage and one with the mudroom |
| **Riser height coordination** | — | **`‹CHECK›` The riser height is not dimensioned on any sheet.** It governs the second-row sightline and the height of every surround speaker. RFI it |
| **Dedicated cooling** | — | `‹CHECK›` The room is served by a shared AHU with no supplementary capacity noted. 13 speakers, a projector and a full row of seats is a real load |

**A media room designed by us end-to-end, in a house where the client has already paid the architect to frame a riser, is the strongest margin line on this job.** Price it as its own section of the proposal so it can be seen, valued and sold — do not bury it in a whole-house number.

### Mounts, extenders, sources

| Item | Qty | Notes |
|---|---:|---|
| Standard fixed / tilting mount, 65–85″ | 8 | TV-1, 3, 4, 6, 7, 8, 9, 10 |
| **Outdoor-rated mount, corrosion-resistant** | 1 | TV-5 (Outdoor Living 118). **S7 requires stainless or hot-dip galvanised for exterior steel depending on distance to the shoreline — see R-07** |
| Media 108 display or projector mount | 1 | Panel-specific; gated by Client Q4 |
| AVPro Edge matrix (size TBD by source count) | 1 | Head-end |
| AVPro Edge transmitters | `‹PRICE NEEDED›` | 1 per source |
| **AVPro Edge receivers** | **10** | 1 per display (Media 108 runs off its own processor) |
| Sources (streamers / cable / AppleTV) | `‹ASSUMPTION›` 5 | **The client has not specified any source. Direct question.** |
| **TV supply** | **0** | **`‹CHECK›` NOBODY has been assigned to supply the televisions.** Electrical gives outlets; no schedule names a display. Same gap as Buonocore — see GC Q3 |

## 3(g) Cable estimate — with the run-length logic, not a round number

### Geometry the estimate is built on (traced)

- Second-floor overall dimensions **97′-9″ × 44′-8½″** (S3); first-floor/foundation overalls 62′-2⅝″, 41′-9⅝″, 32′-10¼″, 25′-1¼″, 21′-9½″ (S1)
- Floor-to-floor **14′-0″**; 1st-floor ceiling 11′-6″; 2nd-floor ceiling 10′-0″
- Head-end **contested** — the estimate below assumes the **structural "AV" room** (roughly central). **If the head-end ends up in the mudroom niche instead, add ~12 % to every interior run.**
- Lot ~100 ft wide × 155–216 ft deep; the dock is at the far west end

### The formula (argue with this, not with the total)

```
Run length = horizontal path from head-end + vertical rise + service loop and termination slack
```

| Destination group | Horizontal | Vertical | Slack | **Avg run** |
|---|---:|---:|---:|---:|
| 1st floor, near wing (101–110, 112, 114) | 55 ft | 13 ft | 15 ft | **83 ft** |
| 1st floor, far wing / lanai (115–119) | 105 ft | 13 ft | 15 ft | **133 ft** |
| 2nd floor (201–219) — **via an AC 205 satellite** | 65 ft | 27 ft | 15 ft | **107 ft** |
| Exterior / site (cameras, landscape, entry) | 130 ft | 12 ft | 15 ft | **157 ft** |
| **Dock / seawall (OPT)** | 200 ft | — | 15 ft | **215 ft** |

**A flat 15 % routing inefficiency is added on top of every figure** — higher than the 10 % I used at Buonocore, because here every interior wall is grouted CMU with rebar in cells we are forbidden to use, and every opening has a CIP concrete beam over it.

### Cat6A (1,000 ft boxes)

| Destination group | Drops | Avg run | Subtotal |
|---|---:|---:|---:|
| 1st fl near wing | 25 | 83 ft | 2,075 ft |
| 1st fl far wing / lanai | 10 | 133 ft | 1,330 ft |
| Exterior / site | 10 | 157 ft | 1,570 ft |
| 2nd floor via satellite | 26 | 107 ft | 2,782 ft |
| **Subtotal** | **71** | | **7,757 ft** |
| **+15 % routing inefficiency** | | | **1,164 ft** |
| **+ inter-switch trunks** (head-end → AC 205, redundant pair, ~160 ft) | 4 | | **640 ft** |
| **TOTAL Cat6A** | | | **≈ 9,561 ft** |
| **BOXES (1,000 ft)** | | | **10 boxes** |

### Speaker wire

| Zone group | Positions | Avg run | Subtotal |
|---|---:|---:|---:|
| 1st fl interior (Z1–Z10) | 21 | 90 ft | 1,890 ft |
| **Media 108 surround 7.2.4** | 13 | 85 ft | 1,105 ft |
| 2nd fl interior (Z15–Z21) | 16 | 107 ft | 1,712 ft |
| Exterior covered (Z11, Z12, Z13, Z22) | 8 | 140 ft | 1,120 ft |
| **Pool deck / in-ground (Z14) — direct burial, in conduit** | 5 | 175 ft | 875 ft |
| **Subtotal** | **63** | | **6,702 ft** |
| **+15 %** | | | **1,005 ft** |
| **TOTAL speaker wire** | | | **≈ 7,707 ft** |
| **BOXES** — 16/2 interior, 14/2 for the long 2nd-floor and lanai runs, Coastal Source burial for Z14 | | | **8 × 1,000 ft equivalent** |

`‹CHECK›` Coastal Source uses a proprietary connectorised burial system. If we hold the CES standard stack, **substitute Coastal Source cable and connectors for the generic direct-burial figure on Z14** — different buy, different labour.

### Control bus (Cresnet or platform equivalent)

| Item | Qty | Avg run | Subtotal |
|---|---:|---:|---:|
| Keypads — **CES proposal, 23** (see below) | 23 | 100 ft | 2,300 ft |
| Touchscreens | 2 | 100 ft | 200 ft |
| **Shade motors (TRACED, 27)** | 27 | 110 ft | 2,970 ft |
| **Phantom screen motors (TRACED, 5)** | 5 | 145 ft | 725 ft |
| Thermostats, if wired control rather than IP `‹CHECK›` | 7 | 105 ft | 735 ft |
| **Subtotal** | | | **6,930 ft** |
| **+15 %** | | | **1,040 ft** |
| **TOTAL control bus** | | | **≈ 7,970 ft** |
| **BOXES (1,000 ft)** | | | **8 boxes** |

### Keypads — CES Plus proposal, 23 `‹ASSUMPTION›`

**There are no keypads on the drawings.** E3.0 and E4.0 are drawn with conventional `$` / `$3` / `$4` switches throughout — despite the E3.0 legend describing a Lutron seeTouch keypad. Our proposal:

| Floor | Locations | Qty |
|---|---|---:|
| **1st** | Foyer 101 (entry, multi-gang), Living 102, Family 114, Dining 113, Dining 119, Kitchen 112, Butler's 111, Mudroom, **Media 108 ×2 (entry + seating row)**, Bedroom 105, **Outdoor Living 118 (weather-rated)**, Garage 109 | **13** |
| **2nd** | Master Bedroom 216 ×2 (entry + bedside), Master Bthrm 213, Loft 207 ×2 (stair head + room), Gym 208, Bedroom 203, Bedroom 210, Bedroom 217, Laundry 212 | **10** |
| | **TOTAL** | **23** |

Plus **2 wall touchscreens** (Foyer 101, Loft 207).

`‹CHECK›` **Ten pocket doors and two concealed doors** are scheduled on A3.1 (types 18, 19, 21 and 20). **Those wall cavities are unusable for keypads, thermostats or in-wall speakers.** Verify every proposed keypad wall against A2.0/A2.2 before the engraving schedule is issued.

**And the commercial argument for Jason:** E3.0/E4.0 carry a large number of 3-way and 4-way switch legs. Multi-way switching disappears entirely on a keypad system — **that is a credit to the electrician.** Raise it with him, the same way we did on Buonocore.

---

# STEP 4 — LABOR & SERVICE

**Rates:** CES Plus labour rates and burden are not in my hands. Every rate below is `‹PRICE NEEDED›`. **What I have given you instead is the crew-day count and the basis, so the number can be argued and defended rather than accepted.**

| Line | Basis | Quantity | Rate | Extended |
|---|---|---:|---|---|
| **Shop Drawings** | Rack elevation · single-line · **23-keypad engraving schedule** · low-voltage plan overlay (**which does not exist and we are effectively authoring**) · **a sleeve and back-box schedule for the CIP first-floor deck and the grouted CMU** · a shade-pocket reconciliation drawing (27 vs 11 vs 7) · the Media 108 design set · Room 103-equivalent heat-load letter | **7 engineer-days** | `‹PRICE NEEDED›` | |
| **Permits** | 1 low-voltage permit, **Town of Jupiter** (NFIP community 125119) | 1 | `‹PRICE NEEDED›` | |
| **★ Pre-pour / pre-grout visit** | ★ **New line vs Buonocore.** Sleeves through the 7″/8″ CIP first-floor deck and the grade beams (per 15/S6); back boxes and conduit set in CMU **before grout** — *"no pipes or conduits in masonry cells containing a reinforcing bar"*; sleeves at the six driveway crossings alongside the irrigation sleeves; the dock/seawall pathway **before the seawall cap is poured** | **2 techs × 4 days = 8 tech-days** | `‹PRICE NEEDED›` | |
| **Pre-Wiring** | 71 data drops + 63 speaker runs + 23 keypads + 2 touchscreens + 12 cameras + 27 shade motors + 5 screen motors ≈ **203 terminations**, at 11′-6″ / 10′-0″ ceilings requiring lift or scaffold, across 2 floors | **2 techs × 10 days = 20 tech-days** | `‹PRICE NEEDED›` | |
| **Technician Installation (trim & final)** | Device trim, rack build, speaker install (**+1 day contingency for the T&G cypress rooms**), display mounting, **Media 108 build-out**, camera aiming, outdoor equipment, shade and screen commissioning | **2 techs × 11 days = 22 tech-days** | `‹PRICE NEEDED›` | |
| **Programming** | 23 keypads + 22 audio zones + Media 108 surround + 10 video endpoints + 12 cameras + **27 shades + 5 screens** + 7 thermostats + elevator/access/pool | **9 programmer-days** | `‹PRICE NEEDED›` | |
| **Accessories & Parts** | Back boxes, mud rings, plates, connectors, blocking hardware, **CMU-rated sleeves and fittings**, terminations, labels | **8 % of equipment** `‹ASSUMPTION›` | `‹PRICE NEEDED›` | |
| **Shipping** | Freight + inside delivery. Coastal Source burial hardware and the Media 108 loudspeakers ship separately and heavy | **3 % of equipment** `‹ASSUMPTION›` | `‹PRICE NEEDED›` | |
| **Mobilizations** | **★ 5, not 4** — pre-pour/pre-grout (1) + rough-in (1) + pre-trim verification (1) + trim (1) + commissioning/client walk (1) | **5 mobilizations** | `‹PRICE NEEDED›` | |
| **Travel / per diem** | **Jupiter, Palm Beach County.** ~85 miles / ~1.5–2 hr each way from a Miami-based crew, across ~50 crew-days — either per diem and lodging, or ~3–4 hrs/day of paid windshield time | `‹CHECK›` — depends on crew origin | `‹PRICE NEEDED›` | |

**Total field labour: 50 tech-days + 9 programmer-days + 7 engineer-days = 66 labour days across 5 mobilizations.**

*(Buonocore, for comparison: 58 labour days across 4 mobilizations. Marlin is ~14 % more labour on a house that is 13 % larger under air — but the extra mobilization and the pre-pour visit are structural to the building type, not to the size.)*

## 4.1 Why this job has five mobilizations and Buonocore had four

Buonocore was a conventional Florida house — CMU exterior, drywall-on-metal-stud interior, wood-framed floors. Our rough-in landed in one window between framing and drywall.

**Marlin does not work that way.**

| Surface | When it closes | What we lose if we miss it |
|---|---|---|
| **7″/8″ CIP first-floor deck on piles** | At the first-floor pour | Every slab penetration. Post-pour coring is governed by *"no structural member shall be cut… without the written approval of this office"* with 3″ bottom cover and a #5 @ 6″ E.W. top mat |
| **Grouted 8″ CMU walls, both floors** | At grout | Every back box and every in-wall conduit. **"No pipes or conduits are allowed in masonry cells containing a reinforcing bar"** |
| **Second-floor concrete beams and tie beams** | At the 2nd-floor pour | **The shade pockets** — and the 27-vs-11-vs-7 problem above lands exactly here |
| **The Phantom screen head cavity** (8¼″ min, cast into the lanai beam) | At the lanai pour | The screen J-boxes, which nobody has drawn |
| **The concrete driveway and pool deck** | At paving | The six irrigation-sleeve crossings — C-1 Sections A-A/B-B require saw-cutting existing pavement flush, so a post-pour crossing means cutting a brand-new driveway |
| **The new concrete seawall cap (by others)** | At the seawall pour | **The dock pathway, permanently** |
| **T&G cypress ceilings** (Dining 119 + all three outdoor rooms) | Before drywall | The five best audio positions in the house |

**That is seven hard dates, and only two of them appear on a normal construction schedule.** See GC Question 5.

---

# STEP 5 — ASSUMPTIONS, FLAGS AND RISK

## 5.1 Consolidated assumption table — ranked by dollars at risk

| Rank | Assumption | If it is wrong | Dollars at risk |
|---:|---|---|---|
| **1** | **`‹ASSUMPTION›` The lighting-control platform is Crestron** | E3.0's legend describes a **Lutron seeTouch keypad, a Lutron-style feed-through DIN-rail power panel and a motorized drapes cabinet**, and defers selection to a **"lighting designer" who does not exist on this job**. If the owner or a late-appointed lighting designer commits to Lutron HomeWorks, the **entire CES lighting, keypad, processor and programming package leaves the bid** | **★★★★★ — the largest single number in this estimate** |
| **2** | **`‹ASSUMPTION›` The shade count is 27, per the electrical** | Three consultants give three answers — **27 electrical J-boxes, 11 structural pockets, 7 architectural drapery pockets.** Sixteen motors have no pocket, and two of those have no circuit either. Resolving upward means adding pockets to a detailed concrete structure; resolving downward means the electrician has 14 orphan J-boxes | **★★★★★** |
| **3** | **`‹ASSUMPTION›` The head-end is the structural "AV" room** | Structural says AV room; electrical says a mudroom niche 35 ft away; architectural says neither exists. Wrong guess = ~1,200–1,800 ft of cable, a different enclosure type, and a rack with no cooling next to two AHUs | **★★★★★** |
| **4** | **`‹ASSUMPTION›` We get a pre-pour / pre-grout mobilization** | If we are not on site before the first-floor pour and before CMU grout, every interior pathway becomes surface raceway or a written EOR variance. **This is the single most schedule-dependent risk on the job** | **★★★★★** |
| **5** | **`‹ASSUMPTION›` Media 108 is a full CES design-build** | The room is a shell with a riser and a cove. If the client buys a soundbar and a TV instead, the biggest margin line on the job evaporates. If they buy the full room, it is the best line on the job | **★★★★★ (both directions)** |
| **6** | **`‹ASSUMPTION›` Conduit, sleeves and back boxes are the electrician's scope** | Nothing in the E-set or the S-set assigns low-voltage pathways to anyone, and the structural set forbids the easy route. ~203 device locations, 23 keypad boxes, exterior burial to the pool and dock, all in CMU and CIP concrete | **★★★★★** |
| **7** | **`‹ASSUMPTION›` TVs are supplied by the client, not CES Plus** | 10 displays including one outdoor-rated, plus whatever Media 108 becomes. If supply flips to us, equipment cost jumps materially and we take warranty and damage risk | **★★★★** |
| **8** | **`‹ASSUMPTION›` In-ceiling speakers may be cut into the T&G cypress ceilings** in Dining 119, Outdoor Kitchen 116, Outdoor Dining 117, Outdoor Living 118 | If the owner or the millworker refuses, four zones need redesign. **And note the sheet requirement: "ALL LIGHTS ON WOOD CLNG. TO HAVE BLACK TRIM & INT."** — any approved speaker must be black-trim, black-baffle | **★★★★** |
| **9** | **`‹ASSUMPTION›` We get a lockable satellite enclosure on the second floor (AC 205 or Lin 204)** | If refused, single-core topology adds **~1,800 ft of Cat6A** plus the labour to pull it, and the head-end rack has to grow | **★★★** |
| **10** | **`‹ASSUMPTION›` Camera count = 12** | No camera is drawn anywhere. Easiest line for a client to halve or double — and the mangroves and the Clusia hedge constrain where they can usefully go | **★★★** |
| **11** | **`‹ASSUMPTION›` The 5 Phantom screens are powered by others** | The Phantom cut sheet marks a J-box location in the head cavity; **no J-box and no circuit is drawn for them.** If it lands on us it is five line-voltage feeds into a cast concrete cavity | **★★★** |
| **12** | **`‹ASSUMPTION›` Data drops = 2 per TV** | Only the TV-companion ▲ is traced. 1 vs 2 per TV = ±10 drops ≈ ±1,000 ft plus terminations | **★★** |
| **13** | **`‹ASSUMPTION›` Thermostats are supplied by the mechanical contractor** | This one is well supported — **M1.0 note M says so explicitly.** Low risk, but confirm whether we integrate over IP (7 drops) or a proprietary bus (0 drops) | **★★** |
| **14** | **`‹ASSUMPTION›` Landscape lighting is NOT CES Plus scope** | **Panel A circuits 30 and 32 — "REAR LANDSCAPE LIGHTING" and "FRONT LANDSCAPE LIGHTING" — already exist.** There is no landscape lighting plan, no fixture schedule and no transformer schedule anywhere. Same trap as Buonocore's X20/X21/X22 | **★★** |
| **15** | **`‹ASSUMPTION›` Crew travels from Miami to Jupiter** | ~85 mi each way × ~50 crew-days = lodging/per diem or ~160–200 hrs of paid travel | **★★** |
| **16** | **`‹ASSUMPTION›` No gate** | No gate, operator or call box is drawn on any of the sixteen documents, despite two runs of proposed 6′ fence. If the client wants one, it is gate conduit from the house to the front line — through the exfiltration trench, the drainage runs and the propane supply | **★★** |

## 5.2 Risk register

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| **R-01** | **★ The head-end location is undecided across three disciplines** | Wrong guess costs cable, a rack rebuild, and possibly a rack in an uncooled mudroom niche beside two air handlers | **Convene a single coordination call with Borrero, UCE and Project Classic and get one location confirmed in writing before shop drawings.** Push for a real room in that central location — the structural engineer has reserved one there, even if the architectural background he was given is stale. If the mudroom niche wins, get the depth and door confirmed and issue a heat-load letter the same week |
| **R-02** | **★ Pathway scope gap in a concrete building** | ~203 low-voltage device locations, 23 keypad boxes, exterior burial to the pool and dock — in **grouted CMU where conduit in reinforced cells is forbidden**, over a **7″/8″ CIP deck with no drawn openings**. Discovered late = surface raceway in a finished house, or an EOR variance we have to pay for | **Issue a written LV pathway request to UCE, Project Classic and Jason before the first-floor pour**, listing every back box by room number, size and height, and every sleeve by location, diameter and elevation. Get it back marked up and signed. **This is the second job with this GC and still no precedent for who eats it** |
| **R-03** | **★ The shade package does not reconcile: 27 / 11 / 7** | Sixteen motors with no pocket, two of them with no circuit tag either. Resolving it after the second-floor beams are poured means surface fascia in finished rooms or structural rework | **RFI it now, in one document, addressed to Borrero with Project Classic copied.** Ask three questions: (a) are the 7 drapery pockets separate from the shade pockets? (b) do the 11 structural pockets match the 27 electrical J-boxes and if not which governs? (c) which openings get shades at all? **Ask before the 2nd-floor pour date, not after** |
| **R-04** | **Ceiling access vs speaker placement — T&G cypress in four rooms** | Dining 119 and all three covered outdoor rooms are stain-grade T&G cypress on plywood. Cutting is irreversible, and the sheet already mandates **black trim and black interior for anything in a wood ceiling** | Get speaker cut-out locations approved by the owner and the millworker **in writing at shop-drawing stage, before the T&G goes up.** Offer three fallbacks now: (a) black-trim cut-in with millworker-supplied matching rings, (b) in-wall at the perimeter, (c) linear drivers concealed in the 4″-minimum LED coves detail 4/A2.5 already specifies. **Price (a) as base, hold (b)/(c) ready** |
| **R-05** | **Seven hard close-in dates, only two of which appear on a normal schedule** | See §4.1. Missing any one of them converts pre-wire into demolition | Get Jason's CPM with **the first-floor pour, the CMU grout, the 2nd-floor pour, the lanai beam pour, the driveway pour, the seawall cap pour and the T&G ceiling install called out separately.** Not "concrete", not "drywall" |
| **R-06** | **Media 108 is undesigned and undimensioned** | Riser height not on any sheet; no screen, projector, seating, acoustics, equipment location or cooling. Every element is a decision nobody has made | **Deliver a Media 108 design package as a separate, priced deliverable early** — it converts an empty room into the highest-margin line on the job and it forces the riser-height RFI before the platform is framed |
| **R-07** | **Coastal corrosion, Exposure D, 170 mph** | Wind design is **170 mph ultimate, Exposure D, Risk Category II**, and S7 requires **hot-dip galvanised exterior steel between 0.5 and 3 miles from the ocean shoreline, and stainless (ASTM 304) inside 0.5 mile.** ★ **The set never states the site's distance to the ocean.** One outdoor TV, 4+ outdoor speaker positions, an in-ground sub, 6–8 exterior cameras, 2 outdoor WAPs and an exterior keypad are all in scope | **Determine the shoreline distance and fix the hardware spec before ordering.** Specify outdoor-rated at every exterior position with no exceptions. **Confirm the Outdoor Living 118 keypad is a weather-rated variant** — the standard part is interior-only. Add a written corrosion exclusion for any client-supplied outdoor display |
| **R-08** | **★ Flood Zone AE — every exterior enclosure has an elevation requirement** | BFE **5.00′ NAVD**; FFE **7.00′ NAVD**; front finished grade ~4.0′. C-1 Note 2: **"ALL MECHANICAL EQUIPMENT TO BE AT MIN. FFE"**, repeated at four locations. **A gate controller, network cabinet, camera power supply or landscape transformer mounted at a normal height in the front yard sits below BFE** | **Hold every exterior LV enclosure to 7.00′ NAVD — roughly 3 ft above front finished grade.** Put it on the shop drawings so the inspector sees it |
| **R-09** | **★ 1–2 inches of site settlement is predicted, and the geotech names buried utilities as at risk** | The house is on 14″ piles to 40 ft and **will not move.** Every exterior conduit, direct-burial run, camera pole base and gate assembly is on grade and **will.** Geotech: *"non-pile supported ancillary structures… including underground utilities should be designed to anticipate some potential settlement due to the organic soils present at the site"* | **Flexible/expansion transition at every conduit entry into the building.** No rigid tie of pole or pedestal bases to the structure. Prefer direct burial over rigid PVC where the run crosses the building line. **A rigid PVC conduit crossing the pile-supported building line will shear** |
| **R-10** | **Nobody has asked us for a rack heat load — and nobody has provided cooling** | Buonocore's M2.0 key note 7 obliged the engineer to size AHU-4 once our equipment was selected, which protected us. **Marlin has no such note.** If the rack lands in the mudroom niche beside AC 110, it has no cooling and no door | **Issue an unsolicited BTU/hr heat-load letter for the head-end within 2 weeks of award**, to UCE with Jason copied, covering rack, switches, amplification and the Media 108 processor at worst case. It costs an hour. Without it, a hot rack is our problem; with it, it is on record |
| **R-11** | **Landscape lighting is designed by nobody and already wired** | **Panel A circuits 30 and 32 feed "REAR LANDSCAPE LIGHTING" and "FRONT LANDSCAPE LIGHTING."** There is no landscape lighting plan, no fixture schedule, no transformer schedule — and the landscape set is **unsealed** | Write the exclusion into the proposal now: *"Landscape lighting fixtures, transformers, and low-voltage landscape wiring are excluded. CES Plus provides control integration to the landscape lighting circuits only."* Then offer the design as a paid upgrade — **the same play as Buonocore R-09** |
| **R-12** | **★ The dock and seawall pathway closes permanently** | New concrete seawall and new dock, both **by others**, on a riverfront lot. Once the seawall cap is poured and the pool deck is placed, there is no route to the water | **Get one 2″ conduit and one pull string to the dock landing into the base scope**, run during our exterior trench, whether or not the client buys dock equipment. It is the cheapest line here and the most expensive to add later |
| **R-13** | **Landscape and irrigation sets are UNSEALED and predate the current civil** | Both are dated 06/01/2026; the civil site plan was revised **8-11-26**. They contradict the civil on the dock, the seawall and five runs of proposed concrete site wall. **Any sleeve or trench coordination based on L-2.0 or IR-1.0 is being read off a superseded site plan** | Require the landscape and irrigation sets to be reissued, sealed, against the 8-11-26 civil **before** we commit to sleeve locations. Meanwhile coordinate trenching against **C-1 only** |
| **R-14** | **The six irrigation sleeves are the only planned hardscape crossings and they are not ours** | IR-1.0 shows **six 2″ Sch 40 PVC sleeves** under the driveway and entry paving. A 2″ sleeve carrying irrigation valve wire has no room for us, and we want dedicated pathway anyway | **Ask for a paired 2″ LV sleeve with sweeps at all six locations before the driveway is poured.** Trivial pre-pour, prohibitive after — and C-1 Sections A-A/B-B require saw-cutting flush, so a late crossing means cutting a brand-new driveway |
| **R-15** | **The set has documentation errors consistent with light proofreading** | Duplicate room numbers 109 and 213 · **completely divergent 2nd-floor numbering between architectural and MEP** · a Panel B that does not exist · **Panel A rated 400 A on its schedule and 300 A MLO on the riser; Panel P rated 125 A on its schedule and 100 A MLO on the riser** — a panel-to-panel contradiction on one sheet, independent of the upstream 300 A / 100 A disconnects · Panel P carrying project no. 2370.00 · "under air" stated as 5,585 / 7,103 / 8,092 · E1.0 key note 8 calling for an irrigation pump the irrigation set does not have · renovation boilerplate ("replace all existing receptacles", "EX indicates an existing outlet to remain") on a new-build set · a geotech Figure 1 titled for **a different project at 212 Seabreeze Avenue, Delray Beach** | Treat every sheet as needing verification. **Do not build a fixed-price BOM off this set without an RFI round.** Log all of it as **one consolidated, numbered RFI** so the answers come back as a record |

---

# STEP 6 — WHAT YOU MUST ASK

## 6.1 Questions for JASON (the GC) — ordered by dollars

| # | Question | Dollar consequence |
|---:|---|---|
| **1** | **Where is the AV head-end?** The structural set names a room "AV" between Media 108 and Bedroom 105 — on ground the architect has drawn as BATHRM 106 and AC 107. The electrical set shows an "A/V EQUIPMENT" niche with two dedicated circuits in the mudroom, 35 ft away, sharing a wall with two air handlers. **The architectural set has neither room.** Which one is real, and does it have a door and cooling? | Rack type, ~1,200–1,800 ft of cable, and whether we are building in a closet or a wall niche. **Largest layout decision on the job** |
| **2** | **Can we have a pre-pour / pre-grout mobilization, and will you sign a demarcation matrix before it?** We need to set sleeves in the first-floor deck and boxes in the CMU **before grout**, and the structural notes forbid conduit in reinforced cells | ~203 device locations. **Miss this window and every interior pathway becomes surface raceway or an EOR variance.** This is the number-one way to lose money on this job |
| **3** | **Who supplies the ten televisions — and what is happening in Media 108?** | Full display package in or out of our number, plus warranty and breakage. Media 108 is an empty shell with a riser and nothing else |
| **4** | **Give me these seven dates as separate line items on the CPM, not "concrete" and "drywall":** first-floor pour · CMU grout · second-floor beam pour · lanai beam pour (the Phantom screen cavity) · driveway pour · **seawall cap pour** · T&G cypress ceiling install | Missing any one converts pre-wire into demolition. **Only two of the seven appear on a standard schedule** |
| **5** | **The shade package does not reconcile — 27 electrical J-boxes, 11 structural pockets, 7 architectural drapery pockets. Which governs, and who is closing it?** | Sixteen motors currently have nowhere to live, and two of them are not on any circuit. **Must be closed before the second-floor beams are poured** |
| **6** | **Do we get a lockable satellite closet on the second floor (AC 205 or Lin 204)?** | Yes: two-switch topology as estimated. No: single-core, **+~1,800 ft of Cat6A** plus the labour, plus a bigger rack |
| **7** | **Can we add a paired 2″ LV sleeve at each of the six irrigation sleeve crossings before the driveway is poured — and one 2″ conduit with a pull string to the dock landing before the seawall cap goes in?** | Trivial pre-pour, prohibitive after. **The dock pathway closes permanently once the seawall is capped** |
| **8** | **Who powers the five Phantom motorized screens?** The Phantom cut sheet on A7.2 marks a J-box in the head cavity; no J-box and no circuit is drawn for them | Five line-voltage feeds into a cavity that is cast into the lanai beam |
| **9** | **Is there a lighting designer on this job?** E3.0 defers the lighting-control panels, drapes control and keypads to "the lighting designer" — who appears nowhere in the drawing list or the consultant list | Determines whether the platform question (Q1 to the client) is even ours to answer |
| **10** | **How far is this site from the ocean shoreline?** S7 requires hot-dip galvanised exterior steel between 0.5 and 3 miles and **stainless inside 0.5 mile** — and the set never states the distance | Every exterior mount, bracket and enclosure on the job |
| **11** | **Is there a front gate in the program?** Two runs of 6′ fence are drawn; no gate, operator or call box appears anywhere | Gate conduit from the house to the front line, across the exfiltration trench, the storm runs and the propane supply |
| **12** | **Please send the HVAC load calcs.** They were listed in the transmittal and did not arrive | It is the document a rack heat-load letter has to be written against |

## 6.2 Questions for the CLIENT (Don Perry) — ordered by dollars

| # | Question | Dollar consequence |
|---:|---|---|
| **1** | **Crestron or Lutron?** Your electrical drawings describe a Lutron-style keypad and lighting panel, and leave the selection to a lighting designer who is not on the job. CES Plus builds on Crestron. **This needs one decision from you before anything is priced** | Determines the entire lighting-control and keypad package, and the platform every other system in the house integrates with for its life |
| **2** | ★ **What do you want the Media Room to be?** Your architect has framed you a riser and a lighting cove in a 16′-4″ × 16′-7″ room — and drawn nothing else in it. No screen, no projector, no seating, no speakers, no equipment location, no acoustic treatment. **We would propose a 7.2.4 immersive room with a projector and screen, processor and amplification in the rack, and acoustic treatment** | **The single biggest decision on this job in either direction.** A designed media room is the best line in the proposal; a soundbar and a wall TV is the worst |
| **3** | **How many motorized shades, and where?** Your electrician has drawn 27 shade J-boxes, your structural engineer has formed 11 pockets, and your architect has drawn 7 drapery pockets. **Those three numbers have to become one, and the deadline is the second-floor concrete pour** | Largest quantity discrepancy in the estimate, and the one with a hard structural deadline |
| **4** | **Your formal Dining room and all three covered outdoor rooms have stained tongue-and-groove cypress ceilings, and the drawings require black trim on anything cut into them. In-ceiling speakers mean cutting that wood. Are you comfortable with that, or would you rather we use in-wall, invisible plaster-in, or drivers concealed in the LED coves your architect has already detailed?** | Affects four of the best listening rooms. **This decision must be made before the ceiling goes up, not after** |
| **5** | ★ **Do you want music, cameras and Wi-Fi at the dock?** Your new dock and seawall are being built by others. **The conduit has to be trenched before the seawall cap is poured.** We can run the pathway now for very little and leave the equipment as a later decision — or run nothing and close the option permanently | **The highest-value optional zone on a riverfront property, and the one with a hard, early deadline** |
| **6** | **Your Gym has three floor receptacles for equipment (1.2 kVA each on the panel schedule), a drapery pocket and a motorized shade — and no television outlet.** Do you want a display and audio in there? | A change order if it comes up after drywall; a line item now |
| **7** | **How many security cameras, and what do you want to see?** No cameras are on the drawings. Our proposal is 12, covering both driveway legs, all four sides, the equipment yard, the pool from two angles, the river elevation and the dock landing. **Note that the mangroves at the north-west shoreline cannot be trimmed and will block that quadrant, and the Clusia hedge on your side lines will be a solid 4 ft wall within two seasons** | Direct linear cost per camera plus PoE ports and cable. **The dock and river cameras cover sightlines the house itself cannot see** |
| **8** | **Would you like eight spare amplified audio zones pre-paid now?** At base scope you have 22 zones in use and only 2 spare. One additional 8-zone amplifier buys headroom for the dock, the front entry, the garage, the sauna and the laundry — turned on later with speakers and wire only | **Pre-paid upgrade.** Later additions without it mean a new amplifier, a rack rework, a return visit and a second programming session |
| **9** | **Sources — what do you actually watch?** Streaming boxes, cable, satellite, gaming? We have carried five sources as a placeholder | Drives the matrix size, the transmitter count and the rack depth |
| **10** | **Do you want a whole-house "away" scene that closes all 27 shades at once?** | Worth asking, because your engineer sized the shade circuits at 0.5 kVA per floor and 27 motors running together is roughly three times that. It is not unsafe, but it is worth knowing before the panel is built |

---

# STEP 7 — MARLIN vs BUONOCORE: WHERE THE SECOND JOB WITH JASON ACTUALLY SAVES MONEY

Buonocore's Step 7 compared a main house to a pool house because that was the only two-structure reading its drawings supported. **Marlin has no detached structure** — one house, one permit, one folio. So the comparison worth making here is the one that is actually live: **this is the second job with the same GC, and the question is what repeats.**

## 7.1 Side by side

| Metric | **Buonocore** (Palm Beach Gardens) | **Marlin** (Jupiter) | Source |
|---|---:|---:|---|
| Under air | 7,146 sf | **8,092 sf** | A1.0 both |
| Covered + garage + terrace | 3,709 sf | 2,282 sf | A1.0 both |
| Occupiable rooms | 40 | **38** (19 + 19) | plans |
| **Structure** | CMU + wood/metal framing, slab on grade | ★ **14″ auger-cast piles to 40 ft · 7″/8″ CIP first floor · grouted CMU both floors · 30″ wood floor trusses at 2nd** | S1–S11 |
| **TV locations (traced)** | 10 | **10** | E-sheets |
| **Keypads (traced)** | **17** | **0** — conventional switching drawn | ID-1E/2E vs E3.0/E4.0 |
| **Lighting-control channels (traced)** | **77 active / 141 positions** | **none scheduled** | E4.0 vs (absent) |
| **Shade locations (traced)** | **0** — unbounded | **27 / 11 / 7** — three conflicting counts | E3.0/E4.0, S3/S4, A2.5/A2.6 |
| **Motorized screens** | 2 outlets, Fenetex | **5 bays, Phantom Executive + Somfy LT50, fully specified** | A7.1/A7.2 |
| **Media room** | **none** | ★ **Media 108, 16′-4″ × 16′-7″, riser framed, everything else ours** | A2.0/A2.5 |
| **Elevator** | none | **Waupaca Paca-Ryde 1,000 lb, controller + LV drop traced** | A2.1 keynote HH, E1.0 |
| **HVAC systems** | 7 + dehumidifier + MAU | **7** (6 split HP + 1 minisplit, 2 heads) | M1.0 |
| **Thermostat supply** | ambiguous | ★ **explicitly the mechanical contractor's** (M1.0 note M) | M1.0 |
| **Competitor platform in the legend** | **Control 4** | **Lutron ("seeTouch")** | A2.3/ID-1E vs E3.0 |
| Audio zones proposed | 20 | **22 + a dedicated media room** | CES proposal |
| Data drops proposed | 62 | **71** | CES proposal |
| WAPs proposed | 7 | **9** | CES proposal |
| Cameras proposed | 11 | **12** | CES proposal |
| Cat6 proposed | ~8,629 ft | **~9,561 ft** | CES proposal |
| **Mobilizations** | 4 | **5** | §4.1 |
| **Labour days** | 58 | **66** | §4 |

## 7.2 What genuinely repeats from Buonocore — and what it is worth

| Repeatable item | How it carries over | Worth |
|---|---|---|
| **The RFI template and the consolidated-RFI habit** | Same architect (Borrero), same MEP engineer (UCE / Navas Pineda), same failure modes — duplicate room numbers, area-table contradictions, competitor platform in a legend, landscape lighting circuits with no landscape lighting plan. **Marlin reproduces all four.** We already know what to ask and who to ask | ~1–2 engineer-days avoided, and a materially faster answer cycle |
| **The demarcation matrix** | We drafted one for Buonocore and it is still unsigned. **Same GC. Sign it once, use it on both.** | The single cheapest risk to close on either job |
| **The heat-load letter** | We built the method on Buonocore's M2.0 key note 7. Marlin has no such note, so **we issue it unprompted** — but the letter itself is a template now | ~0.5 engineer-day |
| **Borrero's and UCE's drafting conventions** | We now know the hexagon-keynote convention, the `$`/`$3` switch symbols, the ▲ LV Ethernet outlet, the "coordinate with owner" ceiling notes. **Reading the second set took materially less time than the first** | Real, and it compounds on job three |
| **The T&G wood-ceiling conversation** | Same problem, same three fallbacks, same script for the owner and the millworker | ~1 tech-day of rework avoided if the conversation happens early |
| **The platform conversation** | Buonocore was Control4-in-the-legend; Marlin is Lutron-in-the-legend. **Same conversation, different competitor** | The largest line on both jobs |

## 7.3 What does NOT repeat — be honest about this before you price it as "another Borrero house"

1. **Marlin is a pile-supported concrete building. Buonocore was not.** The 7″/8″ CIP first-floor deck, grouted CMU on both floors, and the explicit prohibition on conduit in reinforced cells mean **an extra mobilization and a pre-pour discipline that Buonocore never required.** Nothing about that repeats.
2. **Buonocore's E4.0 lighting-control load schedule was the best data in that set. Marlin has no equivalent sheet at all.** The channel-by-channel reconciliation that anchored the Buonocore estimate cannot be performed here — the lighting scope has to be quantified from the panel schedules and the fixture plans instead, which is slower and less certain.
3. **Buonocore's keypad count was traced (17). Marlin's is a pure CES proposal (23).** That is 23 device locations, 23 engravings and 2,300 ft of control cable with no drawing basis whatsoever.
4. **The shade problem inverts.** Buonocore's risk was *"no count exists and I refuse to invent one."* Marlin's risk is *"three counts exist and they disagree."* The second problem is more tractable but it has a **hard structural deadline** the first one did not.
5. **Marlin has a media room and Buonocore did not.** That is the biggest single line of new scope — and it is new design work, not repeated work.
6. **Marlin is a riverfront lot with a new seawall, a new dock, protected mangroves and predicted site settlement.** Buonocore had a lake at the rear and nothing else. **The exterior scope on Marlin is a different job**, with its own trench sequencing, its own flood-elevation rules for enclosures, and a permanent deadline at the seawall pour.
7. **Jupiter, not Palm Beach Gardens.** Different municipality, different low-voltage permit desk, and ~15 miles further from a Miami-based crew.

## 7.4 The honest multiplier

**If someone tells you Marlin is "another Buonocore plus 13 %," they are reading square footage and nothing else.**

On labour, Marlin runs **66 days against Buonocore's 58 — about 1.14×.** But the composition is different: **one extra mobilization, a pre-pour visit that has no Buonocore equivalent, and a media room build-out.** Against that, the second-time-through savings are real but modest — call it **1–2 engineer-days and a faster RFI cycle**, concentrated entirely in the paperwork, not in the field.

**Where the two jobs genuinely share money is procurement and the GC relationship, not construction:** one purchasing conversation with the same vendors, one demarcation matrix signed once, and one set of Borrero/UCE conventions we no longer have to learn. **Everything in the field is priced from scratch.**

---

# EXECUTIVE SUMMARY — ONE PAGE

## What was reviewed
Sixteen files, **138 sheets and pages**, covering architecture, structure, civil, MEP, landscape, irrigation, survey, geotechnical, energy and product approvals for **965 Marlin Drive, Jupiter FL 33458** — the Perry residence, a 2-story custom home on a 17,611 sf Loxahatchee riverfront lot, permit set issued **17–18 August 2026**.

## Five things that change the shape of this bid

1. **Three disciplines disagree about where our head-end goes, and the architect doesn't know it exists.** Structural (S1/S2) names a room "AV" on ground the architect draws as a bathroom and a mechanical closet; electrical shows an "A/V EQUIPMENT" niche in the mudroom 35 ft away with two dedicated circuits; architectural has neither room. The riser already grounds and conduits "to the A/V rack." **Resolve before pricing a rack.**
2. **There is no AV or low-voltage design.** The architect's entire low-voltage instruction is three lines on both RCPs: *"coordinate USB outlets with owner / coordinate speaker locations with owner / coordinate low voltage with owner."* Zero speakers, WAPs, cameras, keypads or standalone data drops in 138 sheets. **~70 % of the BOM below is a CES Plus proposal and is tagged as one.**
3. **The drawings describe a Lutron system and then draw conventional switches.** E3.0's legend specifies a *seeTouch* keypad, a feed-through DIN-rail lighting panel and a motorized drapes cabinet — then defers selection to a **"lighting designer" who is not on this job** — and both lighting plans are drawn with `$` and `$3` switches. **There is no lighting-control load schedule at all**, so Buonocore's channel reconciliation cannot be repeated here.
4. **The shade package does not reconcile: 27 electrical J-boxes, 11 structural pockets, 7 architectural drapery pockets.** Sixteen motors have nowhere to live, and two of them have no circuit either. **This closes at the second-floor concrete pour or it doesn't close.**
5. **This is a pile-supported concrete building, and it needs an extra mobilization.** 14″ auger-cast piles to 40 ft, a 7″/8″ CIP first-floor deck with no drawn openings, grouted CMU on both floors, and a written prohibition on conduit in reinforced cells. **We need to be on site before the pour and before the grout.**

## Numbers

| | |
|---|---|
| **Total equipment** | `‹PRICE NEEDED›` — 48 BOM lines |
| **Total labour** | **66 labour days** — 50 tech-days + 9 programmer-days + 7 engineer-days, across **5 mobilizations**. Rates `‹PRICE NEEDED›` |
| **Conditioned area** | **8,092 sf** (A1.0 Building Areas — *not* the 5,585 in the code block, *not* the 7,103 in the panel schedules) |
| **Glazing** | **1,980.9 sf** (Form R405) across **85 windows** and **8 sliding-glass openings 8′-8″ to 14′-0″ wide × 9′-0″ to 10′-0″ tall** |

**Traced quantities you can rely on:** 10 TV outlets, each with a companion LV Ethernet drop · 2 dedicated A/V equipment circuits (G-25, G-27) · 1 security-system circuit and alarm panel (G-29) · **27 motorized-shade J-boxes** on two 20 A circuits (2 of them untagged for circuit) · **5 Phantom Executive motorized screens with Somfy LT50 motors** · **11 structural shade pockets** · **7 architectural drapery pockets** · 2 LED-driver J-boxes · doorbell + chime · garage-door-opener LV control with 2 conduit stubs · elevator controller with an LV Ethernet drop · 7 HVAC systems, thermostats explicitly by the mechanical contractor · 600 A service, 48 kW Generac, 200 A ATS · telecomm utility cabinet with 2 × 1″ NMC and a #6 ground to the A/V rack · ceiling heights annotated room by room.

**Proposed quantities (no drawing basis):** 22 audio zones + a 7.2.4 media room · 23 keypads · 2 touchscreens · 71 data drops · 96 switch ports · 9 WAPs · 12 cameras · ~9,561 ft Cat6A · ~7,707 ft speaker wire · ~7,716 ft control bus.

## The three numbers most likely to change

1. **The lighting-control platform.** If Lutron HomeWorks is a live commitment rather than legacy legend text, the CES keypad, panel, processor and programming package leaves the bid entirely. **Yes/no question, largest dollar consequence, and it should be answered before anything is priced.**
2. **The shade count — 27, 11 or 7.** Three consultants, three answers, and a hard deadline at the second-floor pour. Sixteen motors currently have no pocket.
3. **Media 108.** An empty 16′-4″ × 16′-7″ room with a framed riser and a lighting cove, and nothing else drawn in it. A full CES design-build is the highest-margin line on this job; a wall TV and a soundbar is the lowest. **It is entirely a client decision and nobody has asked them.**

## What I need before this becomes a quote

Buy prices for every `‹PRICE NEEDED›` line · the platform decision (Crestron or Lutron) · the head-end location confirmed in writing by all three consultants · the shade count reconciled to one number · the Media 108 program from the client · the demarcation matrix signed by Jason — **the same one drafted for Buonocore, still unsigned** · the missing HVAC load calcs · and the site's distance to the ocean shoreline, which decides every exterior mount on the job.

**And two things we should issue out, unprompted, within two weeks of award:**
1. **A BTU/hr heat-load letter for the head-end**, to UCE with Jason copied. Buonocore's engineer asked for one on a sealed sheet; **Marlin's has not, and there is no cooling drawn for a rack.** It costs an hour and it protects us completely.
2. **A one-page pathway request** — every back box by room, size and height; every sleeve by location, diameter and elevation; the six paired driveway sleeves; and one 2″ conduit with a pull string to the dock landing. **Issue it before the first-floor pour, not after.**

---

*Prepared as a redline draft for CES Plus technical review. Nothing in this document has been carried over from Buonocore or any other CES Plus project. Every quantity is either traced to a named sheet or tagged as a CES Plus assumption. No pricing has been invented.*

*Every traced count in this document was made by rendering the sheets at 300–600 dpi and reading them tile by tile, then re-checked in a second independent pass against the original PDFs. That second pass corrected the shade J-box count from 25 to 27 (13 on E3.0, of which 2 carry no circuit tag; 14 on E4.0), established that the riser rates Panel A and Panel P themselves at 300 A and 100 A against 400 A and 125 A on their schedules, and located the structural "AV" room on ground the architect draws as BATHRM 106 and AC 107. The counts most worth a third look before pricing are the 27 shade J-boxes and the 12-camera proposal.*
