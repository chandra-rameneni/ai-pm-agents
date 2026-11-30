# Design Unslop

Plan-first design for websites, landing pages, dashboards and web apps. You say what you want ("our pricing page feels generic", "unslop this dashboard"). Design Unslop draws on 12 open-source design skill sets to build one plan. It writes no code until you approve that plan, then builds it and checks the result with screenshots.

## What it does, step by step

**Phase 1: Plan (no code is written)**

1. **Understands the target.** It works out what is being designed, whether it already exists, the tech stack, the product, the audience and the page's main job. If any of that is unclear, it asks you once.
2. **Picks specialists for your ask.** It lists what your request touches and picks 2–6 matching guides from the library (see "What it considers" below).
3. **Design system** (`ui-ux-pro-max`). Chooses the style, the color palette with each color's role, the font pairing and type scale, spacing and corner radius, effects, and patterns to avoid.
4. **Direction** (`frontend-design`). Picks one opinionated look for this subject: the hero, the typography treatment, the layout idea and the one detail people will remember.
5. **Critique** (`impeccable`, plus `baseline-ui` and `improve-ui` for existing UIs). Lists what's wrong today, or the risks for new work, and the polish checklist the build must meet.
6. **Usability audit** (`web-design-guidelines`, plus `fixing-accessibility`, `fixing-motion-performance` and `fixing-metadata` when relevant). Finds issues in existing code, by file and line, or sets acceptance criteria for new work.
7. **Test plan** (`webapp-testing`). Decides which pages and states to check, at phone (375 px), tablet (768 px) and desktop (1440 px) widths, and what each screenshot must show to pass.
8. **One plan for you to approve.** The plan covers the brief, the specialists picked and why, the design system, the direction, the critique checklist, the usability criteria, the test plan, the files it will change, and how it settled disagreements between skills. Only "approved", "go" or "yes, build it" starts Phase 2. A question or "looks interesting" doesn't.

**Phase 2: Build (only after you approve)**

It follows the same order: write the design tokens, build the direction, polish, re-audit and fix, then take screenshots, compare them with the pass criteria and fix. It does at most three fix rounds and then reports anything still failing. If the build needs something outside the plan, like a new dependency, another specialist or another file, it asks first.

## What it considers

| Area | What it looks at |
|---|---|
| Design system | Style, palette and color roles, contrast, dark mode, fonts and type scale, spacing, corner radius, design tokens, theming |
| Direction | A distinct look instead of a template, the hero, layout, visual style presets (glass, editorial, brutalist, paper, dark tech, skeuomorphic…), choosing between several directions |
| Animation | Whether something should animate at all, its purpose, timing and easing, several elements moving together, missing motion, janky motion, gestures and drag, scroll storytelling |
| Layout & polish | Grouping, alignment, grid, visual hierarchy, responsive behavior, surfaces, shadows, icons |
| Words | Labels, error messages, empty states, interface copy |
| Interaction | Forms, errors, loading states, onboarding, navigation, search, UX laws (Hick's, Fitts's, Miller's, Jakob's) |
| Usability & accessibility | Keyboard and focus, screen readers, contrast, WCAG 2.2, page metadata, mobile web feel |
| Conversion | Landing-page structure, pricing pages, conversion copy |
| Visuals | 3D, WebGL and Three.js, shaders, particles, illustrations and spot art |
| Robustness | Edge cases like long names, empty data and error states, every state of a component |
| Verification | Screenshots at three widths, pass criteria, fix rounds |

## Where the 12 repos are

You gave 13 links: Anthropic's repo twice (for `frontend-design` and `webapp-testing`), plus 11 others. That's 12 repos, and all of them are included in one of two ways:

**As skills you can see (11 skills from 5 repos).** Most apps list these by name. These run the pipeline steps.

| Repo | Skills |
|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | `frontend-design`, `webapp-testing` |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `ui-ux-pro-max` |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `impeccable` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `web-design-guidelines` |
| [ibelick/ui-skills](https://github.com/ibelick/ui-skills) | `baseline-ui`, `fixing-accessibility`, `fixing-motion-performance`, `fixing-metadata`, `improve-ui` |
| (this plugin) | `design-unslop`, which runs everything |

**As the specialist library inside `design-unslop` (312 guides from 7 repos).** These aren't listed as separate skills on purpose. 312 extra skills would crowd every app's skill list and compete to trigger. Instead, `design-unslop` reads the right guide when your request calls for it.

| Repo | In `skills/design-unslop/library/` | Used for |
|---|---|---|
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | `emilkowalski/` (20) | Animation purpose and review, choreography, gestures, Apple-style motion, edge cases, choosing UI libraries |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | `jakubkrehel/` (16) | Typography, color, layout, motion values, UI polish, copy, accessibility, full interface reviews |
| [MengTo/Skills](https://github.com/MengTo/Skills) | `mengto/` (158) | Visual style presets, landing and pricing pages, scroll effects, 3D/WebGL, illustration styles, anti-slop audits |
| [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) | `owl-listener/` (111) | UX laws, interaction patterns, design systems, visual critique, research and strategy |
| [codeswithroh/tastemaker](https://github.com/codeswithroh/tastemaker) | `tastemaker/` (2) | Anti-slop, on-brand UI generation, illustrations |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | `garden/` (3) | Three contrasting design directions, motion videos, long-form article pages |
| [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) | `elayadesign/` (2) | Landing-page conversion system, Figma design |

The full list of guides, each with a one-line description, is in [`skills/design-unslop/references/library-index.md`](skills/design-unslop/references/library-index.md).

## Install

**Claude Code**

```bash
/plugin marketplace add chandra-rameneni/ai-pm-agents
```
```bash
/plugin install design-unslop@ai-pm-agents
```

**ChatGPT** (Business, Enterprise, Edu and Healthcare plans; your admin may need to allow plugin uploads)

1. Zip the contents of this folder, so that `.claude-plugin/` and `skills/` are at the top level of the zip.
2. In ChatGPT go to **Plugins → Add → Upload plugin archive**, choose the zip, then install it.

**Codex, Gemini CLI, Cursor and other agents that read `SKILL.md` skills**

Copy the folders in `skills/` into the agent's skills folder.

**Any chat app without skills**

Paste `skills/design-unslop/SKILL.md` into the app's custom instructions. Routing works, but the specialist guides are only reachable if you attach the ones it asks for.

## What works where

| | Coding agents (Claude Code, Codex, Gemini CLI, Cursor) | Chat apps (ChatGPT, Claude.ai) |
|---|---|---|
| Plan, routing, critique | Yes | Yes |
| Reading your project's code | Yes | Only what you paste or upload |
| ui-ux-pro-max search, impeccable engine | Yes | Reasoned from the written guidance instead |
| Screenshot testing (step 7) | Yes, needs Python Playwright | Becomes a written checklist |

## Notes

- impeccable downloads its own engine from its GitHub releases on first use. The download is checked against a checksum file that ships with the skill.
- The bundled skills and guides come from other authors under MIT and Apache 2.0. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Meng To's `demo/` folders are left out to keep the package small. Each guide still works from its `GUIDE.md`.
- After adding guides to `skills/design-unslop/library/`, rebuild the index with `python3 skills/design-unslop/scripts/build_index.py`.
