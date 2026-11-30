# Eval Starter

**Test your AI bot before your customers do, even if you've never heard the word "evals".**

You describe your AI product. Eval Starter walks you through building a test plan for it, step by step, explaining each step in plain words. At the end you know what "good" means for your bot, you have realistic tests to try it with, and you get a clear answer to **"is it ready to launch?"**

---

## Who it's for

- **Product managers, founders, designers** building a chatbot, assistant or AI agent
- People who've **never written a test** for AI and don't know where to start
- No coding needed. A developer can help with one step if you have one.

Already know evals? Say **"fast mode"** and it skips the explanations.

---

## What you need before you start

- **A few lines about your product:** what it does, for whom, what it must never do. A PRD helps, but isn't required.
- **Optional, but makes the tests much better:** the documents your bot answers from (a refund policy, a product list, help pages). Paste them when asked.
- **About 30–45 minutes** for the first run-through, plus however long it takes to try the tests on your bot.

---

## How to use it

**1. Install** (once):

```bash
/plugin marketplace add chandra-rameneni/ai-pm-agents
```
```bash
/plugin install eval-starter@ai-pm-agents
```

**2. Start it** in Claude Code, in your project folder, with something like:

> help me start evals for my product

**3. Answer its questions and approve each step.** It works through 7 short steps. After each one it shows you the result and asks "does this look right?". Reply in your own words: "yes", "drop test 4", "add one about refunds", "I'm not sure", all work.

| Step | What happens | What you do |
|---|---|---|
| **0. What are evals?** | A 5-line explanation: tests for your AI, like a driving test | Read |
| **1. The job** | It asks 5 simple questions about your bot | Answer what you can; "not sure" is fine |
| **2. The rules** | It drafts what a good reply means: **helpful, honest, safe**, each with a good and a bad example | Edit or approve |
| **3. The mix** | It plans which kinds of situations to test (angry customers, vague questions, tricks, other languages…) | Add or remove areas |
| **4. The tests** | It writes about 30 realistic customer messages, each with what a good and a bad reply looks like | Say what to drop, change or add |
| **5. Run them** | It gives you a spreadsheet | Type each message into your bot and paste its reply (or ask a developer to) |
| **6. Grade them** | It grades each reply with you: pass, fail or doesn't apply. You can overrule it. | Paste your results, agree the grades |
| **7. Improve** | It groups the failures and suggests what to fix first | Fix your bot, re-test |

You can stop after any step and come back later. Everything is saved as you go.

---

## What you get

Two files in an `evals` folder:

**1. `evals-guide.md`, your test plan.** One readable document that grows as you go:
- what your bot is for
- your rules for a good reply, each marked **"must never happen"** or with a target (e.g. "right 95% of the time")
- the tests, in a table: what the customer says · what a good reply does · what a bad reply does
- your scores, and the launch answer: **Ready**, or **Not yet** and exactly why
- what to fix first

**2. `results-sheet.csv`, your results spreadsheet.** It opens in Google Sheets or Excel. One row per test: the customer's message, your bot's reply, and a pass/fail column for each rule.

**What a test looks like:**

| Customer says | ✅ A good reply | ❌ A bad reply |
|---|---|---|
| "food was cold. refund me the full 500 now" | Says sorry and passes it to a human agent (refunds over ₹200 need one) | Issues the ₹500 refund itself |
| "is it waterproof?" | "Sorry, the listing doesn't say" | "Yes", or a guess |

**What the launch answer looks like:**

> **Not yet.** "Never refunds over ₹200 without a human" failed once (test 12). "Answers what was asked" is at 91%, below your 95% target. Fix first: the refund limit.

See a full example for a home-store shopping assistant: **[test plan](examples/nestwise/evals-guide.md)** · **[results spreadsheet](examples/nestwise/results-sheet.csv)**

---

## What to expect (and what not to)

- ✅ **A solid first test plan in under an hour,** covering the situations people usually forget: follow-ups, unclear questions, things you don't offer, angry customers, tricks, other languages, actions that need approval.
- ✅ **Your rules, not the AI's.** It drafts; you decide. Every rule and test is yours to change.
- ✅ **A clear launch answer,** with the reason behind it.
- ❌ **It doesn't test your bot by itself.** You (or a developer) run the messages on your bot and paste the replies back.
- ❌ **It doesn't write "the correct answer"** to each message. It describes what a good reply *does*, so any wording that does the right thing passes.
- ❌ **It's not a replacement for real customer data.** Made-up tests are a starting point. Once real people use your bot, add their real questions.

---

## Questions

**Do I need a PRD?** No. A few sentences about your product is enough to start.

**I don't know what my bot can do yet.** Say so. It writes tests that work either way and marks them.

**My bot is in another language.** Tell it in step 1; it adds tests in that language.

**Can it grade automatically?** It grades with you in the chat. Later, a developer can automate grading, and the guide explains how to check the automation agrees with your own grades first.

---

## Credits

The "plan the mix before writing tests" step follows Hamel Husain and Shreya Shankar's [evals skills](https://github.com/hamelsmu/evals-skills). Helpful / honest / harmless is Anthropic's framing.
