# Zoho process (from the October 28, 2026 walkthrough with Andres and Marisol)

## Which Zoho app does what
- Zoho Books: customers, quotes (estimates), sales orders, retainer invoices, invoices, purchase orders, projects time tracking.
- Zoho CRM: Deals (pipeline), contacts, leads, notes. Deals can only be made here.
- Zoho Sign: signature requests for proposals and project agreements. KR sends them.
- NEVER use the Sales Orders module or the Quotes module inside Zoho CRM. They are not connected to Books or Finance, and nobody sees what is made there.
- Approved jobs get the Books sub-status "Approve to procure". Finance sets it, not you.

## Golden rule
The customer must be the exact same record everywhere: same spelling, same capital letters. If the names differ, Zoho stops linking the Deal, quote, sales order and project. Always search Books first. If the customer does not exist, create it in Books (not CRM). It then appears in CRM.

## Project or service
- Project: design, drawings, site visits, installation or cabling, coordination meetings, hour tracking. Usually over 50,000 dollars. Example: A-Club, sales order SO-01170.
- Service: equipment replacement or upgrade, no drawings, no site coordination. Examples: Antonio Portela, Olga Fernandez (about 17,000 dollars).
- Amount is a guide. When unclear, ask KR to check with Andres.

## Steps after the client signs
1. Find the Zoho Sign completion email ("Document Proposal #<n> - <Client> has been completed") or the written acceptance. Collect: full name, company, email, phone, address, state (taxes), proposal number and total, scope.
2. Customer check in Books (golden rule).
3. Decide project or service and say why.
4. Quote in Books from the signed proposal. Flag products missing from the Books catalog and draft a note to Andres, Martín or Kevin to add them.
5. Sales order in Books from the quote. Attach the signed proposal and scope. Leave it CONFIRMED. Report the number.
6. Deal in CRM: same customer as contact, Deal name, type (new or existing business), needs project yes or no, lead source, market (audio-visual or cinema), sale type, project name (becomes the project's name), amount equal to the sales order total, closing date, stage, one-line description. Stages: Qualification, Discovery, Engineering, Proposal, Closed Won.
7. Service: Deal to Closed Won, short team email and procurement email.
8. Project: when the Deal is won, create the project from the Deal (button on the Deal). If the tool cannot press it, tell KR exactly where to click. Then edit the sales order in Books and link it in three places: the Potential field (the Deal), the Project field, and under the three dots "more information" menu, associate it with the project. Check it shows under Time Tracking, Projects. Billing: fixed cost, amount equal to the sales order total, fill the budget.
9. Project agreement for Zoho Sign (scope, responsibilities, schedule, exclusions such as permits when the general contractor pulls them). KR sends it.
10. Team kickoff email and procurement email (see team.md copy rules), plus the cost versus sale workbook.

## Florida proposal terms (from Alex's proposals)
- 7% sales tax on parts and labor; fees exempt. Confirm per job.
- Payment 60% at acceptance, 30% at trim, balance at completion, unless the job has its own terms (A-Club: deposit plus 12 monthly installments).
- 90-day warranty, 12 standard terms.

## Known issues
- KR may not have Zoho Finance access (she has Zoho One). Finance is what shows quotes and sales orders inside a Deal. Until confirmed, work in Books.
- Quotes made through Zoho Finance were not showing inside the Deal. Open issue, no owner.
- Portal has a Zoho integration (beta) that pushes accepted proposals into Zoho Books. Ask Andres whether CES uses it before you rebuild a quote by hand; if it pushed, do not create a duplicate.
