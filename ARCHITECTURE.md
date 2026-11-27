# SqftPlan Architecture

SqftPlan (<https://sqftplan.com/>) is a browser-only renovation area, material takeoff, and 2026 US installation cost workbench deployed on Cloudflare Workers.

## Design principles

1. **Zero-compute browser math (CPV = $0)**: All area, waste, packaging, and installation cost formulas execute synchronously in pure TypeScript (`src/lib/sqftplan.ts`). The Cloudflare Worker only serves SSR HTML, static bundles, JSON-LD, `/sitemap.xml`, `/robots.txt`, and `/llms.txt`.
2. **One room plan across six tools**: Multi-room and L-shape dimensions measured on `/` persist in `window.sessionStorage` under `sqftplan.project.v1` (`src/lib/project-storage.ts`) and dispatch a custom `sqftplan:project` event so downstream tools prefill immediately with no account or server session.
3. **US retail package rounding**: Every estimator rounds upward (`Math.ceil`) into real US store units:
   - Drywall: `4×8` (32 sq ft) and `4×12` (48 sq ft) sheets, joint compound pails, tape rolls, and screws.
   - Carpet: square yards (`sq ft / 9`) and `12-ft` or `15-ft` broadloom roll cuts with automatic seam detection when both room dimensions exceed roll width.
   - Flooring: retail cartons (`sq ft per box`), 10% straight-lay vs. 15% diagonal waste, spare planks, and underlayment rolls.
   - Exterior paint: configurable coverage (default `350 sq ft/gal`), coat multiplier, optional primer coat, and 5-gallon + 1-gallon pail optimization.
   - Shower tile: separate wall tile and floor mosaic counts, thinset mortar bags, and grout bags with niche (`2 sq ft`), window (`4 sq ft`), and built-in bench (`+6 sq ft`) adjustments.
4. **Zero-dependency inline SVG schematics**: `src/components/tool/sqftplan-diagrams.tsx` renders six responsive `<svg>` schematics directly in React JSX — avoiding third-party charting libraries, canvas overhead, and hydration layout shift.

## Module layout

- `src/lib/sqftplan.ts` — pure calculation functions, US opening constants, 2026 Budget/Average/Premium cost tiers, and plain-text shopping-list formatters.
- `src/lib/project-storage.ts` — versioned `sessionStorage` persistence for cross-page area handoff.
- `src/components/tool/sqftplan-calculator.tsx` — interactive workbench UI for all six calculators, presets, DIY/Pro toggles, and clipboard shopping-list export.
- `src/components/tool/sqftplan-diagrams.tsx` — inline SVG architectural diagrams for floor plans, drywall elevations, 12-ft carpet rolls, flooring grids, exterior siding, and unfolded 3-wall showers.
- `src/tools/specs/*.ts` — per-page SEO/GEO specs (H1, subtitle, how-it-works steps, assumptions/limits, FAQ, and structured metadata).
- `src/server.ts` — Cloudflare Worker entry with `www.` → apex 301 redirect, `*.workers.dev` noindex guard, and `/<INDEXNOW_KEY>.txt` verification endpoint.

## Verification

- **Unit tests (Vitest)**: `tests/unit/lib/sqftplan.test.ts` tests unit conversions, L-shape cutouts, waste rounding, 4×8 vs. 4×12 sheet counts, 12-ft carpet seams, paint pail splits, shower deductions, and DIY vs. Pro cost totals.
- **End-to-end tests (Playwright)**: `scripts/e2e-sqftplan.mjs` verifies SSR HTML + JSON-LD on all six routes, `/robots.txt`, `/sitemap.xml`, `/llms.txt`, interactive presets, `sessionStorage` handoff from `/` to sibling tools, SVG rendering, shopping-list clipboard copy, and zero console errors.
