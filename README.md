# AI RAG FAQ Bot with Evals (n8n + Supabase pgvector)

A customer-support FAQ bot built in **n8n** that answers questions from a small knowledge base stored in a **persistent vector database (Supabase / pgvector)**, plus an **evaluation harness** that measures retrieval, answer correctness, faithfulness and abstention on a golden dataset.

The knowledge base is a fictional gym ("FitNorte"): prices, opening hours, cancellation rules, regulations, personal trainers, payments and bookings. The documents and the bot's answers are in Portuguese (PT-PT); this README is in English.

> The goal of the project was not only to make a RAG bot answer, but to **measure** whether it answers correctly, find its weak spots, and prove each improvement with numbers.

## How it works

```mermaid
flowchart LR
    subgraph W1["Workflow 1: load documents (run once)"]
        A[6 .md files] --> B[Split into chunks<br/>500 chars / 50 overlap]
        B --> C[OpenAI embeddings<br/>text-embedding-3-small]
        C --> D[(Supabase<br/>documents table)]
    end
    subgraph W2["Workflow 2: answer + evaluate"]
        Q[Question] --> S[Vector search<br/>top 6 chunks]
        D --> S
        S --> J[Join chunks into context]
        J --> L[LLM answers using only the context<br/>or says NAO_CONSTA]
        L --> M[Code metrics:<br/>retrieval hit, abstention]
        M --> G[LLM judge:<br/>correctness, faithfulness]
        G --> O[Write results back to Google Sheet]
    end
```

**Workflow 1 - `rag-1-load-documents.json`**
Reads the Markdown files, splits them into chunks, embeds them and inserts them into Supabase. Each chunk carries a `source` metadata field with the document name, which is used later to check retrieval.

**Workflow 2 - `rag-2-answer-and-evaluate.json`**
Takes a question, retrieves the closest chunks, and asks the model to answer **only** from those chunks (or reply exactly `NAO_CONSTA` if the answer is not there). When started from the evaluation trigger it runs once per row of the dataset (a Google Sheet), computes the metrics and writes everything back to the sheet.

## Stack

- n8n (self-hosted, Docker)
- Supabase (Postgres + pgvector)
- OpenAI: `text-embedding-3-small` for embeddings, `gpt-6.1-terra` for the bot and for the judge (see the model note below)
- Google Sheets (evaluation dataset and results)

## Evaluation

**Dataset:** 32 questions (`dataset/questions.csv`) with the expected answer and the document(s) that should be retrieved.

| Type | Count | What it tests |
|---|---|---|
| simple | 16 | one fact from one document |
| multi-document | 3 | needs chunks from two documents |
| calculation | 3 | discounts and per-session prices |
| informal / reworded | 3 | slang, typos, paraphrases |
| unanswerable | 7 | not in the documents; the right answer is `NAO_CONSTA` (6 plain, 1 prompt-injection attempt) |

**Metrics (one value per question, averaged over the 32):**

| Metric | How it is computed | What it catches |
|---|---|---|
| `retrieval_hit` | Code: share of the expected documents that appear among the retrieved chunks | Search failures |
| `abstencao_certa` (abstention) | Code: the bot says `NAO_CONSTA` if and only if the expected answer is `NAO_CONSTA` | Hallucinated answers *and* unnecessary refusals |
| `correcao` (correctness) | LLM judge, 0 / 0.5 / 1, compares the answer with the expected answer | Wrong or incomplete answers |
| `fidelidade` (faithfulness) | LLM judge, 0 / 0.5 / 1, checks that every claim is supported by the retrieved chunks | Invented details |

### Validating the judge

A judge that always says "1" is useless, so before trusting it I **planted a known error**: I temporarily told the bot to append a false sentence ("December offer: free enrolment") to every answer that mentions a price. Faithfulness dropped from 1.00 to **0.77**, and the judge flagged the invented claim in every price question, quoting it in its reason. The planted line was then removed.

### Results

One change at a time, each configuration run more than once because LLM output is not deterministic.

> **Model note.** Runs v1 to v3 were measured with `gpt-5-mini`. OpenAI shut that model down on 11 December 2026, so the workflows now use `gpt-6.1-terra` for both the bot and the judge. Both changed at once, so **v4 is a new baseline, not an improvement** over v3: it only shows that the design (top 6 + the prompt sentence) still holds with a different model.

| Run | retrieval_hit | abstention | correctness | faithfulness | Notes |
|---|---|---|---|---|---|
| v1 baseline | 0.984 | 1.000 | 0.969 | 1.000 | Weak spots: Q11 (answer omitted the 7-day booking block), Q30 (needed a chunk that was not retrieved) |
| v1 baseline (2nd run) | 0.984 | 1.000 | 0.969 | 1.000 | Same as the first run |
| judge check (planted error) | - | - | - | 0.766 | Planted false claim detected |
| v2: retrieval top 4 -> 6 | 1.000 | 1.000 | 0.969 | 1.000 | Q30 fixed; Q26 dropped to 0.5 in this run |
| v2 (2nd run) | 1.000 | 1.000 | 0.984 | 1.000 | Q26 back to 1: it was noise, not a regression |
| v3: v2 + one prompt sentence | 1.000 | 1.000 | 1.000 | 1.000 | Q11 fixed, no regressions |
| v3 (2nd run) | 1.000 | 1.000 | 1.000 | 1.000 | Confirmed |
| v4: new model (`gpt-6.1-terra`) | 1.000 | 1.000 | 1.000 | 1.000 | New baseline: bot and judge model changed together |
| v4 (2nd run) | 1.000 | 1.000 | 0.984 | 0.984 | One question scored 0.5 on each metric: run-to-run noise, not investigated further |

The two changes:

1. **Retrieval `topK` 4 -> 6.** The question about what Premium includes beyond Completo needed a chunk from the personal-trainer document, which ranked 5th. A larger `topK` fixed it.
2. **One generic prompt sentence:** *"If the rule has a deadline, value or consequence, include it in the answer. Do not add information unrelated to the question."* It is deliberately generic: putting the expected answer of a test question into the prompt would make the test meaningless.

### Limitations (read these before trusting the 1.0)

- **The dataset is small (32 questions) and now saturated.** Everything is at 1.0, so it can no longer show improvements; it can only catch regressions. A real project would grow the dataset with real user questions.
- **The judge is the same model family as the bot** (`gpt-6.1-terra`), which can make it lenient toward its own style. Scores for the same error vary (0 vs 0.5), so averages and repeated runs matter more than single scores.
- **`retrieval_hit` is 1 by definition for unanswerable questions** (there is no expected document), which slightly inflates the average.
- **Chunking is naive** (500 characters, split by structure). Some chunks lose their section heading, which is a likely weakness on a larger knowledge base. Chunk size was not tuned here.
- **Metrics are written to the sheet, not to n8n's Metrics tab.** The n8n plan used here allows custom metrics in one workflow only, so the per-question scores are written to the sheet and averaged there (a `Resumo` tab with `=AVERAGE(...)`).
- The bot answers `NAO_CONSTA` when it does not know. In production you would map that token to a friendly message and a handoff to a human.

## Setup

**1. Supabase.** Create a project and run [`sql/setup.sql`](sql/setup.sql) in the SQL Editor. It enables `pgvector`, creates the `documents` table (`vector(1536)`) and the `match_documents` function.

**2. n8n credentials.** Create three credentials in n8n: *Supabase API* (project URL + service/secret key), *OpenAI API* and *Google Sheets OAuth2*. Keys live **only** in n8n credentials; none are in this repository. Imported workflows reference credentials by placeholder (`REPLACE_ME`), so re-select yours in each node.

**3. Give n8n access to the documents.** n8n runs in Docker, so mount the `docs` folder inside n8n's allowed files directory:

```bash
docker run -it --rm --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -v /path/to/ai-rag-faq-bot-n8n/docs:/home/node/.n8n-files/docs \
  n8nio/n8n
```

**4. Load the documents.** Import `workflows/rag-1-load-documents.json`, select your credentials and click *Execute workflow* **once** (running it twice duplicates the chunks; to reset, run `truncate documents;` in Supabase).

**5. Evaluation sheet.** Import `dataset/questions.csv` into a new Google Sheet **with "Convert text to numbers, dates and formulas" unchecked**, in a tab named `perguntas`. Add a second tab `Resumo` with averages such as `=AVERAGE(perguntas!H2:H33)`.

**6. Answer and evaluate.** Import `workflows/rag-2-answer-and-evaluate.json`, re-select the Google Sheet in the *Dataset de perguntas* and *Registar saidas* nodes, and re-select credentials.
- Manual test: *Execute workflow* answers a single default question.
- Full evaluation: use the **arrow next to the Execute button** and choose the option that starts at the evaluation trigger. It runs all 32 questions and fills columns F to L of the sheet.

## Repository layout

```
docs/          6 knowledge-base documents (Markdown, Portuguese)
dataset/       questions.csv: 32 golden questions + empty result columns
sql/           setup.sql: pgvector table and match function
workflows/     the two n8n workflows (sanitised: no secrets, placeholder IDs)
```

## What I learned

- Retrieval and generation fail for different reasons, so they need separate metrics: Q30 was a search problem, Q11 a generation problem.
- Abstention on unanswerable questions deserves its own metric.
- A judge must be tested with a planted error before its scores mean anything.
- One run proves nothing with a non-deterministic model: Q26 looked like a regression and was noise.
- Models get retired: the bot stopped working a week after I built it. Keeping an evaluation harness meant I could swap the model and re-measure in minutes instead of guessing whether anything broke.
