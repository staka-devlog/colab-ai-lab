English | [日本語](./README.ja.md)

# colab-ai-lab

Hands-on Google Colab workflows and reproducible artifacts for **AI evaluation, dataset quality checks, LLM inference, mini-RAG, and lightweight fine-tuning**.

Designed to run reliably within free / low-cost Google Colab environments (T4 GPU or CPU fallback) with zero leaked credentials and clear execution reports.

---

## Repository Structure

```text
colab-ai-lab/
├── README.md                 # English overview (this file)
├── README.ja.md              # Japanese overview
├── CONTRIBUTING.md           # Workflow, privacy, and AI-assistant guidelines
├── docs/
│   ├── en/                   # English study guides & workflow notes
│   └── ja/                   # Japanese study guides & technical glossary
├── notebooks/                # Executable Google Colab notebooks (01–05)
├── data/                     # Small synthetic sample datasets for reproducible runs
└── reports/                  # Execution logs, benchmarks, and post-run findings
```

> **Workflow Policy**: Source notebooks stay clean and reproducible; concrete run results, metrics, and engineering observations are recorded under [`reports/`](./reports/README.md).

---

## Modules & Artifacts

| # | Module | Colab Notebook | Guide (EN / JA) | Key Deliverable | Status |
|---|---|---|---|---|---|
| 01 | **Colab Setup & Reproducibility** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staka-devlog/colab-ai-lab/blob/main/notebooks/01_colab_setup_and_reproducibility.ipynb) | [EN](./docs/en/01_colab_setup_and_reproducibility.md) / [JA](./docs/ja/01_colab_setup_and_reproducibility.md) | Runtime diagnostics, safe Secrets handling, pinned environment template | Completed ([Report](./reports/01_colab_setup_report.md)) |
| 02 | **Dataset Quality & Annotation Checks** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staka-devlog/colab-ai-lab/blob/main/notebooks/02_data_handling_and_quality_checks.ipynb) | [EN](./docs/en/02_data_handling_and_quality_checks.md) / [JA](./docs/ja/02_data_handling_and_quality_checks.md) | Automated JSONL QA validator (missing fields, duplicates, outliers) & charts | Completed ([Report](./reports/02_data_quality_report.md)) |
| 03 | **LLM Inference & Structured Output** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staka-devlog/colab-ai-lab/blob/main/notebooks/03_llm_inference_and_structured_output.ipynb) | [EN](./docs/en/03_llm_inference_and_structured_output.md) / [JA](./docs/ja/03_llm_inference_and_structured_output.md) | Batch inference pipeline with strict JSON schema validation (OSS + optional Gemini API) | Ready |
| 04 | **AI Evaluation & Rubric Benchmarking** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staka-devlog/colab-ai-lab/blob/main/notebooks/04_llm_evaluation_and_rubrics.ipynb) | [EN](./docs/en/04_llm_evaluation_and_rubrics.md) / [JA](./docs/ja/04_llm_evaluation_and_rubrics.md) | Side-by-side LLM rubric scorer, inter-rater agreement (Cohen's Kappa), auto-generated eval report | Ready |
| 05 | **Mini-RAG & Lightweight LoRA Intro** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staka-devlog/colab-ai-lab/blob/main/notebooks/05_mini_rag_and_lora_intro.ipynb) | [EN](./docs/en/05_mini_rag_and_lora_intro.md) / [JA](./docs/ja/05_mini_rag_and_lora_intro.md) | Minimal semantic retrieval QA (Recall@k / MRR) + PEFT/LoRA trainable-parameter inspection | Ready |

---

## How to Run

1. Click any **Open in Colab** badge above.
2. *(Optional)* For Modules 03–04 in API mode, store `GEMINI_API_KEY` in **Colab Secrets** (left sidebar key icon). Every notebook also works without an API key using open-source models or local sample datasets.
3. Run cells top-to-bottom (`Runtime -> Run all`).
4. Record outcomes and observations in `reports/` using [`reports/TEMPLATE_report.md`](./reports/TEMPLATE_report.md).

---

## Security & Cost Notes

- **Zero hardcoded secrets**: API keys are loaded exclusively via `google.colab.userdata` or environment variables.
- **Low-cost / free-tier friendly**: All modules run on standard Colab CPU or free T4 GPU without paid external infrastructure.

---

## AI-Assisted Workflow Policy

To explore how effectively modern AI tools can be used in real workflows, I intentionally rely on AI assistants for drafting code, study materials, and bilingual (EN/JA) documentation. However, workflow design, hands-on Colab execution, debugging, critical review, and final verification are performed by a human engineer—with manual edits and observations documented in [`reports/`](./reports/README.md).
