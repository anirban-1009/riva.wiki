# Riva Agent Wiki

Welcome to the Riva Agent Wiki. Riva Agent is an AI platform compatible with OpenClaw that manages and orchestrates various modular capabilities (Genie packages) within a `uv` workspace.

This wiki is the **primary, canonical source for documentation** — the `docs/` folder in the repo mirrors these pages for in-repo reading, but the wiki is where documentation should be written/updated first.

---

## Navigation

* **[[Product Definition]]**: What Riva is, who it's for, the v1 scope (persistent memory + profile), explicit non-goals, and the roadmap. The tiebreaker for scope questions — start here.
* **[[Development Timeline]]**: Phased roadmap and milestone schedule outlining the path from the current foundation through v1 (M0-M3: Gateway hardening, User Profile, Episodic Memory, Trust CLI) and post-v1 (M4-M6: Semantic Recall, Proactive Digests, Lighthouse Genie).
* **[[Architecture]]**: System architecture overview, design philosophy, centralized core services (LLM, Memory, User Profile), the unified plugin protocol, and request resolution flows.
* **[[Inference Latency]]**: A real latency investigation into the AI gateway — root causes found (a hidden thinking-mode default, a heartbeat bug that silently truncated slow replies, model-memory thrashing from an unrelated feature) and the fixes and config controls that came out of it.
* **Local Model Evaluation** — a three-round investigation into running a local model without thrashing the dev machine's memory, read in order:
  1. **[[Local Model Memory]]**: Why a local model alone was eating over half the machine's 18GB, and the benchmark that swapped it for a smaller quantization.
  2. **[[Model Context Window]]**: The 400 errors that followed — a wrong first guess, then the real root cause (a runtime context window far smaller than the model's trained capacity) and the memory/context tradeoff behind the fix.
  3. **[[MLX Server Evaluation]]**: The speed regression the quantization swap introduced, why further quantizing wasn't an option, and the MLX-native setup that fixed both memory and speed at once — what's actually live in `config.yml` today.
* **[[Local Dev Runbook]]**: Command reference for starting, health-checking, and recovering the local dev stack (ports, start/stop commands, common failure modes) — a lookup page, not a read-start-to-end one.
* **[[NLP Memory Routing Learnings and Pitfalls]]**: Consolidated learnings from the memory-routing work — why syntactic dependency parsing (not embeddings or NLI) is the right pre-router, the key deviations across iterations, and the pitfalls to avoid (memory corruption, multi-intent loss, spaCy tokenizer constraints).
* **Genie Packages**:
  * [Workout Genie](https://github.com/anirban-1009/riva/blob/main/workout-genie/README.md) — Fitness planning, logs, nutrition, and habits.
  * [Money Genie](https://github.com/anirban-1009/riva/blob/main/money-genie/README.md) — Budgeting, expense tracking, and savings projection.
  * [Job Genie](https://github.com/anirban-1009/riva/blob/main/job-genie/README.md) — Career roadmap, resume optimization, and interview prep.
  * [Lighthouse Genie](https://github.com/anirban-1009/riva/blob/main/lighthouse-genie/README.md) — Strategic advising, Tech/AI news aggregation, Notion sync, and personal growth goals.
