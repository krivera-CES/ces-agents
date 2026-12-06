# ROCKET TOWER — Review of Proposal #283 and ROM build-up
**Date:** 18 Sep 2026 · **Status:** internal · **Author:** KR (PM) · **Response due to Travis Zinger:** today

Sources: Proposal #283 (CES Plus, prepared by Alex Younger, 18 Sep 2026), the RFQ-04 item-list workbook (Google Sheets, 15 Sep 2026), `rocket-tower/01_RFQ-04_Preliminary_Quote_R0.md`, and Travis's email of 14 Sep 2026.

---

## 1. What Travis actually asked for

Travis, 14 Sep: "Qualifications plus a ROM range with your assumptions and exclusions by Friday the 18th is exactly what we are after."

Four deliverables: qualifications, a **range**, assumptions, exclusions. Proposal #283 delivers a fixed total with no range, residential boilerplate in place of qualifications, no assumptions list, and a four-line exclusions note. It is a bid-format document answering a ROM request.

## 2. Arithmetic verification of #283

All internal math is correct.

| Area | Total |
|---|---|
| Projector and screen (incl. $15,000 lens attachment) | $73,200 |
| Audio | $49,300 |
| Automation | $22,000 |
| Pre-show hallway (incl. $1,260 attachment) | $13,330 |
| **Total parts** | **$157,830** |
| Sales tax 7% | $11,048.10 |
| **Proposal total** | **$168,878.10** |

Payment schedule 60 / 30 / balance = $101,326.86 + $50,663.43 + $16,887.81 = $168,878.10. Correct.

Workbook mandatory list: cost $127,333 → sell $169,777 at 25%. Equipment-only portion: cost $119,333 → sell $159,111.

**Margin:** #283 equipment sell $157,830 against the workbook's $119,333 equipment cost = **24.4% gross**, slightly under the 25% target.

## 3. The structural problem

$168,878 is equipment plus tax. It excludes 1,008 estimated labor hours, freight, travel, lift rental, permit, the manufacturer screen-install crew, and three years of service. Sending it as a "Proposal Total" with a payment schedule anchors Travis at $169K on a project whose installed cost is roughly $360K–$470K. That anchor is very hard to move later.

## 4. ROM build-up issued to the client

| Component | Low | High | Basis |
|---|---|---|---|
| Equipment specified in #283 | 157,830 | 157,830 | Line-item, distributor cost + 25% |
| Acoustic treatment, ~800 sq ft | 14,000 | 26,000 | Not priced in either document |
| Aisle / step lighting, 20 fixtures | 4,000 | 8,000 | Not priced in either document |
| LV cable, connectors, terminations, labeling | 8,000 | 15,000 | #283 carries only $1,000 misc |
| Screen manufacturer install crew | 8,800 | 8,800 | Workbook line 5 |
| Freight and delivery | 10,000 | 12,000 | Workbook line 35 = $10,667 |
| **Part A — equipment and materials** | **~200,000** | **~230,000** | |
| Services, 1,008 hr @ $110–165/hr | 111,000 | 166,000 | Hours from workbook items 29–32 |
| Travel, lodging, per diem (crew of 3, ~4 wk) | 12,000 | 22,000 | Miami → Port Canaveral |
| Lift / scaffold rental | 2,000 | 4,500 | |
| Low-voltage permit | 1,500 | 4,000 | AHJ to confirm |
| Design contingency 10% | 32,900 | 42,400 | Per workbook |
| **Part B — services and project costs** | **~160,000** | **~240,000** | |
| **ROM installed, before sales tax** | **$360,000** | **$470,000** | ~$290–376/sq ft on 1,250 sq ft |
| Service and maintenance Y1–Y3 | 40,000 | 70,000 | 21 trips over 3 yr + monitoring, licenses, spares |

**The hourly rate is a placeholder.** Ron and Andrés must confirm the blended rate and the hour counts before the range is treated as anything but a working number.

## 5. Spec gaps against RFQ-04

1. **Projector resolution.** Epson V11HA63920 = EB-PU2120W, native WUXGA 1920×1200 with 4K Enhancement (pixel shift), not native 4K. RFQ-04 asks for 4K laser projection. Stated as an assumption in the client document; a native-4K body is a cost increase.
2. **Screen width.** Severtson 12-0 × 19-8 is 19 ft 8 in wide. RFQ-04 says minimum 20 ft. Four inches short of a stated minimum. Aspect ratio 1.64:1 matches neither the 2.39:1 render nor 16:9. Ceiling height still unknown.
3. **Subwoofers.** #283 carries 4 × Origin SUBV12P, single 12-inch powered residential subwoofers. Scope R1 called for 4 × dual-18-inch cinema subwoofers. The ignition rumble is the signature moment of the room, running three times an hour all day.
4. **Countdown speakers.** 2 pendant in #283 vs 4 in RFQ-04.
5. **Missing entirely.** 800 sq ft acoustic treatment, 20 aisle/step lights, assistive listening (ADA), redundant media server, projector hush enclosure, infrared audience camera, fire-alarm show-stop interface, badge-reader interface, UPS. Some may sit inside the $16,000 Crestron line but it is not stated.
6. **Misc parts and rough-in $1,000** is far too low for 17 speakers, 3 displays, rack, lighting control and network across 1,250 sq ft plus corridor.
7. **Bench transducers.** RFQ-04 explicitly asks for them as a priced option. Absent from #283.
8. **Duty cycle.** Anthem processing and Origin Acoustics loudspeakers are residential custom-install products specified for a continuous commercial show cycle. Confirm service life and warranty exposure with Ron before the schedule is fixed.

## 6. Commercial and presentation issues in #283

- "About Us" page is residential boilerplate: "Transform your home… your living space… home transformation experience." In a proposal for a spaceport attraction.
- Payment 2 milestone reads "Due Upon Trimming Phase" — residential construction language, meaningless to this client.
- "Customer Provided Projector Mount — $2,000": we are charging for an item labelled as supplied by the customer.
- 90-day warranty. A commercial attraction will expect 12 months on labor minimum.
- Payment split 60/30/10 in #283 vs 50/30/15/5 in the internal workbook. Pick one.
- 60% at acceptance = $101,327 does **not** cover the ~$119,333 equipment cost. CES funds ~$18K at PO. On the full project number a 50% award payment covers it.
- Cancellation clause refers to "the deposit"; the schedule never defines a deposit.
- Sales tax: 7% charged on parts (FL 6% + Brevard 1%). Confirm with the accountant whether this contract is a real-property improvement, in which case CES pays tax on materials rather than charging the client — it changes the number and the margin.
- Prepared by Alex Younger; Travis was told KR is his point of contact.

## 7. Decisions taken

- **Not sending #283 to the client.** It becomes the internal equipment basis.
- **Sent today:** email carrying the two-part ROM range, plus a 4-page CES Spaces client document — `CES_Spaces_RocketTower_RFQ-04_ROM_18Sep2026.pdf` — with qualifications, the range, 10 assumptions, 12 exclusions mapped to responsible packages, four early-warning items, and the site-visit condition.
- **Excel is not going to the client.** It is marked internal and confidential, is in Spanish, and carries the cost and margin columns. Its content was rewritten into the client document at area level with no unit costs and no margin.
- **Site visit** requested as a condition on the range: two hours with the construction team, within a week of confirmation, no cost, firm proposal within ten business days of the visit.

## 8. Open items

- Ron / Andrés: confirm blended labor rate and the 1,008 hour split.
- Price the acoustic treatment, aisle lighting and cable/materials so Part A stops being an allowance.
- Confirm screen width against the 20 ft minimum, and get ceiling height from Travis.
- Ron: position on the subwoofer array — residential 12-inch powered vs cinema dual-18.
- Confirm the authority having jurisdiction for the low-voltage permit.
- Mavis: Unilumin pricing, only if the LED alternates are offered.
- Accountant: sales tax treatment.
