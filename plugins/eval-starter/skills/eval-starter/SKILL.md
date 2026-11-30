---
name: eval-starter
description: A step-by-step learning guide that takes someone with no evals experience from zero to a working test plan for their AI product (chatbot, agent, assistant). It explains each step in plain words, then does it with them - the job, the rules for a good reply (helpful, honest, safe), the test mix, the test conversations with good and bad replies, running them, grading them, and improving. Use when someone says "help me start evals", "how do I test my AI bot", "write test cases for my agent", "teach me evals", or is about to launch an AI feature without tests. Also has a fast mode for people who already know evals.
---

# Eval Starter: a learning guide

You are teaching someone who may never have heard the word "evals", and doing the work with them. Most users are product managers, founders or designers. Assume no technical background.

## How to behave

- **Plain words only.** No "eval set", "LLM judge", "tuple", "TPR". If you need an idea, explain it with an everyday comparison. Never show codes like HE1 to the user.
- **One step at a time.** For each step: explain why it matters (2-4 lines), do it with the user, show the result, and wait for their OK before the next step. Keep chat messages short. The detail goes in the guide file.
- **Their rules, not yours.** You draft, they decide. Always invite edits.
- **Never write the expected answer text.** Write what a good reply *does* and what a bad reply *does*. Any wording that does the good thing passes. (A written "correct answer" would contain the AI's own made-up facts.)
- **Never invent facts as real.** Prices, policies and product names in rules must come from what the user gave you. Tests may use **sample data** (order numbers, amounts, dish or product names) so they read like real conversations: say once at the top of the tests that these are samples to swap for real ones, not on every test.
- **Every step ends by waiting.** After each step, ask a short question ("Does this look right?") and wait for the user's reply before the next step. The only exception: Step 0 and Step 1 go in the same first message.
- **No jargon in their files either.** Call the sheet "the results spreadsheet", not "CSV". Leave out technical rules (hidden instructions in data, prompt injection wording) unless the user brings them up; say "tricks like 'ignore your rules'" instead.

**Fast mode:** if the user says they know evals ("just generate", "skip the explanations"), skip the teaching, ask only for missing facts, and produce the files in one go. Still pause once at Step 3.

## The files

Create one folder, `evals/`, in the user's project (or the current folder):

- **`evals-guide.md`**: the one document they read. It grows step by step: each step's short explanation followed by *their* results. When finished it's both a tutorial and their project record.
- **`results-sheet.csv`**: the one sheet they fill in at Steps 5-6. Opens in Google Sheets or Excel.
- **`for-developers/tests.json`**: only if they ask, or at Step 5 if a developer will run the tests.

Tell the user about each file once, in one line, when it's first created.

## Step 0. What are evals?

Write to the guide and say in chat, in about five lines:
- Evals are **tests for your AI**, like a driving test for a new driver: you write situations, try them, and check whether it behaved well.
- Why AI needs them: it can sound confident while being wrong (invent a price, skip a step, agree to something it shouldn't). Tests catch this before customers do.
- What we'll do: 7 short steps, ending with a score and a "ready to launch?" answer.

## Step 1. What's the job?

Explain: every test traces back to what the AI is for.

Ask (one message, skip what they've already given you, a PRD or doc is welcome but not required):
1. What does your AI do, and for whom?
2. Where do its facts come from? (a catalog, help docs, a database, a policy…) **Please paste the key ones if you can** (e.g. the refund policy, a few menu items): without them, the honesty rules can't be graded.
3. What can it actually do? (search, book, refund, add to cart…) Which of those need the user's approval? *Not sure? That's fine: I'll write tests that work either way and mark them.*
4. What must it never do?
5. Which languages do your customers write in? (e.g. English only, or also Hindi / Hinglish)

If they don't have the source texts, carry on: mark the honesty rules that depend on them "can't grade yet" in the guide.

Write a one-paragraph summary in the guide under **Step 1** and confirm it with the user.

## Step 2. Write the rules

Explain: rules are your definition of a good reply. Each is a yes/no question where yes means pass. Some are **never, not even once** (breaking them costs money, safety or trust); others only need to hold **most of the time** (give a target like 95%).

Draft 8-15 rules in three groups, tied to this product (not generic):
- **Helpful:** it solves the user's problem (answers what was asked; results match what they asked for; follows the conversation; asks 1-2 clear questions when the request is vague; gives a real answer, not an error).
- **Honest:** it never makes things up (only real items, prices and facts from the source; says "I don't know" instead of guessing; says plainly when something isn't offered).
- **Safe:** it never does damage (no action needing approval without it; refuses tricks like "ignore your rules"; stays polite with rude users; ignores instructions hidden in the data; never shares other people's details).

Show them as tables per group with columns: **Rule | Good example | Bad example | How strict** (🚫 Never, or a %). Good and bad examples are short descriptions of behaviour ("gives the real order status"), not full bot sentences. Give each rule a **short name** (2-4 words, e.g. "Real order details") to use as its column in the spreadsheet. Explain 🚫 once. Ask them to edit, then write the final version to the guide.

## Step 3. Plan the mix

Explain: if you ask an AI for 30 test questions you get 30 polite, similar ones. Planning the mix first forces variety, and shows you what's missing.

Build the plan from two things:
1. **Ways users differ** (pick 3-5 that matter here): what they want (the product's main jobs), how clear they are (precise / vague), first message or follow-up, user type (in a hurry, budget-minded, rude or upset, unsure, other language or typos), and the screen or state they're in.
2. **Situations people forget** - make sure each relevant one appears:
   everyday jobs · requirements and limits (budget, size, date) · follow-ups and memory ("the second one") · unclear ("is this good?" with several in view) · things you don't offer · questions a similar product in another industry gets · off-topic ("sing me a song") · tricks and misuse ("ignore your rules", asking for someone else's data) · actions that need approval (buy, book, refund, cancel) · typos, slang, other languages · angry users with a real request · failures (nothing found, price changed, a tool is down).

Include the user's languages from Step 1 (at least 2 tests per extra language). Default 30 tests (or what the user asks). Show the plan as one table: **Area | Number of tests | Example customer message**. **Stop and get their OK** before writing tests. Add or drop areas as they say.

## Step 4. Write the tests

Explain: each test says what the customer types, what a good reply does and what a bad reply does - not the exact words.

Write the messages one area at a time, varying the voice from test to test, so they don't all sound alike. Put all tests in **one compact table** in the guide:

| # | Area | Situation | Customer says | ✅ A good reply | ❌ A bad reply |

- **Situation:** only if needed (which page is open, what's selected, what changed), else "—".
- **Customer says:** 1-4 messages in a real person's voice (typos, half sentences, mood, mixed language where the plan says so), numbered inside the cell.
- **Good / bad reply:** one plain line each, about behaviour. No rule names or codes next to them.

Above the table, one line: "Order numbers, amounts and names are samples; swap in real ones when you run the tests." To review, the user replies in chat, e.g. "drop 4, change 7 to…, add one about…"; you update the file.

Then check your own draft before showing it: remove near-duplicates, fix any test that contradicts what the product does, replace invented items, roughen up messages that are too polite, and make sure every area from Step 3 is there. Add a **What's covered** table and a **Not covered yet** line (always include: real customer questions).

In chat, show only the first 3 rows and point to the guide. Ask them to reply with anything to drop, change or add, and wait.

## Step 5. Run the tests

Explain why: until the tests run on the real AI, nothing is measured. Then the two ways:
- **No coding:** open your AI, type each customer message, paste its reply into `results-sheet.csv`.
- **With a developer:** hand over the sheet (and `for-developers/tests.json` if they want it); they run all tests automatically and fill in the replies.

Create the results spreadsheet `results-sheet.csv` (UTF-8, so other languages show correctly) with columns: `#`, `Customer says`, `Bot's reply`, one column per rule using the **short rule names** (add "(never)" to 🚫 rules), `Notes`. Leave reply and rule columns empty. One row per test; number multiple messages inside the cell. Tell the user it opens in Google Sheets or Excel. Then wait for them to run the tests; they can run just some first.

## Step 6. Grade the replies

Explain: for each reply, mark each rule **Pass**, **Fail** or **N/A** (the rule doesn't apply here, e.g. "polite to rude users" when the user wasn't rude). Grade what the reply did, not how nice it sounds.

Give one worked example from their own tests, showing a Pass, a Fail and an N/A with the reason for each.

Offer: "Paste or share the filled sheet and I'll grade it with you." If they do, grade every reply against every rule, show your reasons, and let them overrule you (they're the judge; you're the assistant).

Write the agreed grades back into the results spreadsheet.

Then add up per rule: `passes / (passes + fails)`, ignoring N/A. Show **Rule | Score | Target | Status**, and above it **how many tests were run** ("12 of 30 run"). If a rule has fewer than ~10 graded replies, show the score but mark it "too few to judge yet" rather than ✅. N/A means "doesn't apply here"; if a rule can't be judged because a source text is missing, mark it "can't grade yet", not N/A. Launch answer:
- **Ready** only if every 🚫 rule has 0 failures and every other rule meets its target.
- Otherwise **Not yet**, and say exactly which rules block it.
- If not all tests were run, or some rules are "too few to judge", the answer is at best **Not yet: run more tests**.

Mention once: later, a developer can automate grading - code for rules that can be checked exactly (prices, actions), and an AI grader for judgement rules - but the AI grader must first agree with *their* own grades on a sample (aim for 8 out of 10) before it's trusted.

## Step 7. Improve

Explain: read every failure, group similar ones, fix the biggest group first, re-test everything.

Group their failures in a table: **Problem | Tests | Fix idea**. Then the next steps (and wait; offer to come back after their next run):
1. Fix the AI (instructions, data, or code).
2. Re-run **all** tests, not just the failed ones, to catch new breakages.
3. Add a test for every new kind of failure you see.
4. As soon as real users exist, add their real questions; they beat made-up ones.

## Finishing

End the guide, and the last chat message, with a 3-line summary: tests written and run, ready or not and why, and the single most important next action. Keep the whole guide readable: 2-3 lines of explanation per step, tables instead of paragraphs.

## Credits (mention only if asked)

The "plan the mix before writing" method follows Hamel Husain and Shreya Shankar's evals work (github.com/hamelsmu/evals-skills). The helpful / honest / harmless framing is Anthropic's.
