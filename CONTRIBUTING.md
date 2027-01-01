# Contributing & Workflow Guidelines

This repository follows a lightweight set of conventions to keep notebooks reproducible, reports honest, and public documentation clear for both human contributors and AI coding/review assistants.

---

## 1. Documentation & Language

- Keep the root `README.md` in concise, plain, natural **English**, with `[日本語](./README.ja.md)` linked at the very top.
- Maintain bilingual study guides under `docs/en/` and `docs/ja/` (include a short technical English glossary in Japanese guides).
- Maintain the **AI-Assisted Workflow Policy** honestly: AI tools assist with drafting, scaffolding, and bilingual documentation, while workflow design, execution, debugging, critical review, manual edits, and final verification are performed by a human engineer.

## 2. Reproducible Notebooks & Verified Reports

- Keep `.ipynb` files clean and reproducible (avoid committing bloated outputs, local file paths, or temporary debug noise).
- **Never fabricate execution results.** Record actual Google Colab run outputs, metrics, issues encountered, and `Human Review & Manual Edits` in `reports/` using [`reports/TEMPLATE_report.md`](./reports/TEMPLATE_report.md).
- Only update a module's status in `README.md` / `README.ja.md` to `Completed` after an actual execution report has been committed.

## 3. Cost, Data & Privacy Guardrails

- **Low-cost / free-tier friendly**: Keep workflows runnable on free Google Colab CPU or T4 GPU without mandatory paid infrastructure; optional API modes must gracefully fall back to OSS or local sample data when no API key is configured.
- **Zero secrets**: Never commit API keys, tokens, or credentials. Use Google Colab Secrets (`google.colab.userdata`) or environment variables excluded via `.gitignore`.
- **Public data hygiene**: Use only synthetic or properly licensed public sample datasets. Do not include personal information (real names, personal emails, locations/timezones, employer/client names, or private operational details) anywhere in public docs, code, notebooks, or reports.

## 4. Git & Multi-Tool Sync Hygiene

- Before editing in a new session or tool, pull the latest changes from `origin/main` to avoid conflicts.
- Before committing or pushing, verify local git identity uses the repository handle and GitHub `noreply` email (never expose a personal email address).

## 5. Notes for AI Assistants

If you are an AI assistant helping with this repository:
- Follow all conventions above strictly.
- **Ask the repository owner before writing or committing** whenever any private constraint, anonymity boundary, target positioning, or scope preference is unclear.
- Do not invent profile details, experience figures, or unverified benchmark numbers.
