[English](./README.md) | 日本語

# colab-ai-lab

Google Colab 上で **AI評価（Evaluation）・データ品質チェック・LLM推論・ミニRAG・軽量ファインチューニング基礎** を体系的に学び、再現可能な成果物としてまとめる実践リポジトリです。

無料〜低コスト枠の Google Colab 環境（T4 GPU または CPU フォールバック）で安全に動作し、APIキー漏洩を防ぎながら検証レポートを残せる設計になっています。

---

## リポジトリ構成

```text
colab-ai-lab/
├── README.md                 # 英語版概要（デフォルト）
├── README.ja.md              # 日本語版概要（このファイル）
├── CONTRIBUTING.md           # 運用・プライバシー・AIアシスタント向け軽量ガイド
├── docs/
│   ├── en/                   # 英語版の学習ガイド（技術英語のインプット用）
│   └── ja/                   # 日本語版の学習ガイド＋重要英語フレーズ集
├── notebooks/                # Colabで1クリック実行できるノートブック（01〜05）
├── data/                     # 再現実行用の小規模サンプルデータセット
└── reports/                  # 各モジュール実行後の検証ログ・結果レポート
```

> **運用方針**: 教材ノートブック本体はクリーンな再現テンプレートとして保ち、実際に実行した結果・数値・気づきは [`reports/`](./reports/README.md) にレポートとして記録・公開します。

---

## モジュール一覧と成果物

| # | モジュール | Colab 起動 | 教材ガイド (JA / EN) | 主な成果物 | 状態 |
|---|---|---|---|---|---|
| 01 | **Colab 環境構築と再現性** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staka-devlog/colab-ai-lab/blob/main/notebooks/01_colab_setup_and_reproducibility.ipynb) | [JA](./docs/ja/01_colab_setup_and_reproducibility.md) / [EN](./docs/en/01_colab_setup_and_reproducibility.md) | ランタイム診断、Secretsによる安全な鍵管理、環境固定テンプレート | Completed ([Report](./reports/01_colab_setup_report.md)) |
| 02 | **データ品質・アノテーション前処理** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staka-devlog/colab-ai-lab/blob/main/notebooks/02_data_handling_and_quality_checks.ipynb) | [JA](./docs/ja/02_data_handling_and_quality_checks.md) / [EN](./docs/en/02_data_handling_and_quality_checks.md) | JSONLデータの欠損・重複・異常値自動チェッカー＆分布グラフ | Completed ([Report](./reports/02_data_quality_report.md)) |
| 03 | **LLM 推論と構造化出力** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staka-devlog/colab-ai-lab/blob/main/notebooks/03_llm_inference_and_structured_output.ipynb) | [JA](./docs/ja/03_llm_inference_and_structured_output.md) / [EN](./docs/en/03_llm_inference_and_structured_output.md) | JSONスキーマ検証付きバッチ推論パイプライン（OSSモデル / Gemini API両対応） | Ready |
| 04 | **AI 出力の評価（Evaluation）実践** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staka-devlog/colab-ai-lab/blob/main/notebooks/04_llm_evaluation_and_rubrics.ipynb) | [JA](./docs/ja/04_llm_evaluation_and_rubrics.md) / [EN](./docs/en/04_llm_evaluation_and_rubrics.md) | 複数LLM回答のルーブリック採点、評価者間一致率（Cohen's Kappa）、自動レポート生成 | Ready |
| 05 | **ミニ RAG ＆ 軽量 LoRA 入門** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/staka-devlog/colab-ai-lab/blob/main/notebooks/05_mini_rag_and_lora_intro.ipynb) | [JA](./docs/ja/05_mini_rag_and_lora_intro.md) / [EN](./docs/en/05_mini_rag_and_lora_intro.md) | 最小構成RAG（検索精度 Recall@k / MRR 測定）＋ PEFT/LoRA パラメータ削減検証 | Ready |

---

## 学習・実行の進め方

1. 上表の **教材ガイド（JA）** を読み、余裕があれば対応する **EN版** で技術英語の表現を確認します。
2. **Open in Colab** バッジからノートブックを開き、上から順に実行します。
3. *(任意)* Module 03〜04 で Gemini API を使う場合は、Colab 左メニューの **Secrets（鍵アイコン）** に `GEMINI_API_KEY` を登録します（キー未設定でも OSS モデル／ローカルデータで完走できます）。
4. 実行が終わったら、[`reports/TEMPLATE_report.md`](./reports/TEMPLATE_report.md) をコピーして実行結果・気づきをまとめ、`reports/` にコミットします（完了後に表の Status を `Completed` へ更新すると進捗が一目で伝わります）。

---

## AI活用および検証方針

現代のAIツールを実務でどこまで使いこなせるかを前向きに検証するため、コード・学習教材・日英ドキュメントの作成には意図的にAIアシスタントを活用しています。一方で、構成設計・Google Colab 上での実行検証・デバッグ・内容レビュー・最終確認は人間が行っており、手動での修正や実機検証から得た所感は [`reports/`](./reports/README.md) に記録しています。
