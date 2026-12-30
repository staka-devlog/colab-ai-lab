[日本語版はこちら](../ja/05_mini_rag_and_lora_intro.md)

# Module 05: Mini-RAG & Lightweight LoRA Intro

## Learning Objectives

1. **Part A — Minimal RAG Prototype & Retrieval Evaluation**:
   - Embed a small technical knowledge base (`data/sample_knowledge_base.json`) using `sentence-transformers`.
   - Retrieve top-k relevant documents via vector similarity (`FAISS` or NumPy cosine similarity fallback).
   - Measure **retrieval quality** independently using **Recall@k** and **MRR (Mean Reciprocal Rank)** before generating answers.
2. **Part B — Lightweight Fine-Tuning (PEFT / LoRA) Mechanics**:
   - Inspect how **LoRA (Low-Rank Adaptation)** freezes base model weights and trains tiny adapter matrices (typically < 1% of total parameters).
   - Run a minimal toy fine-tuning loop on Colab (T4 GPU recommended, CPU fallback supported) to verify end-to-end mechanics without high compute cost.

## Key Engineering Concepts

- **RAG = Retrieval + Generation**: Always debug retrieval first. If the right document is not in the top-k context, even a frontier LLM will hallucinate.
- **When to use RAG vs. Fine-Tuning (LoRA)**:
  - Use **RAG** for up-to-date facts, private docs, and traceable citations.
  - Use **Fine-Tuning / LoRA** to adapt output style, formatting, domain tone, or specialized classification tasks.

## Hands-on Exercise

1. Open [`notebooks/05_mini_rag_and_lora_intro.ipynb`](../../notebooks/05_mini_rag_and_lora_intro.ipynb) in Google Colab (select `T4 GPU` if available; CPU also works).
2. Run **Part A** and review the Recall@1, Recall@3, and MRR metrics on the test queries. Try adding a hard query where semantic search succeeds or fails.
3. Run **Part B** to inspect trainable vs. frozen parameter counts with `peft` and observe a mini LoRA training step.
4. Summarize your findings in `reports/05_mini_rag_lora_report.md`.
