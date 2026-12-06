# ZIGGURAT — Reconciliation against the R24 Electrical Set
**Source:** `11508ZIGGURATELECTRICAL_R24.pdf` — 83 sheets, GMP set dated 09-17-25
**Project:** Ziggurat · Client: Coconut Grove Condo, LLC · 121 Alhambra Plaza, Coral Gables FL
**Architect:** Oppenheim Architecture · MEP: MG Engineering · Structural: Bliss Nyitray
**Analysis:** 13 Aug 2026

---

## 1. The headline

The electrical set finally tells us the size of the building. It is **much bigger than anything CES has priced.**

| Scope | What the electrical set shows | What CES has priced | What CES has costed |
|---|---|---|---|
| **Residential units** | **18 units**, 39,686 sq ft | **4 units** | 3 units + SO-00959 |
| **Retail** | **12 spaces, 33,075 sq ft** | none | none |
| **Office** | **Levels 2–6**, ~91,000 sq ft | none | none |
| Amenities (pool, deck, breezeway) | Level 3 pool, Level 1 breezeway, terraces | none | none |
| Parking / valet / basement | ~53,000 sq ft basement | none | none |

**CES has priced 4 of 18 residential units and none of the retail, office or amenity scope.**

The unit count is confirmed twice over: the load summary on E-701 states **"TOTAL NO. OF UNITS — 18"**, and exactly 18 distinct `UNIT xxx` labels appear across the set.

---

## 2. The full unit schedule — from the enlarged plans

| Sheet | Unit | Level | Area (sq ft) | In the CES deck? | Costed in the workbook? |
|---|---|---|---:|---|---|
| E-301 | 201 | 2 | 1,288.00 | — | — |
| E-302 | 202 | 2 | 1,555.00 | — | — |
| E-303 | 203 | 2 | 1,770.00 | — | — |
| E-304 | 204 | 2 | 2,133.00 | — | — |
| E-305 | 205 | 2 | 1,791.00 | — | — |
| E-306 | 206 | 2 | 1,806.25 | — | — |
| **E-307** | **207** | 2 | **2,501.00** | ✅ $211,617 – $285,449 | ⚠️ probably SO-00959 |
| E-308 | 208 | 2 | 1,891.50 | — | — |
| **E-309** | **209** | 2 | **2,421.00** | ✅ $197,663 – $232,045 | ❌ |
| E-310 | 210 | 2 | 3,207.00 | — | — |
| *(no enlarged plan)* | 301 | 3 | 1,287.75 | — | — |
| *(no enlarged plan)* | 305 | 3 | 1,791.00 | — | — |
| *(no enlarged plan)* | 306 | 3 | 1,806.25 | — | — |
| *(no enlarged plan)* | 307 | 3 | 2,501.00 | — | — |
| *(no enlarged plan)* | 308 | 3 | 1,891.50 | — | — |
| **E-313** | **PH-A** | PH | **4,591.75** | ✅ $239,353 – $327,565 | ✅ lighting + audio |
| **E-311** | **PH-B** | PH | **1,554.50** | ✅ $176,456 – $212,075 | ✅ lighting only |
| E-312 | **PH-C** | PH | 3,898.50 | ❌ **never priced** | ✅ lighting $36,890 |
| | **TOTAL** | | **39,686** | 4 of 18 | |

### The most useful thing on this page

**Level 3 repeats Level 2 exactly.** The areas match to the square foot:

| Level 3 unit | Area | = Level 2 unit | Area |
|---|---:|---|---:|
| 301 | 1,287.75 | 201 | 1,288.00 |
| 305 | 1,791.00 | 205 | 1,791.00 |
| 306 | 1,806.25 | 206 | 1,806.25 |
| **307** | **2,501.00** | **207** | **2,501.00** |
| 308 | 1,891.50 | 208 | 1,891.50 |

**Unit 307 is the same layout as Unit 207 — which is already fully designed and priced.** That's a second unit we can sell with zero incremental design cost, and it's the repetition that protects the labour curve. Five of the fourteen unpriced units are repeats of layouts we have already drawn.

---

## 3. What the rest of the building is worth

The deck gives us four priced units and the electrical set gives us the areas. That's enough to fit a real model rather than guess.

Price behaves as **a fixed head-end cost plus a variable per-square-foot cost** — which is exactly what you'd expect, because the processor, rack, amplifier and programming don't scale with floor area.

| Model | Fixed | Variable | Fit |
|---|---:|---:|---:|
| **Base options** | $151,893 | $19.65 / sq ft | **R² = 0.924** |
| **Full options** | $162,092 | $36.93 / sq ft | R² = 0.828 |

Back-check against the four known units (base model): PH-A +1.2%, PH-B +3.4%, 207 −5.0%, 209 +0.9%. That is a tight fit.

### Applied to all 18 units

| | Base options | Full options |
|---|---:|---:|
| All 18 residential units | **$3,513,995** | **$4,383,314** |
| Already quoted (4 units) | $825,089 | $1,057,134 |
| **Unquoted residential opportunity (14 units)** | **$2,688,906** | **$3,326,180** |

### The biggest single unquoted units

| Unit | Area | Modelled base | Modelled full |
|---|---:|---:|---:|
| PH-C | 3,898.50 | $228,508 | $306,069 |
| 210 | 3,207.00 | $214,918 | $280,531 |
| 307 *(= 207 layout)* | 2,501.00 | $201,043 | $254,457 |
| 204 | 2,133.00 | $193,811 | $240,867 |
| 208 / 308 | 1,891.50 | $189,065 each | $231,948 each |

`‹NOTE›` This is a **parametric estimate for pipeline sizing, not a quote.** Each unit still needs its own takeoff. But it tells you the shape of the prize: the four units already quoted are roughly **24% of the residential opportunity.**

And retail, office and amenities sit entirely outside that number.

---

## 4. A technical red flag the plans expose

Now that we have real areas, the dimming provision in the quotes doesn't hold together.

| Package | Area | Dimming channels quoted | sq ft per channel | Keypads | sq ft per keypad |
|---|---:|---:|---:|---:|---:|
| **SO-00959** (probably 207) | 2,501 | **128** | **20** | 30 | 83 |
| PH-A | 4,591.75 | 80 | **57** | 28 | 164 |
| PH-B | 1,554.50 | 48 | 32 | 15 | 104 |
| PH-C | 3,898.50 | 64 | **61** | 30 | 130 |

**PH-A is the largest unit in the building — 4,592 sq ft — and carries 80 dimming channels. A 2,501 sq ft unit carries 128.** That's three times the density in a unit less than half the size.

Both cannot be right. Either:
- **SO-00959 is heavily over-provisioned** (and there's cost to take out), or
- **PH-A and PH-C are materially under-provisioned** (and there's scope — and cost — missing).

If every unit were built to the SO-00959 density, PH-A would need **30 modules instead of 10** and PH-C **25 instead of 8**. At $790 + $45 per module that is roughly **$16,700 of hardware missing from PH-A** and **$14,200 from PH-C**, before labour.

`‹ACTION›` Count the actual dimmed circuits per unit off sheets **E-311, E-312, E-313** and reconcile. This is the single highest-value check available now that we have the plans, and it cuts both ways — it may be cost to remove, not just cost to add.

---

## 5. The scope demarcation problem the electrical set creates

**The base-building electrical design already includes a complete lighting control system.** Sheets E-001 and E-003 specify:

- **Dimming panels (`DP`)** with homeruns to designated panelboards, and 3∅ 4-wire dimming panels including an emergency variant (`DEM`)
- **Ceiling-mounted dual-technology occupancy sensors (`OC`)** and **vacancy sensors (`VS`)**
- **Remote control stations (`CS`, `CS1`)**, dimmer switches (`D`), remote control switches
- **Electronic programmable time clocks (`TC`)**
- **Stand-alone wall-box dimming systems**
- Photocell daylight-responsive dimming
- A full **LIGHTING CONTROL NARRATIVE** written to the **2023 Florida Energy Conservation Code**, with prescribed behaviour per room type (auto-off within 20 minutes, on/50%/off, daylight response, egress lights on fire alarm)

**This is not a coordination detail — it is the same scope CES is selling.**

`‹CRITICAL›` Settle in writing, before anything else is priced:
1. In the residential units, does **Crestron replace** the specified dimming panels and sensors, or **layer on top of them**?
2. If Crestron replaces them, is the electrical contractor's price being **credited back** to the developer — or are they being paid for control that we then supply again?
3. Who carries **code compliance** for the Florida Energy Conservation Code control requirements in the units — us or the EC?
4. Who supplies the **occupancy and vacancy sensors** shown on the electrical plans?

This is the "$21,000 of permits billed four times" problem in a much larger form. Somebody is being paid twice, or nobody is carrying a required scope.

### One thing that does check out

The unit fixtures on E-003 (LITON `LH99ICA` downlights, `LCMPD5R` surface, TGS vanity) are all specified **ELV dimming**; garage, stair, exterior and utility fixtures are **0-10V**.

CES quoted **CLX-2DIMU8 universal dimmers** (which handle ELV) for the units and **CLX-2DIMFLV8 0-10V** modules for the 0-10V loads. **The module selection is correct against the fixture schedule.** Good.

---

## 6. Scope that has never been touched

| Scope | Evidence in the set | Status |
|---|---|---|
| **Retail — 12 spaces, 33,075 sq ft** | E-701 load summary: Retail #104 (3,645 sf), #105 (1,032), #106 (1,921), #107 (3,428), #108 (908), #109 (2,551), #113 (2,845), #114 (404), #115 (343), #116 (5,627), #126 (5,769), #127 (4,602). Sized at 50 W/sq ft. | No AV price. No AV cost. Not in the deck. |
| **Office — Levels 2 to 6** | E-102B, E-103B, E-104, E-105, E-106 (lighting); E-202B, E-203B, E-204B, E-205, E-206 (power). Level 2 ≈21,056 sf, L3 ≈18,868 sf, L4 ≈17,319 sf, L5 ≈16,100 sf. | No AV price. No AV cost. **Note sheet E-... calls out office shell as tenant-improvement scope.** |
| **Pool / amenity deck** | E-812 "Level 3 Normal Photometrics Residential Pool"; pool deck plan referenced on E-001 | No AV price. No AV cost. |
| **Level 1 breezeway** | E-806, E-807, E-808 breezeway photometrics | No AV price. No AV cost. |
| **Basement / valet parking** | E-010 basement conduit layout, E-100A/B, E-200A/B; ~52,988 sf | No AV price. No AV cost. |
| **Telecom / BDA risers** | E-603 telecom riser, E-604 BDA riser | **Confirms a DAS/BDA scope exists.** Who owns it? |

`‹OPPORTUNITY›` The **E-603 telecom riser and E-604 BDA riser** are the drawings that decide the network and in-building cellular scope. That is the boundary I flagged for tomorrow's meeting — "who owns the switches, the WAPs, the controller." **The answer is on those two sheets.** Read them before conceding anything to the internet vendor.

---

## 7. What this changes about the meeting

1. **The project is roughly 4× larger than what's been quoted.** Four of eighteen units, and none of the retail, office or amenity scope.
2. **Unit 307 is a free win** — identical layout to 207, already designed, already priced.
3. **PH-C is drawn (E-312) and costed ($36,890) but has never been priced to the client.** It's the largest unquoted unit at $228K–$306K.
4. **The dimming density is inconsistent** across the four packages by a factor of three. Resolve it before any of these numbers are committed.
5. **The base-building electrical already carries a lighting control system.** Until that demarcation is signed, we don't know whether we're adding scope or duplicating it.

---

## 8. Still outstanding

| # | Item | Why |
|---|---|---|
| 1 | **Confirm SO-00959 = Unit 207** | The $285,448.85 deck price vs the $285,000 "current bid" is a $449 gap. Everything commercial hangs on this. |
| 2 | **Circuit count per unit off E-311 / E-312 / E-313** | To settle the dimming-density question. Needs a proper takeoff pass on the vector sheets. |
| 3 | **Signed lighting-control demarcation with the EC** | Base building already specifies dimming panels and sensors. |
| 4 | **E-603 telecom riser and E-604 BDA riser** | Decides network and DAS ownership. |
| 5 | **Architectural set** | The electrical set gives areas and devices; it does not give amenity program, retail demise or FF&E split. |
| 6 | **Shade schedule** | Window treatment is still $347,190 quoted against no BOM. Nothing in the electrical set addresses it. |
| 7 | **Confirm Unit 206 area** | The enlarged plan shows both 2,197 and 1,806.25 sq ft. I used 1,806.25 (it matches Unit 306). Worth a check. |
