[English version](../en/03_llm_inference_and_structured_output.md)

# Module 03: LLM 推論と構造化出力（Structured Output）

## 学習目標

1. Google Colab 上で以下の2通りの LLM 推論を実行できるようにする：
   - **Mode A（APIキー不要・完全無料OSS）**: Hugging Face の軽量モデル（`google/flan-t5-small`）を Colab 上で直接推論。
   - **Mode B（任意・API連携）**: `google-genai` SDK を使い、Colab Secrets の `GEMINI_API_KEY` 経由で Gemini API を呼び出し。
2. LLM の出力を **JSON 形式（Structured Output）** に整形させ、**Pydantic** で型・必須項目のバリデーションを行う。
3. パース失敗時の防御的ハンドリング（リトライ・エラー記録・レイテンシ計測）を組み込む。
4. バッチ実行結果を JSONL に保存し、次の Module 04（評価）へ繋げる。

## 実務エンジニア視点での重要ポイント

- **なぜ構造化出力（Structured Output）が重要か**
  - 自然言語の文章のままでは後段の自動処理や採点ができません。バックエンドAPIのレスポンス設計と同じように、`category` / `severity` / `summary` などの型付きJSONで受け取る設計が実務の基本です。
- **Pydantic による出力バリデーション**
  - LLMは時々JSON構文を壊したり、指定外のカテゴリ名を返します。「外部からの信頼できない入力を必ずバリデーションする」というサーバーサイド開発の鉄則がそのまま生きます。
- **OSS軽量モデル vs 商用API の違いを体感する**
  - 軽量なOSSモデルは無料でオフライン的に試せる一方、複雑なJSON指示への追従性は商用LLMより落ちます。両者の挙動差を知っておくことは、案件での技術選定・評価に直結します。

## 実践ステップ

1. [`notebooks/03_llm_inference_and_structured_output.ipynb`](../../notebooks/03_llm_inference_and_structured_output.ipynb) を Colab で開く。
2. まず API キー不要の `RUN_MODE = "oss"` で最後まで実行し、Pydantic バリデーションの通過率とレイテンシを確認する。
3. *(任意)* Google AI Studio 等で取得した無料枠の `GEMINI_API_KEY` を Colab Secrets に登録し、`RUN_MODE = "gemini"` で再実行して精度・JSON準拠率の違いを比較する。
4. 結果を `reports/03_llm_inference_report.md` に記録する。

## 技術英語フレーズ集（Glossary）

| 英語表現 | 意味・実務での使われ方 |
|---|---|
| **Inference** | 推論（学習済みモデルに入力を渡して出力を得ること） |
| **Structured output** | 構造化出力（JSONスキーマなどに従わせた機械可読な出力） |
| **Batch processing** | バッチ処理（複数件のプロンプトをまとめて自動実行すること） |
| **Latency** | 応答遅延時間（リクエストからレスポンス完了までの所要時間） |
| **Malformed JSON** | 構文が壊れたJSON（LLMの自由出力で頻発するエラー） |
