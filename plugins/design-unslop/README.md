# Design Unslop

Turns "make this look good" into a plan you approve before any code is written. Then it builds the plan and checks it with screenshots.

It runs five skills in order:

1. **ui-ux-pro-max** creates the design system.
2. **frontend-design** sets a bold, memorable direction.
3. **impeccable** critiques and polishes.
4. **web-design-guidelines** audits and fixes usability.
5. **webapp-testing** takes screenshots and fixes what they show.

For each ask it also picks the right specialists from a library of about 300 design guides. Animation that doesn't make sense goes to Emil Kowalski's animation guides. Weak typography goes to Jakub Krehel's typography guide. A landing page that doesn't convert goes to the landing-page system. The library also has Meng To's style and 3D guides, tastemaker, garden and designer-skills.

## Use it

Ask for design work, for example `design-unslop: our pricing page feels generic`, or just `unslop this dashboard`. You get one plan covering the design system, the direction, a critique checklist, usability criteria, the test plan and the files to change. Nothing is built until you say "approved".

## Install

**Claude Code**

```bash
/plugin marketplace add chandra-rameneni/ai-pm-agents
```
```bash
/plugin install design-unslop@ai-pm-agents
```

**ChatGPT** (Business, Enterprise, Edu and Healthcare plans; your admin may need to allow plugin uploads)

1. Download this folder as a zip. Its top level should hold `.claude-plugin/` and `skills/`.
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
| Screenshot testing (step 5) | Yes, needs Python Playwright | Becomes a written checklist |

## Notes

- impeccable downloads its own engine from its GitHub releases on first use. The download is checked against a checksum file that ships with the skill.
- The bundled skills come from other authors under MIT and Apache 2.0. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- After adding guides to `skills/design-unslop/library/`, rebuild the index with `python3 skills/design-unslop/scripts/build_index.py`.
