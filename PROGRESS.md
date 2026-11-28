# Progress & practice map

Every topic in [ROADMAP.md](ROADMAP.md), its priority, and how it gets practised. You learn from the linked videos and articles; Claude Code (opened in this repo) gives you the task and reviews your code. You type all the code.

**Practice types**
| Type | What it is | Where | Time |
|---|---|---|---|
| Watch/read | The topic's resources only, nothing to build | none | — |
| Problem | One small, focused exercise with a check you can run | `problems/<name>/` | 15–45 min |
| BUILD | A Part A code-along that puts several concepts together | `builds/<name>/` | 2–8 h |
| P0–P3 | A step inside one of the four portfolio projects | `projects/p0-extractor/`, `projects/p1-ask-the-book/`, `projects/p2-agent-mcp/`, `projects/p3-llm-gateway/` | varies |

**Priority:** 🔴 Must · 🟡 Should · ⚪ Optional
**Status:** ⬜ not started · 📖 learned (resources done) · ✅ practised (problem / build / project step done)

**Next up:** Week 1 — M0 (3Blue1Brown's *LLMs explained briefly*, Karpathy's *Intro to LLMs*, 3Blue1Brown's *Transformers*), then A1 topic 1 (Prompting) and the first problem (structured extraction).

---

## Part A: How LLMs work

### M0. Big picture (week 1)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. What an LLM is and how it's made | 🔴 | Watch/read | ⬜ |
| 2. The transformer at a glance | 🔴 | Watch/read | ⬜ |
| 3. Tokens in practice (Tiktokenizer) | 🟡 | Watch/read | ⬜ |
| 4. How people use LLMs today | ⚪ | Watch/read | ⬜ |

### M1. The math you need (week 2)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| Slope, vectors, probabilities, model = function with parameters | — | Learned earlier in LearnHarness | 📖 |
| Slope warm-up | ⚪ | Problem `problems/rise-over-run/` | ⬜ |
| 1. Vectors & the dot product | 🔴 | Problem: dot product + cosine similarity vs NumPy | ⬜ |
| 2. Matrices & matrix multiplication | 🔴 | Problem: loops vs `@`, predict output shapes; tensor-shape puzzles | ⬜ |
| 3. Derivatives & the chain rule | 🟡 | Problem: numerical vs exact `problems/derivatives/` | ⬜ |
| 4. Gradients | 🟡 | Problem: numerical gradient of f(x, y) | ⬜ |
| 5. Probability basics | 🟡 | Watch/read | ⬜ |
| 6. Softmax | 🔴 | Problem: softmax + the stable version | ⬜ |

### M2. Neural networks & training (weeks 3–4)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. What a neural network is | 🔴 | Watch/read | ⬜ |
| 2. Loss & gradient descent | 🔴 | BUILD `builds/line-fit/` (~2 h) | ⬜ |
| 3. Backpropagation | 🔴 | BUILD `builds/micrograd/` (one neuron, ~3 h) | ⬜ |
| 4. Cross-entropy loss | 🟡 | Problem: write it, check against PyTorch | ⬜ |
| 5. Optimizers & learning rate | 🟡 | Problem: SGD vs Adam + a learning-rate sweep on the line fit | ⬜ |
| 6. Overfitting | 🟡 | Watch/read | ⬜ |
| 7. PyTorch basics | 🟡 | Problems: line fit in PyTorch; XOR MLP with `nn.Module` | ⬜ |

### M3. Tokens & embeddings (week 5)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. Tokenization (BPE) | 🔴 | Problem: char tokenizer on the book vs `tiktoken` counts | ⬜ |
| 2. Word embeddings | 🔴 | Problem: `nn.Embedding` = one-hot × matrix | ⬜ |
| 3. Embeddings for search | 🔴 | Watch/read (used in P1) | ⬜ |
| 4. Next-token prediction | 🟡 | BUILD `builds/bigram/` (~2 h) | ⬜ |

### M4. The transformer (weeks 7–9)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. Attention | 🔴 | Problem: attention by hand on 3 tokens, then the causal mask | ⬜ |
| 2. The whole transformer | 🔴 | Watch/read | ⬜ |
| 3. Decoder-only models | 🟡 | Watch/read | ⬜ |
| 4. Residual connections & layer norm | ⚪ | Problem: vs `nn.LayerNorm` | ⬜ |
| 5. Build a GPT | 🟡 | BUILD `builds/tiny-gpt/` (week 8, ~8 h) | ⬜ |
| 6. Where knowledge lives (MLP) | ⚪ | Watch/read | ⬜ |

### M5. Generation & how big models are made (week 9)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. Sampling: temperature, top-k, top-p | 🔴 | Problem: one logits vector, compare distributions | ⬜ |
| 2. Pretraining → SFT → RLHF | 🔴 | Watch/read | ⬜ |
| 3. Hallucination | 🔴 | Watch/read | ⬜ |
| 4. KV cache | 🔴 | Problem: time to first token and tokens/sec, short vs long prompt, caching off vs on | ⬜ |
| 5. Quantization | ⚪ | Watch/read | ⬜ |

---

## Part B: The AI engineer job

### A1. LLM APIs & context engineering (weeks 1–5)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. Prompting | 🔴 | Watch/read (used in every problem below) | ⬜ |
| 2. Structured outputs | 🔴 | Problem: typed extraction with Pydantic, handle invalid output | ⬜ |
| 3. Tool calling | 🔴 | Problem: one tool, strict schema, bad arguments | ⬜ |
| 4. Streaming & latency | 🔴 | Problem: FastAPI SSE endpoint with retries, timeouts, backoff | ⬜ |
| 5. Concurrency, rate limits & cost control | 🔴 | Problem: 50 parallel requests with an `asyncio` semaphore, handle 429s, log total cost | ⬜ |
| 6. Prompt caching & batch | 🔴 | Problem: chat with summary memory, measure cache hits | ⬜ |
| 7. Context engineering | 🔴 | Same problem as topic 6 | ⬜ |
| 8. Choosing a model | 🟡 | Problem: same task on 3 models, cost / latency / quality | ⬜ |
| 9. Multimodal | ⚪ | Problem: extract data from a PDF and a screenshot | ⬜ |

### A2. Evals & observability (weeks 6–7)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. Why evals, error analysis first | 🔴 | P0 step 4 | ⬜ |
| 2. Golden datasets & code assertions | 🔴 | P0 step 4 | ⬜ |
| 3. LLM-as-judge | 🔴 | P0 step 4 | ⬜ |
| 4. Lessons from teams in production | 🟡 | Watch/read | ⬜ |
| 5. Tracing & observability | 🟡 | P1 step 5 | ⬜ |

### A3. RAG (weeks 10–12)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. What RAG is, when to use it | 🔴 | P1 step 1 | ⬜ |
| 2. Chunking | 🔴 | P1 step 2 | ⬜ |
| 3. Vector search & pgvector | 🔴 | P1 steps 2–3 | ⬜ |
| 4. Hybrid search | 🔴 | P1 step 3 | ⬜ |
| 5. Reranking | 🔴 | P1 step 3 | ⬜ |
| 6. Contextual retrieval | 🟡 | P1 step 3 (optional experiment) | ⬜ |
| 7. Evaluating RAG | 🔴 | P1 step 5 | ⬜ |

### A4. Agents, tools & MCP (weeks 13–15)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. Workflows vs agents | 🔴 | P2 step 1 | ⬜ |
| 2. Designing tools for agents | 🔴 | P2 steps 1–2 | ⬜ |
| 3. Agent failure modes | 🟡 | P2 step 1 (limits) | ⬜ |
| 4. MCP: what and why | 🔴 | P2 step 2 | ⬜ |
| 5. Build an MCP server | 🔴 | P2 step 2 | ⬜ |
| 6. Agent SDKs | ⚪ | Watch/read | ⬜ |

### A5. Security, guardrails & AI UX (weeks 14–15)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. OWASP Top 10 for LLM apps | 🔴 | P2 step 5 | ⬜ |
| 2. Prompt injection & lethal trifecta | 🔴 | P1 step 6 | ⬜ |
| 3. AI UX | 🟡 | P2 step 4 (approval UI) | ⬜ |
| 4. Regulation basics | ⚪ | Watch/read | ⬜ |

### A6. Fine-tuning & open models (week 15)
| Topic | Priority | Practice | Status |
|---|---|---|---|
| 1. When to fine-tune | 🔴 | Watch/read | ⬜ |
| 2. LoRA | 🟡 | Optional problem: LoRA on a small classifier | ⬜ |
| 3. Running open models locally | 🟡 | P3 step 1 | ⬜ |
| 4. Serving with vLLM | 🟡 | Watch/read | ⬜ |

---

## Projects

### P0. Document extractor API (weeks 5–7) — `projects/p0-extractor/`
| Step | Status |
|---|---|
| 1. Extraction endpoint: valid JSON for 5 sample receipts, one retry on invalid output | ⬜ |
| 2. `convert_currency` tool, called only when currencies differ | ⬜ |
| 3. Streaming summary over SSE with timeouts and backoff | ⬜ |
| 4. Eval suite: 30 labelled documents, per-field accuracy, one LLM-as-judge check | ⬜ |
| 5. 3-model comparison in the README; pick and justify a default | ⬜ |

### BUILD. Tiny GPT (week 8) — `builds/tiny-gpt/`
| Step | Status |
|---|---|
| Code along with *Let's build GPT*, train on the book, README with loss curve and samples | ⬜ |

### P1. Ask the book (weeks 10–12) — `projects/p1-ask-the-book/`
| Step | Status |
|---|---|
| 1. Baseline: whole book in the prompt with caching; measure cost and latency | ⬜ |
| 2. Ingestion job: chunking + metadata, embeddings in pgvector | ⬜ |
| 3. Retrieval: vector → hybrid (BM25) → reranker, measured with evals | ⬜ |
| 4. Streaming answers with citations and "I don't know" | ⬜ |
| 5. Eval suite in CI (Ragas) + Langfuse tracing with cost per request | ⬜ |
| 6. Per-user filters (tenant isolation) + PII redaction + poisoned-document test | ⬜ |
| 7. Keep embeddings up to date: re-embed only changed documents; switch embedding model with a new column + backfill, evals before switching reads | ⬜ |

### P2. Study agent with MCP (weeks 13–15) — `projects/p2-agent-mcp/`
| Step | Status |
|---|---|
| 1. Plain agent loop: tool calls, step limit, cost limit, run trace | ⬜ |
| 2. Your own MCP server (search + notes + flashcards), connected to Claude Desktop / Code | ⬜ |
| 3. Durable state with checkpoints | ⬜ |
| 4. Human approval before risky actions (approve / cancel UI) | ⬜ |
| 5. Online feedback → new eval cases; OWASP check | ⬜ |

### P3. LLM gateway (week 16) — `projects/p3-llm-gateway/`
| Step | Status |
|---|---|
| 1. One endpoint over two hosted providers + a local Ollama model | ⬜ |
| 2. Fallback on timeout/5xx + per-provider concurrency limit honouring 429 / retry-after + per-tenant daily cost budgets | ⬜ |
| 3. Redis response cache + routing by task; P0's evals re-run through the gateway | ⬜ |
| 4. Deploy: Docker image, secrets from env vars, health check, on a small cloud server; load test with 50 concurrent requests | ⬜ |
| 5. Stretch: usage dashboard | ⬜ |

---

## Log
Newest first. One line per session: date, what was learned or built, where.

- 2026-11-26: goal reframed as "backend developer who builds and integrates AI systems": added A1 concurrency & rate limits, P1 re-embedding step, P3 deployment step; KV cache → 🔴, vLLM → 🟡; A6 moved to week 15 so P3 has week 16.
- 2026-11-26: roadmap split into topics with priorities (🔴/🟡/⚪), a video for most topics, four projects (P0–P3) with descriptions, and a "Keep learning" reading list.
- 2026-11-26: switched to the resource-based roadmap (videos and articles instead of LearnHarness lessons). Earlier LearnHarness progress kept under M1.
- 2026-11-17: Slope, Vectors, Probabilities and Model-with-parameters quizzes done in LearnHarness. Optional slope warm-up set up in `problems/rise-over-run/` (not solved yet).
- 2026-11-17: repo set up for practice (this file, `CLAUDE.md`, folders). Slope taught in LearnHarness, quiz pending.
