# Contributing to openstatecraft.us

In the American (Tocquevillean) tradition of voluntary associations, **openstatecraft.us** stays open at the edge for independent specialists, graduate students, engineers, and builders, and tightly curated on the canonical trunk (`v1.x` releases).

This project follows a Linux-kernel curation model: anyone can fork, analyze, draft redlines, refine the living *Federal Capitalism* system model, or claim a quarterly *Policy Ledger* audit, while the canonical trunk moves only through disciplined editorial review.

## The Three Hard Merge Gates

Every proposed addition, redline, or blueprint update must clear all three gates before it can merge into the canonical trunk:

1. **Real institutional artifact.** Contributions must take the form of a concrete, inspectable artifact — a redlined term sheet, statutory citation table, capital stack model, engineering assumption sheet, or quarterly audit memo with primary sources. Essays without an actionable artifact belong outside the trunk.
2. **Fiscal discipline.** Proposals must respect hard balance-sheet constraints: **zero open-ended deficit grants**. Where public backstops, loan guarantees, or off-take agreements are proposed, identify the revenue source, sunset or milestone exit trigger, and private capital co-investment ratio.
3. **Plain institutional English.** Write for a Senate chief of staff, state PUC commissioner, or infrastructure lender. Remove internal jargon, partisan labels, and promotional language. Every claim that relies on external data must link to a verifiable primary source.

## Parallel Drafting vs. Human-Signed Canonical Trunk

- **Edge (parallel drafting):** Contributors and AI workflows may draft freely in forks, issues, `.md` Agent Packs, or pull requests without bottlenecking the main site.
- **Trunk (human-signed writes):** AI agents may assist with research, structuring, and formatting, but **no automated or unreviewed write lands on `main`**. Every merge into the canonical trunk requires review and explicit sign-off from a human maintainer.

## Dual Attribution Standard

Every accepted contribution records two distinct attribution fields in the changelog and issue/PR metadata:

- **`originator`:** The human individual, team, or working group responsible for the judgment, primary verification, and final submission.
- **`agent_assist`:** The model, tool, or `.md` Agent Pack (if any) used during drafting, synthesis, or formatting. Enter `none` if drafted entirely by hand.

Example:
```yaml
originator: "Jane Doe (Energy Systems Lab, Utah)"
agent_assist: "Reclamation 2.0 Agent Pack"
```

## How to Participate

- **Claim a Policy Ledger row:** Open the [`Claim Policy Ledger Row`](.github/ISSUE_TEMPLATE/claim_policy_ledger.yml) issue template to take responsibility for a quarterly audit of one of the 11 load-bearing U.S. industrial policy pillars.
- **Submit a redline or sub-project update:** Open the [`Redline / Blueprint Submission`](.github/ISSUE_TEMPLATE/redline_submission.yml) issue template with a concise diff, primary sources, and your attribution tags.

## Archiving Low-Traction Forks

To keep the canonical library calm, accurate, and easy to scan, experimental sub-projects, working groups, or forks that show no verified primary-source progress or active maintainer response after two quarterly review cycles may be marked **Archived** and moved out of the active navigation. Archived work remains readable in Git history and can be reopened when an active `originator` steps forward.

## Issue Templates

- `.github/ISSUE_TEMPLATE/claim_policy_ledger.yml` — Quarterly audit claim for an **Industrial Policy Tracker** row.
- `.github/ISSUE_TEMPLATE/redline_submission.yml` — Sub-project one-pager or blueprint redline.
- `.github/ISSUE_TEMPLATE/architecture_update.yml` — Living **Architecture** update, layer expansion, new blueprint, sub-project, or executable task proposal.
