# Changelog

## 0.2.1 — unreleased
Fixes from the pilot on a legacy PHP project and on Clic Moda SCZ.
- detect: legacy PHP and plain HTML apps are detected by their pages; copied libraries (jquery-ui/, bootstrap*/) are not apps; "No app detected" when nothing is found (#8, #13).
- scan: a folder in a git repository respects .gitignore (#9); libraries copied by hand are skipped and listed, --include-vendor scans them (#10); literal colors in style attributes, named colors, rgb() and hsl() (#11); code moved between files is not reported as new in --changed (#14).
- config: `input` (touch | pointer | both | auto) and `density` (compact | comfortable | spacious) per app; a web used only on computers is `input: pointer` (#12). Density sizes in visual-system.md, minimums are floors, new `oversized-ui` rule (#15).
- tokens: `--from-tailwind` reads a Tailwind v4 CSS file with `@theme` like `--from-css` (#17); canvas → bg and accent → action are mapped, and roles still missing are listed in `$extensions["ux-kit.roles-pending"]` (#20).
- detect: the root of a monorepo is not an app because of a stray `.html` when sub-apps exist, and `graphify-out/` is skipped (#18); a backend with HTML pages in `.ts`/`.js` strings is flagged under "Without UI" so it can be added by hand (#19).
- repo: `.gitattributes` keeps files in LF so the copied templates are not CRLF on Windows (#20).
- ux-guide / ux-check: variant selectors, coherence across screens, partial updates that keep focus and scroll; render.mjs --interact reports reloads, scroll jumps and lost focus (#7).

## 0.2.0 — unreleased
- New core skill `ux-laws`: the 6 core laws of UX (Fitts, Hick, Jakob, Miller, Peak-End, Aesthetic-Usability) with one deep reference per law, a declare-before-coding step and a delivery checklist. Based on the team's `leyes-ux` skill.
- Team rules become configurable severity ids: `fitts-reach`, `fitts-spacing`, `hick-options`, `hick-steps`, `jakob-conventions`, `miller-chunks`, `peak-end`, `type-levels`, `aesthetic-consistency`. `touch-target-platform` and `primary-action-competition` now default to blocker.
- `ux-check` runs the ux-laws checklist and names the law and rule id in each finding; `ux-guide` and `ux-plan-review` require the law declaration.
- `laws-of-ux.md` keeps the other laws; `myths.md` no longer calls the team's numeric limits myths.
- Blockers must be fixed before a change is declared finished, unless the team lowers the rule or approves an exception.
- Scripts: theme extraction (`tokens.mjs --from-tailwind/--from-css/--from-mui`), monorepo detection by project folders, scripts run through linked folders.

## 0.1.0 — unreleased
- Core skills: ux-guide, ux-init, ux-discover, ux-plan-review, ux-check.
- Knowledge base: laws of UX, myths, Nielsen heuristics, WCAG 2.2 across platforms, platform conventions (Material 3, Apple HIG, Fluent 2, web, desktop), visual system and DTCG tokens, states and components, forms and content, performance, data visualization, dark patterns, per-stack guides.
- Node.js scripts (no dependencies): detect (monorepo-aware), scan (multi-stack, --changed), contrast, tokens; render (Playwright, optional).
- `.ux/` templates: config.yaml, standard (users, references, user questions, brand, tokens, CHANGELOG), report.
