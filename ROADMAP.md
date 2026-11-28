# AI Engineer roadmap (resource-based)

**Goal:** become a **backend developer who builds and integrates AI-powered systems** (the role is usually called AI engineer): user-facing features on existing LLMs (OpenAI, Anthropic, open-weight models), built as real backend services. Day to day: RAG pipelines, structured outputs, tool calling, latency and throughput, cost control, evaluation suites and deployment. Also understand **how LLMs work under the hood**, from tokens and attention to how they are served, enough to reason about them, not to research them.

**How to learn:** every module is split into **topics**. Each topic has a video (▶️) and, where it helps, an article (📄). Watch or read in order, then practise in this repo with Claude Code ([PROGRESS.md](PROGRESS.md) tracks it). Small problems drill one idea; the **four projects** (see [Projects](#projects)) put the ideas together into things you can show an employer. No courses: every link is a single video, article or doc page chosen for one concept. LearnHarness is optional, for quick quizzes after a module.

**Time:** ~165 hours over 16 weeks, ~10 hours a week (~85 minutes a day). The A1 and A2 practice problems feed straight into P0, so they overlap rather than add up.

**Priority of each topic**
| Mark | Meaning | What to do |
|---|---|---|
| 🔴 **Must** | Used every week in the job, or asked in interviews | Learn it properly and do the practice. Don't move on until you can explain it. |
| 🟡 **Should** | Makes you clearly better; comes up often | Do it, but a working understanding is enough. |
| ⚪ **Optional** | Background or depth | Skip if short on time; come back when you need it. |

Each topic also has a **Focus on** line: the one or two ideas to get out of it. If you only remember that line, the topic did its job.

**Rules that keep it lean**
- Watch at 1.25–1.5× where it's comfortable. Stop a video when the note says so.
- When a topic has a video *and* an article, the first one listed is the main one; the second is for when it didn't click or you want the detail.
- Practice beats re-watching: if a concept is fuzzy, do the practice, then rewatch only the part you need.
- You write all the code yourself; Claude Code reviews and helps in chat ([CLAUDE.md](CLAUDE.md)).

**Legend:** ▶️ video · 📄 article or docs · 🌐 interactive site · 🔧 tool to try

---

## The 16 weeks at a glance

| Week | Internals (how LLMs work) | Applied (the job) | Project work | ~Hours |
|---|---|---|---|---|
| 1 | **M0** Big picture | **A1** LLM APIs (start) | | 8 |
| 2 | **M1** Math you need | A1 | | 10 |
| 3 | **M2** Neural nets & training | | | 9 |
| 4 | M2 (finish) | A1 | | 9 |
| 5 | **M3** Tokens & embeddings | A1 (finish) | **P0** steps 1–2 | 12 |
| 6 | | **A2** Evals | P0 steps 3–4 | 10 |
| 7 | **M4** Transformer (start) | A2 (finish) | P0 step 5 (done) | 10 |
| 8 | M4 | | BUILD tiny GPT | 9 |
| 9 | M4 (finish) + **M5** Generation & how big models are made | | | 11 |
| 10–12 | | **A3** RAG | **P1** Ask the book | 33 |
| 13–15 | | **A4** Agents & MCP; **A5** Security & UX; **A6** Fine-tuning & open models (week 15) | **P2** Study agent with MCP | 33 |
| 16 | | | **P3** LLM gateway (incl. deployment); polish all READMEs | 12 |

Why this order: you're a backend developer, so you can call LLM APIs from week 1 and keep building while the internals sink in. Evals come **before** RAG and agents, because every later feature is judged by evals. The internals finish before RAG, so embeddings and attention are clear when you need them. If a week runs over, push the schedule by a week rather than skipping a 🔴 topic; drop ⚪ topics first.

## Where to focus most (the 🔴 topics in one list)
If time gets tight, these are the topics that make you hireable. Everything else supports them.
- **Internals:** tokens, embeddings & cosine similarity, attention, sampling (temperature / top-p), pretraining → fine-tuning → RLHF, hallucination, KV cache.
- **Applied:** prompting, structured outputs, tool calling, streaming & latency, concurrency & rate limits, prompt caching, context engineering, **evals (error analysis, golden sets, LLM-as-judge)**, chunking, vector search, hybrid search, reranking, RAG evals, keeping embeddings up to date, agent loops, MCP, prompt injection, when to fine-tune, deploying an AI service.

---

# Projects

Four projects, each one building on the last. Together they cover every 🔴 applied topic, and each ends with a README that shows **numbers** (eval scores, latency, cost), which is what makes a portfolio project credible for this role. All live in this repo under `projects/`. You write the code; Claude Code gives you each step's task and reviews your work.

| Project | When | Main skills | What an employer sees |
|---|---|---|---|
| **P0** Document extractor API | weeks 5–7 | structured outputs, tool calling, streaming, evals | "Turns messy documents into valid JSON, with an eval suite proving 95%+ accuracy." |
| **BUILD** Tiny GPT | week 8 | how a transformer works | "Trained a small GPT from scratch; I can explain every layer." |
| **P1** Ask the book (RAG) | weeks 10–12 | chunking, pgvector, hybrid search, reranking, RAG evals | "Q&A over documents with citations, measured retrieval quality, multi-tenant." |
| **P2** Study agent with MCP | weeks 13–15 | agent loops, MCP, approvals, security | "An agent with its own MCP server, step/cost limits and human approval." |
| **P3** LLM gateway | week 16 | routing, fallback, caching, concurrency, cost control, local models, deployment | "One internal API in front of every model, with budgets and fallbacks, running on a real server." |

## P0. Document extractor API (weeks 5–7, ~10 h)
`projects/p0-extractor/`

**What you build:** an API that takes a receipt, invoice or email (text, PDF or screenshot) and returns clean, typed JSON: vendor, date, line items, totals, currency. It can also stream a short plain-English summary. Think "the AI feature inside an expense app".

**How it works**
```
POST /extract  (file or text)
   → prompt + Pydantic schema → LLM (structured output)
   → validate; on failure, retry once with the error message
   → tool call: convert_currency(amount, from, to) ← your own function, rates from a table
   → JSON response
GET /summary/{id}  → streams a summary over SSE
pytest evals/      → 30 real documents with expected JSON → accuracy per field, cost, latency
```

**What it teaches:** A1 (prompting, structured outputs, tool calling, streaming, model choice) and A2 (error analysis, golden dataset, assertions, LLM-as-judge).

**What's new for you** (compared with normal backend work)
- Your "service" is non-deterministic: the same input can give a different output, so you test with **eval suites and pass rates**, not exact-match unit tests.
- Validation and retry around a model call, instead of trusting a response contract.
- Letting a model decide when to call *your* function (tool calling).
- Measuring cost per request in tokens and money.

**Stack:** Python, FastAPI, Pydantic (Instructor optional), the Anthropic or OpenAI SDK, pytest.

**Steps** (each one is "done" when its check passes)
1. Extraction endpoint returns valid JSON for 5 sample receipts. Invalid output triggers one retry with the validation error.
2. Add the `convert_currency` tool; the model calls it only when the currencies differ.
3. Streaming summary over SSE, with timeouts and retries with backoff.
4. Eval suite: 30 labelled documents, per-field accuracy, one LLM-as-judge check for the summary, run with `pytest`.
5. Run the evals on 3 models and write the comparison (accuracy / latency / cost) in the README. Pick a default model and justify it.

**Show in the portfolio:** the README table from step 5, plus one example of a failure you found by error analysis and how you fixed it.

## BUILD. Tiny GPT (week 8, ~8 h)
`builds/tiny-gpt/`

**What you build:** a small GPT trained on your book, following Karpathy's *Let's build GPT* (M4). It generates text that sounds like the book.

**How it works:** characters → tokens → embeddings + positions → a few transformer blocks (self-attention + feed-forward) → next-character probabilities → sampling. Trained with cross-entropy on your Mac's GPU.

**What it teaches:** M1–M5 in one place: embeddings, attention, causal masking, the training loop, temperature.

**What's new for you:** training a model instead of calling one, and watching the loss go down. After this, model cards and "context window" stop being abstract.

**Show in the portfolio:** a short README with the loss curve and sample output at temperature 0.5 vs 1.2.

## P1. Ask the book — RAG with evals (weeks 10–12, ~28 h)
`projects/p1-ask-the-book/`

**What you build:** a question-answering service over your book and a few other documents. Users ask questions and get streamed answers with citations to the exact passages, and "I don't know" when the documents don't contain the answer. Each user only sees their own documents.

**How it works**
```
Ingestion (background job, e.g. a queue worker)
   upload → extract text → chunk (+ chapter/page metadata) → embed → Postgres (pgvector) + full-text index
   document changed? → re-chunk and re-embed only that document (content hash per chunk)
   new embedding model? → new vector column, backfill job, switch reads when done (no downtime)

Query
   question → embed → hybrid search: pgvector (meaning) + BM25 (exact words), filtered by user_id
            → merge (reciprocal rank fusion) → rerank top 50 → best 5 chunks
            → prompt with chunks + "answer only from these, cite them"
            → LLM → stream answer + citations over SSE

Quality
   golden questions → retrieval metrics (did we find the right chunks?) + answer metrics (faithful? relevant?)
   every request traced in Langfuse with tokens, cost and latency
```

**What it teaches:** A3 (all of it), plus A1 streaming and caching, A2 evals, A5 prompt injection, M3 embeddings.

**What's new for you**
- Search by **meaning** (vectors) as well as by keywords, and combining the two.
- Measuring search quality with numbers (recall, precision) and improving it one change at a time.
- Grounding: stopping the model from inventing answers.
- Documents as an attack surface: a document can contain instructions aimed at the model.
- Embeddings as derived data: they go stale when documents change, and *all* of them must be rebuilt when you change the embedding model, because vectors from different models can't be compared.

**Familiar ground:** Postgres, background jobs, Redis, multi-tenant filtering, APIs and zero-downtime migrations (the re-embedding step is one) are your existing strengths. Use them; that's your edge over AI engineers without backend experience.

**Stack:** FastAPI, PostgreSQL + pgvector, Redis (job queue and cache), an embedding model, a reranker (API or local), Ragas, Langfuse.

**Read before step 7** — 🟡 Should
- 📄 [Migrate to a New Embedding Model with Zero Downtime](https://qdrant.tech/documentation/tutorials-operations/embedding-model-migration/) — Qdrant docs, 20 min. Written for Qdrant, but the blue-green pattern is the same in pgvector.
- **Focus on:** vectors from two models can't be mixed; build the new ones next to the old ones, then switch.

**Steps**
1. Baseline: the whole book in the prompt with prompt caching. Record cost and latency per question; this is what RAG has to beat.
2. Ingestion as a background job (chunking + metadata), embeddings in pgvector.
3. Retrieval: vector, then hybrid (BM25), then a reranker. Measure each change with the golden questions.
4. Answers stream over SSE with citations to chunks, and say "I don't know" when the context lacks the answer.
5. Eval suite in CI (golden questions, Ragas metrics) and Langfuse tracing with cost per request.
6. Per-user document filters inside the vector query (tenant isolation), PII redaction before calling the API, and a test with a poisoned document that tries to inject instructions.
7. Keeping embeddings up to date: edit or delete a document and only its chunks are re-embedded; then switch to a different embedding model with a new vector column and a backfill job, re-run the evals, and switch reads over only if scores hold.

**Show in the portfolio:** a table of retrieval and answer scores for vector-only → hybrid → hybrid + reranker (and for both embedding models), plus cost and latency vs the step-1 baseline.

## P2. Study agent with MCP (weeks 13–15, ~20 h)
`projects/p2-agent-mcp/`

**What you build:** a study assistant that can search your documents (P1's search), take and update notes in a small database, and make flashcards. It runs as an agent loop you write yourself, and its tools are exposed through **your own MCP server**, so Claude Desktop or Claude Code can use the same tools.

**How it works**
```
User: "Summarise chapter 3 into notes and make 5 flashcards"
Agent loop (your code):
   LLM decides → tool call → your code runs it → result back to LLM → repeat
   stops at: task done | step limit | cost limit
MCP server (separate process):
   tools: search_book (calls P1), get_note, save_note, delete_note, create_flashcards
Risky tools (delete_note) → paused → approve / cancel in the UI → continue
State saved after every step → a crashed run resumes where it stopped
Thumbs up / down on the result → stored → bad ones become new eval cases
```

**What it teaches:** A4 (agents, tool design, MCP), A5 (excessive agency, approvals, the lethal trifecta), A2 (evals on agent runs).

**What's new for you**
- Control flow decided by the model at runtime instead of by your code, and how to keep it safe (limits, approvals).
- Designing tools for a model as the "user": names, descriptions and error messages it can act on.
- MCP: a standard protocol so any AI client can use your tools.

**Familiar ground:** checkpoints, retries and resumable jobs are the same ideas as durable workflows and job queues.

**Stack:** Python, the official MCP Python SDK, the Anthropic or OpenAI SDK (no agent framework), Postgres or SQLite for notes and state, a minimal web page for approvals.

**Steps**
1. A plain agent loop (no framework): tool calls, step limit, cost limit, a full trace of each run.
2. Your MCP server exposing search and notes tools; connect it to Claude Desktop or Claude Code too.
3. Durable state with checkpoints, so a long task resumes after a crash.
4. Human approval before risky actions (delete, send), with an approve / cancel UI.
5. Online feedback (thumbs up/down) stored and turned into eval cases; an OWASP Top 10 check of the whole agent.

**Show in the portfolio:** a short demo GIF of the approval step, the agent's success rate on 20 test tasks, and the average steps and cost per task.

## P3. LLM gateway (week 16, ~10 h)
`projects/p3-llm-gateway/`

**What you build:** one internal API that every other app (P0, P1, P2) calls instead of calling providers directly. It picks the model, falls back when a provider fails, caches, enforces budgets and logs everything. Many companies build exactly this, and it's the most "backend" of the four, so it shows off both skill sets.

**How it works**
```
App → POST /v1/chat {task: "extract" | "answer" | "chat", messages, user_id}
Gateway:
   1. budget check: user/tenant over the daily cost limit? → 429
      concurrency limit per provider (stay under its rate limit; queue the rest)
   2. exact-match cache in Redis (same prompt + model) → return cached
   3. route by task: cheap/fast model for easy tasks, strong model for hard ones, local Ollama model for private data
   4. call the provider (via LiteLLM or your own adapters); on 429 → wait as told (retry-after); on timeout or 5xx → fall back to the next model
   5. log tokens, cost, latency, cache hit → Langfuse / Postgres
   6. stream the response back
Deployed: Docker image → a small cloud server, secrets from environment variables, health check endpoint
```

**What it teaches:** A1 (model choice, latency, concurrency and rate limits, caching, providers), A6 (open models with Ollama), A2 (using evals to decide routing), and shipping an AI service.

**What's new for you:** routing by *quality per cost*, which you decide with evals (P0's suite shows whether the cheap model is good enough); provider rate limits and outages as normal events; open-weight models running locally behind the same API; secrets (API keys) and cost limits as part of deployment.

**Stack:** FastAPI, Redis, LiteLLM (optional), Ollama, Postgres for usage logs, Docker, one small cloud server.

**Learn before step 4: deploying an AI service** — 🔴 Must
- ▶️ [Python FastAPI Tutorial (Part 19): Deploy with Docker](https://www.youtube.com/watch?v=eqjngvKfabg) — Corey Schafer.
- 📄 [FastAPI in Containers - Docker](https://fastapi.tiangolo.com/deployment/docker/) — FastAPI docs, 30 min.
- **Focus on:** one image for every environment, secrets injected at runtime (never baked into the image), a health check, and long request timeouts on the load balancer for streaming responses.

**Steps**
1. One endpoint that calls two hosted providers and one local Ollama model behind the same request/response shape.
2. Fallback on timeout/5xx, a concurrency limit per provider that honours 429 and retry-after, plus per-tenant daily cost budgets.
3. Redis response cache and routing by task; point P0 at the gateway and re-run its evals through it to prove nothing broke.
4. Deploy: Docker image, API keys from environment variables (never in the image), a health check, running on a small cloud server; P0 calls the deployed gateway.
5. Stretch: a usage dashboard (cost per tenant per day).

**Show in the portfolio:** cost and latency for P0's eval suite with routing vs always using the strongest model, the fallback working when a provider is "down" (simulated), and a load test (e.g. 50 concurrent requests) showing no 429s reach the caller.

---

# Part A: How LLMs work (internals, ~52 h)

You won't train models at work, but these modules explain *why* LLMs behave the way they do: why tokens cost money, why long prompts get slow, why models hallucinate, why temperature changes answers. Interviews ask about this.

## M0. Big picture (week 1, ~4 h)
**Why:** a mental model of the whole pipeline (text → tokens → transformer → next token) before any detail.

**1. What an LLM is and how it's made** — 🔴 Must
- ▶️ [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) — 3Blue1Brown, 8 min. Start here.
- ▶️ [Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) — Andrej Karpathy, 60 min. Watch it all.
- **Focus on:** an LLM is a next-token predictor; pretraining (internet text) vs fine-tuning (assistant behaviour); why it can be confidently wrong.

**2. The transformer at a glance** — 🔴 Must
- ▶️ [Transformers, the tech behind LLMs](https://www.youtube.com/watch?v=wjZofJX0v4M) — 3Blue1Brown, 27 min.
- **Focus on:** text → tokens → vectors → layers → probabilities for the next token. Details come in M3–M4.

**3. Tokens in practice** — 🟡 Should
- 🔧 [Tiktokenizer](https://tiktokenizer.vercel.app): paste English, code, Hindi and JSON, and watch how the token counts differ. 10 min.
- **Focus on:** you pay per token, not per word; non-English text and JSON cost more.

**4. How people use LLMs today** — ⚪ Optional
- ▶️ [How I use LLMs](https://www.youtube.com/watch?v=EWvNQjAaOHw) — Karpathy, 2 h 10 min. A user's tour of today's models and tools.

**Skip:** AGI-timeline talks and "AI news" channels.

**Practice:** none. This week's coding is A1.

**Real world:** you'll explain to a product manager why the chatbot "forgets" (context window), why answers vary (sampling) and why the bill grows with input length (tokens).

## M1. The math you need (week 2, ~7 h)
**Why:** neural networks are dot products and matrix multiplications, trained with gradients. That's all the math you need; no proofs.

**1. Vectors & the dot product** — 🔴 Must
- ▶️ [Vectors](https://www.youtube.com/watch?v=fNk_zzaMoSs) — 3Blue1Brown, 10 min.
- ▶️ [Dot products and duality](https://www.youtube.com/watch?v=LyGKycYT2v0) — 3Blue1Brown, 14 min (the first half is enough).
- **Focus on:** the dot product measures how much two vectors point the same way. This *is* how semantic search ranks results.

**2. Matrices & matrix multiplication** — 🔴 Must
- ▶️ [Linear transformations and matrices](https://www.youtube.com/watch?v=kYB8IZa5AuE) — 3Blue1Brown, 11 min.
- ▶️ [Matrix multiplication as composition](https://www.youtube.com/watch?v=XkY2DOUCWMU) — 3Blue1Brown, 10 min.
- **Focus on:** a matrix transforms vectors; output shape rules (`(a×b) @ (b×c) → (a×c)`). Shape bugs are the most common bug you'll hit.

**3. Derivatives & the chain rule** — 🟡 Should
- ▶️ [The essence of calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM) — 3Blue1Brown, 17 min.
- ▶️ [The paradox of the derivative](https://www.youtube.com/watch?v=9vKqVkMQHKk) — 3Blue1Brown, 17 min.
- ▶️ [Visualizing the chain rule](https://www.youtube.com/watch?v=YG15m2VwSjA) — 3Blue1Brown, 16 min.
- **Focus on:** a derivative says "if I nudge this input, how much does the output move"; the chain rule multiplies those nudges through steps (that's backprop).

**4. Gradients (many inputs)** — 🟡 Should
- ▶️ [Gradient 1](https://www.youtube.com/watch?v=U7HQ_G_N6vo) — Khan Academy, 10 min.
- **Focus on:** the gradient is the list of all partial derivatives, and it points uphill; training walks the other way.

**5. Probability basics** — 🟡 Should
- 🌐 [Seeing Theory: Basic Probability](https://seeing-theory.brown.edu/basic-probability/index.html) — interactive, 20 min.
- ▶️ Optional: [Bayes theorem, the geometry of changing beliefs](https://www.youtube.com/watch?v=HZGCoVF3YvM) — 3Blue1Brown, 15 min.
- **Focus on:** a model outputs a probability distribution over the next token; all probabilities add up to 1.

**6. Softmax** — 🔴 Must
- ▶️ [Neural Networks Part 5: ArgMax and SoftMax](https://www.youtube.com/watch?v=KpKog-L9veg) — StatQuest, 14 min.
- **Focus on:** softmax turns raw scores (logits) into probabilities; it's used for the next-token output and inside attention.

**Skip:** determinants, eigenvectors, integrals, and any full linear-algebra or calculus course.

**Practice** (`problems/`): derivative (numerical vs exact), gradient of f(x, y), dot product + cosine similarity, matmul with loops vs `@`, tensor-shape puzzles, softmax (and the stable version). Optional warm-up: `problems/rise-over-run/`.

**In the projects:** cosine similarity *is* the "find similar chunks" step of P1.

**Real world:** semantic search, recommendations and duplicate detection all rank by dot product / cosine similarity.

## M2. Neural networks & training (weeks 3–4, ~11 h)
**Why:** "training", "loss", "gradients", "overfitting" and "learning rate" show up in every model card, fine-tuning discussion and paper summary.

**1. What a neural network is** — 🔴 Must
- ▶️ [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) — 3Blue1Brown, 19 min.
- **Focus on:** a network is layers of weighted sums plus a non-linearity; "parameters" = the weights.

**2. Loss & gradient descent** — 🔴 Must
- ▶️ [Gradient descent, how neural networks learn](https://www.youtube.com/watch?v=IHZwWFHWa-w) — 3Blue1Brown, 21 min.
- ▶️ Optional, slower and more concrete: [Gradient Descent, Step-by-Step](https://www.youtube.com/watch?v=sDv4f4s2SB8) — StatQuest, 24 min.
- **Focus on:** loss = how wrong the model is; training = repeatedly nudging weights against the gradient to lower the loss.

**3. Backpropagation** — 🔴 Must
- ▶️ [Backpropagation, intuitively](https://www.youtube.com/watch?v=Ilg3gGewQ5U) — 3Blue1Brown, 13 min.
- ▶️ [The spelled-out intro to neural networks and backpropagation: building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) — Karpathy, 2 h 26 min. **The single most valuable video in Part A.** Code along in `builds/micrograd/`. If short on time, stop after the neuron and small MLP.
- ▶️ Optional: [Backpropagation calculus](https://www.youtube.com/watch?v=tIeHLnjs5U8) — 3Blue1Brown, 10 min.
- **Focus on:** backprop is the chain rule applied backwards through the computation, giving every weight its gradient.

**4. Cross-entropy loss** — 🟡 Should
- ▶️ [Neural Networks Part 6: Cross Entropy](https://www.youtube.com/watch?v=6ArSys5qHAU) — StatQuest, 10 min.
- **Focus on:** the loss LLMs are trained with: "how much probability did you give the correct next token?"

**5. Optimizers & learning rate** — 🟡 Should
- ▶️ [Optimizers - EXPLAINED!](https://www.youtube.com/watch?v=mdKjMPmcWjY) — CodeEmporium, 7 min.
- **Focus on:** SGD vs Adam; a learning rate too high diverges, too low crawls.

**6. Overfitting** — 🟡 Should
- ▶️ [Machine Learning Fundamentals: Bias and Variance](https://www.youtube.com/watch?v=EuBBz3bI-aA) — StatQuest, 7 min.
- **Focus on:** memorising training data ≠ generalising. The same idea applies to "tuning a prompt until it passes only your test cases".

**7. PyTorch basics** — 🟡 Should
- ▶️ [PyTorch in 100 Seconds](https://www.youtube.com/watch?v=ORMx45xqWkA) — Fireship, 3 min.
- 📄 [PyTorch: Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) — only *Tensors*, *Autograd* and *Optimization* (~1 h).
- **Focus on:** tensors, `requires_grad`, `loss.backward()`, `optimizer.step()`: the training loop in 5 lines.

**Skip:** CNNs, RNNs, classical ML (decision trees, SVMs), Kaggle-style feature engineering.

**Practice:** BUILD `builds/line-fit/` (gradient descent in NumPy, ~2 h), BUILD `builds/micrograd/` (one neuron, ~3 h). Problems: cross-entropy, SGD vs Adam, a learning-rate sweep, the line fit redone in PyTorch, an XOR MLP with `nn.Module`.

**In the projects:** improving P0 and P1 with evals works like a training loop: measure the error, change one thing, measure again.

**Real world:** reading a fine-tuning report ("loss plateaued, learning rate too high") or judging whether a vendor's "we trained it on your data" claim makes sense.

## M3. Text → tokens → embeddings (week 5, ~6 h)
**Why:** tokens are the unit you pay for and the reason models miscount letters; embeddings are the foundation of RAG and semantic search.

**1. Tokenization (BPE)** — 🔴 Must
- ▶️ [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) — Karpathy, 2 h 14 min. Watch the first ~45 min (what BPE is and why tokenization causes weird bugs); the rest is optional.
- **Focus on:** text is split into sub-word pieces; that's why models struggle to count letters and why token counts drive cost and context limits.

**2. Word embeddings** — 🔴 Must
- ▶️ [Word Embedding and Word2Vec, Clearly Explained](https://www.youtube.com/watch?v=viZrOnJclY0) — StatQuest, 16 min.
- 📄 [The Illustrated Word2vec](https://jalammar.github.io/illustrated-word2vec/) — Jay Alammar, 30 min.
- **Focus on:** words become vectors, and similar meanings end up close together.

**3. Embeddings for search** — 🔴 Must
- 📄 [Embeddings: What they are and why they matter](https://simonwillison.net/2023/Oct/23/embeddings/) — Simon Willison, 30 min (a written talk, with slides).
- 📄 Optional deep dive: [What are embeddings?](https://vickiboykis.com/what_are_embeddings/) — Vicki Boykis (free book; skim chapters 1–2).
- **Focus on:** whole sentences and documents get one vector each; "find similar" = nearest vectors by cosine similarity. This is the core of RAG.

**4. Next-token prediction (bigram model)** — 🟡 Should
- ▶️ [The spelled-out intro to language modeling: building makemore](https://www.youtube.com/watch?v=PaCmpygFfXo) — Karpathy, 1 h 58 min. Code along in `builds/bigram/`; stop after the neural-network version of the bigram.
- **Focus on:** a language model = "given what came before, a probability for each next token", trained with cross-entropy.

**Practice:** problems: a character tokenizer on your book + token counts compared with `tiktoken`; `nn.Embedding` equals one-hot × matrix. BUILD `builds/bigram/` (~2 h).

**In the projects:** P1 embeds every chunk of the book and every question; the choice of embedding model changes retrieval quality. P0 and P3 log token counts to compute cost.

**Real world:** estimating the cost of a feature before building it (tokens × price), and why non-English users pay more per word.

## M4. The transformer (weeks 7–9, ~15 h)
**Why:** attention explains context windows, why long prompts are slow and expensive, and "lost in the middle" behaviour.

**1. Attention** — 🔴 Must
- ▶️ [Attention in transformers, step-by-step](https://www.youtube.com/watch?v=eMlx5fFNoYc) — 3Blue1Brown, 26 min.
- ▶️ Optional second angle: [Attention for Neural Networks, Clearly Explained](https://www.youtube.com/watch?v=PSs6nxngL6k) — StatQuest, 16 min.
- **Focus on:** query, key, value; each token looks at earlier tokens and pulls in what's relevant; the cost grows with the square of the length.

**2. The whole transformer** — 🔴 Must
- ▶️ [Transformer Neural Networks, ChatGPT's foundation, Clearly Explained](https://www.youtube.com/watch?v=zxQyTK8quyY) — StatQuest, 36 min.
- 📄 [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — Jay Alammar, 45 min.
- **Focus on:** embeddings + position → (attention + feed-forward) × N layers → next-token probabilities.

**3. Decoder-only models (GPT, Claude, Llama)** — 🟡 Should
- ▶️ [Decoder-Only Transformers, ChatGPT's specific Transformer, Clearly Explained](https://www.youtube.com/watch?v=bQ5BoolX9Ag) — StatQuest, 37 min.
- 📄 [The Illustrated GPT-2](https://jalammar.github.io/illustrated-gpt2/) — Jay Alammar, 45 min.
- **Focus on:** causal masking (a token can't see the future) and generation one token at a time, feeding each output back in.

**4. Residual connections & layer norm** — ⚪ Optional
- ▶️ [Layer Normalization in Transformers](https://www.youtube.com/watch?v=QKirqpM3bfk) — Sebastian Raschka (Manning), 22 min, live coding.
- **Focus on:** these keep a deep stack of layers trainable; know the names, not the math.

**5. Build a GPT** — 🟡 Should
- ▶️ [Let's build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY) — Karpathy, 1 h 56 min. This is the [Tiny GPT BUILD](#build-tiny-gpt-week-8-8-h); expect ~8 h including debugging.
- **Focus on:** seeing every piece from topics 1–4 working together in ~200 lines.

**6. Where knowledge lives (the MLP part)** — ⚪ Optional
- ▶️ [How might LLMs store facts](https://www.youtube.com/watch?v=9-Jl0dxWQs8) — 3Blue1Brown, 23 min.

**Skip:** the original "Attention Is All You Need" paper (the videos and illustrated posts cover it), encoder-decoder details, positional-encoding math variants.

**Practice:** problems: attention by hand on 3 tokens, then causal masking; layer norm vs `nn.LayerNorm`. BUILD `builds/tiny-gpt/`.

**In the projects:** knowing that every token attends to every other token explains why P1 retrieves a few good chunks instead of stuffing the whole book into every prompt.

**Real world:** explaining why a 200k-token prompt takes seconds before the first token appears, and why prompt caching helps.

## M5. Generation & how big models are made (week 9, ~9 h)
**Why:** temperature, top-p, KV cache, quantization, pretraining vs fine-tuning vs RLHF, and hallucination are everyday vocabulary in this job.

**1. Sampling: temperature, top-k, top-p** — 🔴 Must
- ▶️ [Temperature, Top-K & Top-P Explained in 10 Minutes](https://www.youtube.com/watch?v=YMIQrH9BQK0) — 16 min (small channel, clear visuals).
- 📄 [How to generate text](https://huggingface.co/blog/how-to-generate) — Hugging Face, 30 min (greedy, beam, temperature, top-k, top-p).
- **Focus on:** temperature reshapes the probabilities; low = predictable (extraction, facts), high = varied (brainstorming).

**2. Pretraining → SFT → RLHF** — 🔴 Must
- ▶️ [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) — Karpathy, 3 h 31 min. Watch it in 2–3 sittings; it also covers hallucinations and tool use.
- ▶️ Optional quick recap: [RLHF, Explained in 10 minutes](https://www.youtube.com/watch?v=GSqZ8oQ6s50) — Byte Goose AI, 10 min.
- 📄 Optional: [Illustrating RLHF](https://huggingface.co/blog/rlhf) — Hugging Face.
- **Focus on:** the base model learns language from the internet; SFT teaches the assistant format; RLHF teaches preferences (helpful, harmless).

**3. Hallucination** — 🔴 Must
- ▶️ Covered in the hallucinations section of *Deep Dive into LLMs* above.
- 📄 [Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/) — OpenAI, 15 min.
- 📄 Optional: [Extrinsic Hallucinations in LLMs](https://lilianweng.github.io/posts/2024-07-07-hallucination/) — Lilian Weng.
- **Focus on:** the model generates plausible text, not checked facts, and training rewards guessing over saying "I don't know". The fixes are grounding (RAG), allowing "I don't know", and tools.

**4. KV cache** — 🔴 Must
- ▶️ [The KV Cache: Memory Usage in Transformers](https://www.youtube.com/watch?v=80bIUggRJf4) — Efficient NLP, 9 min.
- 📄 [Understanding and Coding the KV Cache in LLMs from Scratch](https://magazine.sebastianraschka.com/p/coding-the-kv-cache-in-llms) — Sebastian Raschka, 30 min (read the explanation; the code is optional).
- **Focus on:** why the first token is slow (the whole prompt is processed) and later tokens are fast (cached), why long contexts use so much GPU memory, and that prompt caching (A1) is the provider keeping this cache for your prompt prefix. This is the under-the-hood reason behind most latency and cost numbers you'll see.

**5. Quantization** — ⚪ Optional
- ▶️ [Optimize Your AI - Quantization Explained](https://www.youtube.com/watch?v=K75j8MkwgJ0) — Matt Williams, 12 min.
- 📄 [A Visual Guide to Quantization](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization) — Maarten Grootendorst, 45 min (stop after the GGUF/GPTQ overview).
- **Focus on:** fewer bits per weight → smaller, faster model with a little quality loss; what "Q4" on a model name means.

**Skip:** scaling-law papers, distributed training, mixture-of-experts internals.

**Practice:** problems: apply temperature, top-k and top-p to one logits vector and compare the distributions; measure time to first token and tokens per second against a real API for a short vs a very long prompt, with prompt caching off and on, and explain the numbers with the KV cache.

**In the projects:** P0 and P1 use low temperature for factual output; P2's agent needs predictable tool calls; P3 picks quantized local models.

**Real world:** choosing temperature per feature, explaining to stakeholders why the model invented a fact, picking a quantized open model that fits a GPU.

---

# Part B: The AI engineer job (applied, ~114 h including projects)

## A1. LLM APIs & context engineering (weeks 1–5, ~22 h)
**Why:** this is most of the day job: getting reliable, typed, fast and cheap responses from a model.

**1. Prompting** — 🔴 Must
- ▶️ [Prompting 101](https://www.youtube.com/watch?v=ysPbXH0LpIE) — Anthropic (Code w/ Claude), 25 min. Builds one real prompt step by step.
- 📄 [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) — Anthropic docs; read the linked technique pages (be clear, examples, XML tags, chain of thought, system prompts). ~1.5 h.
- ▶️ Optional: [AI prompt engineering: A deep dive](https://www.youtube.com/watch?v=T9aRN5JkmL8) — Anthropic, 1 h 17 min (a panel; good once you've written a few prompts).
- 🔧 Optional: [Anthropic's interactive prompt engineering tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) (notebooks).
- **Focus on:** clear instructions, examples, structure (XML tags), and treating prompts like code: versioned and tested.

**2. Structured outputs** — 🔴 Must
- ▶️ [Pydantic is all you need](https://www.youtube.com/watch?v=yj-wSRJwrrc) — Jason Liu (AI Engineer Summit), 18 min.
- 📄 [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs) — OpenAI docs, 30 min.
- 📄 [Instructor](https://python.useinstructor.com/) — Pydantic-typed responses with automatic retries, 30 min.
- **Focus on:** define the output as a Pydantic model, let the API enforce the schema, and handle the cases where it still fails (refusals, validation errors).

**3. Tool calling** — 🔴 Must
- ▶️ [LLMs Can Use Tools, Just Like You and I - LLM Function Calling Explained](https://www.youtube.com/watch?v=kwvA2Cxntuw) — Gary Explains, 8 min.
- 📄 [Tool use with Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) and [Function calling](https://developers.openai.com/api/docs/guides/function-calling) — read one fully, skim the other. 1 h.
- **Focus on:** the model never runs code; it returns "call X with these arguments", *your* code runs it and sends the result back. Validate arguments like any untrusted input.

**4. Streaming & latency** — 🔴 Must
- ▶️ [Server-Sent Events Crash Course](https://www.youtube.com/watch?v=4HlNv1qpZFY) — Hussein Nasser, 30 min (backend view of SSE).
- 📄 [Streaming Messages](https://platform.claude.com/docs/en/build-with-claude/streaming) — Anthropic docs, plus MDN [Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) for the browser side.
- 📄 [Latency optimization](https://developers.openai.com/api/docs/guides/latency-optimization) — OpenAI's guide; the principles apply to every provider. 30 min.
- **Focus on:** time to first token vs total time; streaming hides latency; fewer output tokens and smaller models are the biggest speed wins.

**5. Concurrency, rate limits & cost control** — 🔴 Must
- ▶️ [Your AI Feature Breaks Under Load. Fix LLM Rate Limits & Retries](https://www.youtube.com/watch?v=VWKD7LS39uk) — ByteLearn.
- ▶️ [Master Asyncio Concurrency with Locks & Semaphores](https://www.youtube.com/watch?v=ZO74-pZLr1w) — Bitswired (Python side: limiting how many calls run at once).
- 📄 [Rate limits](https://platform.claude.com/docs/en/api/rate-limits) — Anthropic docs, and [Rate limits](https://developers.openai.com/api/docs/guides/rate-limits) — OpenAI docs. Read one fully, skim the other. 30 min.
- 📄 [Concurrency and async / await](https://fastapi.tiangolo.com/async/) — FastAPI docs, 20 min (why a blocking LLM call in an `async` endpoint freezes your whole server).
- **Focus on:** LLM calls are slow (seconds) and rate-limited (requests *and* tokens per minute), so you limit concurrency with a semaphore or queue, honour 429 and `retry-after`, add backoff with jitter, set timeouts, and cap spend per user. This is where your backend skills matter most.

**6. Prompt caching & batch** — 🔴 Must
- ▶️ [Prompt Caching Explained](https://www.youtube.com/watch?v=etYgu0Q50vI) — CoderzColumn, 2 min (quick intro).
- 📄 [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) — Anthropic docs, 30 min.
- 📄 [Batch API](https://developers.openai.com/api/docs/guides/batch) — OpenAI docs, 15 min (half price for work that can wait).
- **Focus on:** put the stable part of the prompt first so it's cached (cheaper and faster); use batch for anything not user-facing.

**7. Context engineering** — 🔴 Must
- ▶️ [Context Engineering for Agents](https://www.youtube.com/watch?v=4GiqzUHD5AA) — LangChain, 22 min.
- 📄 [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — Anthropic, 30 min.
- 📄 [Lost in the Middle](https://arxiv.org/abs/2307.03172) — read the abstract and figure 1 only (5 min).
- **Focus on:** the context window is limited working memory; decide what goes in (and what gets summarised or dropped) on every call.

**8. Choosing a model and switching providers** — 🟡 Should
- 🌐 [Artificial Analysis](https://artificialanalysis.ai/) — compare quality, speed and price; [Arena](https://arena.ai/) (formerly LMArena) for human-preference rankings.
- 📄 [LiteLLM](https://docs.litellm.ai/) — one API across providers, with fallbacks. Skim, 20 min.
- **Focus on:** pick per task (cheap and fast for easy requests, strong for hard ones), decided by *your* evals, not leaderboards.

**9. Multimodal (images, PDFs)** — ⚪ Optional
- 📄 [Vision](https://platform.claude.com/docs/en/build-with-claude/vision) — Anthropic docs, 15 min.
- **Focus on:** images and PDFs are just more input tokens; the same extraction patterns apply.

**Skip:** LangChain tutorials (use the provider SDKs directly first) and "100 prompt templates" lists.

**Practice** (`problems/`, each 15–45 min, done before the matching P0 step): structured extraction with Pydantic and invalid-output handling; one tool with a strict schema; a FastAPI endpoint that streams over SSE with retries, timeouts and backoff; 50 requests in parallel with an `asyncio` semaphore, handling 429s and logging the total cost; the same task on 3 models comparing cost / latency / quality; chat with summary memory, measuring prompt-cache hits; data extraction from a PDF and a screenshot.

**In the projects:** [P0](#p0-document-extractor-api-weeks-57-10-h) is built from these pieces; P1's streaming API and P3's routing reuse them.

**Real world:** an invoice-extraction feature that must return valid JSON every time; a support chat that must show its first words in under a second; a nightly job that processes 100,000 documents without hitting rate limits; cutting the monthly LLM bill with caching and a cheaper model for easy requests.

## A2. Evals & observability (weeks 6–7, ~13 h) — *highest hiring priority*
**Why:** anyone can make a demo work once; evals show it works on the 500th question and doesn't regress when you change the prompt or model.

**1. Why evals, and error analysis first** — 🔴 Must
- ▶️ [Evals, error analysis, and better prompts](https://www.youtube.com/watch?v=PgzOBNse2EA) — Hamel Husain (How I AI), 55 min.
- 📄 [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) — Hamel Husain, 45 min. Start here if you prefer reading.
- 📄 [A Field Guide to Rapidly Improving AI Products](https://hamel.dev/blog/posts/field-guide/) — Hamel Husain, 45 min.
- **Focus on:** read real outputs, label what's wrong, group the failures, *then* write tests for the biggest groups. This is the core skill of the job.

**2. Golden datasets & code assertions** — 🔴 Must
- ▶️ [LLM Evals: Common Mistakes](https://www.youtube.com/watch?v=GL0XhAj5LPE) — Hamel Husain & Shreya Shankar, 28 min.
- 📄 [Task-Specific LLM Evals that Do & Don't Work](https://eugeneyan.com/writing/evals/) — Eugene Yan, 45 min.
- **Focus on:** a fixed set of real inputs with expected results; cheap code checks (valid JSON, contains citation, under N words) before anything fancy; pass/fail beats 1–10 scores.

**3. LLM-as-judge** — 🔴 Must
- ▶️ [Learn LLM-as-a-Judge in 15 minutes](https://www.youtube.com/watch?v=uvJswVmnatM) — COMMAND, 16 min.
- 📄 [Using LLM-as-a-judge](https://hamel.dev/blog/posts/llm-judge/) — Hamel Husain, 45 min (the main resource).
- **Focus on:** a judge prompt with a clear pass/fail rule, and checking the judge against your own labels before trusting it.

**4. Lessons from teams in production** — 🟡 Should
- 📄 [What We Learned from a Year of Building with LLMs](https://applied-llms.org/) — read the "Tactical" section now, the rest later. 1 h.
- ▶️ Optional: [Why AI evals are the hottest new skill for product builders](https://www.youtube.com/watch?v=BsWxPI9UM4c) — Hamel Husain & Shreya Shankar (Lenny's Podcast), 1 h 47 min.

**5. Tracing & observability** — 🟡 Should
- ▶️ [AI Observability with OpenTelemetry & Langfuse](https://www.youtube.com/watch?v=N9fk6raGR6w) — Aman Panjwani, 22 min.
- 📄 [Langfuse docs](https://langfuse.com/docs) — read the tracing and evaluation overviews, 30 min.
- **Focus on:** log every LLM call as a trace (input, output, tokens, cost, latency) so you can debug one bad answer and feed it into your eval set.

**Skip:** academic benchmark leaderboards (MMLU etc.) as a way to evaluate *your* feature.

**Practice:** P0 steps 4–5: the eval suite and the 3-model comparison. Then change the prompt and watch the scores move.

**In the projects:** every project from P0 on ships with an eval suite; P1 runs it in CI; P2 turns user feedback into new cases; P3 uses P0's evals to decide routing.

**Real world:** "we switched to the new model and quality dropped" — with evals you know which cases broke before users do.

## A3. RAG (weeks 10–12, ~5 h of learning + P1)
**Why:** RAG is the most common LLM feature in companies: answering questions from their own documents, with citations. You build it as [P1](#p1-ask-the-book--rag-with-evals-weeks-1012-25-h).

**1. What RAG is, and when to use it** — 🔴 Must
- ▶️ [What is Retrieval-Augmented Generation (RAG)?](https://www.youtube.com/watch?v=T-D1OfcDW1M) — IBM Technology, 7 min.
- ▶️ [RAG vs. Fine Tuning](https://www.youtube.com/watch?v=00Q0G84kq3M) — IBM Technology, 9 min.
- 📄 [Patterns for Building LLM-based Systems & Products](https://eugeneyan.com/writing/llm-patterns/) — Eugene Yan, read the RAG section. 30 min.
- **Focus on:** retrieve relevant text, put it in the prompt, answer from it. RAG for knowledge that changes; fine-tuning for behaviour or format.

**2. Chunking** — 🔴 Must
- ▶️ [Text Chunking for RAG: 4 Methods Explained in Python](https://www.youtube.com/watch?v=Ut_MqzUMwLA) — 22 min.
- 📄 [Chunking Strategies for LLM Applications](https://www.pinecone.io/learn/chunking-strategies/) — Pinecone, 30 min.
- **Focus on:** chunk size and overlap trade precision for context; keep metadata (chapter, page) with every chunk for citations and filters.

**3. Vector search & pgvector** — 🔴 Must
- ▶️ [What is a Vector Database?](https://www.youtube.com/watch?v=t9IDoenf-lo) — IBM Technology, 8 min.
- 📄 [What is a Vector Database?](https://www.pinecone.io/learn/vector-database/) — Pinecone, 30 min; then the [pgvector](https://github.com/pgvector/pgvector) README (HNSW vs IVFFlat sections). You already know Postgres, so pgvector is the natural choice.
- ▶️ Optional: [What is pgvector? HNSW vs IVFFlat](https://www.youtube.com/watch?v=zIkv2wGjdMw) — 3 min.
- **Focus on:** approximate nearest-neighbour indexes (HNSW) are like a B-tree for "closest vectors": fast, slightly approximate. Filter by tenant/user *inside* the query.

**4. Hybrid search (keywords + vectors)** — 🔴 Must
- ▶️ [Hybrid Search Finds What Vectors Miss](https://www.youtube.com/watch?v=WwYhjGYlFpQ) — 6 min.
- 📄 [Hybrid Search Explained](https://weaviate.io/blog/hybrid-search-explained) — Weaviate, 20 min.
- **Focus on:** vectors miss exact terms (product codes, names); BM25 catches them; merge both lists with reciprocal rank fusion.

**5. Reranking** — 🔴 Must
- ▶️ [Two-Stage Retrieval with Cross Encoder](https://www.youtube.com/watch?v=3w_D1L0F-uE) — Coding Crash Courses, 14 min (uses LangChain; focus on the idea, not the library).
- 📄 [Rerankers and Two-Stage Retrieval](https://www.pinecone.io/learn/series/rag/rerankers/) — Pinecone, 30 min (the main resource).
- **Focus on:** retrieve ~50 cheaply, rerank to the best ~5 with a slower, more accurate model. Often the single biggest quality jump.

**6. Contextual retrieval (and when to skip RAG)** — 🟡 Should
- ▶️ [Anthropic's Contextual Retrieval Explained](https://www.youtube.com/watch?v=tmiBae2goJM) — Prompt Engineering, 16 min.
- 📄 [Introducing Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval) — Anthropic, 20 min.
- **Focus on:** add a one-line summary of the document to each chunk before embedding; for small document sets, skip RAG and send everything with prompt caching.

**7. Evaluating RAG** — 🔴 Must
- 📄 [Ragas docs](https://docs.ragas.io/) — the RAG metrics (context precision/recall, faithfulness, answer relevance). 30 min. (No video good enough to recommend; the A2 videos cover the method.)
- **Focus on:** evaluate retrieval (did we find the right chunks?) separately from generation (did the answer stick to them?).

**Skip:** comparing ten vector databases, "advanced RAG" frameworks, GraphRAG (until you need it).

**Real world:** internal knowledge bases, support bots over help-centre articles, contract or policy Q&A — usually multi-tenant, which is exactly your backend experience.

## A4. Agents, tools & MCP (weeks 13–15, ~5 h of learning + P2)
**Why:** features where the model takes actions (calls your APIs, queries databases) are where the role is heading. You build it as [P2](#p2-study-agent-with-mcp-weeks-1315-20-h).

**1. Workflows vs agents** — 🔴 Must
- ▶️ [How We Build Effective Agents](https://www.youtube.com/watch?v=D7_ipDqhtwk) — Barry Zhang, Anthropic (AI Engineer), 15 min.
- 📄 [Building effective agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic, 45 min. Read first.
- ▶️ Optional: [Tips for building AI agents](https://www.youtube.com/watch?v=LP5OCa20Zpg) — Anthropic, 18 min.
- **Focus on:** an agent = an LLM calling tools in a loop until done. Use a fixed workflow when the steps are known; an agent only when they aren't.

**2. Designing tools for agents** — 🔴 Must
- 📄 [Writing effective tools for agents](https://www.anthropic.com/research/writing-tools-for-agents) — Anthropic, 30 min. (The tool-calling video in A1 covers the basics.)
- **Focus on:** few, well-named tools with clear descriptions and helpful error messages; return only what the model needs.

**3. Agent failure modes & planning** — 🟡 Should
- 📄 [Agents](https://huyenchip.com/2025/01/07/agents.html) — Chip Huyen, 1 h.
- 📄 Optional: [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/) — Lilian Weng (background).
- **Focus on:** loops, wrong tool choice, runaway cost: why you need step limits, cost limits and evals on agent runs.

**4. MCP: what and why** — 🔴 Must
- ▶️ [Model Context Protocol (MCP), clearly explained](https://www.youtube.com/watch?v=7j_NE6Pjv-E) — Greg Isenberg, 20 min.
- 📄 [Model Context Protocol introduction](https://modelcontextprotocol.io/docs/getting-started/intro) — 20 min.
- **Focus on:** MCP is a standard plug for tools and data: write a server once, use it from any MCP client (Claude, IDEs, your own agent).

**5. Build an MCP server** — 🔴 Must
- ▶️ [Build an MCP Server in Python (SDK v2)](https://www.youtube.com/watch?v=zX3pMXmRaPE) — Back To Code, 12 min.
- 📄 The official Python SDK quickstart, linked from the MCP docs above. 1 h.
- **Focus on:** tools, resources and prompts; how a client discovers and calls them.

**6. Agent SDKs** — ⚪ Optional
- 📄 [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) — skim to see what SDKs give you (handoffs, guardrails, tracing). 20 min.

**Skip:** multi-agent frameworks and "autonomous agent" demos; LangGraph unless a job asks for it.

**Real world:** an ops assistant that creates tickets, a sales assistant that updates the CRM, an internal tool that answers "how many users signed up last week" by querying the database.

## A5. Security, guardrails & AI UX (weeks 14–15, ~6 h)
**1. OWASP Top 10 for LLM apps** — 🔴 Must
- ▶️ [Explained: The OWASP Top 10 for Large Language Model Applications](https://www.youtube.com/watch?v=cYuesqIKf9A) — IBM Technology, 14 min.
- 📄 [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — skim all 10, 45 min.
- **Focus on:** prompt injection, sensitive-data leaks, excessive agency (tools with too much power), and over-trusting output.

**2. Prompt injection & the lethal trifecta** — 🔴 Must
- ▶️ [Prompt Injection, explained](https://www.youtube.com/watch?v=FgxwCaL6UTA) — Simon Willison, 12 min.
- ▶️ Optional: [What Is a Prompt Injection Attack?](https://www.youtube.com/watch?v=jrHRe9lSqqA) — IBM Technology, 11 min.
- 📄 [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) — Simon Willison, 15 min; more in his [prompt injection series](https://simonwillison.net/series/prompt-injection/) (optional).
- **Focus on:** there's no reliable filter; private data + untrusted content + a way to send data out = a leak. Remove one of the three.

**3. AI UX** — 🟡 Should
- 📄 [People + AI Guidebook](https://pair.withgoogle.com/guidebook/) — Google PAIR; read the chapters on explainability and trust, and on errors and graceful failure. 45 min.
- **Focus on:** show sources, show uncertainty, make it easy to correct or undo, and design for when the model is wrong.

**4. Regulation basics** — ⚪ Optional
- 📄 [EU AI Act explorer](https://artificialintelligenceact.eu/) — know the risk categories, 20 min.

**Practice:** P1 step 6 (poisoned document, PII redaction, tenant filters) and P2 steps 4–5 (approval gate, OWASP check).

**Real world:** a support bot leaking another customer's data, or an email agent tricked by a malicious email — both are interview favourites and real production incidents.

## A6. Fine-tuning & open models (week 15, ~4 h of learning; practised in P3)
**Why:** you'll be asked "should we fine-tune?" The usual answer is "not yet"; know why, and when the answer flips.

**1. When to fine-tune** — 🔴 Must
- ▶️ [RAG vs Fine-Tuning vs Prompt Engineering](https://www.youtube.com/watch?v=zYGDpG-pTho) — IBM Technology, 13 min.
- **Focus on:** prompt first, RAG for knowledge, fine-tune for consistent format/style or a cheaper small model on one narrow task.

**2. LoRA** — 🟡 Should
- ▶️ [LoRA Fine-Tuning Explained: How It Works and When to Use It](https://www.youtube.com/watch?v=3lqcCs3jVdk) — deepsense, 9 min.
- 📄 [Practical Tips for Finetuning LLMs Using LoRA](https://magazine.sebastianraschka.com/p/practical-tips-for-finetuning-llms) — Sebastian Raschka, 45 min.
- 📄 Optional: [Hugging Face PEFT](https://huggingface.co/docs/peft) quicktour, if you try a LoRA.
- **Focus on:** freeze the model, train small add-on matrices: cheap fine-tuning that fits on one GPU.

**3. Running open models locally** — 🟡 Should
- ▶️ [Ollama: Run LLMs Locally On Your Computer](https://www.youtube.com/watch?v=SZNRkGqaYTI) — pixegami, 6 min.
- 📄 [Ollama](https://github.com/ollama/ollama) README — run Llama or Qwen locally and call its API, 30 min.
- **Focus on:** the same chat API shape as hosted models, so your code can swap providers.

**4. Serving models in production (vLLM)** — 🟡 Should
- ▶️ [PagedAttention: Behind vLLM's Insane Speed](https://www.youtube.com/watch?v=6uPnLkCiy5g) — Tales Of Tensors, 7 min.
- 📄 [vLLM docs](https://docs.vllm.ai/) — the overview only: what a production inference server does (batching, paged KV cache). 20 min.
- **Focus on:** continuous batching and a paged KV cache are why one GPU can serve many users; this is how the providers you call (and any self-hosted model) work under the hood, and why throughput and latency trade off against each other.

**Practice:** [P3](#p3-llm-gateway-week-16-10-h) step 1 puts a local Ollama model behind the same API as the hosted ones. Optional: LoRA on a small classifier.

**Real world:** keeping data on-premises for a privacy-sensitive client; a cheap fine-tuned small model for one narrow, high-volume classification task.

---

# Keep learning: AI reading & watching

Not part of the weekly plan. Use these for commutes, weekends, or when a module finishes early. Each one is worth the time; the "when" column says when it will make the most sense.

**Big picture & where things are going**
| | Resource | When | Why read/watch it |
|---|---|---|---|
| ▶️ | [State of GPT](https://www.youtube.com/watch?v=bZQun8Y4L2A) — Andrej Karpathy (Microsoft Build), 43 min | after M5 | how assistants are trained, and practical advice for using them |
| ▶️ | [Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) — Andrej Karpathy (Y Combinator), 40 min | any time | LLMs as a new kind of computer; what that means for building software |
| 📄 | [The Rise of the AI Engineer](https://www.latent.space/p/ai-engineer) — Latent Space | week 1 | the essay that named your target role and what it does |
| 📄 | [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) — Rich Sutton, 5 min | any time | why general methods + more compute keep winning in AI |
| 📄 | [Things we learned about LLMs in 2024](https://simonwillison.net/2024/Dec/31/llms-in-2024/) and [2025: The year in LLMs](https://simonwillison.net/2025/Dec/31/the-year-in-llms/) — Simon Willison | after A1 | the fastest way to catch up on what changed and what matters |

**How models work, a level deeper**
| | Resource | When | Why read/watch it |
|---|---|---|---|
| 📄 | [What Is ChatGPT Doing … and Why Does It Work?](https://writings.stephenwolfram.com/2023/02/what-is-chatgpt-doing-and-why-does-it-work/) — Stephen Wolfram, long | after M4 | a slow, careful explanation of next-token prediction and embeddings |
| 📄 | [Tracing the thoughts of a large language model](https://www.anthropic.com/research/tracing-thoughts-language-model) — Anthropic, 20 min | after M4 | interpretability: what is actually happening inside a model when it plans or makes things up |
| 📄 | [Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/) — OpenAI | after M5 | (also linked in M5) why training rewards guessing |

**The AI engineering craft**
| | Resource | When | Why read/watch it |
|---|---|---|---|
| 📄 | [Fuck You, Show Me The Prompt.](https://hamel.dev/blog/posts/prompt/) — Hamel Husain | after A1 | why you should always look at the actual prompts frameworks send |
| 📄 | [Building A Generative AI Platform](https://huyenchip.com/2024/07/25/genai-platform.html) — Chip Huyen, 1 h | before P3 | the full architecture of a production LLM system: gateway, cache, guardrails, observability |
| 📄 | [Anthropic Engineering blog](https://www.anthropic.com/engineering) | ongoing | first-hand write-ups on agents, tools and evals |

**Follow two sources, not twenty**
- [Simon Willison's blog](https://simonwillison.net/) — practical, honest notes on new models and tools, several times a week.
- [Latent Space](https://www.latent.space/) — the AI engineer newsletter and podcast.
- One reference book if you want it: *AI Engineering* by Chip Huyen (O'Reilly, 2025). Use it as a reference, not a cover-to-cover read.

## After the 16 weeks
- Four portfolio projects (P0–P3) plus the tiny GPT, each README showing eval results, latency and cost numbers.
- Keep following the two sources above, and keep adding eval cases to your projects whenever you change them: that habit is what the job actually looks like.
