# Fraud Signal

## Open it without installing anything

Download one of these and double-click it. Everything is in the one file, and it works offline:

- [`standalone/fraud-signal-layout-a.html`](standalone/fraud-signal-layout-a.html): layout A (Current)
- [`standalone/fraud-signal-layout-b.html`](standalone/fraud-signal-layout-b.html): layout B (Integrated)

- [`standalone/fraud-signal-design-system.html`](standalone/fraud-signal-design-system.html): the design system (principles, colour, type, components, charts, rules)

You can switch between A and B in the sidebar of either prototype file. The design system is also written up in [`DESIGN_SYSTEM.md`](DESIGN_SYSTEM.md). (The `index.html` in the repository root is only the build entry point, so it is blank on its own.)


A fraud observability dashboard concept. It shows what is happening across fraud alerts, then lets an analyst open a single case and see the evidence behind an AI-generated risk summary.

**Live demo:** https://dsunwar-stack.github.io/Fraud-Data-Visualisation/ (works once GitHub Pages is switched on: Settings › Pages › Source: GitHub Actions; until then, use the files in `standalone/`)

All data is synthetic and generated in the browser from a fixed seed. No real customers, cases or institutions appear in this project.

## Views

| View | What it shows |
| --- | --- |
| **Overview** | Alert volume per hour by risk band, risk score distribution with the auto-decline line, top risk factors, cases by type, data source health, and high-risk cases closest to their SLA. |
| **Case queue** | Every case in a searchable, sortable table, with a risk score marker (band pill, number and bar) in each row. |
| **Case investigation** | At a glance summary, Risk Hub (score per fraud type), AI summary (with its confidence and 👍 👎 feedback), Risk score card (score and thresholds in one dial in layout B, one bar in layout A, and how the score adds up), findings with Examine and Mitigate, source evidence, decision panel, investigation note, full customer profile and timeline. |

### Filters and toggles

- **Shared filters** (Overview and Case queue, kept when you switch between them): risk band, case type, data source, and include decided cases. Click a case type or data source on the Overview to filter by it.
- **Overview:** time range (12h, 24h or 48h), auto-declined line on the alert chart, and rank risk factors by number of cases or by average points.
- **Case queue:** search, sort, due within 1 hour or breached, show or hide the signals column, and compact rows.
- **Case investigation:** **Show factors** on a fraud type narrows the summary and findings to it, findings can be filtered by source, and there are toggles to hide fraud types with no signals and show flagged signals only.

## Screens

- **Overview:** alert volume, risk spread and SLA for the queue.
- **Case queue:** every open case, filterable and sortable.
- **Case:** one view of the customer across 5 systems, with the AI summary, evidence and decision.
- **Team lead › Team & SLA** (an observability screen): SLA breaches and why, assign and reassign cases, team workload, system health and AI agreement (round 21).

## Layout versions

| Version | What it is | Open |
|---|---|---|
| **A · Current** | Case page with *Source evidence* organised by platform (rounds 1–18) | Default build; switch in the sidebar |
| **B · Integrated** | One *Evidence* card grouped by question (Money, Behaviour, Account changes, Identity), with 7-day and 30-day history against the customer's usual, absolute numbers and plain terms (round 19). The AI summary and findings are written from the same data, and each links to its evidence (round 20) | Build with `VITE_VARIANT=B`, or switch in the sidebar; Pages: `/b/` |

Both live in the same code (`src/variant.tsx`), so they stay in step for A/B testing.

## Design system

See [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md). Run `npm run storybook` for live components with controls, or `npm run dev:ds` for the design system site. Once GitHub Pages is on, they're also at `/storybook/` and `/design-system.html` on the live site.

## Versions

See the [design history and feedback log](docs/versions/README.md) for every round of feedback, what changed, screenshots, and a branch with the code for each round.

## Design principles

These come from user research on an earlier LLM fraud summary concept:

1. **Exact figures, not vague terms.** Each factor gives a count and a time window ("2 indirect matches in the last 15 days"), never "recent" or "longstanding".
2. **Explain the score.** The Risk score card shows the score against the band thresholds (low 0–39 accept, medium 40–69 refer, high 70–100 decline; auto-decline at 85+) and how it adds up: a baseline plus the points each factor adds.
3. **Evidence in one place.** In layout B, one Evidence card groups the data from all five systems by question (money, behaviour, account changes, identity), each figure compared with the customer's usual (e.g. "23× usual") and with the reason it's flagged.
4. **Analyst control.** *Adjust score* (rather than "Manual adjustment") lets the analyst exclude a factor they've ruled out and see the adjusted score, band and recommendation; large changes go for a second review. *Mitigate* moves a finding to the Mitigation column, and 👍 👎 with a reason records feedback on the AI summary.
5. **Every decision has a recorded reason.** Recording an outcome needs a reason code and a written explanation. Overriding the recommendation is flagged, and the decision, reason and investigation note stay visible on the case and in its timeline.
6. **The specialist decides, not the AI.** The AI summarises the evidence. The score and recommendation come from the fraud scoring system, and the specialist makes the final call. If the AI is down or unsure, the score and evidence still work.
7. **Colour carries meaning, not instructions.** Risk is shown in red, amber and green labels and markers; the decision buttons stay neutral with one primary action, so colour never nudges the decision.

## Run locally

```bash
npm install
npm run dev
```

## Deploy

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to GitHub Pages. In the repo, set **Settings → Pages → Source** to **GitHub Actions** once.

## Stack

React 19, TypeScript and Vite, styled with **SLDS 2** (`@salesforce-ux/design-system-2`, Cosmos theme, the Enhanced Lightning UI): every colour, font, radius and shadow comes from SLDS 2 global styling hooks, and buttons, select menus, text areas, toggles, the path, tabs, tables, badges and toasts use SLDS 2 components. AI content follows the SLDS 2 **Agentic Experiences** patterns (agentic card, AI label, human feedback). Charts are hand-built SVG using the SLDS 2 data palette. Light and dark mode both come from SLDS 2 Cosmos itself.

## Project layout

```
src/
  data.ts              synthetic case, alert and source generator
  components/charts.tsx sparkline, stacked bars, histogram, gauge, bar list
  views/Overview.tsx
  views/Queue.tsx
  views/CaseView.tsx
  styles.css           design tokens and component styles
```
