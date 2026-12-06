# ZIGGURAT — Client Meeting Pack
**Meeting:** 13 Aug 2026 · Public areas + user-ability
**Our side:** CES PLUS (AV, lighting automation, networking, shades)
**Prepared:** 12 Aug 2026

---

## 0. Before you walk in — three internal answers you need

These are ours to settle, not the client's. Do not open the meeting without them.

| # | Question | Why it can't wait |
|---|---|---|
| 1 | **What does SO-00959 actually cover?** One penthouse, the amenity package, or the whole building? | The scope reads like one large residence — media room, landscape audio, gate + LPR, one 48-port switch. If the client thinks $275,000 is the *building*, we have a problem in the room. |
| 2 | **Have PH-A / PH-B / PH-C ever been sent out as prices?** | All three carry **0% markup** — $151,705 of cost with no margin. If those numbers are in the client's hands, we're anchored at zero profit on the penthouses. |
| 3 | **Do PH-B and PH-C include audio?** | Only PH-A has an audio sheet. If B and C are meant to have it, roughly **$81,000 of cost is unpriced** — and possibly promised. |

**Price position for the room:** the current bid is **$285,000**. Option 1 as written prices at **$275,000.07**. Holding the bid is worth **$9,351** of profit. Do not volunteer the lower number.

---

## 1. Agenda — 90 minutes

| Time | Item | Objective |
|---|---|---|
| 0:00–0:05 | Where we are | Confirm scope basis and what's already been priced |
| 0:05–0:25 | **Public areas walk-through** | Zone-by-zone: lobby, arrival, elevator lobbies, corridors, mail/package, parking |
| 0:25–0:40 | **Retail provisions** | Where the landlord's obligation stops; ask for pre-approved vendor status |
| 0:40–1:00 | **Amenities** | Confirm the list; settle the screening-room question |
| 1:00–1:20 | **User-ability** | The four-user operating model (resident / staff / retail tenant / us) |
| 1:20–1:30 | **Decisions + next steps** | Lock the decision log, set the design-freeze date |

---

## 2. Public areas — the questions that move money

Ask these in this order. The first one is worth the most.

1. **Is there background music in corridors and elevator cabs, or only lobby and amenities?**
   *Why it matters:* this single answer can swing speaker, amplifier and cabling count by 2–3×. Most residential towers run corridors silent. Get it on the record.
2. **Who controls the lobby music and volume day to day** — concierge, building manager, or a locked schedule?
   *Feeds directly into the staff-dashboard design.*
3. **Digital signage — informational or experiential?**
   Notices and wayfinding is a fixed install. Brand/art content means a CMS licence and a content budget — **that's a recurring revenue line we should be holding.**
4. **Video intercom: does a visitor call the unit, or only the concierge desk?**
   Concierge-only is materially cheaper and changes the in-unit device count on every apartment.
5. **Is access control (readers, locks, credentials) ours or a separate security vendor's?**
   The Ubiquiti gate reader and LPR cameras in SO-00959 suggest it's ours. Confirm it, in writing.
6. **Parking levels:** audio and signage, or intercom and cameras only?
7. **Who owns the network** — the switches, the access points, the controller, the SSIDs? Us or the internet vendor?
   *This is the quietest and most valuable boundary in the whole project.*

---

## 3. Retail — one ask, worth more than the base scope

Base-build retail provisions are small money. The real prize is being the **pre-approved AV vendor for tenant fit-outs** — repeat work, higher margin, and it doesn't touch the developer's budget.

Questions:

1. How many retail demises, and what's the F&B vs dry-retail mix?
2. Does base build deliver conduit, back-boxes and a cabling demarc to each demise — and does it deliver a **BGM feed**, or nothing?
3. Is there a tenant design-criteria manual? **Offer to write the AV/low-voltage section.** It costs us a day and it makes our standard the building's standard.
4. Will the developer mandate an AV standard for tenants, or leave it open?

**The ask, in one sentence:** *"Name us the pre-approved AV vendor in the tenant criteria manual — it costs you nothing and it protects the building's consistency."*

---

## 4. Amenities — confirm the list, then settle the screening room

We do not yet have the plans, so treat this list as a prompt, not a fact: pool deck, gym, coworking/lounge, screening or media room, party/social room, spa, rooftop terrace, kids' room.

| Area | The question to ask |
|---|---|
| Pool deck / rooftop | Is there a sound-limit obligation to the units above or to the municipality? *(Sound spill becomes a defect claim — settle it before speaker selection.)* |
| Gym | How many screens, and what's the source — cable, streaming, or a fitness platform? |
| Coworking | Wireless presentation, or just a display? *(Wireless presentation is a permanent support burden — spec something boring.)* |
| **Screening room** | **Projector or direct-view LED?** |
| Party room | Bookable? Should the AV only power up during a booked slot? |
| All amenities | Who supplies the TVs — us or FF&E? |

### The screening-room play

SO-00959 currently carries an Epson Home Cinema 3800 + 119" Da-Lite screen at **$4,800 cost / $6,000 sell / 20% margin** — a commodity projector line.

**CES PLUS sells direct-view LED.** In a building whose lobby render is its entire sales pitch, the screening room is the natural place for an LED wall — and it converts a 20%-margin pass-through into a manufacturer-margin line we control end to end. Raise it as an upgrade option, with a render.

---

## 5. User-ability — the narrative for the room

Four users. The system has to work for all four, and the client only ever thinks about the first one.

### 1 · The resident
> *One app. One keypad. Three things done well — light, shade, temperature. Music if they bought it.*

- **One app.** A second app for shades and a third for the lock means we eat the support calls forever.
- **The keypad works when the phone is dead and the internet is down.** Physical control never depends on the cloud.
- **Scenes, not sliders.** "Morning", "Evening", "Away". Nobody dims to 43%.
- Guest entry from the phone, whether the resident is in the unit or at the office.

*Grounded in what's already priced:* PH-A has 28 Crestron HZ2 keypads with engraved buttons and 10 named audio zones — the vocabulary of the building is already "press the button that says what you want."

### 2 · Building staff
> *One dashboard. Every amenity zone, every display, every intercom. Mute the pool deck at 10pm without calling us.*

- Staff get **scheduling and override**, not configuration.
- Anything they'd otherwise phone us about at 9pm has to be a button they already have.
- Fault alerts go to staff **and** to our monitoring platform — we should know a display is down before the manager does.

### 3 · The retail tenant
> *Runs their own space. Can't break the building.*

- Hard isolation: tenant network, tenant audio, tenant signage.
- One mandatory shared path only: the **life-safety audio override**.

### 4 · Us
> *Nobody drives to site for something we could have fixed from Miami.*

- Remote monitoring on every head-end device from day one.
- Standardized, repeated unit configuration. A truck roll to a bespoke apartment costs 3× a truck roll to a standard one.
- **The service plan goes into the handover documents, not into a conversation after handover.**

`‹NOTE›` There is currently **$0 of recurring revenue** in the SO-00959 model. No monitoring, no service plan, no CMS licence. Tomorrow is the right moment to introduce it as part of the operating story — not later as an invoice.

---

## 6. Decision log — to be filled in the room

| # | Decision | Owner | Answer | Cost impact |
|---|---|---|---|---|
| D1 | Corridor + elevator-cab audio: yes / no | Client | | High |
| D2 | Signage: informational vs experiential | Client | | Medium + recurring |
| D3 | Intercom: to-unit vs concierge-only | Client | | High (per-unit) |
| D4 | Access control in CES PLUS scope: yes / no | Client | | Medium |
| D5 | Network ownership: CES PLUS vs internet vendor | Client | | High |
| D6 | Screening room: projector vs LED wall | Client | | High (upside) |
| D7 | Amenity TVs: CES PLUS vs FF&E | Client | | Medium |
| D8 | Retail: pre-approved vendor status granted | Client | | High (future) |
| D9 | Pool-deck SPL limit | Client / acoustics | | Medium |
| D10 | Design-freeze date for public + amenity scope | Both | | Protects everything |

---

## 7. What to ask them to send us

1. Full architectural set — all levels, including parking and roof
2. Unit schedule: count and mix by type
3. Apartment layouts (the repeating stacks)
4. Amenity program with areas
5. Retail demise plan
6. Construction schedule / floor cycle dates
7. Their FF&E scope split
8. MEP low-voltage drawings, so we can settle the conduit demarcation with the electrical vendor

---

## 8. Close the meeting on these two sentences

> *"We'll come back with the public-area and amenity scope priced against today's decisions — and a design-freeze date, so that what we price is what gets built."*

> *"And we'd like to be named in the tenant criteria manual as the approved AV vendor."*
