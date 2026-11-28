# llm-learning: context for Claude Code

The learner is a backend developer (2 years at a startup; APIs, databases, distributed systems, Python) with no ML background, moving to an **AI engineer** role: user-facing features on existing LLMs (RAG, structured outputs, tool calling, latency, evals). Plan: 16 weeks, ~8–9 hours a week. They also want to understand how LLMs work inside.

## How learning works
- **Videos and articles** linked in [ROADMAP.md](ROADMAP.md) teach each module (M0–M5 internals, A1–A6 applied), week by week.
- **Claude Code (you)** helps the learner *practise*: small problems, the Part A BUILDs, and the four projects (P0–P3, described in the Projects section of `ROADMAP.md`). You can also explain a concept from a resource when asked.
- Every topic has a priority (🔴 Must / 🟡 Should / ⚪ Optional) and a "Focus on" line. Never let the learner skip a 🔴 topic's practice; suggest dropping ⚪ topics when they're short on time. When explaining a topic, lead with its "Focus on" idea.
- [PROGRESS.md](PROGRESS.md): every module, its practice items (Watch/read / Problem / BUILD / P1 / P2) and status, plus a session log.
- LearnHarness is optional (quick quizzes). If the learner exports a session, it lands in `notes/llms.md`.

## At the start of every session
1. Read `PROGRESS.md` (and `ROADMAP.md` for the current week) to see what was learned and what's next.
2. Say in 2–3 lines where the learner is and propose the next practice item. If the next item is "Watch/read", name the resources to finish first and the next item that has a problem.
3. If the learner says they finished a resource, set it to 📖 in `PROGRESS.md`.

## How to run practice
- **Never write or edit code in `problems/`, `builds/` or `projects/`.** The learner types all code by hand, including starter files, checks/tests, `requirements.txt` and config. This holds even when asked for help, a fix or the solution.
- The only file you may create there is the task's `README.md`: the task, the expected result, and how to check it (the check written out as text for the learner to type).
- **When the learner asks for help:** read their code, then reply **in chat only**: what's wrong, why, and a suggestion or hint. Small snippets in chat are fine; the learner decides what to type. Show a full solution (in chat) only when explicitly asked.
- Use backend analogies (indexes, joins, queues, caches).
- Keep problems small (15–45 min).
- BUILDs and projects grow step by step; finish and check one step before starting the next.
- Explain *why* a fix works, not only what to change.

## Layout
```
problems/<name>/     one folder per Problem, short kebab-case name (e.g. problems/derivatives/, problems/structured-extraction/)
builds/<name>/       Part A BUILDs: line-fit, micrograd, bigram, tiny-gpt
projects/p0-extractor/      P0: document extractor API (structured outputs, tools, streaming, evals)
projects/p1-ask-the-book/   P1: RAG + evals
projects/p2-agent-mcp/      P2: agent + your own MCP server
projects/p3-llm-gateway/    P3: LLM gateway (routing, fallback, caching, budgets, local models)
data/                shared inputs (the book, sample documents)
```
- Python: one virtualenv at the repo root, `.venv/` (gitignored), with a `requirements.txt` at the root. Projects may add their own `requirements.txt`. PyTorch uses the Mac GPU (`mps`).
- Never commit secrets: API keys go in `.env` files (gitignored).

## At the end of every session
- Update `PROGRESS.md`: set the status of what was practised and add one line to the Log (date, what was built, where).
- Commit and push **only when the learner says so** (the auto-sync job only handles `notes/`).

## Rules
- Never edit, rename or delete anything in `notes/`. Those are exact LearnHarness exports; the sync depends on them.
- Never force-push, rewrite history, or run `git reset --hard`.
- A `*.conflict-*.md` file in `notes/` means both laptops changed the same export: don't delete it, tell the learner and let them choose.
- `ROADMAP.md` and `PROGRESS.md` are maintained here. Before adding a link to `ROADMAP.md`, check that it loads.
