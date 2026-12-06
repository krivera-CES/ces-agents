# ZIGGURAT — Margin Analysis, SO-00959
**Source:** Google Sheet "Ziggurat" (owner apipe@ces.plus), read 12 Aug 2026, last modified 12 Aug 2026 20:21 UTC
**Sheets analysed:** `SO-00959- Option 1` · `SO-00959 - Compras` · `Option 2` · `Ziggurat PH - A` · `Ziggurat PH - B` · `Ziggurat PH - C`
**Analyst note:** every figure below is traced to a cell. Where I derive something, the arithmetic is shown.

---

## 1. Headline

| | Option 1 | Option 2 | Δ (Opt2 − Opt1) |
|---|---:|---:|---:|
| Equipment + labor sell (pre-tax) | $257,828.10 | $253,734.50 | −$4,093.60 |
| Total cost | $191,540.00 | $191,184.00 | −$356.00 |
| **Gross profit (pre-tax basis)** | **$66,288.10** | **$62,550.50** | **−$3,737.60** |
| Blended gross margin | 25.71% | 24.65% | −1.06 pt |
| Sales tax 7% (excl. permits + shipping) | $17,247.97 | $16,961.41 | −$286.56 |
| "Ajuste" | −$76.00 | — | +$76.00 |
| **Total quote (tax-inclusive)** | **$275,000.07** | **$270,695.91** | **−$4,304.16** |
| **Profit after tax pass-through** | **$66,212.10** | **$62,550.50** | **−$3,661.60** |
| Profit ÷ total quote | 24.08% | 23.11% | |

**Current bid on the table: $285,000** (noted in `Option 2!E96`).

### The three things that matter

1. **Option 1 beats Option 2 on both axes.** It's $4,304 more expensive to the client *and* $3,662 more profitable to us. Option 2 is not a "better deal for them, worse for us" trade — it's simply a lower price with lower profit. There is no commercial reason to lead with it.
2. **Both options are priced below the $285,000 bid already on the table.** Holding $285,000 with Option 1's cost base yields **$75,562.81** profit at **28.29%** margin — **$9,350.71 more than Option 1 as written.** Unless the client has already negotiated us down, we are discounting ourselves.
3. **The three penthouse sheets (PH-A, PH-B, PH-C) carry 0% markup.** $151,705 of cost is sitting in the workbook with **zero margin applied.** At Option 1's blended 25.71% that is **$52,501 of profit not yet in the model**; at a flat 30% it is **$65,016.**

---

## 2. Where the profit actually comes from — Option 1

| Section | Cost | Sell | Profit | Margin | % of sell | % of profit |
|---|---:|---:|---:|---:|---:|---:|
| Lighting & Automation (Crestron) | $24,525 | $34,975.10 | $10,450.10 | 29.9% | 13.6% | **15.8%** |
| Pre-Wire TV / Bracket / AP | $3,296 | $4,390.80 | $1,094.80 | 24.9% | 1.7% | 1.7% |
| Networking / CCTV / Access (Ubiquiti) | $9,349 | $11,687.00 | $2,338.00 | 20.0% | 4.5% | 3.5% |
| Video — Media Room | $4,800 | $6,000.00 | $1,200.00 | 20.0% | 2.3% | 1.8% |
| Audio | $36,295 | $45,369.30 | $9,074.30 | 20.0% | 17.6% | 13.7% |
| Crestron Shades | $30,675 | $38,344.00 | $7,669.00 | 20.0% | 14.9% | 11.6% |
| **Labor & Material** | **$82,600** | **$117,061.90** | **$34,461.90** | **29.4%** | **45.4%** | **52.0%** |
| **TOTAL** | **$191,540** | **$257,828.10** | **$66,288.10** | **25.71%** | 100% | 100% |

### Read this carefully

- **Labor is the business.** 45.4% of revenue and **52.0% of profit** comes from Pre-Wiring, Technician-Installation, Programming, Shop Drawings, Permits and Shipping. Equipment resale is the smaller half.
- **Labor + Crestron lighting = 67.8% of all profit** on $107,125 of cost. Everything else — audio, shades, networking, video — is 20%-margin box-moving.
- **Crestron Shades are the third-largest revenue line ($38,344) at only 20% margin.** $30,675 of that is a single lump line, *"Crestron Shades & Track – $26,000"*, with no breakdown. That line alone is 13.6% of total cost. It is the least verifiable number in the quote and the easiest place for a costing error to hide.
- **Audio is $36,295 of cost at 20%.** Coastal Source alone is $16,850 of that ($8,200 + $2,500 + $1,150 + $2,000×2 + $3,000). High-value, low-margin.

---

## 3. Option 1 vs Option 2 — they are not the same scope

Option 2 is presented as a markup variation, but **the scope also changes.** Two lines were quietly reduced:

| Item | Option 1 | Option 2 | Cost effect |
|---|---:|---:|---:|
| AVPro Edge AC-AEX-KIT | 6 @ $158 | 4 @ $158 | −$316 |
| Ubiquiti UA-BUTTON | 2 @ $40 | 1 @ $40 | −$40 |
| | | **Total** | **−$356** |

`‹RISK›` If Option 2 is put in front of the client as "the same system, cheaper," it is not. Two HDBaseT extender kits and one access button have been removed. Either restore them or state the reduction explicitly — a scope difference discovered later becomes a free change order against us.

### And the markup logic differs by section, not uniformly

| Section | Opt 1 margin | Opt 2 margin | Profit Opt 1 | Profit Opt 2 |
|---|---:|---:|---:|---:|
| Crestron lighting | 30% | 20% | $10,450.10 | $6,134.00 |
| Pre-wire TV | 25%/30% mix | 20% | $1,094.80 | $745.20 |
| **Labor** | **29.4% (mixed)** | **30.0% (flat)** | **$34,461.90** | **$35,400.00** |
| All other equipment | 20% | 20% | $20,281.30 | $20,271.30 |

**Option 2 actually earns $938.10 more on labor than Option 1.** Option 1 wins overall purely on the 30% Crestron lighting margin (+$4,316.10).

Inside Option 1's labor block the margins are inconsistent with the sheet's own summary note ("Labor 30%"):

| Labor line | Cost | Margin applied | Sell |
|---|---:|---:|---:|
| Pre-Wiring | $30,000 | **33%** | $44,776.10 |
| Technician — Installation | $30,000 | **25%** | $40,000.00 |
| Programming | $10,000 | 30% | $14,285.70 |
| Shop Drawings | $800 | 30% | $1,142.90 |
| Permits | $5,000 | 30% | $7,142.90 |
| Shipping | $3,000 | 30% | $4,285.70 |
| Strong 21U rack | $800 | 30% | $1,142.90 |
| Accessories & Parts | $3,000 | 30% | $4,285.70 |

`‹ACTION›` Decide deliberately whether Technician-Installation should sit at 25% while Pre-Wiring sits at 33%. Right now it reads as an accident, not a strategy. Levelling both to 30% adds $938.10.

### The obvious better option — "Option 1B"

Option 1's full scope + Option 1's 30% Crestron lighting + Option 2's flat 30% labor + 30% on pre-wire:

| | Amount |
|---|---:|
| Pre-tax sell | $259,083.97 |
| Cost | $191,540.00 |
| Gross profit | **$67,543.97** |
| Blended margin | **26.07%** |
| Gain over Option 1 | **+$1,331.87** |

Modest — because the real lever isn't the labor split. It's the price. See §5.

---

## 4. Mechanics audit — what the sheet actually does

Verified against the live formulas, not the displayed values.

| Item | Formula | Verdict |
|---|---|---|
| Unit sales price | `=ROUND(Cost/(1−MarkUp),1)` | ✅ Correct **gross-margin** math |
| Sales tax | `=(Subtotal − Permits − Shipping) × 0.07` | ✅ Deliberate, consistent across all 6 sheets |
| Total quote | `=Subtotal + Tax + Ajuste` | ✅ |
| Profit | `=TotalQuote − (Cost + Tax)` | ✅ Tax correctly treated as pass-through, not margin |
| Cost subtotal | `=SUM(H10:H92)` | ⚠️ starts one row above the sales subtotal `=SUM(G11:G92)` — harmless today (row 10 is a header), but fragile |

### Findings

1. **The column labelled "Mark Up" is actually gross margin.** `$1,195 ÷ (1 − 0.30) = $1,707.10`. A true 30% markup would be `$1,195 × 1.30 = $1,553.50` — **$153.60 less per unit.** The math is right; the label is wrong. Rename the column to **"Margin %"** before this sheet is read by a vendor, a client, or a new estimator. This is exactly the kind of label that produces a mispriced bid.
2. **Tax excludes Permits ($7,142.90) and Shipping ($4,285.70)** — $11,428.60 of base, worth $800.00 of tax per option. Applied identically in every sheet, so it is intentional. `‹CONFIRM WITH ACCOUNTING›` that permits and freight are genuinely non-taxable in the delivery jurisdiction. If they are taxable, we are under-collecting $800 per quote and absorbing it.
3. **The "Ajuste" of −$76.00** exists only to land Option 1 on $275,000.07. It comes straight out of profit. Harmless, but it should be a documented rounding line, not a silent plug.
4. **`SO-00959 - Compras` is a byte-for-byte copy of Option 1** (same $257,828.10 sell / $191,540 cost), with one edit: *Ubiquiti U7-Pro-Outdoor* is flagged **"VERIFICAR"**. Two open points:
   - `‹ACTION›` Close out the U7-Pro-Outdoor verification — 2 units, $560 cost.
   - `‹RISK›` **The purchasing sheet carries our sell prices, margins and profit columns.** If Compras is ever sent to a supplier, we hand them our entire margin structure. Strip columns E–J before it leaves the building.

---

## 5. Pricing scenarios — Option 1 scope, cost fixed at $191,540

| Target margin | Pre-tax sell | Total quote (incl. 7%) | Gross profit | vs Option 1 |
|---:|---:|---:|---:|---:|
| 20.00% | $239,425.00 | $255,384.75 | $47,885.00 | −$18,403 |
| 22.50% | $247,148.39 | $263,648.77 | $55,608.39 | −$10,680 |
| 25.00% | $255,386.67 | $272,463.73 | $63,846.67 | −$2,441 |
| **25.71% (Option 1 as written)** | **$257,828.10** | **$275,000.07** | **$66,288.10** | **—** |
| 27.50% | $264,193.10 | $281,886.62 | $72,653.10 | +$6,365 |
| **28.29% (holds the $285,000 bid)** | **$267,102.81** | **$285,000.00** | **$75,562.81** | **+$9,275** |
| 30.00% | $273,628.57 | $291,982.57 | $82,088.57 | +$15,800 |
| 35.00% | $294,676.92 | $314,504.31 | $103,136.92 | +$36,849 |

**Every 1 point of blended margin on this scope is worth roughly $2,600–$3,600 of profit.** Discounting to a round number is the most expensive habit in this workbook.

---

## 6. The penthouses — the biggest open item

| Sheet | Section | Cost | Markup applied | Sell | Profit |
|---|---|---:|---:|---:|---:|
| Ziggurat PH - A | Lighting & Automation | $38,210 | **0%** | $38,210 | **$0** |
| Ziggurat PH - A | Audio (10 zones + media room) | $46,170 | **0%** | $46,170 | **$0** |
| Ziggurat PH - B | Lighting & Automation | $30,435 | **0%** | $30,435 | **$0** |
| Ziggurat PH - C | Lighting & Automation | $36,890 | **0%** | $36,890 | **$0** |
| | **TOTAL** | **$151,705** | | **$151,705** | **$0** |

### 6.1 Margin not yet captured

| Applied margin | Sell | Profit created |
|---|---:|---:|
| 25.71% (Option 1 blended) | $204,206.49 | **$52,501.49** |
| 30.00% (Crestron/labor rate) | $216,721.43 | **$65,016.43** |

`‹ACTION — HIGHEST PRIORITY›` These three sheets are cost builds, not quotes. If any of them has been shown to a client as a price, we are selling $151,705 of work at zero margin. Confirm status before tomorrow's meeting.

### 6.2 PH-B and PH-C have no audio scope at all

Only PH-A has an audio sheet. PH-B and PH-C are lighting/automation only.

If audio is in fact intended for all three penthouses, the missing scope scales roughly with the lighting package (PH-A audio ÷ PH-A lighting = 46,170 ÷ 38,210 = **1.208×**):

| Unit | Lighting cost | Implied audio cost (×1.208) | Status |
|---|---:|---:|---|
| PH-A | $38,210 | $46,170 (actual) | ✅ priced |
| PH-B | $30,435 | **~$36,770** | ❌ **not in the workbook** |
| PH-C | $36,890 | **~$44,570** | ❌ **not in the workbook** |
| | | **~$81,340 of cost unpriced** | |

At 30% margin that is roughly **$116,200 of sell and $34,900 of profit** either missing from our number — or, worse, missing from the *scope* while the client believes it's included.

`‹ACTION›` Before tomorrow: confirm whether PH-B and PH-C are lighting-only by design or by omission. This is a bigger exposure than the entire Option 1 vs Option 2 debate.

### 6.3 PH-A audio zone schedule (useful for the usability conversation)

10 named zones + media room: Bedroom 1 / Bedroom 2 / Bedroom 3 / Kitchen / Dining / Master Bedroom / Master Bathroom / Master Walk-in Closet / Balcony 1 / Balcony 2, plus a 7.2.4 media room on an Anthem MRX 740. Two Crestron DM-NAX-8ZSA give 16 zones of amplification against 10 used — **6 zones of headroom already paid for.** That's a ready-made buyer-upgrade path: additional zones cost speakers and wire only, not amplification.

---

## 7. What SO-00959 actually covers — needs confirming

The scope in Option 1 / Option 2 reads like **one large residence, not a building**: a media room with projector and 119" screen, Coastal Source landscape audio, a gate access reader with LPR cameras, a doorbell kit and chime, 10 turret cameras, and a single 48-port switch.

That is inconsistent with "all the AV of the Ziggurat — public areas, retail, apartment units, common areas and amenities."

`‹CRITICAL OPEN QUESTION›` Is SO-00959 (a) one penthouse/villa, (b) the amenity + common-area package, or (c) an early whole-project placeholder? **Nothing else in the commercial model can be finalized until this is answered**, because it determines whether $275,000 is the project or a line item in it.

---

## 8. Action list, in priority order

| # | Action | Owner | Value at stake | By |
|---|---|---|---|---|
| 1 | Confirm what SO-00959 covers (one unit vs building) | KR / apipe | Defines the whole model | Before the meeting |
| 2 | Confirm PH-A/B/C are internal cost builds, not issued prices | KR | **$52.5k–$65k** | Before the meeting |
| 3 | Resolve whether PH-B and PH-C include audio | KR / design | **~$81k cost, ~$35k profit** | Before the meeting |
| 4 | Decide the price: hold $285,000 or issue $275,000 | KR | **$9,351** | Before the meeting |
| 5 | Withdraw Option 2, or disclose its 2-line scope reduction | KR | $3,662 + credibility | Before the meeting |
| 6 | Level labor margins to 30% flat | Estimating | $938 | This week |
| 7 | Break down "Crestron Shades & Track $26,000" into line items | Estimating | 13.6% of cost, unverified | This week |
| 8 | Close the U7-Pro-Outdoor "VERIFICAR" flag | Purchasing | $560 | This week |
| 9 | Rename "Mark Up" → "Margin %" in all sheets | Estimating | Error prevention | This week |
| 10 | Strip sell/margin columns from the Compras sheet | Purchasing | Margin confidentiality | This week |
| 11 | Confirm permits & shipping are non-taxable | Accounting | $800/quote | This week |
| 12 | Add recurring revenue (monitoring / service plan) — currently **$0** in the model | KR | Ongoing | This week |

---

## 9. Still missing for the ATH comparison

The ATH proposal has not been provided, so **no vendor comparison is possible yet.** When it arrives, the comparison must be normalized before any conclusion is drawn:

- Same scope basis (zone-for-zone, device-for-device)
- Same labor inclusions (does ATH's number include pre-wire, programming, shop drawings, permits, freight?)
- Same tax treatment (tax-inclusive or not — a 7% difference will otherwise look like a pricing difference)
- Same warranty and service period
- Same equipment tier (Crestron vs their control platform is not like-for-like on either cost or lock-in)

`‹BLOCKED›` Provide: ATH proposal, the plans, the apartment design set, our initial proposal, and the full CES presentation.
