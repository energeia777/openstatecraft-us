# openstatecraft.us

An open-source reference library turning America's ad-hoc industrial policy into something systematic, measurable, and load-bearing.

**Edition v3.8 (Dec 21, 2026):** Ultra-minimal engraved `Overview` cover paired with the 11-pillar **Industrial Policy Tracker** (including **Hollings MEP**, progressive `+ Details` disclosure, a 4-node execution flow diagram, and 16 clickable **Execution Offices** across 5 functional columns), **Performance** (7 Vital Signs), **Architecture** (`SYSTEM MODEL` `I` → `BLUEPRINTS` `I.A`–`I.C` → collapsible `SUB-PROJECTS` `I.A.1`–`I.A.5` with `architecture_update.yml` contribution links), and **Charter** (`I. Orientation` → `II. Mission` → `III. Method` → `IV. Governance Model`). Styled with *Brygada 1918*, *Public Sans*, and *Red Hat Mono* in Classic Engraved Futurism (sharp `0–1px` corners, flat matte surfaces, zero soft shadows, inline SVG keystone favicon, canonical URL, and single-line footer).

Built as a calm, static single-page site for Senate chiefs of staff, state PUC commissioners, infrastructure investors, engineers, and operators. Long-form civilizational and philosophical theory lives separately at **opentheory.us**.

## What Is Inside

- **Living System Model — *Federal Capitalism* (flagship):** A faithful, descriptive working model of U.S. political economy—not a prescriptive ideology—tracing historical lineage and mapping federal institutions, each of the 50 states, domestic private markets, foreign capital, and global institutions. Updated continually by human contributors and their agents. Includes a 7-slide Intro Briefing deck, 2026 baseline and 7 Vital Signs, 10 Geological Strata, coalition and worked audits, downloadable `.md` Agent Pack, prompt starters, and changelog.
- **Flagship Blueprint — *Reclamation 2.0* :** 12-slide Intro Briefing deck, 5 closed-loop physical pillars, 3-layer stack, J-curve defenses, 34-task nested execution checklist, downloadable `.md` Agent Pack, and **5 Example Sub-Projects** (each with a standalone one-pager):
 1. Geothermal Compute-Industrial Cluster (UT / NV)
 2. California–Mountain West Water Exchange (CA / Lower & Upper Basin)
 3. Retiring Coal Plant Repowering (Single-Site WY / UT / CO)
 4. Subterranean Defense & Compute Pilot (UT / NV)
 5. 12–24 Month Watershed Quick-Win Pilot (Single-County Western Basin)
- **Additional Blueprints (seeded + checklists):** *Arctic Shield* and *GENIUS 2.0* .
- **Performance:** Key national capacity metrics (7 Vital Signs) across U.S. industrial, energy, fiscal, and infrastructure performance.
- **Industrial Policy Tracker (flagship standalone tab + Overview snapshot):** A starter audit tracking 11 load-bearing U.S. industrial policy pillars — BAAJA Permitting Reform, DOE LPO & OSC, DPA Title III Off-Takes, CHIPS Act Grants & Equity Conversions, Section 232/301 Tariffs, 21st Century ROAD to Housing Act, Export Controls & Investment Screening (ECRA/FIRRMA), Procurement & Demand Guarantees (BABA), Critical Minerals & Upstream Supply (Energy Act § 7002), Industrial Labor & Technical Talent (WIOA / Apprenticeships / INA), and Hollings Manufacturing Extension Partnership / MEP (15 U.S.C. § 278k) — each open to claim for quarterly review.

## Repository Structure

```text
openstatecraft-us/
├── index.html                  # Complete static web app (no build step)
├── README.md                   # Project overview & deployment settings
├── CONTRIBUTING.md                # Curation rules, merge gates & attribution
└── .github/
  └── ISSUE_TEMPLATE/
    ├── claim_policy_ledger.yml        # Quarterly audit claim for a Policy Ledger row
    ├── redline_submission.yml        # Sub-project one-pager or blueprint redline
    └── architecture_update.yml       # Update, expansion, new blueprint, or sub-project proposal
```

## Deploy on Cloudflare Pages

This repository serves a single static HTML file with no build step or package manager required.

1. Push these files to a GitHub repository (for example, `https://github.com/energeia777/openstatecraft-us`).
2. Before publishing, replace `energeia777` in `index.html` and this file with your GitHub username (optional if using relative links only).
3. In the Cloudflare dashboard, go to **Workers & Pages → Create → Pages → Connect to Git** and select your repository.
4. Use these deployment settings:
  - **Framework preset:** `None`
  - **Build command:** *(leave empty)*
  - **Build output directory:** `/`
5. Click **Save and Deploy**. Once deployed, attach your custom domain `openstatecraft.us` under **Custom domains**.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the three merge gates, human-signed trunk curation rules, and dual attribution standard (`originator` vs. `agent_assist`).


## Maintainer

Maintained by **Brett Maverick Musser** — [GitHub (@energeia777)](https://github.com/energeia777/openstatecraft-us).
