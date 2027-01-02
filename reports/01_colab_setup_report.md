# Module 01 Execution Report: Colab Setup & Reproducibility

- **Date**: 2027-01-02
- **Notebook**: [`notebooks/01_colab_setup_and_reproducibility.ipynb`](../notebooks/01_colab_setup_and_reproducibility.ipynb)
- **Runtime**: Google Colab (verified on both `CPU` and `Tesla T4 GPU`; detailed log captured on `Tesla T4 GPU`)
- **Python / Key Packages**: `Python 3.13.18`, `numpy 2.4.6`, `pandas 2.2.3`, `matplotlib 3.10.0`, `sklearn 1.6.1`, `torch 2.14.1+cu130`, `transformers 5.24.1`

## 1. Objective

Verify Google Colab runtime diagnostics across CPU and GPU accelerators, confirm deterministic random seed behavior, and test safe secret loading via Colab Secrets without printing raw values.

## 2. Observed Results & Metrics

| Metric / Check | Observed Value | Notes |
|---|---|---|
| Platform & OS | Google Colab (`in_colab=true`), `Linux 6.6.159+` | Captured at `2027-01-02 07:51:45 UTC` |
| Compute Hardware | `8` CPU cores / `Tesla T4` (`gpu_available=true`) | Also verified on CPU runtime and confirmed `Accelerator` switches between `CPU` and `Tesla T4` |
| Core Packages | `numpy 2.4.6`, `pandas 2.2.3`, `matplotlib 3.10.0`, `sklearn 1.6.1`, `torch 2.14.1+cu130`, `transformers 5.24.1` | All 6 diagnostic target packages pre-installed |
| Seed Reproducibility (`seed=42`) | Pass (`[82, 15, 4, 95, 36]`) | `assert sample_a == sample_b` passed cleanly |
| Safe Secret Loader | `DEMO_FLAG: CONFIGURED (length=6)`, `GEMINI_API_KEY: CONFIGURED (length=3)` | Verified with dummy test values in Colab Secrets; raw values were never exposed |

### Verified Environment Summary (Cell 4 Output)

```markdown
### Verified Environment Summary
- **Timestamp**: 2027-01-02 07:51:45 UTC
- **Platform**: Google Colab
- **Accelerator**: Tesla T4
- **Python**: 3.13.18
- **CPU Cores**: 8
- **Key Packages**: pandas=2.2.3, numpy=2.4.6, torch=2.14.1+cu130
```

## 3. Issues Encountered & Fixes

- **Issue**: No runtime errors occurred across Cells 1–4. One minor documentation ambiguity was noticed: the Japanese guide instruction (`Open in Colab から開く`) did not explicitly state that "Open in Colab" refers to the badge in the repository README rather than a separate tool or context menu item.
- **Resolution**: Confirmed how GitHub-hosted notebooks behave in Colab (read-only temporary copy unless explicitly saved back to Drive or GitHub) and clarified the wording in [`docs/ja/01_colab_setup_and_reproducibility.md`](../docs/ja/01_colab_setup_and_reproducibility.md).

## 4. Human Review & Manual Edits

- **Verified by hand**:
  - Executed the notebook in Google Colab on both CPU and `Tesla T4` GPU runtimes, confirming that `Accelerator` updates as expected.
  - Registered dummy values for `DEMO_FLAG` and `GEMINI_API_KEY` in Colab Secrets, enabled notebook access, and confirmed only presence and character length were printed.
  - Read both the Japanese and English guides (`docs/ja/` and `docs/en/`) and reviewed key English technical terminology.
- **Manual changes / critiques of AI-drafted code or docs**:
  - Audited `set_global_seed()` in Cell 2 to verify why `torch.manual_seed(seed)` and `torch.cuda.manual_seed_all(seed)` run sequentially instead of using an `if/else` branch (GPU runtimes still invoke CPU-side RNG for data shuffling, splitting, and initial tensor setup).
  - Updated [`docs/ja/01_colab_setup_and_reproducibility.md`](../docs/ja/01_colab_setup_and_reproducibility.md) to explicitly reference the README `Open in Colab` badge for first-time readers.

## 5. Engineering Takeaways

- Capturing a structured environment snapshot (Python, OS, GPU model, key library versions, and UTC timestamp) makes ephemeral Colab runs reproducible and auditable.
- Reproducible ML/LLM experiments must seed every active RNG layer (`random`, `numpy`, PyTorch CPU, and PyTorch CUDA) rather than assuming GPU execution removes CPU-side randomness.
- Keeping `.ipynb` files clean and recording real outputs in `reports/` maintains clear proof of execution while avoiding accidental credential exposure or noisy notebook diffs.

---

## Notes (日本語メモ・任意)

- 日英両方のガイドを通読し、AI とのディスカッションを通じて `Reproducibility` や `Ephemeral runtime` などの技術英語表現の理解を深めた。
- 後続の Module 05（ミニ RAG）を見据え、RAG におけるコサイン類似度とユークリッド距離の違い（情報量でベクトルの長さが変わっても、意味の近さは角度＝コサイン類似度で安定して測れる点）を先行して整理した。
- カリキュラムの Python 実装は問題なく理解できた。今後はよりイディオマティックな Python 記述力も別枠で深掘りする予定。
