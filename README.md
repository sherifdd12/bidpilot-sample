# BidPilot: sample data for judges

BidPilot is a Forge app for Confluence, Jira and Rovo that turns a tender or RFP into a tracked compliance plan.
Built for Codegeist 2026. Demo video: https://youtu.be/BUraOq9t1kA

This repository only holds **invented sample data** to test the app. All tenders, companies and people are fictional.

| File | What it is |
|---|---|
| [NM-2026-114_tender.docx](NM-2026-114_tender.docx) | Solar street lighting tender (English + an Arabic section). The one analysed in the video. |
| [EH-2026-077_rfp.docx](EH-2026-077_rfp.docx) | A second RFP (clinic network), to have more than one bid. |
| [past-answers.md](past-answers.md) | Three "past answer" pages to paste into Confluence, so the Rovo agent can draft cited answers. |

## How to test

1. Open the installation link from the Devpost submission, choose your site and install on **Confluence and Jira**. Rovo must be enabled on the site for the agent.
2. In Jira, have any project (for example key `BID`). BidPilot asks which project to use.
3. In Confluence, create a page and attach `NM-2026-114_tender.docx` (or any tender in Word or PDF).
4. On that page open **••• → Apps → BidPilot: analyse tender**, set a closing date a few weeks ahead and click **Analyse**.
   You get every requirement with its clause, type, owner team and internal due date, the risky clauses and a Go / No-Go score.
5. In the same window: **Create Jira tasks**, **Publish compliance matrix**, **Draft clarification letter**.
   The matrix and the letter are created as child pages of the tender page.
   Then open the **Second reader** tab and click **Check what the rules left out**: it lists the paragraphs that did not
   become requirements, likely obligations first (here: clause 6.5, "Annex C form part of this specification").
   **Add as requirement** adds it with a Jira task and refreshes the matrix page. Works with or without Rovo.
6. In Jira open **Apps → BidPilot** to see all bids. Open a bid, pick an approver and request approval.
   A second user can approve or request changes. You cannot approve your own request (maker-checker).
7. Optional: create the three pages from [past-answers.md](past-answers.md) in any Confluence space.
8. In Rovo pick the **BidPilot** agent and ask, for example:
   - Which bids close this month and are we on track?
   - Who is late on the latest bid?
   - Draft an answer for the warranty requirement from our past answers
   - ما هي البنود الخطرة في المناقصة؟
   - Did the matrix miss any requirement? (the agent reviews every paragraph the rules did not extract and can add one after you confirm)

No API keys or external services are needed. All data stays in your own Confluence and Jira.
