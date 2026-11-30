# Third-party notices

`design-unslop` (the orchestrator skill, its routing table and `scripts/build_index.py`) is by Chandra Rameneni, under the repo's [MIT license](../../LICENSE).

Everything else in this plugin is copied from these open-source repos. Each keeps its own license, which is included next to it. Changes made here: the library's `SKILL.md` files are renamed `GUIDE.md` (and links to them updated), and Meng To's `demo/` folders are left out to keep the package small.

## Core skills (`skills/`)

| Skill | Source | Commit | License |
|---|---|---|---|
| `frontend-design`, `webapp-testing` | [anthropics/skills](https://github.com/anthropics/skills) | e4bb5d9 | Apache 2.0 (`LICENSE.txt` in each folder) |
| `ui-ux-pro-max` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 968fb31 | MIT (`LICENSE`) |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 89dd7ea | Apache 2.0 (`LICENSE`) |
| `web-design-guidelines` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | 5a37a63 | MIT (stated in the source README; the repo ships no license file) |
| `baseline-ui`, `fixing-accessibility`, `fixing-motion-performance`, `fixing-metadata`, `improve-ui` | [ibelick/ui-skills](https://github.com/ibelick/ui-skills) | 8185e64 | MIT (`LICENSE`) |

## Specialist library (`skills/design-unslop/library/`)

| Folder | Source | Commit | License |
|---|---|---|---|
| `emilkowalski/` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | cdc447a | MIT |
| `jakubkrehel/` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | 672ae44 | MIT |
| `mengto/` (ui, web-design, 3d, illustration) | [MengTo/Skills](https://github.com/MengTo/Skills) | 93b6c19 | MIT |
| `owl-listener/` | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) | 9a6930c | MIT |
| `tastemaker/` | [codeswithroh/tastemaker](https://github.com/codeswithroh/tastemaker) | 792a28a | MIT |
| `garden/` (web-design-engineer, motion-showreel, beautiful-article) | [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | f2d7ade | MIT |
| `elayadesign/` | [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) | 456d9e0 | MIT |

Each library folder has its `LICENSE` and a `SOURCE.txt`.
