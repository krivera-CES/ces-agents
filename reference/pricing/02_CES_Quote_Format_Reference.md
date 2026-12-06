# CES Plus — Quote Format Reference (from real CES quotes)

**1 October 2026 · internal reference for building quotes**

Three issued CES quotes KR supplied as the model to follow. Sell prices from them are in `pricing/CES_Past_Quote_Sell_Prices.csv` (54 lines) — a sell-side reference only; the master price list stays cost only.

| Quote | Format | Client / project | Date | Total |
|---|---|---|---|---:|
| Proposal #282 — Equipment Replacement and Upgrade | CES proposal (prepared by Alex Younger) | Wollberg Residence, Miami | 18 Sep 2026 | $17,589.46 |
| Proposal #257 — GYM, Margret Pace Park | CES proposal (prepared by Alex Younger) | Margret Pace Park, Miami | 15 Sep 2026 | $128,210.05 |
| QT-000460 — Pantalla LED Costa Rica | Zoho quote | Bambú Costa Rica | 06.05.2026 as printed | $432,350.00 |

All three totals were re-computed line by line and match the documents.

## Format A — Florida AV / low-voltage proposal (English)

Used for Florida residential and commercial jobs (#282, #257).

1. **Cover:** project name, "A proposal for" client, prepared by (Alex Younger), CES Plus contact block.
2. **About Us** (standard paragraph).
3. **Project Description** — short; can carry a conditional note (e.g. #282: if the existing network issue is fixed on the first visit, the Ubiquiti Flex Mini and U7 In-Wall are deducted).
4. **Not Included** (commercial jobs, #257): high-voltage electrical, civil / structural supports, patch and paint, internet service, low-voltage permits.
5. **Areas & Items** — grouped by area (e.g. Processor; Networking - CCTV - Access Control; Automation & Audio Processing; Area TV; Rack + Cable + Accessories; Labor). Each line: brand, model, short description, **sell price × quantity = total**; optional "attachments" (accessory sub-items) priced under the main item; **Area Total** per area.
6. **Labor area** lines used: Technician - Installation ($125/hour on #282, or lump sum), Pre-Wiring, Programming ("includes needed hardware"), Design and Engineering, Permits (tax exempt), Shipping ("Product procurement - shipping & freight", a fee).
7. **Financial Summary:** Parts (taxable) · Labor (taxable / tax exempt) · Fees (tax exempt) · Subtotal · **Sales tax 7% on parts and labor, fees exempt** · Proposal Total.
8. **Payment schedule: 60% on acceptance · 30% at trimming phase · balance on completion.**
9. **Project Terms (12 clauses):** scope; payment (1.5% monthly late interest); timeline; cancellation (full deposit refund more than 15 days before start, forfeited within 15 days); **90-day warranty** on installation and equipment; confidentiality; intellectual property until paid; access to premises; force majeure; mediation before litigation; acceptance; client responsibilities (access, client-performed electrical, prompt payment).

Check: #257 tax = 7% × ($72,215 parts + $42,000 taxable labor) = $7,995.05; #282 tax = 7% × ($11,878 + $4,000) = $1,111.46.

## Format B — Latin America LED quote (Zoho, Spanish)

Used for Bambú / Latin America (QT-000460).

- Header: Quote # (QT-xxxxxx), quote date, reference, Bill To, ROUTE: Make to Order. Columns: # · Item & Description · Qty · Rate · Amount.
- **One section per screen**, titled with site, screen number and size (e.g. "Encuentro San Carlos Pantalla 1 - Tamaño 2.4 m (ancho) × 7.2 m (alto)"). Each screen carries: Unilumin cabinets, NovaStar TB60 controller, spare modules, light sensor, "CES IS - Technical Labor" (installation), "CES IS - Technical Labor" (last-run connection to the existing network point, with scope text), and Shipping (sea freight CIF, with scope text: insurance, inland China freight, international sea freight, storage and delivery; destination taxes and duties excluded).
- **One supervision camera section per screen** (Axis M3077-PLVE + mount T91B53 + holder T91A04 + 256 GB card + D8004 PoE switch = $1,370 per screen).
- Project-level lines: CES - Travel Related Expenses; Impuestos Aduaneros (estimated, subject to final customs settlement).
- Terms (Spanish): quote covers only the described equipment and services; excludes electrical, civil works, screen mounting structures and extra installation accessories; changes by change order.

QT-000460 build-up: San Carlos 1 $48,565 + San Carlos 2 $47,865 + Guácima 1 $82,145 + Guácima 2 $82,145 + Alajuelita 1 $48,065 + Alajuelita 2 $48,065 = $356,850; + travel $15,000 + estimated customs $60,500 = **$432,350**.

## What the sell prices show against the cost master

- Ubiquiti UVC-G5-Turret-Ultra sold at $170 on #257. Cost with surcharges is $151 → 11.2% margin; on the $129 base price it would be 24.1%. Ubiquiti surcharges eat margin — check them on every Ubiquiti line.
- Several items quoted on #257 / #282 are not in the cost master yet: UVC-AI-360-W, U7-Pro-XGS, U7-IW, USW-FLEX-MINI, USW-Pro-XG-8-PoE, UDM-Pro-Max, EAH-8-US, USP-PDU-Pro (Ubiquiti networking), 2N intercoms, Crestron, Sonos, Samsung, Strong, AVPro Edge, SurgeX, Wirepath, Axis.
