# Foundry Firm 🏢

**An agent-run firm that does the whole job.**

Built for the **Homingo Hackathon (Edition 01, Agents track)**.

Foundry Firm is a working prototype of a full-stack AI firm. Pick a service, run it, and watch a team of agents do the work end to end. A human steps in only at the one decision that needs judgment.

🔗 **Live demo:** https://<your-username>.github.io/<repo-name>/

## The idea

Small businesses pay a traditional firm for bookkeeping, tax, compliance, insurance, hiring and support. Most of that work is routine. Only a few decisions need a person.

Foundry Firm lets agents do the routine steps and pauses at the **Human desk** for the single call that needs judgment. Then the agents finish the job.

## Services

| Service | What the agents do | Human decision |
|---|---|---|
| Bookkeeping | Clean and categorise transactions, build the ledger | Asset purchase or normal expense |
| Tax filing | Read documents, compute, cross-check with 26AS | Presumptive route or actual expenses |
| Compliance | Track deadlines, draft GST and PF/ESI filings | Pay late fee or request waiver |
| Insurance claims | Read policy, check evidence, fill the claim | Accept payout or contest depreciation |
| Hiring | Screen resumes, score skills, schedule interviews | Tie-break on the final shortlist |
| Customer support | Triage and answer routine messages | Refund exception for an angry customer |

## Features

- Live job progress log with agent steps
- Human desk that pauses the job and waits for a decision
- Cost and time comparison: traditional firm vs agent firm
- Running totals: jobs delivered, steps done by agents, human decisions, money saved
- Editable transaction list in Bookkeeping (try adding your own lines)
- Light and dark mode, responsive on mobile, keyboard accessible

## Tech

- Single file: plain HTML, CSS and JavaScript
- No framework, no build step, no server
- Google Fonts: Bricolage Grotesque and IBM Plex Sans

## Run locally

1. Download `index.html`
2. Double click to open it in any browser

## Deploy on GitHub Pages

1. Keep the file name exactly `index.html` in the repo root
2. Go to **Settings → Pages**
3. Select branch `main` and folder `/ (root)`, then save
4. Open the link after 1 to 2 minutes

## Note

This is a prototype. Agent steps are **simulated** to show the workflow. Fees and times are illustrative estimates for comparison, not real quotes.

## Author

Built by **<your-name>** for the Homingo Hackathon.
