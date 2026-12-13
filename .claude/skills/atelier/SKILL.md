---
name: atelier
description: "One design studio skill bundling four: Hallmark (new pages that look designed, not generated), Impeccable (design-director layout audit, critique and 390px mobile polish), Emil Design Eng (spring physics, tactile micro-interactions, animation polish) and Hairline (interactive 1px isometric SVG figures in one HTML file). Use when the user runs /atelier or names any of the four, or asks to build, redesign, audit, polish or animate a frontend, or to draw an isometric line illustration."
argument-hint: "[hallmark | impeccable <command> | emil | hairline <idea> | hairline adopt <file.svg>] [target]"
---

# Atelier

Four design skills under one name. Each lives in its own folder here, unchanged except for paths, and keeps its own rules. This file only routes.

Skill folder: `.claude/skills/atelier/` (below, `<atelier>`). When a mode's file mentions `<skill-dir>`, the skill's own directory, or a relative path such as `scripts/…`, `references/…` or `examples/…`, resolve it inside that mode's folder.

## Modes

| Mode | Folder | Read first | Use for |
| --- | --- | --- | --- |
| `hallmark` | `<atelier>/hallmark` | `hallmark/SKILL.md` | Building a new website, landing page or page from scratch so it looks designed, not generated. A redesign of an existing page only when the user says `hallmark` (e.g. `/atelier hallmark redesign path/to/page`). |
| `impeccable` | `<atelier>/impeccable` | `impeccable/SKILL.md` | Senior design-director work on an existing frontend: `audit`, `critique`, `layout`, `polish`, `adapt` (mobile, 390px), `typeset`, `harden` and the rest of its commands. |
| `emil` | `<atelier>/emil` | `emil/SKILL.md` | Motion and feel: spring physics, press and hover states, transitions, gestures, drag, popover origin, tooltip timing, the tactile details. |
| `hairline` | `<atelier>/hairline` | `hairline/SKILL.md` | One interactive isometric line figure (1px strokes, answers the pointer), shipped as a single self-contained HTML file. `hairline adopt <file.svg>` turns an existing SVG into one: read `hairline/adopt.md`, which hands off to `hairline/SKILL.md`. |

## Routing

1. If the first word of the arguments is a mode name (`hallmark`, `impeccable`, `emil`, `hairline`), use that mode and pass the rest of the arguments to it as if its own command had been run. `/atelier impeccable audit src/` means Impeccable with `audit src/`.
2. If the first word is an Impeccable command (`audit`, `critique`, `polish`, `layout`, `adapt`, `typeset`, `animate`, …), use Impeccable with those arguments.
3. Otherwise pick from the request: a new page means `hallmark`; reviewing or fixing an existing UI means `impeccable`; how something moves or feels under the finger means `emil`; an isometric illustration or figure means `hairline`.
4. Read the chosen mode's file in full before doing anything else, then follow it exactly as if it had been invoked directly. Load another mode's file only when the work actually reaches it.
5. With no arguments and no request, reply with one short line listing the four modes and an example of each, and wait.

## Full pass

When the user asks for everything (`/atelier full <brief>`, "use all of them", "the full treatment"), run the modes in this order, each one's rules binding while it runs:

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
