# Portal (app.portal.io)

Portal holds the CES Plus product catalog with costs and sell prices, and is where client proposals are built, presented and signed online.

## Rules
- If an item has a price in the Portal catalog, use that price as is. Never overwrite costs, sell prices or supplier defaults that are already in Portal.
- Proposals are created as drafts. Never send a proposal from Portal.
- Areas in Portal match the scope areas (room, floor, amenity).
- Every proposal PDF for a client must show attachments and options. In PDF Preview, set "Attachments" to "Show All" and "Area Options" to "Show All" before Download PDF. Flag any PDF where attachments or options came out collapsed.
- KR's downloaded Portal proposal PDFs land in /Users/karenrstyle/Downloads on her computer. Only look there if this system has been given access to that folder; otherwise ask KR to forward the PDF to krivera@ces.plus or drop it in the job's Drive folder.

## How to reach Portal without KR's computer (pick the first one that works)
1. Portal API or Portal's Zapier / Make integration. Needs an API key or a connected Make scenario from CES (open to-do: ask Andres or Portal support). If it is set up, the key is in the environment variable PORTAL_API_KEY and the Make webhook in PORTAL_MAKE_WEBHOOK. Never print either value.
2. Portal's Zoho integration (beta) for the push from Portal to Zoho Books after acceptance.
3. Fallback that always works: build a Portal-ready build sheet (Google Sheet in CES Agents/Outputs/<job> on Drive) with one tab per area: area, brand, model, description, quantity, unit cost (from Portal catalog or price file), labor lines with no price, scope text. Andres or KR loads it into Portal. Say clearly that you used the fallback.

## Prompt to give KR when she has to do a Portal step herself (Claude in Chrome)
Always produce a numbered prompt with: the proposal number, exactly which lines to add, change or remove, "do not change any other line, quantity, model or price", the PDF Preview step (Attachments Show All, Area Options Show All), and "stop and ask if anything is unclear".
