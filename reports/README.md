# Execution & Evaluation Reports (`reports/`)

This directory stores concise, verifiable execution reports produced after running each notebook in Google Colab.

Keeping source notebooks clean while logging concrete runs here makes it easy to review:
- What runtime/hardware was tested
- Which metrics or outputs were observed
- What issues occurred and how they were resolved
- Practical engineering takeaways

## Naming Convention

```text
reports/
├── TEMPLATE_report.md
├── 01_colab_setup_report.md
├── 02_data_quality_report.md
├── 03_llm_inference_report.md
├── 04_llm_evaluation_report.md
└── 05_mini_rag_lora_report.md
```

---

## 運用ガイド（日本語）

各モジュールのノートブックを Google Colab で実行し終えたら、`TEMPLATE_report.md` をコピーして上記のファイル名でレポートを作成します。

- ノートブック本体に出力セルのゴミや一時データを残さず、**「実際に動かして検証した証拠と所感」**をここに残します。
- 英語ベースで簡潔に書き、必要に応じて末尾に日本語メモを添える運用がおすすめです。
- 各レポートをコミットしたら、ルート `README.md` / `README.ja.md` の該当モジュールの Status を `Ready` → ``Completed ([Report](./reports/01_colab_setup_report.md))`` のように更新します。
