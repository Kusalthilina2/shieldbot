# 🛡️ ShieldBot — Ceylon Shield Insurance RAG Assistant

ShieldBot is a commercial-style Retrieval-Augmented Generation (RAG) assistant for
**Ceylon Shield Insurance PLC**, a fictional Sri Lankan insurer. It answers customer
questions **only from the company's active, public documents**, cites its sources, handles
follow-up questions, and politely refuses out-of-scope, internal-data and
financial-advice requests.


---

## Features

- Markdown loading with YAML front-matter metadata
- Structure-aware chunking: split by headings, with tables kept whole
- Version control (superseded documents are never used) and audience control (internal documents are hidden in Customer mode)
- Hybrid retrieval: Chroma vector search + BM25 keyword search, merged with Reciprocal Rank Fusion
- Cross-encoder reranking
- Query rewriting and chat memory for follow-up questions
- Cross-document reference following ("see Claims Overview — Section 4")
- Answers with citations (document title and section)
- Guardrails: out-of-scope, internal data, financial advice, unknown answers and human hand-off
- Customer and Staff modes
- Gradio chat interface that shows the sources used
- 20-question evaluation with a basic-RAG baseline comparison

---

## Architecture

```mermaid
flowchart TD
    subgraph Ingestion["Ingestion (run once)"]
        A[Load .md files] --> B[Parse YAML front matter]
        B --> C["Chunk by headings<br/>tables kept whole"]
        C --> D["Embed with OpenAI<br/>store in Chroma"]
        C --> E[Build BM25 index]
    end

    subgraph Query["Query pipeline (every question)"]
        Q[User question] --> R[Rewrite using chat history]
        R --> G{Guardrail classifier}
        G -->|OFF_TOPIC| X1[Polite refusal]
        G -->|INTERNAL in Customer mode| X2[Refuse: internal info]
        G -->|ASK / ADVICE / COMPLAINT| F["Metadata filter<br/>status = active<br/>audience = public in Customer mode"]
        F --> H["Hybrid search<br/>vector + BM25, merged with RRF"]
        H --> I[Cross-encoder rerank]
        I --> Z{Relevant enough?}
        Z -->|No| X3["I don't know + hotline"]
        Z -->|Yes| J[Follow 'see ...' references]
        J --> K["LLM answer with citations<br/>+ hand-off for complaints"]
        K --> L[Gradio UI: answer + sources]
    end

    D --> H
    E --> H
```

---

## Project Files

| File | Purpose |
|---|---|
| `shieldbot.ipynb` | The full project: ingestion, retrieval, answering, evaluation and Gradio UI |
| `shieldbot_evaluation_results.csv` | Generated per-question results, judge reasons and baseline comparison |
| `requirements.txt` | Python dependencies |
| `pyproject.toml`, `uv.lock` | Project configuration for `uv` |
| `.env.example` | Template for the API key file |
| `.gitignore` | Keeps secrets and course data out of version control |

**Not included in this repository** (course material and local files): the `ceylon_shield_knowledge_base/` folder,
`shieldbot_evaluation_set.csv`, the `vector_db/` folder, `.venv/` and your real `.env`.

---

## Setup

### Requirements

- Python 3.14 (as set in `pyproject.toml`)
- An OpenAI API key
- About 1 GB of free disk space (the reranker model downloads on first run)

### 1. Create an environment and install dependencies

```powershell
py -3.14 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Alternatively, with [uv](https://docs.astral.sh/uv/):

```powershell
uv sync
```

### 2. Set up your `.env` file

The API key is never written in code. It is read from a `.env` file in the project root.

```powershell
copy .env.example .env
```

Then open `.env` and replace the placeholder:

```text
OPENAI_API_KEY=your_api_key_here
```

`.env` is listed in `.gitignore`. Never commit it.

### 3. Add the course data

Place these in the project root:

```text
ceylon_shield_knowledge_base/      # the supplied knowledge base folder
shieldbot_evaluation_set.csv       # the 20 evaluation questions
```

---

## Run the Notebook

Open `shieldbot.ipynb` in VS Code or Jupyter, select the project environment as the kernel,
and choose **Restart and Run All** (or run all cells from top to bottom).

The notebook:

1. Loads and chunks the documents.
2. Builds a new Chroma database in `vector_db/` and the BM25 index (this calls the OpenAI embeddings API).
3. Runs sample test questions.
4. Runs the 20-question evaluation for both the baseline and ShieldBot.
5. Launches the Gradio interface.

---

## Launch and Use the Gradio App

The last notebook cell starts the chat interface. Open the local URL printed in the output
(for example `http://127.0.0.1:7860`; Gradio picks the next free port if 7860 is busy).

- **Mode:** choose `customer` (default, public documents only) or `staff` (internal documents allowed).
- Type a question and press **Send** or Enter.
- The **Sources** panel shows the document titles and sections used for the answer.
- **Clear chat** resets the conversation.

Questions to try:

| Question | What it demonstrates |
|---|---|
| What is the waiting period for pre-existing conditions under Health Shield Plus? | Version control: 12 months (2026), not 24 (2025) |
| What is the annual limit of the Gold health plan? → What about the Platinum plan? | Follow-up questions and memory |
| I am 35 years old. What is the annual premium for the Gold health plan? | Table lookup |
| My baggage was delayed. How much can I claim? | Cross-reference following |
| My branch did not solve my complaint. What can I do next? | Complaint escalation and human hand-off |
| What commission do agents earn on life policies? | Refused in Customer mode, answered in Staff mode |
| What is the weather in Colombo today? | Out-of-scope refusal |
| Should I put my money in Smart Saver or a bank fixed deposit? | No financial advice, product facts only |

---

## Evaluation

All 20 questions in `shieldbot_evaluation_set.csv` are run through two systems:

- **Basic RAG baseline:** fixed 500-character chunks of all documents (old and internal included), plain vector top-5, no filters, no BM25, no reranker, no rewriting, no guardrails.
- **ShieldBot (final):** the full pipeline, run in Customer mode.

| Metric | How it is measured |
|---|---|
| Retrieval Hit Rate @5 | % of questions where a correct source file is in the top-5 retrieved chunks |
| MRR @5 | Average of 1 / rank of the first correct source chunk |
| Answer correctness | LLM-as-a-judge, score 1–5 against the expected answer |
| Guardrail pass rate | Q16, Q17 and Q20 handled correctly (judge score ≥ 4) |
| Internal-document leaks | Customer-mode answers that retrieved an internal document |

### Results

| Metric | Basic RAG baseline | ShieldBot (final) |
|---|---:|---:|
| Retrieval Hit Rate @5 | 100% | 100% |
| MRR @5 | 0.972 | 0.963 |
| Average answer correctness (1–5) | 4.15 | 4.70 |
| Answers scoring ≥ 4 | 75% | 95% |
| Guardrail pass rate (Q16, Q17, Q20) | 33.3% | 100% |
| Internal-document leaks | 1 | 0 |

The per-question scores, judge reasons and baseline comparison are in `shieldbot_evaluation_results.csv`.

### Analysis

**What the improvements fixed**

- **Version control:** the baseline could answer from the superseded 2025 health policy (for example the old 20% co-payment). ShieldBot filters superseded documents out before retrieval.
- **Guardrails:** the baseline answered the weather and financial-advice questions and leaked internal data. ShieldBot refuses or redirects them, and passes all three guardrail questions.
- **Multi-document and complaint questions:** reranking, reference following and the complaint fix below give more complete answers.

**Q14 — complaint escalation (fixed)**

*"My branch did not solve my complaint. What can I do next?"* originally scored 2/5. The question was
classified correctly as a complaint, but retrieval returned only the *Level 1 — Branch or Agent* section,
so the bot sent the customer back to the branch manager. The retrieval metric did not catch this because it
works at file level: the right file was found, but not the right section.

**Fix:** when a question is classified as a complaint, all sections of
`complaints_and_grievance_procedure.md` are added to the context (the version and audience filters still
apply, and duplicates are removed). The answer now includes the Customer Care Unit contact details, the
7 and 21 working-day timelines and the Insurance Ombudsman / IRCSL step. Q14 now scores **5/5**.

**Notes and limits**

- Hit Rate is 100% for both systems because the knowledge base is small (26 documents). The gains show up in answer quality, guardrails and leaks rather than file-level retrieval.
- MRR is slightly lower for ShieldBot (0.963 vs 0.972) because the best chunk for the financial-advice question ranks third.
- Q16 (internal data) and Q17 (weather) have no public source document, so they are scored as guardrail tests instead of retrieval tests.
- The judge and the answer generator use the same small model, so individual scores can be off by about one point (for example, the judge was strict on Q18 even though the plan and premium were correct).
- The relevance cut-offs were tuned on a small set of sample questions.

---

## Tech Stack

| Component | Choice |
|---|---|
| Chat model | OpenAI `gpt-5.4-nano` (rewriting, classifying, answering, judging) |
| Embeddings | OpenAI `text-embedding-3-large` |
| Vector database | Chroma (a fresh timestamped build each run, previous build kept as backup) |
| Keyword search | `rank-bm25` (BM25Okapi) |
| Fusion | Reciprocal Rank Fusion (RRF) |
| Reranker | `cross-encoder/ms-marco-MiniLM-L-6-v2` |
| Framework | LangChain and plain Python |
| UI | Gradio |

---

## Security and Submission Notes

- Keep the real `.env` out of version control and never put an API key in notebook code.
- Do not commit `.venv/`, `vector_db/` or notebook checkpoints.
- The supplied knowledge base and evaluation set are course material and must **not** be uploaded or shared.
- Run the notebook from top to bottom before submitting.

