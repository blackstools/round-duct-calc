# プロジェクト概要
丸ダクト切り出し計算ツール（最新バージョン: v1.8）の開発・保守用プロジェクト。

# 技術・UI構成ルール
- 基本は単一HTML（HTML / CSS / JS / SVG / Three.js）構成を維持すること。
- 90°・45°エルボの差し引き計算や、かっつけ高さ推定などの計算ロジックは、勝手に変更・削除しないこと。
- 2D SVGおよび3D Three.jsの描画やテーマ切り替え機能（標準・屋外・ダーク・ネオン）を壊さないこと。

# 編集・開発の進め方
- 既存コードを変更する前に、必ず「どこをどう変えるか」の計画を日本語で簡潔に提示し、確認を取ってから編集すること。
- 修正範囲は指示された箇所に限定し、関係ないレイアウトやスタイルまで勝手に書き換えないこと。
- コードの改修後は、計算値や表示にズレが出ないか確認ポイントを日本語で報告すること。

# バージョン管理ルール
バージョンアップ（リリース）時は、ローカルの Git・GitHub（Pages）・既存の Google Drive・Googleドキュメントを併用して以下を実施すること（実行前に確認を取ること）。
- **ローカル（Git）**：`round_duct_calculator.html`（固定名）で開発・コミットし、バージョン確定時にタグ（例：`v1.8`）を付与する。あわせて `GEMINI.md` の最新バージョン表記も更新する。
- **GitHub / GitHub Pages（スマホ公開URL更新）**：`main` ブランチおよびバージョンタグをリモート（`https://github.com/blackstools/round-duct-calc.git`）へ `git push` し、スマホ公開URL（`https://blackstools.github.io/round-duct-calc/`）を最新版へ反映する（トップ転送用 `index.html` は維持すること）。
- **Google Drive（世代アーカイブ）**：保存先フォルダ `丸ダクト計算ツール_バージョン管理`（ID: `1VHATl-Co_CWLeIilOog15cMmGjwrcH36`）内で、前バージョンのファイル名から `（最新）` を外し、最新版を `v1.x（最新）_round_duct_calculator_YYYYMMDD_HHMM.html` としてアップロードする。
- **Google Drive（最新版固定リンク）**：`round_duct_calculator_latest.html`（ID: `133HYL966MlUmMianqhE5Wsqz8TMdzwUy`）の内容を最新版HTMLで上書き更新する（ファイルID・リンクを維持）。
- **Googleドキュメント（バージョン管理表）**：`丸ダクト計算ツール バージョン管理表`（ID: `1HiKcbiaStVDCdrzozCsn3tpUo-gXiUMAGzLt5r3A8GU`）の履歴表先頭に新バージョン行（バージョン名・保存日時・ファイルリンク・主な変更内容）を追加し、前版の `（最新）` 表記を外す。あわせて最下行の「最新版固定リンク」の保存日時も更新する。
