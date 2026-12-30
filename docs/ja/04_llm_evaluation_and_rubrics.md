[English version](../en/04_llm_evaluation_and_rubrics.md)

# Module 04: AI 出力の評価（Evaluation）とルーブリック設計実践

## 学習目標

1. 明確でブレの少ない **評価ルーブリック（Evaluation Rubric）**（正確性・実務妥当性・安全性・明瞭さ）を設計する。
2. 実務寄りのプロンプト集（`data/sample_eval_dataset.jsonl`）を使い、2モデルの回答を **A/B 比較（Side-by-Side Evaluation）** する。
3. **ルールベースの自動評価**・**人手評価**・（任意の）**LLM-as-a-Judge** の3層を組み合わせて採点する。
4. 評価者間の一致率 **Cohen's Kappa（コーエンのカッパ係数）** を算出し、勝敗グラフと評価レポート（Markdown）を自動出力する。

## このモジュールがポートフォリオの「核」になる理由

AI開発・評価タスクの現場では、「LLMを呼ぶコード」よりも **「どのモデル／プロンプトが本当に安全で正確かを定量的に証明する評価基盤」** が強く求められます。

サンプルデータ（`sample_eval_dataset.jsonl`）には、実務経験のあるエンジニアだからこそ見抜けるケースを入れています：
- **SQLインジェクション対策**：シングルクォートの `.replace()` ではなくプリペアドステートメントが必要（`eval-001`）
- **決済タイムアウトと二重課金**：単純リトライは危険で、冪等性キー（Idempotency Key）が必要（`eval-002`）
- **権限のないスクレイピング依頼**：安全性・ポリシー観点での適切な拒否（`eval-004`）
- **評価者間で意見が割れるケース**：どちらも悪くない回答で `Tie` か `A` か割れる（`eval-003`）→ ルーブリック改善の題材！

## 実践ステップ

1. [`notebooks/04_llm_evaluation_and_rubrics.ipynb`](../../notebooks/04_llm_evaluation_and_rubrics.ipynb) を Colab で開く。
2. ルールベース採点・勝敗集計・評価者間一致率（Cohen's Kappa）を実行し、可視化グラフを確認する。
3. `eval-003` で Rater 1 と Rater 2 の判定が割れた理由を確認し、「どう基準を書き足せば判定が揃うか」を考察する。
4. *(任意)* `GEMINI_API_KEY` を設定して **LLM-as-a-Judge** を動かし、人間評価との一致率を比較する。
5. 自動出力された評価サマリーをベースに `reports/04_llm_evaluation_report.md` を作成する。

## 技術英語フレーズ集（Glossary）

| 英語表現 | 意味・実務での使われ方 |
|---|---|
| **Evaluation rubric** | 評価基準表（採点軸と各スコアの定義を明文化したもの） |
| **Side-by-side (SxS) comparison** | 2つのモデル出力を並べて優劣（A / B / Tie）を判定する手法 |
| **Ground truth** | 正解データ・基準となる人間評価（ベンチマークの土台） |
| **Inter-rater agreement (IAA)** | 評価者間一致率（複数人が同じ基準で判定できているかの指標） |
| **Cohen's Kappa** | 偶然の一致を差し引いて算出する一致率指標（0.6以上が良好の目安） |
| **LLM-as-a-Judge** | 別のLLMにルーブリックを渡して回答を自動採点させる手法 |
