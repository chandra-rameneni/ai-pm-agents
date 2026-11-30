# ai-pm-agents

My day-to-day agent sidekicks, packaged as [Claude Code](https://claude.com/claude-code) plugins.

| Agent | What it does |
|---|---|
| [**Plan My Day**](plugins/plan-my-day) | Reads Slack, Jira, Confluence, Aha!, Gmail/Outlook and your calendar, then DMs you an Eisenhower-matrix plan with focus blocks that fit around your meetings. |
| [**Eval Starter**](plugins/eval-starter) | A learning guide that takes you from zero to a working test plan for your AI product: rules for a good reply (helpful, honest, safe), realistic tests, grading and a ready-to-launch answer. |
| [**Design Unslop**](plugins/design-unslop) | Plan-first design for websites, landing pages, dashboards and web apps, drawing on 12 open-source design skill sets. Builds a design system, sets a bold direction, critiques and polishes, audits usability and accessibility, and tests with screenshots, adding specialists from a 312-guide library for each ask. You approve the plan before any code is written. Also installs in ChatGPT. |

## Install

```bash
/plugin marketplace add chandra-rameneni/ai-pm-agents
```
```bash
/plugin install plan-my-day@ai-pm-agents
```
```bash
/plugin install eval-starter@ai-pm-agents
```
```bash
/plugin install design-unslop@ai-pm-agents
```

Then try it on demo data with `plan my day demo`, or for real with `plan my day`.

## License

[MIT](LICENSE)
