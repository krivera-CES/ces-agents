# ZIGGURAT — CES Deck vs Cost Workbook
**Deck:** `Ziggurat CES.pdf.pdf` — 42 pages, dated **24 Apr 2026**, staged from `/Users/karenrstyle/Desktop/ZIGGURAT`
**Workbook:** Google Sheet "Ziggurat" (apipe@ces.plus), read 12 Aug 2026
**Date of analysis:** 13 Aug 2026

---

## 1. First, the answer on the plans

**There is no plan set in the folder.** It contains one file — the CES deck — plus a zip of the same thing.

The plans *do* exist, but only **inside the deck**, as marked-up device drawings on 12 pages. Each is a raster image at roughly **850 × 590 pixels per apartment**. That's enough to read the layout and the device legend; it is **not enough to count symbols reliably**. A full-project takeoff cannot be built from these.

### The plan pages in the deck

| Page | Unit | Discipline | Drawings |
|---|---|---|---|
| 12 | PH-A | Lighting Control | 2 (Full Home / Common+Primary) |
| 14 | PH-A | Window Treatment | 1 |
| 16 | PH-A | Audio | 2 (Ultimate / Visible) |
| 20, 22, 24 | PH-B | Lighting / Shades / Audio | 2, 1, 2 |
| 28, 30, 32 | UNIT 207 | Lighting / Shades / Audio | 2, 1, 2 |
| 36, 38, 40 | UNIT 209 | Lighting / Shades / Audio | 2, 1, 2 |

Each drawing is titled `UNIT [x] – FLOOR PLAN`, carries a **DEVICE LEGEND** and a **KEY PLAN** inset showing the unit's position in the floor plate. The key plan proves a full building floor plate exists in the source CAD — we just don't have it.

**Device legend as printed:** lighting keypad · lighting keypad (sleep) · keyless/modular switch · shade motor · occupancy sensor · existing lighting loop · added lighting loop · deleted lighting loop · wireless repeater. The audio plans carry a longer legend (~14 device types).

### What I *could* count

The shade-motor marker is a single distinct teal symbol and sparse enough to segment by colour on the native image. **PH-B was verified by eye — 7 — and the automated count agreed exactly.**

| Unit | Shade motors | Deck price | $ per shade position | Confidence |
|---|---:|---:|---:|---|
| PH-A | 14 | $110,473.60 | $7,891 | Medium |
| PH-B | **7** | $66,346.40 | $9,478 | **High — verified by eye** |
| UNIT 207 | 9 | $82,003.93 | $9,111 | Medium |
| UNIT 209 | 9 | $88,366.00 | $9,818 | Medium |
| **TOTAL** | **39** | **$347,189.93** | **$8,902** | |

`‹FLAG›` **$8,902 per shade position is high** for a motorised roller shade. Either the count is understated — a sheer *and* a blackout on the same window may sit under one marker — or the price carries very heavy margin. Either way it needs a real shade schedule behind it.

Lighting keypads and audio devices **cannot** be counted at this resolution. I tried; the results were internally inconsistent (the lesser audio option returned more symbols than the greater one), which is the signature of a bad measurement. I'm not going to hand you numbers I can't defend.

---

## 2. What the deck actually is

A **client-facing pricing deck** covering **four units**, each with three categories, most with two price options:

| Unit | Lighting — Common + Primary | Lighting — Full Home | Window Treatment | Audio — Visible | Audio — Ultimate |
|---|---:|---:|---:|---:|---:|
| **PH-A** | $61,073.05 | $78,284.15 | $110,473.60 | $67,806 | $138,807 |
| **PH-B** | $51,880.03 | $56,012.21 | $66,346.40 | $58,230 | $89,716 |
| **UNIT 207** | $59,663.13 | $71,944.92 | $82,003.93 | $69,950 | $131,500 |
| **UNIT 209** | $49,753.60 | $55,049.35 | $88,366.00 | $59,543 | $88,630 |

### Unit totals

| Unit | Base options | Full options | Spread |
|---|---:|---:|---:|
| PH-A | $239,352.65 | $327,564.75 | $88,212.10 |
| PH-B | $176,456.43 | $212,074.61 | $35,618.18 |
| UNIT 207 | $211,617.06 | $285,448.85 | $73,831.79 |
| UNIT 209 | $197,662.60 | $232,045.35 | $34,382.75 |
| **ALL FOUR** | **$825,088.74** | **$1,057,133.56** | **$232,044.82** |

---

## 3. The headline — and a correction to my earlier read

### First, the correction

Yesterday I flagged that PH-A / PH-B / PH-C sit at **0% markup** and warned they might have gone out at zero margin. **That flag is withdrawn.** The PH sheets are internal *cost* builds; the **deck carries the sell prices**, and where both exist the margins are healthy:

| Unit | Category | Cost | Deck base | Margin | Deck full | Margin |
|---|---|---:|---:|---:|---:|---:|
| PH-A | Lighting | $38,210 | $61,073.05 | **37.4%** | $78,284.15 | **51.2%** |
| PH-A | Audio | $46,170 | $67,806 | **31.9%** | $138,807 | **66.7%** |
| PH-B | Lighting | $30,435 | $51,880.03 | **41.3%** | $56,012.21 | **45.7%** |

Good margins. Better than the 25.71% blended margin on SO-00959.

### Now the actual problem

**Only $114,815 of cost sits behind $825,088.74–$1,057,133.56 of quoted work.**

| | Base options | Full options |
|---|---:|---:|
| Quoted to the client | $825,088.74 | $1,057,133.56 |
| Cost build that exists | $114,815 | $114,815 |
| **Quoted with NO cost build** | **$644,329.66** | **$784,030.20** |
| **as % of the quote** | **78.1%** | **74.2%** |

Line by line, here is what has been priced with nothing behind it:

| Unit | Category | Quoted | Cost build |
|---|---|---:|---|
| PH-A | Window Treatment | $110,473.60 | **NONE** |
| PH-B | Window Treatment | $66,346.40 | **NONE** |
| PH-B | Audio | $58,230 – $89,716 | **NONE** |
| UNIT 207 | Lighting | $59,663.13 – $71,944.92 | **NONE** |
| UNIT 207 | Window Treatment | $82,003.93 | **NONE** |
| UNIT 207 | Audio | $69,950 – $131,500 | **NONE** |
| UNIT 209 | Lighting | $49,753.60 – $55,049.35 | **NONE** |
| UNIT 209 | Window Treatment | $88,366.00 | **NONE** |
| UNIT 209 | Audio | $59,543 – $88,630 | **NONE** |

**Window treatment alone is $347,189.93 across four units with zero costed BOM anywhere.** The only shade cost in the entire workbook is SO-00959's single unbroken `Crestron Shades & Track — $26,000` line.

---

## 4. Scope mismatch between the deck and the workbook

| | In the deck | In the workbook |
|---|---|---|
| PH-A | ✅ all three categories | ⚠️ lighting + audio only, no shades |
| PH-B | ✅ all three categories | ⚠️ lighting only |
| **PH-C** | ❌ **not in the deck at all** | ✅ lighting $36,890 |
| **UNIT 207** | ✅ all three categories | ❌ **no cost build** |
| **UNIT 209** | ✅ all three categories | ❌ **no cost build** |
| SO-00959 | not identified as any unit | ✅ cost $191,540 / quote $275,000.07 |

**PH-C has been costed but never priced. UNIT 207 and UNIT 209 have been priced but never costed.** Those are opposite failures of the same missing link.

---

## 5. A hypothesis worth testing before the next client conversation

| | |
|---|---:|
| UNIT 207, full option, in the April deck | **$285,448.85** |
| "Current bid" written into the workbook (`Option 2!E96`) | **$285,000.00** |
| Difference | **$448.85** |

A $449 gap on a $285,000 number is unlikely to be coincidence. **SO-00959 is probably UNIT 207.**

If that's right, the implied margins against the April deck price are:

| Section | Cost | Deck price | Implied margin |
|---|---:|---:|---:|
| Lighting | $24,525 | $71,944.92 | 65.9% |
| Shades | $30,675 | $82,003.93 | 62.6% |
| Audio | $36,295 | $131,500.00 | 72.4% |
| **Whole package** | **$191,540** | **$285,448.85** | **32.9%** |

And it means **Option 1 at $275,000.07 is $10,448.78 below the price already presented to the client in April.** That reinforces yesterday's conclusion — hold the $285,000 — and gives you the reason why: it isn't a negotiating position, it's the number already on the table.

`‹ACTION›` Confirm with apipe@ces.plus whether SO-00959 = UNIT 207 before tomorrow's follow-up. Everything downstream depends on it.

---

## 6. What a full-project takeoff still needs

The deck covers **four apartments**. The project is "all the AV of the Ziggurat — public areas, retail, apartment units, common areas and amenities." Those remaining scopes have **never been drawn, never been priced, and never been costed.**

Ranked by what unblocks the most:

| # | Item | Format | Why |
|---|---|---|---|
| 1 | **The native AV / lighting plan set** | **Vector PDF or DWG** | The deck plans are 850 × 590 rasters. This is the single blocker on any real count. |
| 2 | **Full architectural floor plates, all levels** | PDF or DWG | Public areas, corridors, parking, roof have never been drawn for AV. |
| 3 | **Unit schedule — count and mix by type** | XLSX | The building number is unit-count × per-unit package. Without it we have four apartments, not a project. |
| 4 | Typical / repeating unit layouts | PDF or DWG | Repetition is the labour curve. How many distinct layouts exist? |
| 5 | Amenity program with areas | PDF | Pool deck, gym, lounge, screening room — all unpriced. |
| 6 | Retail demise plan | PDF | To set the landlord/tenant demarcation. |
| 7 | **The shade schedule behind $347,189.93** | XLSX or PDF | Largest uncosted line. Count, sizes, fabric, sheer vs blackout, track lengths. |
| 8 | Cost build for UNIT 207 and UNIT 209 | XLSX | Priced to the client with nothing behind them. |
| 9 | Written confirmation of what SO-00959 covers | — | Determines whether $275,000 is a unit or the project. |
| 10 | MEP low-voltage drawings | PDF or DWG | To settle conduit/pathway demarcation with the electrical vendor. |
| 11 | Construction schedule / floor cycle | PDF | Drives rough-in and trim mobilisation and the vendor payment timeline. |

Items 1–3 are the ones that matter. **Send me the vector plan set and the unit schedule and I can produce the full device count and takeoff for the building.**

The takeoff template is already built and waiting — `TakeoffTemplate` tab in the accompanying workbook, structured to the deck's own device legend, with the 39 shade motors already filled in.
