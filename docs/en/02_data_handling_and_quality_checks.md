[日本語版はこちら](../ja/02_data_handling_and_quality_checks.md)

# Module 02: Dataset Quality & Annotation Checks

## Learning Objectives

1. Load and parse JSONL datasets (the standard format for LLM fine-tuning and evaluation tasks).
2. Detect common annotation defects automatically: missing fields, empty strings, duplicate IDs, out-of-range ratings, and label/rating mismatches.
3. Visualize dataset distributions (task types, languages, ratings, response lengths) with Matplotlib.
4. Export a clean dataset alongside a structured QA summary report.

## Why This Matters in AI Work

In annotation, RLHF, and evaluation projects, **bad data silently breaks models and skews benchmarks**. Engineers who can programmatically audit datasets—not just eyeball rows—stand out immediately.

Common defect patterns included in `data/sample_annotations.jsonl`:
- **Duplicate records**: Same `id` appearing twice.
- **Missing or empty values**: Blank `prompt`, empty `response`, or `null` rating.
- **Out-of-range scores**: `rating = 9` on a 1–5 scale.
- **Suspicious / factually wrong high-rated rows**: e.g., bad security advice labeled `good` (demonstrates why automated checks must be combined with domain expert review!).

## Hands-on Exercise

1. Open [`notebooks/02_data_handling_and_quality_checks.ipynb`](../../notebooks/02_data_handling_and_quality_checks.ipynb) in Google Colab.
2. Run the automated JSONL validator on `data/sample_annotations.jsonl`.
3. Inspect the flagged anomalies and identify which issue **only a human domain reviewer** catches (hint: check `ann-008`).
4. Add one custom validation rule of your own (e.g., minimum response character length) and note the result in `reports/02_data_quality_report.md`.
