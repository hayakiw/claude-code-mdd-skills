# claude-code-plugin-mdd

**Mockup Driven Development (MDD)** を Claude Code で実践するための **プラグイン**（`mdd-skills`）と、案件用 **スタータープロジェクトテンプレート**（`template/`）を提供する。

モックアップを起点に、機能仕様書 → 画面設計書 → 実装、と段階的にドキュメントとコードを生成していく開発フローを支援する。

---

## Mockup Driven Development とは

「**最初に動く HTML モックアップを作り、それを設計と実装のすべての起点とする**」開発手法。

```
モックアップ（HTML）
        │
        ▼
   機能仕様書（md）
        │
        ▼
   画面設計書（md）
        │
        ▼
   実装（コード）
```

各フェーズで「AI が成果物を作る → 人間がレビューする」を 1 サイクルとして進める。本リポは、この各フェーズで Claude Code が参照すべきテンプレート・規約・エージェントをプラグインとしてパッケージしたもの。

詳細なフローは [template/docs/00_開発フロー.md](template/docs/00_開発フロー.md) を参照。

---

## ディレクトリ構成

リポルートは **プラグイン本体** で、`template/` 配下が案件にコピーする **プロジェクトテンプレート** という二段構成。

```
.
├── .claude-plugin/
│   └── plugin.json          # プラグインマニフェスト（name: mdd-skills）
├── skills/                  # MDD 用テンプレート・補助スキル
│   ├── mockup-template/
│   ├── functional-spec-template/
│   ├── screen-design-template/
│   ├── coding-rules/        # コーディング規約とよくある間違い
│   ├── project-structure/
│   ├── common-tasks/
│   └── troubleshooting/
├── agents/                  # 専門エージェント（bug-fixer / code-reviewer / test-writer）
├── commands/                # スラッシュコマンド（/review / /test）
├── README.md                # 本ファイル（プラグインとテンプレートの説明）
└── template/                # 案件プロジェクトのスターターテンプレート
    ├── CLAUDE.md            # プロジェクト概要・技術スタックの入口（案件ごとに記述）
    ├── .gitignore
    ├── .claude/
    │   ├── .gitignore
    │   └── settings.json    # 案件側の権限設定（permissions）
    ├── docker-compose.yml
    ├── docker/
    └── docs/
        ├── 00_開発フロー.md
        ├── 01_モックアップ/
        ├── 02_機能仕様書/
        └── 03_画面設計書/
```

---

## 使い方

### A. 新規案件を始める（テンプレート + プラグイン）

1. `template/` 配下のファイルを新しい案件のリポジトリにコピーする。`template/.gitignore`・`template/.claude/`・`template/CLAUDE.md` 等を含めて移すこと。
2. コピー先の `CLAUDE.md` の `{...}` プレースホルダーを案件固有の情報で埋める。
3. 案件のコーディング規約に合わせて、プラグインの `skills/coding-rules/coding-standards.md` を書き換える（あるいは案件側で同名スキルをローカルに上書き）。
4. 案件リポで Claude Code を起動し、`mdd-skills` プラグインをロードする：
   - **ローカル参照**：本リポをチェックアウトしておき、`claude --plugin-dir <本リポへのパス>` で起動する。
   - **チームで共有**：本リポを marketplace に登録し、利用側で `/plugin install mdd-skills@<marketplace>` する（詳細は [Claude Code plugins](https://code.claude.com/docs/en/plugins) を参照）。
   - 変更を反映するときは `/reload-plugins` を実行する。

### B. プラグイン単体で利用する

既存プロジェクトに後からスキル群だけ導入したい場合は、`template/` を無視して **プラグインだけ** をロードする。

```bash
# 本リポをチェックアウトしておき
claude --plugin-dir <本リポへのパス>
```

または marketplace 経由で `/plugin install mdd-skills@<marketplace>` する。

### C. プラグインを開発する（本リポでの作業）

本リポ自身で `skills/`・`agents/`・`commands/` を編集する場合、リポルートで以下を実行する。

```bash
claude --plugin-dir .
```

スキルやコマンドを編集したら、Claude Code 内で `/reload-plugins` を実行して反映する。

---

## 開発サイクル（フェーズ別の指示例）

MDD の各フェーズで、Claude Code に次のように指示すれば、対応するスキルが自動的に参照される（明示呼び出しは `/mdd-skills:<skill-name>`）。

### フェーズ 1：モックアップ作成

```
{機能名} のモックアップを docs/01_モックアップ/ 配下に作成してください。
参考画像：{参考画像のパス}
```

→ [mockup-template](skills/mockup-template/SKILL.md) スキル（`/mdd-skills:mockup-template`）を読み込み、Tailwind CSS ベースの HTML を生成する。

### フェーズ 2：機能仕様書の作成

```
docs/01_モックアップ/ のモックアップを元に、機能仕様書を作成してください。
```

→ [functional-spec-template](skills/functional-spec-template/SKILL.md) スキル（`/mdd-skills:functional-spec-template`）を読み込み、`docs/02_機能仕様書/機能仕様書.md` を生成する。

### フェーズ 3：画面設計書の作成

```
機能仕様書とモックアップを元に、{機能名} の画面設計書を作成してください。
```

→ [screen-design-template](skills/screen-design-template/SKILL.md) スキル（`/mdd-skills:screen-design-template`）を読み込み、`docs/03_画面設計書/{連番}_{機能名}.md` を生成する。

人間レビュー → 修正 → 承認 → コミット で確定させる。

### フェーズ 4：実装

```
docs/03_画面設計書/{設計書} の {画面ID} を実装してください。
```

→ [coding-rules](skills/coding-rules/SKILL.md) スキル（`/mdd-skills:coding-rules`）が [coding-standards.md](skills/coding-rules/coding-standards.md) と [common-mistakes.md](skills/coding-rules/common-mistakes.md) を参照し、バックエンド／フロントエンドのコードを生成する。

詳細な指示テンプレートは [template/docs/00_開発フロー.md](template/docs/00_開発フロー.md) の「5. AI への指示テンプレート」を参照。

---

## 補助コマンド・エージェント

| コマンド | 内容 |
|----------|------|
| `/mdd-skills:review` | 変更コードを品質・セキュリティ・パフォーマンスの観点でレビュー |
| `/mdd-skills:test` | バックエンド・フロントエンド・E2E テストを実行し結果を確認 |

| エージェント | 内容 |
|--------------|------|
| `bug-fixer` | エラーログ解析と根本原因特定 |
| `code-reviewer` | コードレビュー専門 |
| `test-writer` | テストコードの自動生成 |

---

## 含まれるスキル一覧

いずれもプラグイン `mdd-skills` 配下のスキル。明示呼び出しは `/mdd-skills:<skill-name>`。

| スキル | 役割 |
|--------|------|
| [mockup-template](skills/mockup-template/SKILL.md) | HTML + Tailwind CSS によるモックアップの共通フォーマット |
| [functional-spec-template](skills/functional-spec-template/SKILL.md) | 機能仕様書の共通フォーマット |
| [screen-design-template](skills/screen-design-template/SKILL.md) | 画面設計書の共通フォーマット |
| [project-structure](skills/project-structure/SKILL.md) | ディレクトリ構成と主要ファイルの役割 |
| [common-tasks](skills/common-tasks/SKILL.md) | 環境構築・Docker 操作・テスト・デプロイ手順 |
| [troubleshooting](skills/troubleshooting/SKILL.md) | よくあるエラーと対処法・FAQ |
| [coding-rules](skills/coding-rules/SKILL.md) | コーディング規約・命名規則・よくある間違い |

---

## MDD で守るべき鉄則

[template/docs/00_開発フロー.md](template/docs/00_開発フロー.md) から抜粋：

- **設計を確定させてから実装に進む**（設計と実装の並行は矛盾の温床）。
- **1 サイクルの粒度は「機能 1 つ」または「画面 1 つ」まで**。
- **各サイクルで人間レビューを必ず挟む**。AI 単独で先に進めない。
- **未確定事項は推測で埋めない**。「未確定事項」セクションに残し、人間が確定させてから設計書に反映する。
- **AI に「やったこと」を要約で説明させない**。差分そのものを確認する。

---

## 参考

- [.claude-plugin/plugin.json](.claude-plugin/plugin.json) — プラグインマニフェスト
- [template/CLAUDE.md](template/CLAUDE.md) — 案件プロジェクトの入口ドキュメント雛形
- [template/docs/00_開発フロー.md](template/docs/00_開発フロー.md) — 開発フローの詳細
- [skills/coding-rules/coding-standards.md](skills/coding-rules/coding-standards.md) — コーディング規約
- [skills/coding-rules/common-mistakes.md](skills/coding-rules/common-mistakes.md) — よくある間違いと修正例
- [Claude Code plugins](https://code.claude.com/docs/en/plugins) — プラグイン作成・配布の公式ドキュメント
