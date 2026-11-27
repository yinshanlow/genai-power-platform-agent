# GenAI + Power Platform Knowledge Assistant

## At a glance

A local, testable RAG (Retrieval-Augmented Generation) assistant that answers HR/IT
policy questions from a company's own documents, with citations, and says "I don't
know" instead of guessing. It comes with a FastAPI service and a documented Power
Automate stub showing how it would reach employees through Teams / Copilot Studio.

| | |
|---|---|
| **Corpus** | 10 synthetic HR/IT policy documents for a fictional company (Meridian Holdings) |
| **Retrieval** | Local `all-MiniLM-L6-v2` embeddings + Chroma vector store, top 4 chunks per question |
| **Guardrail** | Two-stage grounding gate: vector distance check **and** a lexical overlap check |
| **Eval (mock mode, 20 questions)** | Retrieval 100% (18/18), keyword grounding 100% (18/18), correct refusals 100% (2/2), 0 hallucination flags |
| **Cost to run** | Zero. No API key needed; live mode with Claude is optional |
| **Surfaces** | Streamlit chat UI, FastAPI `/ask` endpoint, Power Automate flow stub (documented, not deployed) |

**Quick start (2 minutes, no API key needed):**

```bash
cd genai-power-platform-agent
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python -m rag.ingest              # chunks + embeds the 10 policy docs into Chroma (local, free)
python -m eval.run_eval           # runs the 20-question evaluation set, writes eval/eval_results.md
streamlit run app/streamlit_app.py
```

**The point of the project:** "can build a RAG chatbot" is increasingly table stakes.
The differentiator this project is built to demonstrate is **"can build a RAG chatbot
*and* knows how it actually reaches an employee through Teams/Copilot Studio in a real
enterprise rollout."** (More on why in [Why this project exists](#why-this-project-exists).)

---

## How one question is answered

```mermaid
sequenceDiagram
    participant U as Employee
    participant S as Streamlit UI or FastAPI /ask
    participant P as rag/pipeline.py
    participant R as Chroma retriever
    participant G as rag/generation.py

    U->>S: "How many days of annual leave do I get?"
    S->>P: ask(question)
    P->>R: similarity search, top 4 chunks
    R-->>P: chunks + cosine distances
    P->>P: Grounding gate (distance, then lexical overlap)
    alt Gate passed
        P->>G: generate_answer(question, chunks)
        G-->>P: Mock = quoted policy text, Live = Claude answer
        P-->>S: answer + citations, grounded = true
    else Gate failed
        P-->>S: "Not found in knowledge base" message, grounded = false
    end
    S-->>U: Answer with cited sources, or a pointer to the People Team / IT Service Desk
```

---

## The business narrative

> Meridian Holdings (fictional) is a mid-size company with HR/IT teams that field the
> same repetitive policy questions every day — leave balances, expense deadlines, IT
> equipment requests. This assistant answers them instantly from the company's actual
> policy documents, with citations, instead of routing every question to a human — and
> it says "I don't know" instead of guessing when a question falls outside what the
> policies actually cover.

All 10 policy documents in `data/policies/` are synthetic and fictional. No real
company, employer, or client policy is used anywhere in this project.

---

## Architecture

```mermaid
flowchart LR
    A["data/policies/*.md<br/>10 synthetic HR/IT policy docs"] --> B["rag/ingest.py<br/>section-aware chunking"]
    B --> C["sentence-transformers<br/>all-MiniLM-L6-v2<br/>local embeddings"]
    C --> D[("Chroma vector store<br/>data/chroma_db/")]
    E[User question] --> F["rag/retrieval.py<br/>top-k similarity search"]
    D --> F
    F --> G{"rag/pipeline.py<br/>grounding gates"}
    G -->|"distance + lexical<br/>overlap OK"| H[rag/generation.py]
    G -->|"not confidently<br/>grounded"| I["'Not found in knowledge base'<br/>fallback, no guessing"]
    H -->|no API key| J["Mock mode:<br/>extractive answer, cited"]
    H -->|ANTHROPIC_API_KEY set| K["Live mode:<br/>Claude, grounded system prompt"]
    J --> L[Streamlit chat UI]
    K --> L
    J --> M["rag/api.py FastAPI /ask"]
    K --> M
    M --> N["Power Automate flow stub<br/>to Teams / Copilot Studio"]
```

Two things set this apart from a typical RAG tutorial:

1. **A grounding gate sits between retrieval and generation** (`rag/pipeline.py`), not
   just a single distance threshold. See [The grounding gate](#the-grounding-gate) and
   the [honest failure case](#honest-failure-case-what-i-caught-and-fixed) for why.
2. **The same pipeline is exposed through three surfaces:** Streamlit, FastAPI, and
   (via the FastAPI layer) a Power Automate flow. The FastAPI layer is what a real
   Teams/Copilot Studio deployment would actually call.

---

## The grounding gate

A question only gets an answer if it clears **both** checks. Otherwise the pipeline
returns the not-found message with no citations.

```mermaid
flowchart TD
    Q[User question] --> R["Retrieve top 4 chunks from Chroma"]
    R --> D{"Gate 1: best cosine distance<br/>at most 1.05?"}
    D -->|No| NF["Not-found fallback<br/>grounded = false, no citations"]
    D -->|Yes| L{"Gate 2: does the question share a<br/>non-boilerplate content word<br/>with the top chunk?"}
    L -->|No| NF
    L -->|Yes| A["Generate answer with citations<br/>grounded = true"]
```

- **Gate 1 (distance):** `MAX_RELEVANT_DISTANCE = 1.05` in `rag/config.py`, calibrated
  against real questions on this corpus.
- **Gate 2 (lexical overlap):** `rag/pipeline.py::_is_lexically_grounded` strips shared
  boilerplate words ("Meridian", "Holdings", "policy", "employee", ...) and requires at
  least one real content word from the question to appear in the top chunk's title,
  section or text.

How the two out-of-scope eval questions were stopped (distances from
[`eval/eval_results.md`](eval/eval_results.md)):

| Out-of-scope question | Best distance | Stopped by |
|---|---|---|
| Reimbursement policy for leasing a personal car in Jakarta | 1.138 | Gate 1 (above 1.05) |
| Meridian Holdings' stock buyback policy for shareholders | 1.003 | Gate 2 (passes distance, no shared topic words) |

---

## Tech stack, and why

| Component | Choice | Why |
|---|---|---|
| Orchestration | **LangChain** (not LlamaIndex) | Both are fine at this scale. LangChain's `Chroma`/text-splitter/embeddings integrations are slightly more battle-tested for a "local, no-cloud-dependency" setup, and it's one of the more widely-used orchestration frameworks worth being fluent in. |
| Vector store | **Chroma** | Runs embedded/local with zero external service. No hosted vector DB account needed. |
| Embeddings | **sentence-transformers (`all-MiniLM-L6-v2`)** | Free, local, no API key. This is what makes the whole pipeline testable with **zero cost and zero signup**, a deliberate requirement from the project spec. |
| Generation (mock) | Extractive, no LLM call | Default mode. Quotes retrieved chunks directly rather than paraphrasing, so the "generation" step can't introduce an unsupported claim. |
| Generation (live) | **Anthropic Claude** (`claude-haiku-4-5`) | Optional. Requires `ANTHROPIC_API_KEY` in `.env`, never hardcoded. A cheap/fast model is enough for a policy-Q&A PoC. |
| Chat UI | **Streamlit** | Matches the first portfolio project's dashboard stack; fast to build and demo live. |
| Service layer | **FastAPI** | What Power Automate would actually call over HTTP in a real deployment. See `power_automate/`. |

---

## Running it

### Mock mode (default)

The [quick start](#at-a-glance) commands run entirely in **mock mode**: no
`ANTHROPIC_API_KEY` required, no paid API calls anywhere in the pipeline. Mock mode
returns the retrieved policy text directly (with citations) rather than an LLM
paraphrase. That is exactly why it's a safe default: it cannot hallucinate a fact that
isn't in the source text.

### Live mode (optional)

```bash
cp .env.example .env
# then edit .env and set:
# ANTHROPIC_API_KEY=sk-ant-...
```

- With a key set, the Streamlit sidebar and the `/ask` API both default to live mode.
- Live mode calls Claude with a system prompt that restricts it to the retrieved context
  and tells it to say so explicitly when the context doesn't cover the question (see
  `rag/generation.py::SYSTEM_PROMPT`).
- **Not benchmarked:** the evaluation below was run in mock mode. Live mode is
  implemented and wired end-to-end, but wasn't API-tested against a real key while
  writing this up. Treat it as implemented-not-benchmarked, not as "the numbers below
  reflect live mode."

### FastAPI service (what Power Automate calls)

```bash
uvicorn rag.api:app --host 0.0.0.0 --port 8000
curl -s -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "How many days of annual leave do I get?"}'
```

---

## Evaluation

`eval/eval_questions.json` has 20 hand-written questions: 18 in-scope (covering all 10
policy documents) and 2 deliberately out-of-scope. `eval/run_eval.py` scores three
things and writes the full per-question breakdown to `eval/eval_results.md`:

- **Retrieval accuracy:** does the expected source document show up in the top-k
  retrieved chunks?
- **Keyword grounding accuracy:** does the generated answer actually contain the
  expected fact (not just cite the right document)?
- **Correct refusal rate:** for the 2 out-of-scope questions, does the pipeline say
  "not found" instead of fabricating an answer from irrelevant chunks?

**Latest run (mock mode):**

| Metric | Result |
|---|---|
| Retrieval accuracy | 100% (18/18) |
| Keyword grounding accuracy | 100% (18/18) |
| Correct refusal rate (out-of-scope) | 100% (2/2) |
| Hallucination flags raised | 0 |

```mermaid
pie showData
    title 20 eval questions by outcome (mock mode)
    "In-scope, answered with expected fact" : 18
    "Out-of-scope, correctly refused" : 2
```

Full per-question table: [`eval/eval_results.md`](eval/eval_results.md).

---

## Honest failure case: what I caught and fixed

This project's counterpart in the first PoC caught a data-leakage bug in the churn
model (`recency_days` was both a feature and the literal basis of the label). The
equivalent story here:

### The bug

- The first grounding check was a single rule: if the best retrieved chunk's vector
  distance is below a threshold, answer; otherwise say "not found."
- On the eval set, one of the two out-of-scope questions, *"What's Meridian Holdings'
  stock buyback policy for shareholders?"*, **passed the distance threshold (0.99,
  under the 1.05 cutoff) and got answered anyway.**
- The answer stitched together unrelated chunks from the Expense Claims and
  Performance Review policies. Neither document has anything to do with stock buybacks.

### Why it happened

Every policy document repeats the same header boilerplate ("Meridian Holdings",
"Document owner", "Applies to: All ... employees"). That shared vocabulary, plus a
formal policy tone, was enough to pull an off-topic question's embedding distance below
a naive single-threshold cutoff, even though the actual *topic* (stock buybacks)
appears nowhere in the corpus.

### The fix

`rag/pipeline.py::_is_lexically_grounded` adds a second gate after the distance check
(see [The grounding gate](#the-grounding-gate)): strip boilerplate words from both the
question and the top chunk, then require at least one real content word to overlap.

| Metric | Before fix | After fix |
|---|---|---|
| Correct refusal rate | 50% | 100% |
| Hallucination flags | 1 | 0 |
| Retrieval / keyword accuracy on in-scope questions | No drop | No drop |

The first version of this fix had its own bug: "laptops" vs "laptop" was normalized
inconsistently, causing a false rejection on an in-scope question. Re-running the eval
set after the change caught it, and it was fixed by normalizing the boilerplate list
the same way as the input text.

### The honest limitation that remains

- The distance gate can still under-answer on genuinely ambiguous questions.
- Example (not in the scored eval set, tested separately): *"Can I work from Bali for
  a month?"* returns the not-found fallback, even though the Remote & Hybrid Work
  Policy's "Working from overseas" section is relevant (it caps cross-border remote
  work at 20 working days/year).
- The question's framing (a place name and a casual time unit, "a month") sits far
  enough in embedding space from the policy's wording (working days, cross-border
  remote work request) that it doesn't clear the distance threshold.
- **This is a deliberate trade-off, not an oversight.** The system is tuned to
  under-answer rather than confidently answer with a citation that doesn't actually
  settle the question. A false "I don't know" is a much cheaper failure than a
  fabricated policy detail on something like leave entitlement or reimbursement.

---

## Power Automate integration

See [`power_automate/README.md`](power_automate/README.md) and
[`power_automate/rag_flow_definition.json`](power_automate/rag_flow_definition.json)
for the full walkthrough.

- **What it is:** a documented (hand-written, schema-accurate) Power Automate flow
  definition showing how a Teams channel message or a Copilot Studio topic would call
  `rag/api.py`'s `/ask` endpoint and post the answer back as an Adaptive Card with
  citations.
- **What it isn't:** deployed. No licensed Power Platform environment was available to
  export and test a real flow package against.
- **What is real and runnable:** the FastAPI service itself.

---

## Why this project exists

This is the second of two portfolio projects built for Data & AI Presales / Solutions
Engineer applications.

- The first, [`sg-data-ai-demo`](https://github.com/yinshanlow/sg-data-ai-demo), covers
  the SQL/Python/ML/dashboard baseline that's foundational to that role.
- This one targets a faster-growing, complementary skillset: GenAI/LLM capability
  combined with Microsoft Copilot/Power Platform integration. That combination is rare
  precisely because most candidates have one side or the other, not both.
- The candidate's real Power Platform delivery background (Job Movement Platform,
  Employee Verification Application, HR workflow automation at Teleperformance) is what
  makes the Power Automate half of this credible rather than decorative.

---

## Skills demonstrated

| Core competency | Where it's shown here |
|---|---|
| GenAI/LLM concepts (RAG, embeddings, prompt engineering) | `rag/ingest.py`, `rag/retrieval.py`, `rag/generation.py` |
| Microsoft Copilot Studio / Power Platform integration | `power_automate/` |
| Ability to build PoCs and communicate technical trade-offs to business stakeholders | The honest-failure-case section above, and the mock/live mode split |
| Python, evaluation/testing discipline for AI systems | `eval/run_eval.py`, `eval/eval_questions.json` |
| Hands-on with vector databases / modern data platforms | Chroma integration in `rag/ingest.py` |

---

## What's not done / possible extensions

- **Live mode not benchmarked.** It's implemented but wasn't run against a real
  Anthropic API key in this write-up (no key was used, to avoid incurring cost while
  building). The honest summary is "wired end-to-end, mock-mode-verified."
- **The lexical gate is a heuristic,** not a learned relevance classifier. It would not
  scale cleanly to a much larger, more topically diverse corpus. A production version
  would likely replace it with a lightweight cross-encoder reranker.
- **No conversation memory.** Each question is answered independently. That's fine for
  single-turn HR/IT lookups but wouldn't handle a genuine multi-turn follow-up ("what
  about for Malaysia-based staff?") gracefully.
- **Natural extension:** connect this same pipeline to the RetailPulse dataset from the
  first project, e.g. "why is customer X flagged as high churn risk?" answered in plain
  language, grounded in that project's actual scored data instead of static docs.

---

## Disclaimer

All policy documents, company names, and evaluation questions in this repository are
synthetically generated for demonstration purposes. No real company, employer, or
client policy or data is used anywhere in this project.
