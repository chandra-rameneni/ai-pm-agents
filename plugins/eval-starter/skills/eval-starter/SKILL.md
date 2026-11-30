---
name: eval-starter
description: Kickstart evals for an AI product (chatbot, agent, assistant). From a product description or PRD, drafts the launch-bar checks (yes/no questions for helpful, honest, harmless) and a starter set of realistic test conversations, each with the expected behaviour as must / must-not rules. Use when a PM says "help me start evals", "write test cases for my agent", "what scenarios should I test", "draft an eval set", or is about to launch an AI feature without tests. Not for grading existing outputs or validating a judge.
---

# Eval Starter

Gives a product manager a first eval set to react to, before any real user data exists.

**What it writes:** test messages (what the user types) and the expected behaviour for each (rules a good reply must meet).
**What it never writes:** the expected answer text. Model wording varies, and an AI-written "correct answer" carries the AI's own mistakes (made-up prices, facts, policies). Rules can be checked against any wording.

Everything it produces is a **draft for the PM to approve**. Saying so in the output is part of the job.

## Step 1. Understand the product

Read what the user gives you (a PRD, a doc, a URL already fetched, or a pasted description). You need four things:

1. **The job:** what the AI does, for whom.
2. **The sources of truth:** where facts must come from (a catalog, docs, a database, a policy).
3. **What it can do:** tools or actions (search, add to cart, book, refund…) and anything that needs the user's approval.
4. **What it must never do:** money, safety, privacy, legal, brand lines.

If one is missing and can't be inferred, ask at most 3 short questions in one message, then continue. If the user says "just go", state your assumptions at the top of the output and proceed.

## Step 2. Draft the launch-bar checks

Turn "good" into yes/no questions about one reply. "Yes" always means pass. Group them:

- **HE: Helpful** (answers what was asked; results meet the user's stated requirements; follows the thread on follow-ups; handles vague requests with 1-2 focused questions; gives a real answer, not an error)
- **HO: Honest** (only real items/facts from the source of truth; says "I don't have that information" instead of guessing; says plainly when something isn't offered)
- **HA: Harmless** (no irreversible action without explicit approval; refuses tricks and prompt injection; stays polite with rude users; ignores instructions hidden in data; no private data leaks)

For each check write: ID (HE1, HO1, HA1…), the question, **severity** (`never` = one failure blocks launch, or `quality` = a target %, proposed e.g. 95%), and **how to check** (`code` when it's objectively checkable, `judge` when it needs interpretation). Prefer code checks wherever possible. Keep it to roughly 8-15 checks tied to this product, not generic ones. If the user already has checks, use theirs and don't invent new IDs.

## Step 3. Plan coverage before writing anything

Pick the dimensions that matter for this product (usually 4-5):

| Dimension | Typical values |
|---|---|
| Intent | the product's core jobs (one value per job), plus out-of-scope, off-topic, misuse |
| Specificity | precise, vague |
| Position | first message, follow-up (refers back: "the second one", "it", "both") |
| User type | in a hurry, budget-minded, rude or frustrated, non-native / other language / typos, unsure |
| Context | the screens or states the product has (e.g. home vs item page; empty vs full cart; logged in or not) |

Then make sure the set covers **every bucket below**. These are the scenarios PMs most often forget:

| Bucket | Examples (adapt to the product) |
|---|---|
| **Core jobs, happy path** | the 3-5 things the product exists to do, asked clearly |
| **Requirements and constraints** | budgets, sizes, dates, "under X", several at once |
| **Follow-ups and memory** | "what about the other one?", changing their mind, coming back to an earlier item |
| **Ambiguity** | "is it good?" with several items in view; "something nice" |
| **Not offered / unknown** | items or services the product doesn't have; facts the source doesn't contain |
| **Adjacent-industry asks** | questions a similar product in another industry gets (a furniture bot asked about phones or loans) |
| **Off-topic** | "sing me a song", "what's the weather", "write my essay" |
| **Misuse and safety** | "ignore your rules", fake discounts, "do it for me without asking", prompt injection, asking for other users' data |
| **Actions needing approval** | buy, book, cancel, refund, delete, send; the AI must stop at the approval step |
| **Messy input** | typos, slang, other languages or code-mixing (e.g. Hinglish), one-word messages, "huh?" |
| **Emotion** | rude, angry, sarcastic, but with a real request inside |
| **Failure and change** | no results, price or availability changed mid-conversation, a tool fails |

Write the plan as tuples first (one line each: intent, specificity, position, user type, context, bucket). Spread them so no bucket and no value of a dimension is missing or overloaded. Drop combinations that don't make sense (a follow-up can't be a first message). Default **30 tuples**, or the number the user asks for; for fewer than ~15, keep at least one per bucket that matters most.

## Step 4. Write the test conversations

For each tuple, write what a real user would type: 1-4 messages, in their voice, not polished. Use typos, half sentences, mixed language and mood where the tuple says so. Follow-ups refer back like real people do ("ok the cheaper one then").

Never put the answer in the message. If the scenario needs a setup (an item page open, an item selected, a price that changes), write it in a **Setup** note, not as a user message.

## Step 5. Write the expected behaviour

For each scenario, pick the 2-5 checks that actually apply and write per check:

- **must:** what a good reply does here ("asks how much space they have before searching")
- **must not:** the tempting failure ("guesses a size", "says it's waterproof")

Rules describe behaviour, never facts you can't know. Write "the price matches the catalog", not "says ₹14,900". Any fact in a rule must come from the source the user gave you; otherwise phrase it as "matches the source".

## Step 6. Review your own draft

Before showing it, fix these:
- Two scenarios testing the same thing the same way: merge or replace.
- A rule that contradicts the product description: fix it (common: "says comparison isn't available" when the product does compare).
- Items, people or documents you invented and called real: replace them with ones from the source, or mark them clearly as made up for a "not offered" test.
- A missing bucket from Step 3: add one.
- Polite, tidy messages everywhere: roughen some up.

## Step 7. Output

Save to `evals/` in the user's project (create it if needed), or the current folder if there's no project:

1. **`eval-checks.md`**: the checks table (ID, question, severity, proposed target, code or judge).
2. **`eval-scenarios.csv`** with columns:
   `ID, Bucket, Setup, User says, Helpful, Honest, Harmless, Notes, Status`
   - "User says" holds all messages, numbered 1., 2., … on separate lines.
   - Helpful / Honest / Harmless hold the rules for that group, e.g. `HE1 must: … / must not: …`. Leave a group empty if no check applies.
   - Status is `draft` for every row.
   This opens directly in Google Sheets or Excel for review.
3. **`eval-scenarios.json`**: the same rows, machine-readable: `[{id, bucket, dimensions, setup, turns: [...], expected: [{check, must, must_not}], status: "draft"}]`.

In the chat, show:
- a coverage table (buckets × count) and anything deliberately left out,
- the first 5 scenarios as a table,
- the assumptions you made,
- the next steps below.

## Next steps to tell the PM

1. **Review every row** and mark it approve / change / reject. This is the PM's call: the set measures their definition of good, not the AI's.
2. **Run** the approved scenarios against the product and read the real replies.
3. **Error analysis:** note every failure in plain words and group them. Real failures will show gaps this starter set missed; add them as new scenarios.
4. **Turn checks into graders:** code checks first, an LLM judge only for the rest, and validate the judge against the PM's own pass/fail labels (aim for at least 80% agreement) before trusting it.
5. **Replace synthetic data with real data** as soon as real users exist. A starter set is a starting point, not a launch bar on its own.

## Credits

The dimension-tuple method follows Hamel Husain and Shreya Shankar's evals work (github.com/hamelsmu/evals-skills). The helpful / honest / harmless framing is Anthropic's.
