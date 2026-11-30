# Eval Starter

Kickstarts evals for an AI product. Give it a product description or PRD; it drafts:

1. **Launch-bar checks:** yes/no questions for **helpful, honest and harmless** (e.g. "Does every price match the catalog?"), each marked as a never-event or a quality target, and as a code check or an AI-judge check.
2. **A starter test set** (30 by default): realistic, messy user conversations that cover the scenarios PMs usually forget (follow-ups, ambiguity, things you don't offer, off-topic and misuse, actions that need approval, typos and other languages, angry users, failures).
3. **Expected behaviour for each:** `must` / `must not` rules per check. **Never the answer text**: rules can be checked against any wording, and an AI-written "correct answer" would carry the AI's own mistakes.

Everything is a draft for the PM to approve, then run, then improve with error analysis on real replies.

## Use

```bash
/plugin marketplace add chandra-rameneni/ai-pm-agents
```
```bash
/plugin install eval-starter@ai-pm-agents
```

Then, in your project: `start evals for this product` (point it at your PRD), or `draft 20 test cases for my support bot`.

## Output

- `evals/eval-checks.md`: the checks table
- `evals/eval-scenarios.csv`: one row per scenario, opens in Google Sheets / Excel for review: `ID, Bucket, Setup, User says, Helpful, Honest, Harmless, Notes, Status` ([example](examples/eval-scenarios.csv), from a home-store shopping agent)
- `evals/eval-scenarios.json`: the same, for test code

## Credits

Built on the dimension-tuple method from Hamel Husain and Shreya Shankar's [evals skills](https://github.com/hamelsmu/evals-skills), and Anthropic's helpful / honest / harmless framing.
