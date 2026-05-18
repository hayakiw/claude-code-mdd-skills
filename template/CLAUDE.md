# CLAUDE.md

このファイルは、このリポジトリ内のコードを操作する際に Claude Code (claude.ai/code) にガイダンスを提供します。

> 本ファイルは案件非依存のテンプレートとして書かれている。
> プロジェクトを開始する際は、各セクションの `{...}` プレースホルダーを案件固有の値で埋める。
>
> 本テンプレートは Claude Code プラグイン `mdd-skills`（リポ: [claude-code-plugin-mdd](https://github.com/hayakiw/claude-code-plugin-mdd)）と組み合わせて使うことを前提にしている。プラグインのインストールは `claude --plugin-dir <claude-code-plugin-mdd へのパス>` または marketplace 経由で行う。

## プロジェクト概要

{プロジェクトの目的・対象ユーザー・主要価値を 2〜4 行で記述する}

主な機能の一覧は [docs/02_機能仕様書/機能仕様書.md](docs/02_機能仕様書/機能仕様書.md) を参照。

## 技術スタック

{使用する言語・フレームワーク・主要ライブラリを箇条書きで記述する}

- バックエンド：{例：Python / FastAPI、Node.js / Express など}
- フロントエンド：{例：Next.js / TypeScript / Tailwind CSS など}
- データベース：{例：PostgreSQL、MySQL など}
- インフラ：{例：Docker、AWS、GCP など}

## 開発ガイド

開発フローは [docs/00_開発フロー.md](docs/00_開発フロー.md) を参照。各フェーズで利用するスキル・コマンド・エージェントはプラグイン `mdd-skills` から提供され、Claude Code がタスクに応じて自動で読み込む。明示的に呼び出す場合は `/mdd-skills:<skill-name>` の形式。

| スキル／コマンド | 役割 |
|--------------|------|
| `/mdd-skills:mockup-template` | モックアップ（HTML + Tailwind CSS）の共通フォーマット |
| `/mdd-skills:functional-spec-template` | 機能仕様書の共通フォーマット |
| `/mdd-skills:screen-design-template` | 画面設計書の共通フォーマット |
| `/mdd-skills:coding-rules` | コーディング規約・命名規則・よくある間違い（実装時の必読スキル） |
| `/mdd-skills:project-structure` | ディレクトリ構成と主要ファイルの役割 |
| `/mdd-skills:common-tasks` | 環境構築、Docker 操作、テスト・デバッグ、デプロイ手順 |
| `/mdd-skills:troubleshooting` | よくあるエラーと対処法、FAQ |
| `/mdd-skills:review` | 変更コードのレビュー（品質・セキュリティ・パフォーマンス） |
| `/mdd-skills:test` | バックエンド・フロントエンド・E2E テスト実行 |

専門タスク用エージェント：`bug-fixer`（エラーログ解析）、`code-reviewer`（コードレビュー）、`test-writer`（テストコード生成）。

## AI／LLM 利用方針

{プロジェクトで採用する LLM・音声認識などの方針を必要に応じて記述する。利用しない場合は本セクションごと削除してよい}

## ドキュメント構成

```
docs/
├── 00_開発フロー.md         # 開発フロー
├── 01_モックアップ/         # 各画面モックアップ
├── 02_機能仕様書/           # 機能仕様書（md）
└── 03_画面設計書/           # 画面設計書
```
