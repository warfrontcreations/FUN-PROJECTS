---
name: atelier
description: "One design studio skill bundling four: Hallmark (new pages that look designed, not generated), Impeccable (design-director layout audit, critique and 390px mobile polish), Emil Design Eng (spring physics, tactile micro-interactions, animation polish) and Hairline (interactive 1px isometric SVG figures in one HTML file). Use when the user runs /atelier or names any of the four, or asks to build, redesign, audit, polish or animate a frontend, or to draw an isometric line illustration."
argument-hint: "[hallmark | impeccable <command> | emil | hairline <idea> | hairline adopt <file.svg>] [target]"
---

# Atelier

Four design skills under one name. Each lives in its own folder here, unchanged except for paths, and keeps its own rules. This file only routes.

Skill folder: `.claude/skills/atelier/` (below, `<atelier>`). When a mode's file mentions `<skill-dir>`, the skill's own directory, or a relative path such as `scripts/…`, `references/…` or `examples/…`, resolve it inside that mode's folder. Each mode's main file is its `GUIDE.md` (its original `SKILL.md`, renamed so this bundle has one skill file); when a mode's files say `SKILL.md` or "this skill", they mean that mode's `GUIDE.md`.

## Modes

| Mode | Folder | Read first | Use for |
| --- | --- | --- | --- |
| `hallmark` | `<atelier>/hallmark` | `hallmark/GUIDE.md` | Building a new website, landing page or page from scratch so it looks designed, not generated. A redesign of an existing page only when the user says `hallmark` (e.g. `/atelier hallmark redesign path/to/page`). |
| `impeccable` | `<atelier>/impeccable` | `impeccable/GUIDE.md` | Senior design-director work on an existing frontend: `audit`, `critique`, `layout`, `polish`, `adapt` (mobile, 390px), `typeset`, `harden` and the rest of its commands. |
| `emil` | `<atelier>/emil` | `emil/GUIDE.md` | Motion and feel: spring physics, press and hover states, transitions, gestures, drag, popover origin, tooltip timing, the tactile details. |
| `hairline` | `<atelier>/hairline` | `hairline/GUIDE.md` | One interactive isometric line figure (1px strokes, answers the pointer), shipped as a single self-contained HTML file. `hairline adopt <file.svg>` turns an existing SVG into one: read `hairline/adopt.md`, which hands off to `hairline/GUIDE.md`. |

## Routing

1. If the first word of the arguments is a mode name (`hallmark`, `impeccable`, `emil`, `hairline`), use that mode and pass the rest of the arguments to it as if its own command had been run. `/atelier impeccable audit src/` means Impeccable with `audit src/`.
2. If the first word is an Impeccable command (`audit`, `critique`, `polish`, `layout`, `adapt`, `typeset`, `animate`, …), use Impeccable with those arguments.
3. Otherwise you decide, from the request, which modes the work needs: one, several or all four. Use every mode the work genuinely calls for and none it does not:
   - a new site or page (portfolio, landing page, product page) → `hallmark` to build it, then `emil` for its interactions, then `impeccable` (`audit`, `adapt` at 390px, `polish`) before handing it back; add `hairline` when the page wants an illustration, a hero figure or a diagram of an object;
   - reviewing, fixing or tightening an existing UI → `impeccable`, plus `emil` when the problem is motion or feel;
   - how something moves or feels under the finger → `emil`;
   - an isometric illustration or figure on its own → `hairline`.
   Before starting, state in one line which modes you chose and why (e.g. "Using hallmark → hairline → emil → impeccable: new portfolio with a hero illustration."), so the user can redirect. Run them in the Full pass order below.
4. Read each chosen mode's file in full when its step begins, then follow it exactly as if it had been invoked directly. Do not load a mode you did not choose.
5. With no arguments and no request, ask in one short line what they want to make or fix, and wait.

## Full pass

Whenever more than one mode runs (chosen by you in step 3, or forced with `/atelier full <brief>`, which runs all four), run them in this order, skipping any not chosen, each one's rules binding while it runs:

1. **hallmark**: build the page. Its Floor holds for the rest of the pass.
2. **hairline**: draw any illustration the page needs as a Hairline figure and embed its HTML (an iframe or the inlined SVG and script).
3. **emil**: add and tune interactions and motion: springs, press states, transitions. Every animation keeps Hallmark's reduced-motion fallback.
4. **impeccable**: `audit`, then `adapt` at 390px wide, then `polish`. Fix what it finds.

Where two modes disagree, the earlier mode's hard rules win over the later mode's preferences: Hallmark's Floor is never broken to satisfy a later step.

## Credits

Bundled under their licenses (each folder keeps its `LICENSE`):
- Hallmark (MIT, Hallmark contributors / Nutlope)
- Impeccable by Paul Bakaus (Apache 2.0), github.com/pbakaus/impeccable
- Emil Design Eng by Emil Kowalski (MIT), github.com/emilkowalski/skill
- Hairline by Lucas Marques (MIT), github.com/lucasmarkes/hairline
