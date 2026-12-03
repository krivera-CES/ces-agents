# CES Plus Agent Team: setup for Claude Code

## What is in this folder

ces-plus-agents/
  CLAUDE.md                      Main instructions. Claude Code reads it every session.
  README_SETUP.md                This file.
  .mcp.json.example              Connections to Zoho, Gmail, Plaud (rename to .mcp.json).
  .claude/
    settings.json                Safety: blocks sending, deleting and approving; asks before creating Zoho records.
    agents/
      inbox-agent.md             Gmail sweep, drafts, follow-ups
      estimator.md               Site visit to priced Portal proposal
      designer-elkin.md          Equipment placement, rack and riser (Elkin's role)
      reviewer-andres.md         Technical and math check (Andres's role)
      sales-order-agent.md       Signed proposal to Zoho Books, CRM Deal and project
      project-manager.md         Procurement, schedules, collections, daily and Tuesday reports (Jessied and Rodrigo's role)
      sales-pipeline.md          Deals, follow-ups, 1,000,000 dollar target, commission
    commands/
      new-job.md  signed.md  sweep.md  status.md  pipeline.md
  knowledge/
    rules.md  team.md  zoho-process.md  portal.md  pricing.md  brand.md  projects-index.md
  reference/
    pricing/   Verkada and Origin price books are already here. Add the rest (list below).
    quotes/    Past CES proposals as PDF (add them).
    design/    Elkin's Ziggurat plan set (add it).
    brand/     CES Spaces logo (add it as ces-spaces-logo.png).
  projects/    One file per job; the agents write here.
  outputs/     Build sheets, workbooks, design briefs.
  logs/        One line per action.

## Files you still need to add (download them from the claude.ai CES PLUS project)

Into reference/pricing/
- 00_Vendor_Price_List_Index.md
- 01_AV_Master_Price_List_Index.md
- 02_CES_Quote_Format_Reference.md
- Ubiquiti_Physical_Security_Store_20261001.csv
- CES_Past_Quote_Sell_Prices.csv
- Crestron and Lutron dealer price lists when you have them

Into reference/quotes/
- Proposal 282 (Wollberg), Proposal 257 (Margret Pace Park), QT-000460 (Bambú Costa Rica) as PDF
- Any signed Portal proposals you want the estimator to learn from (A-Club 257, Fernandez, Gianakoplis 292, 4037 Park Avenue 294)

Into reference/design/
- Elkin Burgos's Ziggurat design plan set (PDF)

Into reference/brand/
- CES Spaces logo (PNG now, vector when you get it)

Optional, into projects/ (gives each job a head start)
- The job documents from the CES PLUS project: a-club/, dkja/, prado/, giannakopoulos/, portela/, solano-prado/, ponce-park/, ziggurat/, rocket-tower/, buonocore/, marlin/, the Bambú Costa Rica files and reports/

## Setup steps

1. Put this folder in a private GitHub repository (so it runs in the cloud and does not depend on your computer being on).
2. Open Claude Code (claude.ai/code or the desktop app), sign in with the same account you use in claude.ai, and open that repository.
3. Connections: run /mcp inside Claude Code. Check that Gmail (krivera@ces.plus), Zoho CRM, Zoho Books, Google Drive, Google Calendar, Google Sheets and Plaud show as connected. Anything missing: rename .mcp.json.example to .mcp.json and paste the URL from that provider's setup page. Make sure Gmail is signed in as krivera@ces.plus, not your personal Gmail, and that no Microsoft or Outlook connection is enabled in this repository.
4. Portal: there is no ready connection today. Ask Andres or Portal support for API access or for CES's Make or Zapier connection. Until then the estimator builds a Portal-ready build sheet and you or Andres load it, or you run the Portal prompt it gives you in Claude in Chrome. When you get a key, add it as a secret named PORTAL_API_KEY in the environment settings (never inside a file).
5. Test with one real job: type /new-job Tomlinson and check the report, the build sheet and the Gmail draft.
6. Schedule the recurring runs as scheduled tasks in Claude Code:
   - Weekdays 7:00 AM: /sweep
   - Weekdays 6:00 PM: /status daily
   - Tuesdays 8:30 AM: /status tuesday
   - Fridays 1:40 PM: /pipeline

## How to talk to it
- "/new-job Southeast Printing, cameras for the warehouse, site visit was today"
- "/signed Proposal 294"
- "/sweep"
- "/status tuesday"
- Or plain language: "Prepare the Andres review email for Gianakoplis" and it routes to the right agent.

## What it will never do
Send an email, send a proposal or signature request, approve a sales order, delete anything, or touch Clean Tec Outsourcing. Those are blocked in .claude/settings.json and in knowledge/rules.md.
