# toraco claude-skills

> **このリポジトリは archive しました（2026-12-09）。** skill は private の [toraco/dotclaude](https://github.com/toraco/dotclaude) の `plugins/toraco` に移転しました（claude.ai の Plugins と、ローカルの `claude plugin marketplace add toraco/dotclaude` で使えます）。
> このリポジトリの内容は、移転時点（commit `bed7f6d`）のまま更新されません。

toraco の共有 Claude Code skills を plugin marketplace として公開しているリポジトリ。

ローカルの Claude Code だけでなく、**Claude Code Web / Cowork のクラウドセッションからも使えるようにする**ために public にしてある。クラウドセッションの GitHub アクセスは専用プロキシ経由で、セッションにアタッチされたリポジトリにしか到達できないため、private リポジトリを marketplace にするとクラウドから clone できない。

## 構成

```
claude-skills/
├── .claude-plugin/marketplace.json   # marketplace: toraco-skills
└── plugins/toraco/
    ├── .claude-plugin/plugin.json    # plugin: toraco
    ├── hooks/                        # plugin 同梱の hooks（plugin を有効にすると自動で効く）
    └── skills/
        ├── _shared/                  # 複数 skill から参照する共通ドキュメント（skill としては発動しない）
        └── <skill-name>/SKILL.md
```

## 収録 skill

| skill | 用途 |
|---|---|
| `commit` / `ship` | コミット・PR 作成・ブランチ退避 |
| `check` / `bugfix` | テスト/リント/ビルド・バグ修正 |
| `local-review` / `fix-review` / `auto-fix-review` | レビュー生成と指摘の反映。`auto-fix-review --mode local` は PR 上のレビューを使わず手元で直し、push を 1 回にまとめる。PR 作成前でも使える（重大度の基準は `_shared/review-severity.md`） |
| `revise-spec` / `revise-tests` | 仕様書・テストの見直し |
| `make-plan` / `grilling` | 計画立案・壁打ち |
| `file-issue` | issue 起票。実装タスクが複数の PR に分かれるなら、指示がなくても親 issue と sub-issues（1 issue 1 PR）に分けて起票し、`stack-issues` に渡せる形にする |
| `stack-issues` | 親 issue の sub-issues を一括計画（確認は最初に 1 回）→ 実装 → revise → 1 issue 1 PR の Stacked PRs 作成 → auto-fix-review |
| `review-guide` | セルフレビューの下準備。確かめること（根拠の差分へのリンクつき）・要件とテストの対応・ファイルの関係図を、スマホでも読めるレビューページ（Artifact）と PR のコメントにまとめ、ガイドを読めば差分を開かなくてよいファイル（見なくてよい・流し読み・ドキュメント）に Viewed を付ける。`--stack` で Stacked PRs をまとめて処理する（Viewed の仕組みは下の「review-guide の Viewed」を参照） |
| `land` | レビュー済み PR のマージ → マージ後 CI（デプロイ）監視 → 動作確認 → 関連 issue のクローズ |
| `release` / `fix-ci` | リリース・CI 修復 |
| `garden-deps` | 依存パッケージのガーデニング（Renovate の手動分・管轄外の棚卸しと一括更新）。`--majors=stack` で、ガーデニング PR の上に major を 1 パッケージ 1 PR の Stacked PRs として積む |

## 使い方

### ローカル

```
claude plugin marketplace add toraco/claude-skills
claude plugin install toraco@toraco-skills
```

skill は `/toraco:<skill-name>` で起動する。

> marketplace はローカルディレクトリではなく **GitHub ソースで登録すること。** ディレクトリソースで登録すると plugin skill がスラッシュコマンドとして登録されない（anthropics/claude-code#57737）。

### クラウドセッション（Claude Code Web / Cowork）

ユーザースコープの設定（`~/.claude/settings.json` や `~/.claude/skills/`）はクラウドに引き継がれない。作業リポジトリ側で用意する必要がある。

`.claude/settings.json`（コミットする）:

```json
{
  "extraKnownMarketplaces": {
    "toraco-skills": { "source": { "source": "github", "repo": "toraco/claude-skills" } }
  },
  "enabledPlugins": { "toraco@toraco-skills": true }
}
```

宣言だけではインストールが走らない場合があるため（初回セッションで marketplace の clone が session start に間に合わない既知の問題）、クラウド環境の **Setup script** にも冪等な導入コマンドを書いておくと確実。Setup script は Claude Code の起動前に実行される。

```bash
# --- toraco skills ---
# リポジトリの .claude/settings.json での宣言が session start に間に合わないことが
# あるための保険。ここが落ちてもセッションは起動させたいので、失敗は許容する。
# 環境のスナップショットは script を変更するまで再利用されるため、
# claude-skills の更新をすぐ反映したいときはこの日付を書き換えて再構築させる: 2026-10-01
set +e
claude plugin marketplace list | grep -q toraco-skills || \
  claude plugin marketplace add toraco/claude-skills
claude plugin list | grep -q "toraco@toraco-skills" || \
  claude plugin install toraco@toraco-skills
claude plugin marketplace update toraco-skills || true
claude plugin update toraco@toraco-skills || true
set -e
```

> **skill を追加・修正してもクラウドには自動で反映されない。** 理由は 2 つある。
>
> - **環境のスナップショットが再利用される。** Setup script の実行結果はスナップショットとして保存され、script の内容が変わるまで使い回される。その間は Setup script 自体が走らないため、plugin も更新されない。
> - **install だけでは更新されない。** plugin はインストール時のコミットで `~/.claude/plugins/cache/` に固定される。`install` は導入済みなら何もしないので、`marketplace update` / `plugin update` がないと再構築しても古い版が残ることがある。
>
> そのため、この repo の変更をクラウドに反映したいときは **Setup script 内のコメントの日付を書き換えて保存する**（script が変わるのでスナップショットが作り直され、`update` で最新版が入る）。すぐに試したいだけなら、セッション内で `update` の 2 行を実行してから新しいセッションを開始してもよい（`plugin update` は再起動後に反映。ただしスナップショットには残らない）。
>
> 反映されたかは `/toraco:<追加した skill>` が補完に出るか、`claude plugin list` の版（コミット SHA）で確認する。

#### gh-stack（Stacked PRs）

`auto-fix-review` などは [`gh stack`](https://github.com/github/gh-stack) があれば使う。クラウドセッションでは `gh extension install github/gh-stack` が 403 で失敗する（gh の API がセッションにアタッチされたリポジトリに限定されるため）。代わりに Go module proxy からビルドして gh の extension ディレクトリに置く。Setup script に追記する:

```bash
# --- gh-stack ---
# クラウドでは gh extension install が使えないため、proxy.golang.org からビルドして置く。
# スナップショット再構築のたびに最新版でビルドし直す（初回は 1 分弱かかる）。
set +e
GH_STACK_DIR="${XDG_DATA_HOME:-$HOME/.local/share}/gh/extensions/gh-stack"
GH_STACK_TMP="$(mktemp -d)"
if GOBIN="$GH_STACK_TMP" go install github.com/github/gh-stack@latest; then
  mkdir -p "$GH_STACK_DIR" && install -m 755 "$GH_STACK_TMP/gh-stack" "$GH_STACK_DIR/gh-stack"
fi
rm -rf "$GH_STACK_TMP"
set -e
```

`gh extension list` に `gh stack` が出れば導入済み（ソースビルドなので `gh stack --version` は `dev` になる）。

> **クラウドでは一部のコマンドしか動かない。** クラウドの gh は GraphQL API が使えない。gh-stack は stack の操作に REST API を使うが、PR の検索・作成・タイトル取得は GraphQL なので、次のように分かれる。
>
> | 動く | 動かない（GraphQL が必要） |
> |---|---|
> | `init` / `add` / `modify` / `rebase` / `push` / `up` / `down` / `top` / `bottom` / `trunk` / `switch`、`view`（PR 情報は空になる。`needsRebase` などローカルで決まる値は出る） | `submit` / `link` / `merge` / `checkout`（GitHub から stack を取り込む場合） / `sync` の PR 同期 |
>
> PR の作成やマージは GitHub MCP ツール（`mcp__github__*`）で行う。GitHub 上の stack は `gh api "repos/<owner>/<repo>/stacks?pull_request=<PR 番号>"` で取れ、各 PR の head ブランチを fetch してから `gh stack init --base <trunk> <下から順のブランチ...>` すれば、ローカルでの追跡を始められる（`checkout` の代わり）。

## review-guide の Viewed

`review-guide` は、ガイドの「見なくてよい」「流し読み」「ドキュメント」に挙げたファイル（ガイドの説明で何をしているかが分かり、差分を開かなくてよいもの）に、レビューする本人として Viewed を付ける。Viewed は GitHub の GraphQL API（`markFileAsViewed`）でしか付けられないので、実行する場所で手段が分かれる。

| 実行する場所 | 手段 |
|---|---|
| ローカル（`gh` で GraphQL が使える） | skill が `scripts/apply.mjs` を `gh auth token` のトークンで直接実行する |
| クラウドセッション（GraphQL が使えない） | skill が、PAT を置いたリポジトリ（runner）を `add_repo` でセッションに追加し、その workflow を `workflow_dispatch` で起動する |

クラウドから使うには、workflow と PAT を置くリポジトリ（runner）を用意する。toraco では private の `toraco/dotclaude` に置いている（設定の手順はそのリポジトリの `auto-viewed/README.md`）。workflow は、この skill のディレクトリを composite action として呼ぶ:

```yaml
- uses: toraco/claude-skills/plugins/toraco/skills/review-guide@<commit SHA>
  with:
    repo: ${{ inputs.repo }}
    pr-number: ${{ inputs.pr }}
    viewed-token: ${{ secrets.VIEWED_TOKEN_TORACO }}
```

- PAT は fine-grained で、対象リポジトリの Pull requests の Read and write だけを付ける。fine-grained PAT は org をまたげないので、org ごとに 1 つ要る
- このリポジトリは public なので、workflow をここに置かない（Actions のログが公開され、対象のリポジトリ名が残る）
- スクリプトは、PAT の持ち主が投稿したガイドだけを読む。ガイドを書いた後に PR が更新されていれば、一覧を使わない。`.github/**` と `**/migrations/**` には Viewed を付けない（migration の SQL と同じ PR で生成された `migrations/meta/` の journal と snapshot だけは付ける）
- スクリプトのテストは `node --test 'plugins/toraco/skills/review-guide/scripts/*.test.mjs'` で実行する

## 同梱 hooks

| hook | 内容 |
|---|---|
| `pr-review-submit-guard.sh` (PreToolUse) | PR レビューの submit を止め、pending review（下書き）の作成までに留める。submit は本人が GitHub 上で確認してから行う |

`pr-review-submit-guard.sh` が止める操作と通す操作は次のとおり。

| 止める | 通す |
|---|---|
| GitHub MCP の `pull_request_review_write`（`submit_pending`、または `create` に `event` 付き） | `pull_request_review_write` の `create`（`event` なし）・`delete_pending`・`resolve_thread` / `unresolve_thread` |
| `gh pr review` | `add_comment_to_pending_review`（下書きへのコメント追加） |
| `gh api` / `curl` での `pulls/{n}/reviews`（`event` 付き）・`reviews/{id}/events`・GraphQL の `submitPullRequestReview` / `event` 付き `addPullRequestReview` | 既存スレッドへの返信（`add_reply_to_pull_request_comment`、`comments/{id}/replies`） |
| `gh api` での `pulls/{n}/comments` への単独の行コメント作成（即時公開されるため） | PR 本体への通常コメント（`add_issue_comment`） |

hook は plugin に入っているので、ローカルでもクラウドセッションでも toraco plugin が有効なら効く。コマンド文字列での判定なので、`--input` で渡した JSON ファイルの中身までは見ない。

## SKILL.md の規約

- **frontmatter は Agent Skills spec の 6 キーに絞る**: `name` / `description` / `license` / `compatibility` / `metadata` / `allowed-tools`。plugin 経由の配布では Claude Code 固有キー（`argument-hint` / `disable-model-invocation` など）も使えるが、claude.ai へのアップロード経路と共用できるよう spec に寄せてある。
  - 引数の説明は本文 H1 直後の `**使い方**: /<name> [args]` に書く。
  - 明示起動専用にしたい skill は description 末尾に「自動起動はせず、ユーザーが明示的に指示したときだけ使う。」と書く。
- **description は 200 文字以内**。skill 一覧は文字数予算があり、溢れると使用頻度の低い skill の description ごと落とされる。
- 同梱ファイルを参照するときは `${CLAUDE_SKILL_DIR}` を使う。`_shared/` は `${CLAUDE_SKILL_DIR}/../_shared/` で参照する。
- **subagent のモデル指定**: `Agent` ツールで `model` を指定する場合は、役割に応じて次のエイリアスを使う（エイリアスは常に各系統の最新モデルに解決される。バージョン付きのモデル ID は書かない）。
  - 設計・オーケストレーション（計画立案、複数 agent の結果の統合・判断など）: `model: "opus"`
  - 単純作業（読解・抽出、scoring / 分類など、親が誤りに気づきやすいもの）: `model: "sonnet"`
  - `haiku` は使わない。
  - コード編集と最終判断は subagent に渡さず、親（セッションのモデル）が行う。
  - `model` を省略すると subagent はセッションのモデルで動く。並列数のぶんコストが膨らむので、上の役割に当てはまる呼び出しでは必ず明示する。

## 検証

```
claude plugin validate .
claude plugin marketplace add toraco/claude-skills && claude plugin install toraco@toraco-skills
claude plugin details toraco   # Skills (18) と出れば OK
```
