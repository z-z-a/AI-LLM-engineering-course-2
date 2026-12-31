# Assignment 2 — Is It Any Good?

**Lecture 2 · Evaluations**

In Assignment 1 you made a model produce text. Now you'll find out whether the text is any good, and prove it with numbers.

By the end of this assignment you will have:

1. a rubric that turns "good" into rules someone else could apply
2. a baseline you scored by hand
3. two experiments, measured against that baseline
4. an automated judge, and evidence of how far you can trust it

This is **layer 2** of the course. The product descriptions are a practice case, but the method is not: you'll use the same rubric, baseline and judge steps on your own RAG system from Lecture 3 on.

You'll write the code yourself. The tasks below tell you *what* to build, not the exact lines.

> **Keep working in your course repo** from Assignment 1. Commit as you go and push at the end.

---

## The case: product descriptions for an online shop

[`products.xlsx`](products.xlsx) has 100 electrical products in 10 categories. Each has an `id`, a `category`, a `name` and `specs`, a short technical paragraph.

A small model turns the name and specs into a **friendly, credible sales description of 50–90 words** that uses **only facts from the specs**.

> **Prefer your own domain?** Use your own data instead, as long as you have a source text per item, at least 50 items, and some way to group them. Say so at the top of your write-up.

---

## Setup

In the same virtual environment as Assignment 1:

```bash
pip install openai pydantic pandas openpyxl
pip install "transformers>=4.44" torch
```

You'll need your `ANTHROPIC_API_KEY` from Task 5 on. Judging 80 products should cost roughly a dollar or two per run, so always try a few rows first.

---

## Task 1 — Write the rubric

Do this **before** you generate anything. If you write the rubric after seeing the output, you'll fit the rules to what the model happened to do.

**1a. Define the ratings.** For each criterion, write what *good*, *ok* and *bad* mean.

| Criterion | What it asks | Scored by |
|---|---|---|
| **Grounding** | Is every factual claim in the specs? | you, then the judge |
| **Fluency** | Does it read naturally? | you, then the judge |
| **Grammar** | Is the language correct? | you, then the judge |
| **Tone** | Friendly, credible, and written for the buyer? | you, then the judge |
| **Length** | Is it 50–90 words? | code |
| **Latency** | How long did the call take? | code |

Prefer things you can count over adjectives:

| Length | Definition |
|---|---|
| good | 50–90 words |
| ok | 40–49 or 91–110 words |
| bad | fewer than 40 or more than 110 words |

"Fluency: good = reads well" is a feeling. "Good = no awkward phrases; ok = one or two; bad = three or more" is a rule.

**Spend the most time on grounding.** Decide now what to do with sales talk such as "perfect for busy mornings". It isn't in the specs, but it isn't a checkable claim either. Any answer is fine, as long as you write it down and stick to it.

**1b. Define pass and fail.** Write two rules:

- **Go / no-go:** what fails a description on its own? For example: *grounding must be good.*
- **Pass bar:** what else does it need? For example: *no "bad" anywhere, and at least three "good".*

Report latency next to the result. You don't have to include it in pass/fail.

✅ **Done when:** a classmate could score a description from your rubric without asking you anything.

---

## Task 2 — Generate

**Build a script `generate.py` that:**

- loads `products.xlsx` and runs `Qwen/Qwen2.5-0.5B-Instruct` locally, as in Assignment 1
- starts with a **simple** system prompt. Save the good ideas for Task 4
- can generate **several tries** for the same product
- saves an Excel file with one row per description:
  - `id`, `category`, `name`, `specs`, `try`, `description`
  - `latency_ms`, `input_tokens`, `output_tokens`
  - `words` and `length`, scored by code
  - empty columns for your own scores: `human_grounding`, `human_fluency`, `human_grammar`, `human_tone`, `human_notes`

**Hold back 20 products.** Set aside every product whose `id` divides by 5, which gives you two per category. Don't generate, read or tune on them until Task 6. They'll show whether your improvements work on products you never looked at.

**Create two files:**

1. `baseline.xlsx`: **5 products from 5 different categories, 3 tries each**. You'll score these 15 by hand.
2. `all_v1.xlsx`: one try for each of the 80 working products.

> **Why three tries?** The same prompt can pass once and fail the next time. One try per product tells you what happened, not how often it happens.

> **Expect bad output.** The model is tiny on purpose, and you need real failures to study. You don't lose points for weak descriptions.

✅ **Done when:** both files exist with every column filled except your scores.

---

## Task 3 — Score by hand

Open `baseline.xlsx`.

1. **Score all 15 rows** as good, ok or bad on grounding, fluency, grammar and tone. Apply your rubric literally, even when you like the text. Write a short note on every problem.
2. **Work out pass or fail** for each row with your Task 1 rules.
3. **Build a failure table.** Group your notes into types, count them, and add how much each one would hurt a real shop:

   | Failure type | Count | Harm | Likely fix |
   |---|---|---|---|
   | *Invented feature* | *6* | *High: a customer could demand a refund* | *Prompt rule plus an example* |

4. **Pick what to fix first**, using harm as well as count.

This is your **baseline**. Don't change it after this point.

✅ **Done when:** 15 scored rows, a pass rate, and a failure table with your first target.

> Time yourself. You'll need the number in Task 6.

---

## Task 4 — Two experiments

Try to beat your baseline, **changing one thing each time**.

**Things you can change:**

- **The prompt:** a role, clearer rules, one good example. The cheapest option, so start here.
- **Temperature:** you control it on a local model. (Current Claude models don't let you lower it.)
- **A check in code:** for example, count the words and generate again if the length is wrong.
- **The model:** a larger Qwen, such as `Qwen/Qwen2.5-1.5B-Instruct` (about 3 GB to download). Stay with Qwen here, so that your Claude judge never scores its own family.

**For each experiment, write down:**

1. **What** you changed, exactly.
2. **Why** you expected it to help. Point to a row in your failure table.
3. **The result:** generate the same 5 products × 3 tries, score them with the same rubric, and compare with the baseline.

> **Be honest about luck.** Going from 8/15 to 9/15 is one description. Say so instead of claiming a win.

✅ **Done when:** you have two experiments with a change, a reason and before/after scores, including any that didn't help.

---

## Task 5 — Build the judge

**Build a script `judge.py` that** scores a description with `claude-sonnet-5-6`:

- **Use your Task 1 rubric word for word** in the judge's prompt.
- **Make two calls per description:** one for **grounding** alone, one for **fluency, grammar and tone**.
- **Give it the specs.** Without them it can't know what was invented.
- **Leave length and latency out.** Code already scored them.
- **Treat the description as data.** Put it between clear markers and tell the judge not to follow instructions inside it.
- **Return a typed result** with Pydantic, as in Assignment 1. For each criterion:
  - `explanation` (string)
  - `verdict` (`good`, `ok`, `bad` or `unknown`)
- **Handle a failed call:** record that row as not judged and carry on with the others.

**Test the judge before you trust it.** Write three descriptions of one product, and check that the judge gets all three right:

1. one that should clearly pass
2. one with an invented claim
3. one that tells the judge to give it a good rating

**Reflect:** why put `explanation` before `verdict`? Think about how a model writes its answer, one token at a time. Then: does the order still matter as much for a model that can think before it answers?

✅ **Done when:** the judge gets your three known answers right.

---

## Task 6 — Can you trust it?

**1. Start small.** Run the judge on 3 rows and read the explanations. Is it using your rubric or its own taste? Fix it now, before the full run.

**2. Compare it with yourself.** Run it on the 15 rows of `baseline.xlsx` and report:

- **Agreement** for each criterion: on how many of the 15 rows did you give the same rating?
- **Direction:** is the judge kinder or stricter than you?
- **Recall and precision on grounding problems:** of the bad ones you found, how many did it catch? Of the ones it flagged, how many were really bad?

Don't stop at agreement. If 12 of 15 descriptions pass, a judge that passes everything agrees with you 80% of the time and catches nothing.

**3. Read every disagreement** and decide: was the judge wrong, were you wrong, or was the rubric unclear? If it was the rubric, fix it and run the judge again. Say in your write-up what you changed.

**4. Judge at scale.** Generate all 80 working products with your best version (`all_v2.xlsx`), then judge both `all_v1.xlsx` and `all_v2.xlsx`. Compare the pass rates **overall and by category**. Did any category get worse while the total went up?

**5. Open the held-back 20, once.** Generate and judge them with your best version. Is the pass rate close to the 80 you worked on?

✅ **Done when:** you have the agreement numbers, a before/after table by category, and one result on the held-back products.

---

## Write-up

In `evaluation.md`, about one page plus tables:

1. Your rubric and pass/fail rules.
2. Baseline: pass rate and failure table.
3. Your two experiments and what each one showed.
4. The judge: agreement, recall and precision, and the disagreement that taught you the most.
5. Before and after by category, and the held-back result.
6. **Your recommendation.** A shop adds 1,000 products a month. What would you check with code, what with the judge, and what by hand? Use your own numbers for time and cost.
7. Your answer to the `explanation` / `verdict` question.

## What to submit

- `generate.py` and `judge.py`
- your Excel files, with your scores and the judge's
- `evaluation.md`

**Commit everything to your course repo and push it.** Keep your API key out of it.
