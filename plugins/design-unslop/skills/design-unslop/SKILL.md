---
name: design-unslop
description: "Plan-first design for websites, landing pages, dashboards and web apps. Runs 5 core skills in order: ui-ux-pro-max sets the design system (palette, fonts, spacing, style); frontend-design picks a bold, memorable direction; impeccable critiques and polishes; web-design-guidelines audits usability, accessibility and metadata; webapp-testing screenshots phone, tablet and desktop sizes and fixes what fails. For each request it also picks specialists from a built-in library of 312 guides (Emil Kowalski, Jakub Krehel, Meng To, tastemaker, garden, landing-page-design, designer-skills) covering animation, typography, color, layout, copy, forms, accessibility, conversion, 3D/WebGL, illustration and UX laws. Shows one combined plan and writes no code until the user approves it. Use when asked to design, redesign, polish, 'unslop' or de-template a UI, or to make it not look AI-generated, even if the skill isn't named."
---

# Design Unslop

An orchestrator. It does not design anything itself. It runs five core skills in a fixed order, adds the specialists that fit **this** ask, merges everything into **one plan**, and stops for the user's approval. Only after a clear "yes" does it build.

This skill is written to work in any agent that reads `SKILL.md` skills (Claude, ChatGPT, Codex, Gemini CLI, Cursor and others). All paths below are relative to this skill's folder.

## The core pipeline (always runs, in this order)

The order matters because each step narrows the next one:

| # | Skill | Job | Why it sits here |
|---|-------|-----|------------------|
| 1 | `ui-ux-pro-max` | Create the design system | Tokens (color, type, spacing, style) are the foundation; everything after reads from them. |
| 2 | `frontend-design` | A bold, memorable direction | Direction applied on top of a system stays consistent; without a system it drifts. |
| 3 | `impeccable` (+ `baseline-ui`) | Critique + polish | Critique needs a direction to judge against. |
| 4 | `web-design-guidelines` (+ `fixing-accessibility`, `fixing-motion-performance`, `fixing-metadata`) | Audit + fix usability | Rule-level audits come after taste decisions, so they fix and don't fight them. |
| 5 | `webapp-testing` | Screenshot + fix | Only rendered pixels prove the earlier steps landed. |

The core skills ship next to this one, in the same `skills/` folder. Open each one when its step comes, not all at once. If your app has a skill loader, use it with the skill's name. Otherwise read `../<skill-name>/SKILL.md` directly.

## The specialist library (picked per ask)

The core five are generalists. `library/` holds specialists that go deeper on one aspect. A specialist **deepens** the core step its aspect belongs to and never replaces that step. Each specialist is a folder with a `GUIDE.md`: read `library/<path>/GUIDE.md`, and read the files next to it only when the guide sends you there. They are named `GUIDE.md` rather than `SKILL.md` on purpose, so that apps don't load all ~300 of them as separate skills.

### How to choose
1. List the aspects the ask touches, from both what the user said and what you see in the UI. Include the expectations they imply: "make it feel premium" touches typography, color and motion. "Conversion is bad" touches landing-page structure and copy.
2. For each aspect, take the best one or two specialists from the routing table below. When the table doesn't cover it, search [references/library-index.md](references/library-index.md) for the aspect's keywords (it lists every guide with a one-line description). Don't read the index top to bottom.
3. Keep the total small, usually 2–6 specialists. Each one costs context, and too many voices give conflicting advice. Pick the one that answers the **actual problem**: "the animation doesn't make sense" is a purpose question (`emilkowalski/remove-animations`, `review-animations`), not a performance question (`animation-performance`).
4. Order of authority when advice conflicts: **the user's brief > the approved design system (Step 1) > core skill > specialist.** Record each conflict and how you resolved it in the plan.

### Routing table

| When the ask is about… | Specialists (path under `library/`) | Deepens step |
|---|---|---|
| Anti-slop, "looks AI-generated", generic, templated | `tastemaker/tastemaker`, `mengto/ui/no-ai-design-slop`, `mengto/ui/audit-ai-design-slop` | 2, 3 |
| Choosing between directions, exploring options | `garden/web-design-engineer` (proposes 3 contrasting directions), `emilkowalski/prototype`, `jakubkrehel/variant` | 2 |
| A specific visual style or aesthetic (glass, editorial, brutalist, paper, dark tech, skeuomorphic…) | search the index under `mengto/web-design/` for the style word | 2 |
| Animation: whether it should exist, purpose, timing, easing | `emilkowalski/review-animations`, `emilkowalski/remove-animations`, `emilkowalski/animate`, `jakubkrehel/better-motion` | 3 |
| Many elements moving together, sequencing | `emilkowalski/choreograph` | 3 |
| Where motion is missing | `emilkowalski/find-animation-opportunities` | 3 |
| Janky or slow animation | `emilkowalski/animation-performance` (+ core `fixing-motion-performance`) | 4 |
| Gestures, drag, sheets, springs, "feels like Apple" | `emilkowalski/gestures`, `emilkowalski/apple-design`, `owl-listener/interaction-design/gesture-patterns` | 2, 3 |
| Scroll storytelling, GSAP, cinematic scroll | `mengto/web-design/gsap-scrolltrigger-storytelling`, `mengto/web-design/cinematic-scroll-storytelling`, `mengto/web-design/animation-on-scroll` | 2 |
| 3D, WebGL, Three.js, shaders, particles | search the index under `mengto/3d/` and `mengto/web-design/` (threejs, webgl, shader, particle) | 2 |
| Typography | `jakubkrehel/better-typography`, `owl-listener/ui-design/typography-scale`, `owl-listener/visual-critique/critique-typography` | 1, 3 |
| Color, palette, contrast, dark mode | `jakubkrehel/better-colors`, `owl-listener/ui-design/color-system`, `owl-listener/ui-design/dark-mode-design` | 1 |
| Layout, spacing, grid, hierarchy, responsive | `jakubkrehel/better-layout`, `owl-listener/ui-design/layout-grid`, `owl-listener/ui-design/spacing-system`, `owl-listener/ui-design/visual-hierarchy` | 1, 3 |
| Surfaces, radius, shadows, icon polish | `jakubkrehel/better-ui`, `mengto/web-design/beautiful-shadows`, `emilkowalski/emil-design-eng` | 3 |
| Landing page, conversion, pricing page | `elayadesign/landing-page-design`, `mengto/web-design/landing-page`, `mengto/web-design/pricing-page` | 2 |
| Copy, labels, errors, empty states | `jakubkrehel/better-writing`, `owl-listener/designer-toolkit/ux-writing` | 3 |
| Forms, errors, loading, onboarding, navigation, search | `owl-listener/interaction-design/` → `form-design`, `error-handling-ux`, `loading-states`, `onboarding-design`, `navigation-patterns`, `search-ux` | 3, 4 |
| Feels cluttered, too many choices, hard to use (UX laws) | `owl-listener/interaction-design/` → `hicks-law`, `fitts-law`, `millers-law`, `jakobs-law`; `owl-listener/visual-critique/critique-information-density` | 3 |
| Accessibility beyond the core audit | `jakubkrehel/better-accessibility` | 4 |
| Edge cases, long text, empty and error states | `emilkowalski/break-ui`, `jakubkrehel/break`, `jakubkrehel/state-machine` | 4, 5 |
| Mobile web should feel native | `emilkowalski/mobile-native` | 4 |
| Which UI library to use (toasts, drawers, command menu…) | `emilkowalski/pick-ui-library` | 2 |
| Charts, dashboards, data viz | `owl-listener/ui-design/data-visualization` | 1, 2 |
| Illustrations, spot art | `tastemaker/tastemaker/ideagram`, search `mengto/illustration/`, `owl-listener/ui-design/illustration-style` | 2 |
| Building from Figma or a screenshot | `jakubkrehel/build-design`, `elayadesign/figma-designer` | 2 |
| Design tokens, design system, theming | `owl-listener/design-systems/` → `design-token`, `theming-system`, `component-spec` | 1 |
| A broad review across every area | `jakubkrehel/better-interface` (one ranked report) | 3 |
| Reviewing a PR or a diff for UI regressions | `jakubkrehel/interface-review` | 4 |
| Motion video or product film (MP4) | `garden/motion-showreel` | outside the web pipeline |
| Long-form article page | `garden/beautiful-article` | 2 |
| Research, personas, strategy (only when asked) | search the index under `owl-listener/design-research/` and `owl-listener/ux-strategy/` | before 1 |

Notes on the library:
- Meng To's guides often point to a `demo/` folder. The demos are not bundled, to keep the package small. Each guide's `GUIDE.md` is enough to work from. The demos are in the source repo listed in `library/mengto/SOURCE.txt`, under `agent-skills/<category>/<skill>/demo/`.
- Some guides (for example tastemaker's `fetch_photos.py` and `fetch_icons.py`, or `motion-showreel`) download assets or write files. Treat those as Phase 2 actions, not planning.

## When you can't run code or reach the project

In a chat app with no shell or project access, some steps lose their tools: ui-ux-pro-max's search script, impeccable's engine and webapp-testing's browser. Don't stop. Do each step by reasoning from the skill's written guidance and its reference files, and ask the user for what you can't see: code snippets, screenshots, the live URL. In the plan, say which checks were reasoned rather than run. Step 5 then becomes a written test checklist for the user or a coding agent to run.

---

## Phase 1: Plan (read-only, no code)

The user wants to see and approve the whole plan before a single line of code exists. So in this phase you **do not create or edit any project file**: no components, no CSS, no config, and no `--persist` design-system files. You may read the project, run read-only commands, and run analysis scripts that only print output. If a step's skill tells you to write a file now, hold that write for Phase 2 and add it to the plan.

### 1.0 Understand the target and pick specialists
- Find out what is being designed. Is it a new page/app or an existing UI? What is the stack (check `package.json` and similar)? What is the product, who uses it, and what is the main job of the surface?
- If the product, audience or goal is unclear, ask **once**, in one short message, before running the steps. Don't guess a brief: every later step depends on it.
- Choose specialists as described in "How to choose" above, and note which core step each one deepens. Read each one's guide when its step comes, not all up front.

### 1.1 Step 1: design system (`ui-ux-pro-max`)
Open the skill and follow its "Generate Design System" step, **without `--persist`**, so nothing is written. Use `--stack` if a stack was detected. Record the style, palette (hex and semantic roles), type pairing, spacing and effects it recommends, and its anti-patterns. Apply any Step 1 specialists (typography, color, tokens) to sharpen these choices.

### 1.2 Step 2: direction (`frontend-design`)
Open the skill. Using the Step 1 system as the base, choose one opinionated direction specific to this subject: hero concept, typographic treatment, layout idea, and the one thing people will remember. Step 2 specialists (anti-slop, style presets, landing-page structure, 3D, scroll storytelling) feed in here. Where the direction overrides a Step 1 token, say which token and why.

### 1.3 Step 3: critique (`impeccable`)
Open the skill and use only its planning commands: `critique` for an existing UI, `shape` for new work. Don't run `polish` or any other command that edits files. If the skill's launcher has to download its engine on first run and that fails or is refused, follow the skill's own "Launcher unavailable" fallback rather than stopping. Record each problem found and the polish checklist the build must meet. Step 3 specialists (motion, copy, surfaces, UX laws) add findings and criteria in their area. For an existing UI, `baseline-ui` (and the read-only `improve-ui`) can add findings.

### 1.4 Step 4: usability audit (`web-design-guidelines`)
Open the skill. For an existing UI, audit the real files and record findings as `file:line`. For a new UI, turn the guideline rules that apply to this surface into acceptance criteria. Pull in `fixing-accessibility`, `fixing-motion-performance`, `fixing-metadata` or Step 4 specialists only when there is something in their area.

### 1.5 Step 5: test plan (`webapp-testing`)
Open the skill. Plan how the result will be checked: how to start the server, which pages and states to cover, and which viewports (at least 375, 768 and 1440 wide). Also list what each screenshot must show to count as passing. Add edge-case states if an edge-case specialist was picked. Don't run it yet unless there is an existing UI worth taking "before" screenshots of. Those screenshots are read-only and help the plan.

webapp-testing needs Python Playwright. If `import playwright` fails, look for a virtual environment that has it (for example `~/.venvs/playwright/bin/python`). If there is none, put "install Playwright in a virtual environment" in the plan as a Phase 2 prerequisite.

### 1.6 Present the plan and stop
Merge everything into the template below. Resolve conflicts between the skills yourself and say how you resolved each one. Never hand the user a pile of separate reports. Keep it skimmable: the user is deciding, not reading a thesis.

If your app has a plan-approval step (Claude Code's plan mode, for example), submit the plan through it. Otherwise post it and end with: **"Approve this plan, or tell me what to change. I won't write any code until you approve."**

Then **stop**. "Looks interesting" or a follow-up question is not approval. Answer the question, revise the plan if needed, and ask again. Only an explicit go-ahead ("approved", "go", "yes, build it") starts Phase 2. If the user changes part of the plan, re-present only the changed sections and ask again. If they ask for a different or extra specialist, swap it in and re-run only the step it deepens.

```markdown
# Design Unslop Plan: <surface name>

## Brief
Product, audience, main job of this surface, stack. (3–4 lines)

## Specialists picked
| Aspect of the ask | Specialist | Deepens step | Why this one |

## 1. Design system (ui-ux-pro-max)
- Style:
- Palette: primary / secondary / accent / surface / text (hex + role)
- Type: display / body, with scale
- Spacing & radius scale:
- Anti-patterns to avoid:

## 2. Direction (frontend-design)
- The concept in one sentence:
- Hero:
- Typography treatment:
- Layout:
- Memorable detail:
- Overrides to Step 1 (and why):

## 3. Critique & polish targets (impeccable + specialists)
- Problems found (existing UI) / risks to avoid (new UI):
- Polish checklist the build must meet:

## 4. Usability acceptance criteria (web-design-guidelines + specialists)
- [ ] criterion (or `file:line` finding to fix)

## 5. Verification (webapp-testing)
- Server command:
- Pages/states × viewports:
- Pass criteria per screenshot:

## Files to create / change
| File | Change | Step |

## Conflicts resolved
- <skill X said A, skill Y said B> → chose <C> because <reason>

## Reasoned, not run (only in apps without code execution)
- <check> — how it was judged instead

## Open questions (if any)
```

---

## Phase 2: Build (only after explicit approval)

Carry out the approved plan in the same order, so each step builds on the one before. Apply each specialist inside the step it deepens:

1. **System.** Write the tokens and design-system files from Step 1 (now `--persist` is fine, into the project root).
2. **Direction.** Build the UI with Step 2's direction on top of those tokens.
3. **Polish.** Run `impeccable` (`polish`, plus any commands the plan named) and the Step 3 specialists against the Step 3 checklist.
4. **Audit.** Re-run `web-design-guidelines` (and any Step 4 specialists) on the changed files, and fix every finding until the Step 4 criteria are met.
5. **Test.** Run the Step 5 `webapp-testing` plan: take screenshots at each viewport, compare them with the pass criteria, fix, and take them again. At most three fix rounds. If something still fails, report it instead of looping.

Stay inside the approved plan. If, during the build, you find something that needs a real change to the plan (a new dependency, a different direction, another specialist, a file outside the agreed list), pause and ask before making it. That is the promise the user approved.

Finish with a short report: what was built, which specialists shaped it, which screenshots were taken (with paths), which criteria passed, and anything left open.

---

## Maintaining the library
After adding or updating guides in `library/`, rebuild the index: `python3 scripts/build_index.py`. A new guide's main file must be named `GUIDE.md`, not `SKILL.md`. Each author folder has a `SOURCE.txt` with the GitHub repo and the commit it was copied from, plus its license.
