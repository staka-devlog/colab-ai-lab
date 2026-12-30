[日本語版はこちら](../ja/04_llm_evaluation_and_rubrics.md)

# Module 04: AI Evaluation & Rubric Benchmarking

## Learning Objectives

1. Design a clear, multi-criteria **evaluation rubric** (Correctness, Practicality/Depth, Safety, Clarity).
2. Run **side-by-side (A/B) comparison** across two models on realistic engineering & safety prompts (`data/sample_eval_dataset.jsonl`).
3. Combine **deterministic rule checks**, **human judgments**, and optional **LLM-as-a-Judge** scoring.
4. Compute **Inter-Rater Agreement (Cohen's Kappa)** to measure rubric consistency and generate a clean Markdown evaluation summary.

## Why Evaluation Is High-Value Engineering Work

Modern AI teams struggle less with "calling an LLM" and more with **proving whether Model B is actually better or safer than Model A**.

A strong evaluation workflow covers three layers:
1. **Deterministic checks**: Fast, cheap checks (length, forbidden patterns, required technical concepts, valid code syntax).
2. **Rubric-based human review**: Expert judgment on subtle failures (e.g., recommending naive quote-escaping instead of parameterized SQL, or blind retries on payment timeouts).
3. **LLM-as-a-Judge + Agreement audit**: Scaling evaluation with a judge model while checking alignment against human ground truth (`Cohen's Kappa` / confusion matrix).

## Hands-on Exercise

1. Open [`notebooks/04_llm_evaluation_and_rubrics.ipynb`](../../notebooks/04_llm_evaluation_and_rubrics.ipynb) in Google Colab.
2. Run the automated rule scorer and human inter-rater agreement analysis (`Cohen's Kappa` + win-rate chart).
3. Inspect the case where human raters disagreed (`eval-003`) and think about how you would tighten the rubric to reduce ambiguity.
4. *(Optional)* Enable Gemini API as an **LLM-as-a-Judge** and compare its win/loss verdicts against the human ground truth.
5. Export the generated Markdown summary into `reports/04_llm_evaluation_report.md`.
