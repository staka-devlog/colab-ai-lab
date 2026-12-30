[日本語版はこちら](../ja/03_llm_inference_and_structured_output.md)

# Module 03: LLM Inference & Structured Output

## Learning Objectives

1. Run batch inference in Google Colab using either:
   - **Mode A (No API Key / Free OSS)**: A lightweight Hugging Face model (`google/flan-t5-small`) running directly in Colab.
   - **Mode B (Optional API)**: Google Gemini API (`google-genai` SDK) with a key stored safely in Colab Secrets.
2. Enforce **structured JSON output** and validate responses using Pydantic schemas.
3. Handle transient failures defensively (timeouts, malformed JSON, retry with backoff, latency & token tracking).
4. Export structured batch results to JSONL for downstream evaluation (Module 04).

## Key Engineering Concepts

- **Structured Output (`response_mime_type="application/json"` / schema enforcement)**: Free-form prose is hard to grade or integrate into pipelines. Requiring typed JSON fields (`category`, `severity`, `summary`, `action_items`) turns LLM output into reliable data.
- **Validation Layer (Pydantic)**: Never trust raw LLM output blindly. Always parse and validate types, enum values, and required fields—just like validating untrusted external API payloads in backend systems.
- **Cost & Rate-Limit Awareness**: Measure latency and input/output character or token counts on small batches before scaling up.

## Hands-on Exercise

1. Open [`notebooks/03_llm_inference_and_structured_output.ipynb`](../../notebooks/03_llm_inference_and_structured_output.ipynb) in Google Colab.
2. Run in **OSS mode** first (works immediately without any API key).
3. *(Optional)* Add `GEMINI_API_KEY` to Colab Secrets, switch `RUN_MODE = "gemini"`, and compare schema pass rates and output quality against the lightweight OSS model.
4. Log your comparison in `reports/03_llm_inference_report.md`.
