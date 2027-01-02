[English version](../en/01_colab_setup_and_reproducibility.md)

# Module 01: Google Colab 環境構築と再現性の基礎

## 学習目標

1. Google Colab のランタイム（CPU / GPU / 一時ディスク）の仕組みを理解する。
2. ハードウェア・Python・主要パッケージのバージョンを自動で記録できるようにする。
3. **Colab Secrets** を使って、APIキーをコードに直書きせず安全に読み込む方法を習得する。
4. 再現性（Reproducibility）の高いノートブックの型（シード固定・環境情報ログ・安全なGitHub保存）を身につける。

## 重要ポイント解説

### 1. 揮発性ランタイム（Ephemeral Runtime）とハードウェア選択
- Colab の仮想マシン（VM）は一定時間放置や切断で**初期化（リセット）**されます。
- `/content/` に置いた一時ファイルは消える前提で扱い、重要な成果物は Google Drive に退避するか、クリーンなレポートとして GitHub に残します。
- メニューの `ランタイム -> ランタイムのタイプを変更` から、軽量処理は `CPU`、モデル推論やLoRAは `T4 GPU` を選びます（無料枠のGPU時間には上限があるため、普段はCPUにして必要なときだけGPUに切り替えるのがコツです）。

### 2. 再現性チェックリスト（Reproducibility）
- **乱数シードを固定する**: `random`, `numpy`, `torch` のシードを固定することで、検証結果の再現性が上がります。
- **環境メタデータを出力する**: どのPython/GPU/ライブラリバージョンで動いたかを実行ログに残す習慣をつけると、実務のバグ調査やクライアント報告で信頼されます。

### 3. 安全なシークレット管理（APIキー漏洩防止）
- APIキーは絶対にコードセルに直書き（hardcode）しないでください。
- Colab 左メニューの **鍵アイコン（Secrets）** に登録し、`google.colab.userdata.get("KEY_NAME")` で読み込みます。ローカル実行にも対応できるよう `os.getenv()` へのフォールバックを用意するのが実務標準です。
- 取得したキーは `print()` で表示せず、`bool(key)` のように「設定済みかどうか」だけを確認します。

### 4. ポートフォリオ向けのGitHub運用
- ノートブック本体は「誰でも1クリックで再実行できる教材・ツール」として綺麗に保ちます。
- 実行した証拠・計測値・気づきは `reports/01_colab_setup_report.md` としてまとめると、コードノイズのないプロフェッショナルな実績になります。

## 実践ステップ

1. README の **Open in Colab** バッジ（または直接 URL）から [`notebooks/01_colab_setup_and_reproducibility.ipynb`](../../notebooks/01_colab_setup_and_reproducibility.ipynb) を開く。
2. まず CPU ランタイムで上から全セル実行し、環境診断JSONの出力を確認する。
3. 任意で `T4 GPU` に切り替えて再実行し、GPU検出結果の違いを確認する。
4. Colab Secrets にテスト用ダミー変数（例：`DEMO_FLAG` = `enabled`）を登録し、中身を表示せずに検出できることを確認する。
5. `reports/TEMPLATE_report.md` を元に `reports/01_colab_setup_report.md` を作成する。

## 技術英語フレーズ集（Glossary）

| 英語表現 | 意味・実務での使われ方 |
|---|---|
| **Reproducibility** | 再現性（別の人・別環境でも同じ結果が得られること） |
| **Ephemeral runtime** | 揮発性ランタイム（セッション終了で状態が消える一時環境） |
| **Hardcoded credentials** | コードに直書きされた認証情報（セキュリティNGの代表例） |
| **Fallback** | 代替処理（例：GPUが無ければCPUへ、Secretsが無ければ環境変数へ切替） |
| **Pin package versions** | パッケージのバージョンを固定すること（`pkg==1.2.3`） |
