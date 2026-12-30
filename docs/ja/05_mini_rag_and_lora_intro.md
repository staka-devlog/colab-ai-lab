[English version](../en/05_mini_rag_and_lora_intro.md)

# Module 05: ミニ RAG ＆ 軽量ファインチューニング（LoRA）入門

## 学習目標

1. **Part A — 最小構成 RAG と検索精度評価**:
   - 小規模な技術ナレッジベース（`data/sample_knowledge_base.json`）を `sentence-transformers` でベクトル化（Embedding）する。
   - コサイン類似度 / FAISS を使って質問に近いドキュメント上位 k 件を検索する。
   - 回答生成の前に、検索単体の精度を **Recall@k** と **MRR（Mean Reciprocal Rank）** で定量評価する。
2. **Part B — 軽量ファインチューニング（PEFT / LoRA）の仕組み体験**:
   - ベースモデルの重みを凍結（Freeze）し、小さなアダプタ行列だけを追加学習する **LoRA** の構造を実コードで確認する。
   - 学習対象パラメータが全体の **1%未満** に削減される様子と、Colab 無料枠（T4 GPU 推奨・CPUでも動作確認可能）での最小トレーニングループを体験する。

## RAG と ファインチューニングの使い分け（実務の基本）

| 観点 | RAG（検索拡張生成） | Fine-Tuning / LoRA（微調整） |
|---|---|---|
| **向いている用途** | 最新情報・社内ドキュメント参照・出典提示が必要なQA | 出力フォーマット固定・専門ドメインの文体/分類精度向上 |
| **データ更新のしやすさ** | 高い（検索インデックスを差し替えるだけ） | 中〜低（再学習が必要） |
| **よくある落とし穴** | チャンク分割や検索精度が悪く、無関係な文書をLLMに渡してハルシネーションが起きる | 学習データのノイズ・過学習（Overfitting）で汎用性能が落ちる |

## 実践ステップ

1. [`notebooks/05_mini_rag_and_lora_intro.ipynb`](../../notebooks/05_mini_rag_and_lora_intro.ipynb) を Colab で開く（可能ならランタイムを `T4 GPU` に変更）。
2. **Part A（ミニRAG）** を実行し、テストクエリに対する `Recall@1` / `Recall@3` / `MRR` を確認する。自分で言い換えた質問を1つ追加し、検索ヒット順位がどう変わるか試す。
3. **Part B（LoRA入門）** を実行し、`print_trainable_parameters()` で削減率を確認した上で、数ステップの軽量トレーニングを完走させる。
4. 結果を `reports/05_mini_rag_lora_report.md` に記録する。

## 技術英語フレーズ集（Glossary）

| 英語表現 | 意味・実務での使われ方 |
|---|---|
| **RAG (Retrieval-Augmented Generation)** | 外部知識を検索してプロンプトに補完し、回答を生成する手法 |
| **Embedding** | テキストを意味空間上の数値ベクトルに変換したもの |
| **Recall@k** | 正解ドキュメントが検索結果の上位 k 件に含まれた割合 |
| **MRR (Mean Reciprocal Rank)** | 正解ドキュメントが何位に出たかの逆数の平均（1位ほど1.0に近い） |
| **PEFT / LoRA** | 全パラメータではなく一部の低ランク行列だけを学習する軽量微調整手法 |
| **Hallucination** | モデルが根拠のない誤った情報を事実のように生成してしまう現象 |
