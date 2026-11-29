# ism6346_wk6
# DBS transformation roadmap — Group 6

ISM 6346 Digital Business Transformation, Week 6. A Crawl/Walk/Run roadmap, a governance RACI and a QBR dashboard for DBS Bank's 2014–2020 digital transformation, built from public sources.

Live site: [Placeholder]

## Team

| Member | Role | Owns |
|---|---|---|
| Kamil Szmyglewski | Member A: Roadmap Sequencer and Site Editor | `roadmap.html`, repository, source log, consistency check |
| William Mullarkey | Member B: Governance Designer | `raci.html` |
| Troy Gonzalez | Member C: Dashboard Designer | `dashboard.html`; built the site pages |

## Files

| File | What it is |
|---|---|
| `index.html` | About us landing page: team, target audience, benefits, novelty statement, consistency check, sources |
| `roadmap.html` | Transformation roadmap with dependency map |
| `raci.html` | Governance RACI, seven recurring decisions |
| `dashboard.html` | One-page Q4 2017 QBR dashboard, with design notes |
| `Group6-Roadmap-and-RACI.pdf` | Submission PDF for the roadmap and RACI |
| `Group6-QBR-Dashboard.pdf` | Submission PDF for the dashboard |

## Naming contract

- Page files are lowercase, one word, `.html`: `index`, `roadmap`, `raci`, `dashboard`. Do not rename them; every page links to the others by these names.
- Submission PDFs start with `Group6-` and use Title-Case words joined by hyphens.
- Images go in `images/`, named `firstname-lastname.jpg` or `.png`, under 500 KB each.
- Initiative IDs are fixed across all pages: C1, C2, W1, W2, W3, R1, R2, R3. Decision IDs are D1–D7. Source IDs are S1–S20. A change to a name or ID on one page must be made on all of them in the same pull request.

## How we work

- `main` is protected: no direct pushes. Every change goes through a pull request that another member approves.
- One branch per change, named `owner/what-changed`, for example `william/raci-d4-rationale`.
- The page owner reviews any pull request that touches their page.
- Before merging, check the consistency table on the About us page still holds.
