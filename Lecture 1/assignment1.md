# Assignment 1 — Your First LLM App

**Lecture 1 · Intro to LLM**

By the end of this assignment you will have:

1. your own Python code calling a hosted LLM
2. a tool that answers questions from a file, quotes its source, and refuses to invent
3. a small open-source model running on your own machine

This is **layer 1** of the system you'll grow through the whole course.

You'll write the code yourself. The tasks below tell you *what* to build and *which* tools to use, not the exact lines.

> **Pick your own theme.** Choose a domain that interests you: recipes, sports, personal finance, a game, your own docs. Use it to shape your prompts, your questions, and the file you use in Exercise 1c.

> **Start a fresh repo.** Create a **new Git repository**, commit your work there, and **push it to a remote** (e.g. GitHub). You'll keep building in this same repo in the coming lectures.

---

## Setup (do this once)

Use **Python 3.12 or newer** and work inside a **virtual environment**:

```bash
python3 --version                # confirm 3.12+
python3 -m venv .venv            # create the environment
source .venv/bin/activate        # macOS / Linux  (prompt should show (.venv))
# .venv\Scripts\activate         # Windows
```

Activate it again in any new terminal before running your scripts.

Install the packages:

```bash
pip install openai pydantic
pip install "transformers>=4.44" torch
```

You'll need a **Claude (Anthropic) API key**. Set it as an environment variable so it never appears in your code:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."       # macOS / Linux
# setx ANTHROPIC_API_KEY "sk-ant-..."       # Windows (then open a new terminal)
```

Add a `.gitignore` that contains `.venv/` before your first commit, and never commit your key.

> We use the **OpenAI library**, pointed at **Anthropic's OpenAI-compatible endpoint**, so the same client code talks to Claude. Many providers accept this same shape: switching means changing `base_url`, `api_key` and `model`.

---

## Exercise 1 — Hello, LLM

**Goal:** call a hosted model from Python and print its reply.

**Build a script `hello_llm.py` that:**

- uses the `openai` package
- creates an OpenAI client that talks to Claude:
  - **`base_url`**: `https://api.anthropic.com/v1/`
  - **`api_key`**: read from the environment (`os.environ["ANTHROPIC_API_KEY"]`), not written in the code
- sends a chat-completion request with:
  - a **model**: `claude-haiku-5-5` (small and cheap)
  - a **messages** list with one user message, e.g. `"Say hello in one sentence."`
- prints the text of the reply
- prints **`usage`**, the tokens you paid for

```bash
python hello_llm.py
```

✅ **Done when:** you see a one-sentence reply and its token counts.

> Hint: see the "Anatomy of an API call" slide. The parts to know are `model`, `messages`, `max_tokens` and `usage`.

---

## Exercise 1b — Now *engineer* it

Extend `hello_llm.py`. Change **one thing at a time** and watch the effect.

1. **Add a system prompt.** Put a message with the `system` role *before* the user message, with a role and rules (e.g. "You are a pirate. Answer in one sentence."). Ask the *same* question as before and compare.

2. **Swap the model.** Ask a harder question from your theme, one that needs a few steps of thinking. Run it on `claude-haiku-5-5` and on `claude-sonnet-5-6`. Compare the answer, how long you waited, and `usage`.

3. **Get structured output, two ways.** You want an `answer` (string) and a `confidence` (number from 0 to 1).
   - **(a) Ask for it.** Tell the model in the system prompt to reply with JSON only. Parse the reply with Python's `json` module and print each field. Run it a few times. If parsing fails, print the raw reply and see why.
   - **(b) Enforce it.** Define a Pydantic `BaseModel` with those two typed fields. Call `client.chat.completions.parse(...)` with `response_format=YourModel`, then read `.choices[0].message.parsed`. The API now has to follow your schema, and you get a typed object back.

   In (a) you hope for the right shape. In (b) the API enforces it. Neither one makes the *content* correct.

4. **Work out the cost.** Take the `usage` from one Haiku call and calculate the price of that call, and of **1,000** calls like it. Then do the same for Sonnet.

   | Model | Input, per 1M tokens | Output, per 1M tokens |
   |---|---|---|
   | `claude-haiku-5-5` | $0.10 | $0.50 |
   | `claude-sonnet-5-6` | $2.00 | $10.00 |

   *List prices, December 2026. The Haiku price is for prompts up to 100K tokens. Thinking counts as output.*

✅ **Done when:** you've seen the system prompt change the output, compared two models, got JSON both ways, and have a price for 1,000 calls on each model.

**Reflect:** which change had the biggest effect on the output, and why? Was Sonnet worth its price for your question?

---

## Exercise 1c — Answer questions about a file (the main part)

**Goal:** a question-answering tool that answers *only* from a file you give it, and admits when the answer isn't there. This is a first taste of RAG, coming in Lecture 3.

**Build a script `file_qa.py` that:**

- **Loads a file:** takes a path from the command line and reads the text into a string.
- **Takes a question:** from the command line or `input()`.
- **Builds the context in this order:**
  1. **System prompt** with the rules:
     - answer **only** from the document, with no outside knowledge and no guessing
     - **copy the exact passage** that supports the answer
     - if the answer isn't there, reply `I can't find that in the document.`
  2. **User message** with the document between clear markers (e.g. `--- DOCUMENT START ---` and `--- DOCUMENT END ---`), then the question **last**
- **Returns a typed result**, using a Pydantic model as in 1b:
  - `answer` (string)
  - `quote` (string, empty when nothing was found)
  - `found` (true or false)
- **Checks the quote in code:** when `found` is true, confirm that the quote is not empty and really appears in the document. If it doesn't, print a warning.
- **Prints** the answer, the quote, and `usage`.

**Tips:**

1. **Use a small file (about 1,000 words).** The whole file is sent with every question, and you pay per token.
2. **Use plain text** (`.txt` or `.md`). Convert a PDF or Word file first.
3. **A correct quote can fail the check** because of a line break. Normalize the spaces in both texts before comparing: `" ".join(text.split())`.

```bash
python file_qa.py notes.txt "What is the main topic?"
python file_qa.py insurance.md "Does my insurance cover glasses for kids?"
```

**Try three kinds of question:**

1. One the file clearly answers → an answer **plus a real quote**.
2. One the file clearly doesn't cover → "I can't find that in the document."
3. One that **sounds related** but isn't covered → it should still refuse. This is the real test.

**Save the results.** Put your three questions, the answers you got, and whether each was right in `reflections.md`. Keep any **bad** answers too: Lecture 2 is about measuring exactly that.

✅ **Done when:** answers come with a quote that passes your check, and you've tried all three kinds of question and recorded what happened, including any failures.

**Reflect:** why does asking for a quote and allowing "I can't find that" reduce made-up answers? What can your quote check still miss?

---

## Exercise 2 — Run an open model locally (Hugging Face)

**Goal:** run a small open-source model on your own machine, with no API key and no bill per call.

**Build a script `local_llm.py` that:**

- uses `transformers`
- creates a **`pipeline`** for the `"text-generation"` task with `Qwen/Qwen2.5-0.5B-Instruct` (tiny on purpose, so it runs on a laptop CPU)
- sends a prompt from your theme as a **chat message list**, the same `role` / `content` shape as in Exercise 1
- limits the length with `max_new_tokens`
- prints only the model's reply

```bash
python local_llm.py
```

> The **first run downloads about 1 GB**. After that it runs offline.

**Then try temperature.** Use an open-ended prompt (e.g. "Suggest a name for a cat cafe."), with `do_sample=True`. Run it three times with `temperature=0.2`, then three times with `temperature=1.5`. The low setting should give similar answers, and the high one should vary more and sometimes stop making sense.

> Why here and not in Exercise 1? Current Claude models **don't let you lower the temperature**: a value below 1 returns an error. On a model you run yourself, you control it.

✅ **Done when:** the model prints a reply generated on your machine, and you've compared the two temperatures.

---

## Reflect — closed vs. open

You just ran both. Answer in a sentence or two each:

- **Closed (Claude):** what was easy? What did it cost you (money, data leaving your machine, rate limits)?
- **Open (local Qwen):** what did you gain (privacy, no bill per call, control)? What did you pay in (speed, quality, setup, memory)?

There's no universal winner. The right choice depends on the job.

---

## What to submit

- `hello_llm.py`, with your 1b changes
- `file_qa.py`
- `local_llm.py`
- `reflections.md`, with:
  - **1b:** the change with the biggest effect, whether Sonnet was worth it, and your cost for 1,000 calls on each model
  - **1c:** your three questions and results, why quoting and refusing help, and what your check can still miss
  - **2:** what changed between the two temperatures
  - **Closed vs. open:** your answers from the section above

**Commit everything to your new course repo and push it.** The rest of the course builds on it.
