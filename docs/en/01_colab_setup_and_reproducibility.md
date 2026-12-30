[日本語版はこちら](../ja/01_colab_setup_and_reproducibility.md)

# Module 01: Google Colab Setup & Reproducibility

## Learning Objectives

1. Understand how Google Colab runtimes (CPU / GPU / ephemeral disk) behave.
2. Inspect hardware, Python, and installed package versions deterministically.
3. Load API keys securely using **Colab Secrets** without hardcoding credentials.
4. Establish a reproducible notebook template (seed fixing, pinned installs, clean GitHub export).

## Key Concepts

### 1. Ephemeral Runtime & Hardware Selection
- A Colab VM resets whenever the session disconnects or times out.
- Never rely on local VM files (`/content/`) as permanent storage; persist important outputs to Google Drive or commit clean reports to GitHub.
- Switch runtimes via `Runtime -> Change runtime type` (`CPU` for lightweight scripts, `T4 GPU` for neural models).

### 2. Reproducibility Checklist
- **Pin key library versions** (`pip install -q package==x.y.z`) when exact behavior matters.
- **Set random seeds** (`random`, `numpy`, and `torch` when available).
- **Log runtime metadata** (Python version, OS, GPU model, timestamp) at the top of every experiment.

### 3. Safe Secret Management
- Store tokens in **Colab Secrets** (left sidebar key icon) and enable notebook access per secret.
- Read secrets via `google.colab.userdata.get("KEY_NAME")` with an `os.getenv(...)` fallback for local execution.
- Never print secret values to stdout or commit notebooks containing raw keys.

### 4. Keeping GitHub Clean
- Keep source notebooks free of bloated outputs or sensitive logs.
- Use `reports/TEMPLATE_report.md` to record your verified run environment and takeaways.

## Hands-on Exercise

1. Open [`notebooks/01_colab_setup_and_reproducibility.ipynb`](../../notebooks/01_colab_setup_and_reproducibility.ipynb) in Google Colab.
2. Run all cells on CPU first, then optionally switch to T4 GPU and compare the environment summary.
3. Add a dummy test secret (e.g., `DEMO_FLAG=enabled`) in Colab Secrets and confirm the safe loader detects it without printing the value.
4. Record your findings in `reports/01_colab_setup_report.md`.
