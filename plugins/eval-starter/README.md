# Eval Starter

**A learning guide for testing your AI product, from zero.** Made for product managers, founders and designers who've never written an eval.

It walks you through 7 short steps. At each one it explains why it matters in plain words, does the work with you, and waits for your OK:

| Step | You learn | You get |
|---|---|---|
| 0. What are evals? | Tests for your AI, like a driving test | The idea in 5 lines |
| 1. What's the job? | Every test traces back to what your bot is for | A one-paragraph product summary |
| 2. Write the rules | What a good reply means: **helpful, honest, safe**, with good and bad examples | Your rules, each "never" or a % target |
| 3. Plan the mix | Why variety matters, and the situations people forget | An approved plan (e.g. 30 tests by area) |
| 4. Write the tests | Write what a good and a bad reply *do*, not the exact words | Tests to keep, change or drop |
| 5. Run them | By hand (no coding) or with a developer | A results sheet to fill in |
| 6. Grade them | Pass / Fail / N/A per rule, with worked examples | Scores and a "ready to launch?" answer |
| 7. Improve | Group failures, fix the biggest, re-test everything | A "what to fix next" list |

Already know evals? Say "fast mode" and it skips the explanations.

## Install

```bash
/plugin marketplace add chandra-rameneni/ai-pm-agents
```
```bash
/plugin install eval-starter@ai-pm-agents
```

Then say **"help me start evals for my product"**. A PRD helps, but a few lines about your product are enough.

## What you end up with

- `evals/evals-guide.md`: one document you read. It grows as you go: each step's explanation next to your results.
- `evals/results-sheet.csv`: one sheet to fill in with your bot's replies and grades (opens in Google Sheets / Excel).

See the example for a home-store shopping assistant: [guide](examples/nestwise/evals-guide.md) · [results sheet](examples/nestwise/results-sheet.csv).

## Credits

The "plan the mix before writing" step follows Hamel Husain and Shreya Shankar's [evals skills](https://github.com/hamelsmu/evals-skills). Helpful / honest / harmless is Anthropic's framing.
