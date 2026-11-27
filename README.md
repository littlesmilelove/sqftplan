<div align="center">
  <img src="assets/logo.png" alt="SqftPlan" width="92" height="92" />
  <h1>SqftPlan</h1>
  <p><strong>Square footage &amp; US renovation material calculators. Runs 100% in your browser.</strong></p>
  <p>
    <a href="https://sqftplan.com/">Sq Ft Calculator</a> ·
    <a href="https://sqftplan.com/tools/drywall-installation-cost-calculator">Drywall Cost</a> ·
    <a href="https://sqftplan.com/tools/carpet-installation-cost-calculator">Carpet Cost</a> ·
    <a href="https://sqftplan.com/tools/flooring-calculator">Flooring</a> ·
    <a href="https://sqftplan.com/tools/exterior-house-paint-cost-calculator">Exterior Paint</a> ·
    <a href="https://sqftplan.com/tools/shower-tile-calculator">Shower Tile</a>
  </p>
  <p>
    <img alt="2026 US Material Specs" src="https://img.shields.io/badge/specs-2026%20US%20retail-0f4c5c" />
    <img alt="Session Shared Plan" src="https://img.shields.io/badge/project-session%20shared-d97706" />
    <img alt="Inline SVG Schematics" src="https://img.shields.io/badge/schematics-inline%20SVG-475569" />
  </p>
</div>

SqftPlan is a browser-only home renovation takeoff workbench for US homeowners and DIY remodelers. Measure a room or L-shaped floor plan once, then move straight into retail material counts (boxes, 4×8/4×12 drywall sheets, 12-ft carpet roll linear feet, paint gallons, thinset and grout bags) and editable 2026 DIY-vs-Pro installation budgets.

All six pages share one active room plan through `sessionStorage`. There is no account wall, no backend calculation API, and no contractor lead-capture form.

## Live tools

| Tool | What it does |
| --- | --- |
| [Sq Ft Calculator](https://sqftplan.com/) | Measure single rooms, L-shapes, or multi-room plans in ft/in/m with cutouts subtracted, and hand off net area to downstream tools. |
| [Drywall Installation Cost Calculator](https://sqftplan.com/tools/drywall-installation-cost-calculator) | Subtract doors and windows in one click, compare 4×8 vs. 4×12 sheets, estimate mud/tape/screws, and toggle DIY vs. Pro Level 4 finish. |
| [Carpet Installation Cost Calculator](https://sqftplan.com/tools/carpet-installation-cost-calculator) | Convert sq ft to sq yd, detect 12-ft / 15-ft broadloom seams, add pad, stairs, and haul-away, and compare DIY vs. Pro Installed costs. |
| [Flooring Calculator](https://sqftplan.com/tools/flooring-calculator) | Round LVP, laminate, engineered, or solid hardwood up to whole retail cartons with 10% straight vs. 15% diagonal waste and underlayment rolls. |
| [Exterior House Paint Cost Calculator](https://sqftplan.com/tools/exterior-house-paint-cost-calculator) | Size siding gallons at 350 sq ft/gal across coats and primer, deduct doors/windows/garages, split 5-gal pails, and edit regional labor rates. |
| [Shower Tile Calculator](https://sqftplan.com/tools/shower-tile-calculator) | Map 3-wall tub/shower alcoves or walk-in showers with niche/bench adjustments, wall and floor tile boxes, thinset bags, and grout bags. |

## Features

- **Shared room plan across six tools** — the active multi-room plan is stored in `sessionStorage` (`sqftplan.project.v1`), so measuring an L-shaped room on [Sq Ft Calculator](https://sqftplan.com/) pre-populates [Flooring Calculator](https://sqftplan.com/tools/flooring-calculator), [Carpet Installation Cost Calculator](https://sqftplan.com/tools/carpet-installation-cost-calculator), and [Drywall Installation Cost Calculator](https://sqftplan.com/tools/drywall-installation-cost-calculator) with one click.
- **US building-material rounding** — outputs whole retail packages (`Math.ceil`), not raw decimals: 4×8 / 4×12 drywall sheets, 20 sq ft flooring boxes, 12-ft/15-ft carpet rolls, 5-gallon + 1-gallon paint splits, and thinset/grout bags.
- **One-click opening deductions** — subtract standard US doors (21 sq ft), windows (15 sq ft), single/double garage doors (63 / 112 sq ft), or shower niches (2 sq ft) without manual arithmetic.
- **Transparent 2026 DIY vs. Pro pricing** — [Drywall](https://sqftplan.com/tools/drywall-installation-cost-calculator), [Carpet](https://sqftplan.com/tools/carpet-installation-cost-calculator), and [Exterior House Paint](https://sqftplan.com/tools/exterior-house-paint-cost-calculator) ship with Budget, Average, and Premium US presets plus editable material and labor unit prices.
- **Zero-dependency inline SVG schematics** — every tool draws a proportional architectural SVG directly in JSX (floor plan, wall elevation with openings, 12-ft roll layout, carton grid, house elevation, and unfolded 3-wall shower).
- **Copyable shopping list** — every result card exports a plain-text takeoff and budget summary ready for the hardware store or contractor walkthrough.

## Screenshots

### Sq Ft Calculator

![SqftPlan Sq Ft Calculator with L-shaped room blocks and SVG floor plan](screenshots/home.png)

### Drywall Installation Cost Calculator

![SqftPlan Drywall Installation Cost Calculator with 4x8 sheet count and DIY vs Pro breakdown](screenshots/drywall-installation-cost-calculator.png)

### Carpet Installation Cost Calculator

![SqftPlan Carpet Installation Cost Calculator with 12-ft roll layout and square yards](screenshots/carpet-installation-cost-calculator.png)

### Flooring Calculator

![SqftPlan Flooring Calculator with whole-box rounding and waste toggle](screenshots/flooring-calculator.png)

### Exterior House Paint Cost Calculator

![SqftPlan Exterior House Paint Cost Calculator with opening deductions and pail split](screenshots/exterior-house-paint-cost-calculator.png)

### Shower Tile Calculator

![SqftPlan Shower Tile Calculator with unfolded three-wall and floor schematic](screenshots/shower-tile-calculator.png)

## Under the hood

SqftPlan is a React 19 + TanStack Start application deployed on Cloudflare Workers. The Worker serves SSR HTML, assets, and structured data; all calculator math and SVG rendering run in the visitor's browser with zero backend compute cost.

- **Takeoff & Cost Engine** — pure deterministic TypeScript in `src/lib/sqftplan.ts` covered by Vitest unit tests.
- **Shared Project State** — versioned `sessionStorage` sync (`sqftplan.project.v1`) in `src/lib/project-storage.ts`.
- **Inline SVG Diagrams** — six zero-dependency JSX schematics in `src/components/tool/sqftplan-diagrams.tsx`.
- **Verification** — Playwright E2E verifies SSR HTML, interactive math across all 6 calculators, cross-page handoff, clipboard export, and mobile SVG rendering.

See [ARCHITECTURE.md](ARCHITECTURE.md) for formula details, US packaging assumptions, and testing notes.

## Limits

- Cost outputs are 2026 US planning baselines, not stamped contractor bids; edit the material and labor rates to match local quotes.
- Complex custom geometry (curved walls, vaulted ceilings with skylights, intricate herringbone borders) may need higher waste margins than the standard 10%–15% presets.
- Project state lives in `sessionStorage` for privacy and zero-account speed; closing the browser tab clears the session.

## Repository scope

This repository is the public showcase and architecture note for SqftPlan. The production site source is maintained separately. The screenshots are 1280×800 launch images captured directly from the live calculators.

## Links

- Website: <https://sqftplan.com/>
- [Sq Ft Calculator](https://sqftplan.com/)
- [Drywall Installation Cost Calculator](https://sqftplan.com/tools/drywall-installation-cost-calculator)
- [Carpet Installation Cost Calculator](https://sqftplan.com/tools/carpet-installation-cost-calculator)
- [Flooring Calculator](https://sqftplan.com/tools/flooring-calculator)
- [Exterior House Paint Cost Calculator](https://sqftplan.com/tools/exterior-house-paint-cost-calculator)
- [Shower Tile Calculator](https://sqftplan.com/tools/shower-tile-calculator)
- [Technical note: Pure-front-end renovation takeoffs](https://xeon-space.com/posts/sqftplan-browser-only-renovation-takeoff/)
