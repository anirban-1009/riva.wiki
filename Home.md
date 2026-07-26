# Riva Agent Wiki

Welcome to the Riva Agent Wiki. Riva Agent is an AI platform compatible with OpenClaw that manages and orchestrates various modular capabilities (Genie packages) within a `uv` workspace.

This wiki is the **primary, canonical source for documentation** — the `docs/` folder in the repo mirrors these pages for in-repo reading, but the wiki is where documentation should be written/updated first.

---

## Navigation

* **[[Architecture]]**: System architecture overview, design philosophy, centralized core services (LLM, Memory, User Profile), the unified plugin protocol, and request resolution flows.
* **[[Inference Latency]]**: A real latency investigation into the AI gateway — root causes found (a hidden thinking-mode default, a heartbeat bug that silently truncated slow replies, model-memory thrashing from an unrelated feature) and the fixes and config controls that came out of it.
* **Genie Packages**:
  * [Workout Genie](https://github.com/anirban-1009/riva/blob/main/workout-genie/README.md) — Fitness planning, logs, nutrition, and habits.
  * [Money Genie](https://github.com/anirban-1009/riva/blob/main/money-genie/README.md) — Budgeting, expense tracking, and savings projection.
  * [Job Genie](https://github.com/anirban-1009/riva/blob/main/job-genie/README.md) — Career roadmap, resume optimization, and interview prep.
  * [Lighthouse Genie](https://github.com/anirban-1009/riva/blob/main/lighthouse-genie/README.md) — Strategic advising, Tech/AI news aggregation, Notion sync, and personal growth goals.
