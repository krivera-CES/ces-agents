# ZIGGURAT — AV Scope-by-Area Matrix
**Version 0.1 — 12 Aug 2026 — WORKING DRAFT**
Prepared for: client meeting, 13 Aug 2026 (public areas + user-ability)
Status: **built from first principles. No project data ingested yet.** Every quantity, zone count and tier is an assumption placeholder marked `‹ASSUMPTION›`. Replace on receipt of plans, cost sheet, per-unit pricing xlsx and ATH proposal.

---

## 0. How to read this

Five scope buckets, because they price differently, they get *paid* differently, and they have different demarcations with the other trades:

| Bucket | Who pays | When it's built | Margin character |
|---|---|---|---|
| **A. Public areas** | Developer (base building) | Early — follows core & shell | Fixed scope, negotiated once, margin protected by spec control |
| **B. Retail** | Developer provides *provisions*; tenant fits out | Rough-in early, trim by tenant | Thin on base build, real money is in tenant-fitout attach rate |
| **C. Apartment units** | Developer (standard) + buyer (upgrades) | Repetitive, per-floor cycle | **Volume × per-unit margin. This is the bulk of the job.** |
| **D. Amenities** | Developer | Late — follows FF&E | Highest spec, highest visibility, highest change-order risk |
| **E. Back-of-house / head-end / infrastructure** | Developer | First in, last out | Low glamour, non-negotiable, protects everything above |

The single most important commercial line in this project: **the per-unit standard package × unit count**, plus **the buyer-upgrade attach rate**. Everything else is comparatively small. That's where the ATH comparison has to be surgical.

---

## A. PUBLIC AREAS

*Main lobby, arrival/porte-cochère, elevator lobbies (per floor), corridors, mail room, package room, parking levels.*

### Systems in scope
| # | System | Typical scope | Demarcation risk |
|---|---|---|---|
| A1 | **Background music (BGM)** | Distributed 70/100V or networked (Dante/AVB) speakers; amp/DSP in head-end; zone control | Ceiling type & access — coordinate with architect + drywall |
| A2 | **Digital signage** | Lobby display(s), elevator-cab or lobby-landing screens, wayfinding, resident notices | Who supplies content/CMS long-term? Recurring revenue line. |
| A3 | **Video intercom / entry** | Lobby door station, gate/vehicular station, service entrance, in-unit answering point | **Overlaps access control.** Define now: is access control ours or the security vendor's? |
| A4 | **Paging / life-safety interface** | BGM mute-on-alarm, emergency page override | Fire alarm contractor owns the contact closure. Ours is the interface only. |
| A5 | **WiFi coverage — public** | WAPs in lobby, corridors, parking, elevators | **Internet vendor demarcation.** Who owns the WAPs, the switches, the controller, the SSID? |
| A6 | **CCTV adjacency** | Not necessarily ours, but shares pathway, IDF space, PoE budget, and UPS | If not in scope, still must be in the coordination drawings |
| A7 | **Cellular/DAS** | Coverage in parking + core | Usually a separate specialist. Confirm exclusion in writing. |

### Assumptions to confirm
- `‹ASSUMPTION›` Number of BGM zones in public areas: **6–10** (lobby, arrival, mail/package, each elevator lobby grouped, parking, corridors)
- `‹ASSUMPTION›` Corridors are music-off by default (most residential towers are) — confirm, it moves speaker count materially
- `‹ASSUMPTION›` One lobby video wall or large-format display, not a multi-screen array
- `‹ASSUMPTION›` Elevator cabs: display + audio, cab count unknown

### Open questions for the client (public areas)
1. Is there music in **corridors and elevator cabs**, or lobby/amenity only? *(This single answer can swing speaker + amp count by 2–3×.)*
2. Who controls the lobby playlist and volume day-to-day — concierge, building manager, or locked to a schedule?
3. Is digital signage **informational** (notices, wayfinding) or **experiential** (art/brand content)? Experiential means a content budget and a recurring CMS licence — that's a revenue line we should own.
4. Video intercom: does a visitor call the **unit** (in-unit station / app) or only the **concierge desk**? Concierge-only is far cheaper and changes the in-unit package.
5. Is access control (readers, locks, credentials) in our scope or a separate security vendor's?
6. Parking: audio + signage, or intercom/CCTV only?

---

## B. RETAIL

*Ground-floor tenant spaces.*

The commercial question here is not "what do we install" — it's **"where does the landlord's obligation stop."** Get this written before anything is priced.

| # | Item | Landlord (base build) | Tenant (fit-out) |
|---|---|---|---|
| B1 | Conduit + back-boxes to demised space | ✅ | |
| B2 | Structured cabling to tenant IDF/demarc | ✅ (to demarc only) | Beyond demarc |
| B3 | BGM feed from building system | Optional — decide | Tenant's own system otherwise |
| B4 | Storefront / window signage | Usually tenant | ✅ |
| B5 | Tenant AV system (audio, displays, POS network) | | ✅ |
| B6 | Life-safety BGM override into retail | ✅ (code) | |

### Why we care commercially
Base-build retail scope is small and low-margin. **The upside is being the pre-approved AV vendor for tenant fit-outs** — captive, repeat, higher margin, and it doesn't sit on the developer's budget. Ask for it in this meeting; it costs the client nothing to grant.

### Open questions
1. How many retail units, and what's the mix (F&B vs retail)? F&B carries much heavier AV.
2. Does the developer want a **mandated AV standard** for tenants (protects the building's look and our position) or a free-for-all?
3. Is there a tenant design-criteria manual we should write the AV section of? *(Free positioning, paid later.)*
4. Does base build deliver a BGM feed to each retail demise, or none?

---

## C. APARTMENT UNITS

**This is the volume line. Get it right and the job is profitable; get it wrong and nothing else saves it.**

### Package tiering (proposed structure)
| Tier | Applies to | Typical content |
|---|---|---|
| **Standard — included in unit price** | Every unit | Structured cabling (data/TV per room), 1× WAP, video-intercom answering point (or app), smart thermostat, entry lock prep, TV outlet at living + primary bedroom |
| **Enhanced — developer-selected upgrade** | Larger units / selected stacks | In-ceiling audio in living + primary, motorized shades at main glazing, keypad lighting control in main spaces, 2× WAP |
| **Premium / Penthouse** | Top floors, `‹ASSUMPTION›` | Full-home audio zones, full lighting control, full shade coverage, dedicated rack, media room provision |
| **Buyer upgrade menu** | Any unit, sold post-contract | Additional audio zones, shade coverage, lighting scenes, media room, upgraded processor, service plan |

### The numbers that decide the job (need from the pricing xlsx)
- Unit count by type — studio / 1BR / 2BR / 3BR / PH
- Standard package **cost** vs **price** per unit type
- Assumed **upgrade attach rate** (% of buyers) and average upgrade ticket
- Whether upgrades are sold **by us**, by the developer's sales office, or by the interior designer — *this determines who captures the margin and it is frequently given away by accident*

### Structural / commercial notes
- **Rough-in vs trim-out are separate mobilizations.** Rough-in follows the concrete/framing cycle floor by floor; trim happens months later. Two crews, two billing curves, two risk profiles. Price and schedule them separately.
- **Repetition is the margin.** Any per-unit design variance — different speaker positions per layout, non-repeating stacks — destroys the labour curve. Push hard for a maximum of 3–4 repeating unit layouts.
- **Buyer upgrade cutoff date** must be contractual. Upgrades sold after rough-in closes are surface-mounted or refused, both of which cost us.

### Open questions
1. Total unit count and unit-type mix — confirm against plans.
2. Is smart-home **standard in every unit** or an upsell? *(Changes the whole model — standard = guaranteed volume at lower margin; upsell = higher margin, uncertain volume.)*
3. Who sells the upgrades, and what commission structure?
4. Is there a design centre / model unit? **A model unit is the single highest-ROI upgrade-sales tool** — ask for it, and ask who pays for it.
5. Is the developer delivering units furnished/turnkey? Changes TV supply responsibility.
6. What's the buyer-upgrade cutoff relative to the construction schedule?

---

## D. AMENITIES & COMMON AREAS

*`‹ASSUMPTION›` pool deck, gym, coworking/lounge, screening/media room, party/social room, spa/sauna, rooftop terrace, kids' room.*

| Area | Audio | Video | Control | Watch-outs |
|---|---|---|---|---|
| Pool deck / rooftop | Weatherized (IP-rated), landscape or pergola-mount | Optional outdoor display | Staff-locked schedule + local volume | **Sound spill to units above.** Model this early or it becomes a defect claim. |
| Gym | Distributed ceiling audio, high SPL | TV wall, multiple displays, silent-TV + personal audio | Wall keypad, limited by staff | Screen count and source (cable vs streaming vs FitTV) drives cost |
| Coworking / lounge | Low-level BGM | Display(s) + wireless presentation | Simple: on/off/volume/source | Wireless presentation is a support burden — spec something boring and reliable |
| Screening / media room | Surround, acoustically treated | Projector or large LED, `‹ASSUMPTION›` | One-touch scene | **LED wall vs projector is the biggest single line item in amenities.** CES PLUS has direct-view LED capability — this is the natural place to put it and take manufacturer margin instead of reselling a projector. |
| Party / social room | Zoned audio, possible DJ input | Display(s) | Bookable/scheduled | Resident abuse — needs volume limiting and curfew scheduling |
| Spa / sauna | Discreet, moisture-rated | — | Locked | Environmental ratings, warranty exposure |
| Kids' room | Simple | Display | Locked | Durability |

### Open questions
1. Confirm the amenity list and areas from the plans — my list is inferred.
2. **Screening room: LED wall or projection?** *(If they want a wow factor, this is where our Unilumin relationship becomes a competitive advantage and a margin source rather than a pass-through.)*
3. Pool deck: is there a sound-limit obligation to neighbouring units or to the municipality?
4. Are amenity spaces **bookable** by residents, and should booking drive AV enablement (room turns on only during a booked slot)?
5. Who supplies the amenity TVs — us, or FF&E?
6. Is there an outdoor cinema / event use case on the rooftop? Changes power, pathway and rigging early.

---

## E. BACK-OF-HOUSE / HEAD-END / INFRASTRUCTURE

The unglamorous scope that every other bucket depends on. **Underprice this and every other line bleeds.**

| # | Item | Note |
|---|---|---|
| E1 | **MDF + IDF rooms** | Count, location, size, power, cooling, grounding. IDF spacing drives cable lengths → drives copper cost. |
| E2 | **Low-voltage backbone** | Fibre riser + copper distribution. Coordinate with electrical vendor's pathway. |
| E3 | **Pathways, conduit, sleeves, fire-stopping** | Usually electrical's supply, our coordination. **Get this in writing** — it is the classic scope gap. |
| E4 | **Racks, UPS, PDU, surge** | Per IDF and head-end |
| E5 | **Network core** | Switching, routing, VLAN design, controller. **Overlaps the internet vendor.** |
| E6 | **ISP handoff** | Bulk internet contract? Who owns the resident subscriber relationship? *(Potential recurring revenue — do not concede it casually.)* |
| E7 | **Management / security office** | Staff dashboard, monitoring, intercom master, CCTV client |
| E8 | **Remote monitoring & service platform** | The recurring-revenue backbone. Spec it in from day one, not as an afterthought. |

### Three-vendor demarcation table — to be signed, not assumed

| Interface | Us (CES PLUS) | Electrical vendor | Internet vendor | Structure vendor |
|---|---|---|---|---|
| Conduit & back-boxes | Specify | **Supply + install** | — | — |
| Line voltage to racks/displays | Specify locations | **Supply** | — | — |
| Structured cabling | **Supply + install** | — | — | — |
| Switches / WAPs | ? **decide** | — | ? **decide** | — |
| ISP circuit | — | — | **Supply** | — |
| Display/speaker mounting substrate & blocking | Specify | — | — | **Supply** |
| Millwork cutouts for panels/speakers | Specify | — | — | **Supply** |
| Fire-stopping of our penetrations | ? **decide** | ? **decide** | — | — |

`‹ACTION›` Every "?" above is an unpriced risk sitting in someone's assumption. Close them in writing before the number is committed.

---

## F. USER-ABILITY — the operating model

The client asked about "user-ability." That is really four different users, and the system has to be designed around all four. This is the narrative for tomorrow.

### 1. The resident
> *Walks in. The apartment already knows they're home. One app, one wall keypad, three things it does well: light, shade, temperature. Music if they paid for it.*

Design rules:
- **One app.** If a resident needs a second app for shades and a third for the lock, we've failed and we'll eat the support calls.
- **The wall keypad must work when the phone is dead and the WiFi is down.** Never make the physical control depend on the cloud.
- **Scenes, not sliders.** "Morning," "Evening," "Away." Nobody dims to 43%.
- Guest access: the resident buzzes in a visitor from their phone whether they're in the unit or at the office.

### 2. Building staff (concierge, manager, engineer)
> *One dashboard. Sees every amenity zone, every display, every intercom station. Can mute the pool deck at 10pm without calling us.*

Design rules:
- Staff get **scheduling and override**, not system configuration. Locked-down UI.
- Everything they'd otherwise phone us about at 9pm must be a button they have.
- Fault alerting to staff **and** to our monitoring platform — we should know a display is offline before the manager does.

### 3. The retail tenant
> *Runs their own space, can't break the building.*

Design rules:
- Hard isolation: tenant network, tenant audio, tenant signage — separate from base building.
- Only mandatory shared path is the **life-safety audio override**.

### 4. Us — service and support
> *Nobody drives to site for something we could have fixed from Miami.*

Design rules:
- Remote monitoring on every head-end device from day one.
- Standardized, repeated unit configuration — a truck roll to a bespoke apartment costs 3× a truck roll to a standard one.
- **The service plan is written into the handover, not sold afterwards.** Post-handover is the worst possible moment to ask for recurring revenue.

---

## G. RISK REGISTER — opening entries

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| R1 | Unit-layout variance kills labour repetition | High — direct margin | Cap at 3–4 repeating layouts; price variance as a change |
| R2 | Conduit/pathway scope gap with electrical vendor | High | Signed demarcation matrix before pricing is committed |
| R3 | Buyer upgrades sold by others; we install at cost | High | Contract the commission/margin split up front |
| R4 | Rough-in window missed on a floor cycle | High — resequencing cost | Floor-by-floor gate schedule tied to the GC's cycle |
| R5 | Amenity spec inflation late in design (FF&E-driven) | Medium | Freeze amenity spec at a named date; everything after is a change order |
| R6 | Internet vendor absorbs switching/WAP scope | Medium — revenue loss | Settle network ownership in this meeting |
| R7 | Sound spill from pool deck/rooftop into units | Medium — defect claim | Acoustic modelling + contractual SPL limits before speaker selection |
| R8 | ATH scope not like-for-like with ours | High — we look expensive on a false comparison | Normalize both to a common scope basis *(pending files)* |
| R9 | Long-lead items ordered late | Medium | Identify long-leads at design freeze; deposit schedule tied to it |
| R10 | Recurring-revenue scope (CMS, monitoring, bulk internet) given away in base contract | Medium — permanent | Carve out and price separately, now |

---

## H. Data still required

| Item | Needed for | Status |
|---|---|---|
| Architectural plans (all levels) | Zone counts, speaker/display counts, IDF placement | ❌ Not received |
| Internal cost sheet | Margin analysis | ❌ Not received |
| Per-unit pricing xlsx | Unit mix, package pricing, attach-rate model | ❌ Not received (Drive link inaccessible) |
| Apartment design / unit layouts | Package tiering, repetition analysis | ❌ Not received |
| CES presentation (full) | Positioning already committed to the client | ⚠️ Cover slide only |
| Initial proposal (ours) | What we've already promised | ❌ Not received |
| ATH proposal | Comparison + margin read | ❌ Not received |
| Unit count & mix | Everything volume-driven | ❌ Not received |
| Construction schedule / floor cycle | Rough-in + trim mobilization plan | ❌ Not received |
