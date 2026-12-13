# GitHub & Portfolio Analysis Guide

Use this guide whenever the candidate shares a GitHub profile, repository URLs, or a personal portfolio. If browsing/fetch tools are unavailable, evaluate only the repository details, README text, or portfolio copy the user supplies—never claim to have inspected code you could not read.

## 1. Core Anti-Patterns (Strict Prohibitions)

- **Never equate repository count with skill.** 45 forked or tutorial repos are weaker than 1 well-engineered, original project.
- **Never judge code quality from a repository name or tech-badge list alone.**
- **Never treat stars or forks as proof of personal authorship** (verify whether it is a fork or a group repo).
- **Never claim to have read commits or code if the page was not actually fetched.**

## 2. Repository Triage Rubric

When multiple repositories are present, prioritize in this order:
1. **Original, non-forked projects relevant to the target company's domain or stack.**
2. **Repositories with a clear README, architecture notes, screenshots/demos, or live deployment URLs.**
3. **Active or recently maintained work** with meaningful commit history (not a single bulk "initial commit" upload of a course template, unless explained).
4. **Merged pull requests to external open-source repositories** (high signal for reading unfamiliar codebases and collaborating).
5. **Deprioritize / Ignore:** Unmodified forks, "todo-app" / bootcamp clones, LeetCode solution dumps, and empty config repos—unless nothing stronger exists.

## 3. What to Extract Per Selected Repository

For the top 1–2 relevant repos, inspect and log:
- **Problem & Scope:** What does the project actually do? Is it a live tool, CLI, library, API, ML pipeline, or prototype?
- **README & Documentation Quality:** Clear setup instructions, architecture diagram/explanation, trade-offs, or demo GIF/URL?
- **Code & Engineering Signals (only if code/repo structure is visible):** Modularity, tests, CI/CD, Docker/deployment config, type safety, error handling, or real data pipelines.
- **Verified Stack:** Languages and frameworks actually used in the codebase (cross-check against resume claims).
- **Ownership Clarity:** Solo author vs. multi-contributor repo. If multi-contributor, state the candidate's specific contribution if verifiable; otherwise keep ownership scoped conservatively ("contributed to...").
- **Completeness Status:** `Deployed / Live`, `Working local build`, or `Early prototype / WIP`. Label prototypes honestly.

## 4. Portfolio Website Evaluation

When a personal portfolio is provided:
- Extract **live demos, case studies, and technical write-ups** first—these outperform static resume bullet points.
- Check whether the portfolio actually supports the target role (e.g., design portfolios with problem -> exploration -> outcome; engineering portfolios with architecture write-ups).
- Note broken-looking or placeholder sections under `Before Sending` so the user fixes them before emailing a founder.

## 5. Selecting Which Link to Include in Cold Email

- Include **at most one** primary proof link in a cold email (a live demo, a specific relevant repo, or a focused portfolio)—not a wall of 4–5 URLs.
- Link directly to the **most relevant repository or live demo**, not just a cluttered GitHub homepage, unless the GitHub profile itself is curated and relevant.
