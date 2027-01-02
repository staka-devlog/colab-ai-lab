# Module 02 Execution Report: Dataset Quality & Annotation Checks

- **Date**: 2027-01-02
- **Notebook**: [`notebooks/02_data_handling_and_quality_checks.ipynb`](../notebooks/02_data_handling_and_quality_checks.ipynb)
- **Runtime**: Google Colab (`CPU`)
- **Python / Key Packages**: Standard Google Colab runtime (`pandas`, `matplotlib`, Python stdlib `json` / `math`)

## 1. Objective

Load a synthetic JSONL annotation dataset in Google Colab, run automated schema and data-hygiene checks, inspect distribution charts, test a custom defensive validation rule for `rating`, and identify semantic defects that automated rules miss.

## 2. Observed Results & Metrics

| Metric / Check | Observed Value | Notes |
|---|---|---|
| Total raw rows | `12` | Loaded from `data/sample_annotations.jsonl` |
| Passed automated checks (`clean_df`) | `7 / 12` (`58.3%`) | Exported to `/content/clean_annotations.jsonl` |
| Flagged by automated checks (`bad_df`) | `5 / 12` (`41.7%`) | `6` total issue tags (`ann-006` triggered 2 rules) |
| Semantic defects caught by human review | `1` (`ann-008`) | Factually unsafe JS API-key advice rated `good` (`rating=4`) |
| Effectively usable rows after human QA | `6 / 12` (`50.0%`) | Highlights why domain review must pair with automated checks |
| Custom `rating` validation rule | Pass (no regressions) | Added `bool` guard, `math.isfinite()`, and `try/except` coercion safety |

### Flagged Rows Breakdown (Cell 2 & Cell 5 Output)

| Row Index | ID | Task Type | Label | Rating | Detected Issues |
|---|---|---|---|---|---|
| 3 | `ann-004` | `code_review` | `bad` | `1.0` | `empty_response` |
| 5 | `ann-002` | `code_review` | `good` | `5.0` | `duplicate_id` |
| 6 | `ann-006` | `summarization` | `ok` | `9.0` | `invalid_label:ok`, `out_of_range_rating:9.0` |
| 9 | `ann-009` | `safety` | `good` | `NaN` | `missing_rating` |
| 11 | `ann-011` | `summarization` | `bad` | `2.0` | `empty_prompt` |

```json
{
  "empty_response": 1,
  "duplicate_id": 1,
  "invalid_label": 1,
  "out_of_range_rating": 1,
  "missing_rating": 1,
  "empty_prompt": 1
}
```

### Distribution Charts (Clean Dataset)

![Module 02 Clean Dataset Distributions](./assets/02_distribution_charts.png)

## 3. Issues Encountered & Fixes

- **Issue**: All 5 notebook cells ran cleanly with no runtime errors. However, inspecting Cell 2 showed that calling `float(rating)` directly can silently coerce `bool` values (e.g., `True` -> `1.0`) into the valid `1..5` range, and non-numeric strings or non-finite floats (`inf`/`nan`) would raise unhandled errors or slip through.
- **Resolution**: Added a defensive custom validation check for `rating` (explicitly rejecting `isinstance(rating, bool)`, checking `math.isfinite()`, and catching `ValueError`/`TypeError`) and re-ran the validator in Colab to confirm clean execution (`7/12` passed, `5` flagged).

## 4. Human Review & Manual Edits

- **Verified by hand**:
  - Executed Cells 1–5 in Google Colab, inspected both `bad_df` and `clean_df`, verified `/content/clean_annotations.jsonl` generation, and exported the distribution chart (`reports/assets/02_distribution_charts.png`).
  - Manually audited the 7 rows that passed automated validation and confirmed that `ann-008` is a dangerous semantic defect (claiming JavaScript minification makes client-side API keys safe) despite passing every structural check.
  - Read both the Japanese and English study guides (`docs/ja/` and `docs/en/`) and reviewed key English terminology.
- **Manual changes / critiques of AI-drafted code or docs**:
  - Extended Cell 2's `rating` check in Colab with `bool` rejection, `math.isfinite()`, and `try/except (ValueError, TypeError)` handling:
    ```python
    rating = row.get("rating")
    if pd.isna(rating):
        row_issues.append("missing_rating")
    elif isinstance(rating, bool):
        row_issues.append(f"invalid_type_rating:{rating}")
    else:
        try:
            numeric_rating = float(rating)
            if not math.isfinite(numeric_rating):
                row_issues.append(f"invalid_rating:{rating}")
            elif not (MIN_RATING <= numeric_rating <= MAX_RATING):
                row_issues.append(f"out_of_range_rating:{rating}")
        except (ValueError, TypeError):
            row_issues.append(f"invalid_rating:{rating}")
    ```
  - Noted that writing ad-hoc `if` chains by hand becomes brittle at scale (e.g., pandas `float64` upcasting when `NaN` exists, or array values breaking `pd.isna()`), making declarative libraries such as `Pydantic` (record-level) and `Pandera` (DataFrame-level) a better fit for production QA pipelines.

## 5. Engineering Takeaways

- Automated schema and hygiene gates quickly eliminate structural defects (`5/12` rows here), but human domain review remains essential to catch factually wrong or unsafe records (`ann-008`), bringing truly usable data down to `6/12 (50.0%)`.
- Python/pandas data validators require careful type hygiene: `bool` subclasses `int` (`float(True) == 1.0`), and nullable integer columns upcast to `float64` in pandas.
- In production annotation pipelines, pairing record-level schema validation (`Pydantic`) with batch/DataFrame validation (`Pandera` or `Great Expectations`) and targeted human review provides reliable multi-layer QA before SFT/RLHF or benchmark use.

---

## Notes (日本語メモ・任意)

- アノテーション実務における位置づけ（自動バリデーションによる即時 Reject → ドメインレビューによる差し戻し・修正依頼 → 学習／評価データ投入）という品質ゲート全体の流れと具体的に結びつけて理解できた。
- 個別の `if` 分岐でルールを書く手間や抜け漏れリスクから、Python の宣言的スキーマ検証ライブラリ（1レコード単位の `Pydantic`、テーブル全体の `Pandera` / `Great Expectations`）の使い分けを整理した（`Pydantic` は次の Module 03 で実践予定）。
- 関連知識として、**SFT**（模範解答による教師あり学習＝座学）、**RLHF**（人間の比較評価による強化学習＝実践練習）、**LoRA**（元の重みを凍結して小さな差分アダプタのみ学習する省コスト手法＝SFT/RLHF と掛け合わせて使う）の軸の違いを整理した。
- 日英両方のガイドを読み、AI を使って `Schema validation` / `Data hygiene` / `Domain expert review` などの英語表現を掘り下げた。
