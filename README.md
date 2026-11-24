# skills

自分が開発した Claude Skills を整理・管理するためのリポジトリ。

[apm (Agent Package Manager)](https://github.com/microsoft/apm) から利用できるように構成している。

## インストール方法

### apm を使う場合

```bash
# リポジトリ内の全スキルをターゲット環境（検出された環境、または指定ターゲット）に配置する
apm install ryohma0510/skills

# 特定のターゲットを指定してインストールする場合
apm install ryohma0510/skills --target claude
# 複数ターゲットを指定する場合: apm install ryohma0510/skills --target claude,codex,gemini,grok-build

# 個別のスキルだけ入れる場合
apm install ryohma0510/skills/tdd --target claude
```

apm 自体のインストールは [apm の README](https://github.com/microsoft/apm#installation) を参照。

#### 共通ルールを user scope に配る

`.apm/instructions/` に置いた instruction のうち `applyTo` を持たないものは、
グローバルインストールのあと `apm compile --global` で Claude Code のルートコンテキストに展開される。

```bash
apm install ryohma0510/skills --target claude --global
apm compile --global
```

- Claude Code: `~/.claude/CLAUDE.md`（または `$CLAUDE_CONFIG_DIR/CLAUDE.md`）。`apm install -g` だけではこのファイルは書かれない。
- Cursor: ユーザー全体に効くファイル配置はない。同じ文面を Cursor Settings → Rules（User Rules）に入れる。プロジェクト単位ならルートの `AGENTS.md` に書く。

生成された `CLAUDE.md` には APM のマーカーが入り、次回以降の compile で上書きされる。
マーカーのない手書きの `CLAUDE.md` が既にある場合は上書きされないので、
このリポジトリで管理するなら手書きのルートコンテキストは置かない。

いま入っている常時適用ルール:

- `plain-text-questions` — 質問はチャット本文にプレーンテキストで書く。Claude Code の `AskUserQuestion` と Cursor の `AskQuestion`（Question UI）は使わない。

Claude Code では、同じ内容を PreToolUse フックでも遮断する。`apm install --target claude --global` が `~/.claude/settings.json` にマージし、`AskUserQuestion` の呼び出しを拒否してチャット本文へ誘導する。Cursor の Question UI にはフックが発火せず、無効化スイッチもない。

## ディレクトリ構成

```
skills/
├── README.md
├── .gitignore
├── apm.yml                # apm パッケージのマニフェスト
├── .apm/
│   ├── instructions/      # 常時適用のルール。applyTo なし。apm compile --global でルートコンテキストへ
│   └── hooks/             # Claude Code の PreToolUse。apm install が settings.json にマージする
└── skills/
    └── <skill-name>/
        ├── SKILL.md        # 必須。YAML frontmatter (name, description) + 本文
        ├── scripts/        # 任意。決定的・反復的な処理を行う実行可能コード
        ├── references/      # 任意。必要に応じて読み込むドキュメント
        └── assets/          # 任意。出力に使うテンプレート・アイコン等
```

- `SKILL.md` の `description` には、いつ使うか(トリガー条件)と何をするかを具体的に書く。値に `:` を含む場合はダブルクォートで囲む(`scripts/check_skills.py` の S21 が検査する)。
- `SKILL.md` 本体は 500 行程度に収め、肥大化する場合は `references/` に分割する。
- `.apm/instructions/*.instructions.md` の frontmatter は `description` のみ。`applyTo` を書くと path 限定ルールになり、ルートコンテキストには載らない(`scripts/check_skills.py` の S19 が検査する)。
- `.apm/hooks/*.json` の command は `./スクリプト`（JSON と同じディレクトリ）または `${PLUGIN_ROOT}/...` の実行可能ファイルを指す(`scripts/check_skills.py` の S20 が検査する)。
- skills/ または .apm/ を変えたら `apm.yml` の version を上げる。

## スキル一覧

| スキル名 | 概要 |
| --- | --- |
| [code-comments](skills/code-comments/SKILL.md) | コメント・ドキュメンテーションコメントに何を書き何を書かないかの原則。アンチパターンの検出とラベル付けも行う |
| [copy-skill](skills/copy-skill/SKILL.md) | GitHub上に公開されたスキルフォルダを取得し、外国語なら内容を変えずに日本語へ翻訳して取り込む |
| [technical-writing](skills/technical-writing/SKILL.md) | 設計書・仕様・手順など技術文書の構成と文章（テクニカルライティング）。仕上げは `sanitize-doc` に委譲 |
| [drill-down](skills/drill-down/SKILL.md) | 不慣れなコード領域を、ドメイン用語で一段上げたモジュール地図からカテゴリ単位で drill-down する（名前を指定して呼び出す） |
| [eli5](skills/eli5/SKILL.md) | 対象を特定の聞き手の理解度に合わせて説明する。ELI5、「〜に説明して」 |
| [grilling](skills/grilling/SKILL.md) | ユーザーの計画・決定・アイデアを容赦なく問い詰め、共通理解に達するまで一問一答で深掘りする |
| [handoff](skills/handoff/SKILL.md) | 会話を要約し、次のエージェント/セッションが引き継げるドキュメントにする。既定は同一マシン、指定時は別マシン向け |
| [implement](skills/implement/SKILL.md) | 実装作業の入り口。`tdd` でテストファーストに進め、`code-comments` でコメント品質を確認し、完了後に `pr-create` と `review-loop` を実行する |
| [orca-md-pr-comments](skills/orca-md-pr-comments/SKILL.md) | Orca の Markdown レビューコメントを GitHub PR の inline comment として投稿する（明示的な投稿指示時のみ。行特定は orca-md-resolve） |
| [orca-md-resolve](skills/orca-md-resolve/SKILL.md) | Orca の Markdown レビューコメントを excerpt から作業ツリー上の正しい行に特定する（投稿はしない） |
| [plain-vocab](skills/plain-vocab/SKILL.md) | 文章の語彙を平易にする。硬語・場違いな専門語・分かりにくい外来語・スタイルのための日英混在（ルー大柴調）を直す |
| [ponytail](skills/ponytail/SKILL.md) | 怠けたシニア開発者モード（YAGNI・最小変更）。upstream: [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)（MIT） |
| [ponytail-audit](skills/ponytail-audit/SKILL.md) | リポジトリ全体の品質監査（バグ・安全・負荷・テスト・速度・削ぎ）。一回限りのレポート |
| [ponytail-debt](skills/ponytail-debt/SKILL.md) | `shortcut:` コメントを負債台帳として一覧 |
| [ponytail-gain](skills/ponytail-gain/SKILL.md) | ベンチマークに基づく ponytail の削減効果スコアボード |
| [ponytail-help](skills/ponytail-help/SKILL.md) | ponytail のレベル・スキル・コマンドのクイックリファレンス |
| [ponytail-review](skills/ponytail-review/SKILL.md) | 変更（diff・PR 等）の品質レビュー |
| [pr-create](skills/pr-create/SKILL.md) | 変更を push し、base ブランチの推定のうえ draft PR を作成する。タイトルと description は `pr-description` に任せる |
| [pr-description](skills/pr-description/SKILL.md) | diff から日本語のタイトルと description を生成し、既存 PR があれば差し替え、無ければ本文ファイルとして返す |
| [reply-review](skills/reply-review/SKILL.md) | PR のレビューコメントに返信する。未対応スレッドの収集・返信文の作成・投稿まで行う（コードは直さない） |
| [review](skills/review/SKILL.md) | 変更差分をレビューし、バグや改善点を深刻度順に整形して表示する |
| [review-loop](skills/review-loop/SKILL.md) | サブエージェントに `review` を実行させ、確信度の高い指摘を自分で修正する。既定2周。1周目は Cursor の GPT、2周目はホスト（ホストが GPT 系なら Claude） |
| [sanitize-doc](skills/sanitize-doc/SKILL.md) | 文章を完成品として仕上げ直す。語彙の平易化・装飾文言・会話の名残をまとめて直す |
| [skill-design-principles](skills/skill-design-principles/SKILL.md) | Predictable なスキルを書くための語彙と原則。スキルの作成・編集・診断時に参照する |
| [stepwise-explainer](skills/stepwise-explainer/SKILL.md) | 理解度を確認したうえで、段階的な HTML 図解で説明する（名前を指定して呼び出す） |
| [tdd](skills/tdd/SKILL.md) | red → green のループを回す手順。seam の確定・red・green の各ステップと vertical slice |
| [test-design](skills/test-design/SKILL.md) | 良いテストの設計。seam でのテスト、DAMP、should/when 命名と Given-When-Then、アンチパターン、モックの境界。規約違反を検出する lint スクリプトを同梱 |
| [trim-ai-smell](skills/trim-ai-smell/SKILL.md) | Markdown から装飾文言(煽り・脅し、唯一の記述への強調、意味を変えない強度副詞など)を削る。新規執筆時にも常に適用する |
| [trim-session-context](skills/trim-session-context/SKILL.md) | セッション中に作った成果物から会話の名残(production residue)を削り、単独で読める完成品に仕上げ直す |

## スキル間の依存関係

各 `SKILL.md` が他スキルを **発動** または **参照** している関係。図に無いスキルは、他スキルから到達しない（単独で呼ぶ）もの。

- **実線** — Skill ツールで発動（`sanitize-doc` 内は上から順に発動）
- **点線** — 参照（読む・判断基準として使う。発動はしない）

```mermaid
flowchart TB
  subgraph flow_impl["実装〜PR"]
    implement --> tdd
    implement --> code_comments["code-comments"]
    implement --> pr_create["pr-create"]
    implement --> review_loop["review-loop"]
    tdd -.-> test_design["test-design"]
    tdd -.-> review
    review_loop --> review
    review_loop --> pr_description["pr-description"]
    pr_create --> pr_description
  end

  subgraph flow_prose["技術文書・仕上げ"]
    pr_description -.-> technical_writing["technical-writing"]
    pr_description --> sanitize_doc["sanitize-doc"]
    technical_writing --> sanitize_doc
    code_comments -.-> sanitize_doc
    reply_review["reply-review"] --> sanitize_doc
    sanitize_doc --> plain_vocab["plain-vocab"]
    sanitize_doc --> trim_ai_smell["trim-ai-smell"]
    sanitize_doc --> trim_session["trim-session-context"]
  end

  subgraph flow_orca["Orca"]
    orca_comments["orca-md-pr-comments"] --> orca_resolve["orca-md-resolve"]
  end
```

図に載せていないスキル: `copy-skill`, `drill-down`, `eli5`, `grilling`, `handoff`, `skill-design-principles`, `stepwise-explainer`（いずれも他スキルから発動・参照されない）。

## 開発フロー

新しいスキルの作成・改善には `skill-creator` スキルの利用を推奨する(ドラフト作成 → テストケース実行 → 評価 → 改善のループ)。
