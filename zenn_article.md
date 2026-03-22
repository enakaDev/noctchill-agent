---
title: "好きなキャラクターにお仕事してもらいたくて、Claude Code を5人分動かした話"
emoji: "🌊"
type: "tech"
topics: ["claudecode", "multiagent", "tmux", "ai", "llm"]
published: true
---

## はじめに

「もし、好きなキャラクターが自分の代わりにお仕事してくれたら、どんな感じだろう」

そんなことを考えたことが、一度くらいあるんじゃないかな。

……そう思って、本当に作っちゃいました。

**ノクチルマルチエージェント**——アイドルマスター シャイニーカラーズのユニット「ノクチル」をモチーフに、4人のAIエージェントが個性を持って並列に動くシステムです。

浅倉透がマイペースに全体の方向性を考えて、樋口円香がシニカルに問題点を洗い出して、福丸小糸が丁寧にひとつひとつ確認して、市川雛菜が楽しそうに新しいアイデアを出す。

それが、ターミナル画面の4分割ウィンドウで、**本当に同時進行で動く。**

技術スタックは「tmux + YAML + bash」だけ。特別なフレームワークや外部サービスは使いません。シンプルなのに、なんかすごくノクチルっぽい動きをする。

### こんな人にオススメ

- **シャイニーカラーズが好き**で、ちょっと技術にも興味がある人
- AIエージェントって面白そうだけど、**難しいフレームワーク無しで試してみたい**人
- Claude Code を使っていて、**もっと面白い使い方を探している**人
- 「好きなコンテンツ × 技術」で**何か作りたいけど何から始めるかわからない**人
- マルチエージェントシステムの**シンプルな実装例を見たい**開発者

難しいインフラの話はほとんど出てきません。「tmuxって何？」くらいのところから読めます。

---

## システム概要

このシステムのコンセプトは「**キャラクターの個性 = エージェントの役割**」。

| エージェント | 担当 |
|------------|------|
| **浅倉 透** | 直感的な判断・全体統括 |
| **樋口 円香** | 冷静な分析・コードレビュー・リスク評価 |
| **福丸 小糸** | 丁寧な確認・テスト実行・ドキュメント整理 |
| **市川 雛菜** | アイデア出し・ブレインストーミング |

そしてプロデューサー AI が司令塔として全体を指揮します。

ユーザーはプロデューサーにタスクを投げるだけ。あとは4人が並列で動いて結果を返してくれます。

---

## アーキテクチャ・設計思想

### 全体構成：tmuxを使ったマルチエージェントシステム

noctchill-agentは、**複数のClaude Codeインスタンスをtmuxで束ねる**マルチエージェントフレームワークです。

起動すると、1つのtmuxセッション内に以下のウィンドウが作られます。

```
noctchill-default (tmuxセッション)
├── Window 0: producer     ← プロデューサー（司令塔）
├── Window 1: dashboard    ← 進捗ダッシュボード（watch表示）
├── Window 2: idols        ← 4人のアイドル（4ペイン分割）
│   ├── Pane 2.0  浅倉 透
│   ├── Pane 2.1  樋口 円香
│   ├── Pane 2.2  福丸 小糸
│   └── Pane 2.3  市川 雛菜
└── Window 3: web          ← Webダッシュボードサーバー
```

各ウィンドウ・ペインで **個別のClaude Codeプロセス** が動いており、それぞれ異なるシステムプロンプトが注入されています。つまり「1セッション = 5つのClaude Code」が同時に動く構成です。

ユーザーとの対話窓口はプロデューサー（Window 0）のみ。ユーザーはプロデューサーにタスクを投げ、あとは自動で4人に分配されます。

### Claude Codeをエージェントとして使う発想

このシステムの核心は「**Claude Codeそのものがエージェントの実行基盤**」という発想です。

通常、AIエージェントを作るときは「LLM API + 自前のループ処理 + ツール管理」を実装する必要があります。しかしClaude Codeは、ツール呼び出し・ファイル操作・コード実行を最初から備えたインタラクティブCLIです。これをそのままエージェントの実体として使えば、**インフラのコードをほぼ書かずに**マルチエージェントシステムが成立します。

各エージェントの「個性」はシステムプロンプトで定義されます。`instructions/` 以下に各エージェント用の `.md` ファイルがあり、Claude Codeの起動時に注入します。

```bash
# 例: 樋口円香を起動
claude --system-prompt "$(cat instructions/higuchi.md)"
```

システムプロンプトには以下が含まれます：

- **役割と性格定義**：どんな仕事をするか、どんな口調で話すか
- **タスクの受け取り方**：どのYAMLファイルを読むか
- **報告の方法**：どのファイルに書いて、どこに通知するか
- **スキルの参照先**：必要に応じてどのスキルを使うか

この設計により、エージェントの追加・変更がシステムプロンプトの編集で完結します。

### 通信フロー：イベント駆動とキューファイル

エージェント間の通信は **YAMLファイルのキュー** と **`tmux send-keys`** の組み合わせで実現されています。

```
ユーザー
  │
  │ タスクをWebUIまたはCLIから投入
  ▼
instances/default/queue/task_input.yaml  ← タスク書き込み
  │
  │ tmux send-keys → [TASK] メッセージ
  ▼
プロデューサー（Window 0）
  │
  │ タスクを分析して各アイドルYAMLを作成
  ├─→ queue/tasks/asakura.yaml
  ├─→ queue/tasks/higuchi.yaml
  ├─→ queue/tasks/fukumaru.yaml
  └─→ queue/tasks/ichikawa.yaml
  │
  │ tmux send-keys で各アイドルに [TASK] 通知（並列）
  ▼
4人のアイドル（並列実行）
  │
  ├─→ queue/reports/asakura_report.yaml
  ├─→ queue/reports/higuchi_report.yaml
  ├─→ queue/reports/fukumaru_report.yaml
  └─→ queue/reports/ichikawa_report.yaml
  │
  │ tmux send-keys で [REPORT:name] をプロデューサーに通知
  ▼
プロデューサー（全員分揃ったら集約 → ユーザーへ報告）
```

**エージェントはメッセージを受け取ったときだけ動きます。** ポーリングはしない。

理由はシンプルです。Claude Codeはトークンを消費するLLMです。何もしていない間も「確認」のターンを回し続けると、無駄なAPI呼び出しが発生します。`tmux send-keys` によるイベント通知で「必要なときだけ動く」を実現しています。

#### `tmux send-keys` の2回分割ルール

このシステムで最も重要な実装上の注意点がこのルールです。

```bash
# ❌ これは動かない
tmux send-keys -t noctchill-default:2.1 "[TASK] 確認して" Enter

# ✅ これが正解
tmux send-keys -t noctchill-default:2.1 "[TASK] 確認して"
tmux send-keys -t noctchill-default:2.1 Enter
```

`send-keys` のコマンドライン引数として `Enter` を同時に渡しても、それは文字列として送るだけで改行になりません。Enterキーの入力として機能させるには、別コマンドとして分割する必要があります。これを守らないと、受信側のエージェントがプロンプト待ちのまま固まります。

### Webダッシュボード

Webダッシュボードは `web/server.py` にFlaskで実装されており、以下の機能を提供します。

| 機能 | エンドポイント | 説明 |
|------|--------------|------|
| タスク投入 | `POST /api/task` | Webフォームからタスクを送信 |
| レポート確認 | `GET /api/reports` | 4人の報告をまとめて取得 |
| システム状態 | `GET /api/status` | セッション稼働状況・完了数 |
| 承認操作 | `POST /api/approve-pane` | Claude Codeの許可ダイアログに応答 |
| 許可検出 | `GET /api/pending-approvals` | 応答待ちのペインを一覧取得 |
| エージェントへ送信 | `POST /api/agent/message` | 指定アイドルに直接メッセージを送信 |
| プロデューサーへ送信 | `POST /api/producer/message` | プロデューサーに直接メッセージを送信 |

Claude Codeは操作の前後にユーザーへの確認（`y/n`）を求めることがあります。Webダッシュボードはこの問題を解決するため、`tmux capture-pane` で各ペインの表示内容を取得し、正規表現パターンで許可ダイアログを検出します。

```python
_PROMPT_PATTERNS = [
    re.compile(r"[❯>]\s*(Yes|はい)", re.MULTILINE),
    re.compile(r"\[y/n(/a(/N)?)?\]", re.IGNORECASE),
    re.compile(r"Yes,\s*don.t ask again", re.IGNORECASE),
    # ...
]
```

検出されたペインはダッシュボード上に表示され、ボタン一つで `y/n/a/N` を送信できます。**スマートフォンからでも承認操作が可能**です。

#### ntfy によるモバイルプッシュ通知

`config/ntfy.conf` を設定すると、`watch_notifications.sh` がバックグラウンドで立ち上がり、スマートフォンへのプッシュ通知が届くようになります。

```
# config/ntfy.conf の例（config/ntfy.conf.example を参考に作成）
NTFY_TOPIC=your-topic-name
NTFY_SERVER=https://ntfy.sh
```

通知が飛ぶタイミングは3種類です：

| タイミング | 通知内容 |
|----------|---------|
| タスク完了 | 全員のレポートが揃ったとき（失敗があれば警告） |
| 承認リクエスト | Claude Code が操作の許可を求めているとき |
| コマンド実行確認 | 各アイドルペインで確認プロンプトが検出されたとき |

つまり、「タスクを投げてスマホを置いておくと、完了したら通知が来て、承認が必要なら知らせてくれる」という使い方ができます。

### ディレクトリ構成

```
noctchill-agent/
├── instructions/               # エージェント用役割定義（システムプロンプト）
│   ├── producer.md
│   ├── asakura.md
│   ├── higuchi.md
│   ├── fukumaru.md
│   └── ichikawa.md
├── instances/
│   └── default/
│       └── queue/
│           ├── task_input.yaml      # ユーザー → プロデューサー
│           ├── tasks/               # プロデューサー → 各アイドル
│           │   ├── asakura.yaml
│           │   ├── higuchi.yaml
│           │   ├── fukumaru.yaml
│           │   └── ichikawa.yaml
│           ├── reports/             # 各アイドル → プロデューサー
│           │   ├── asakura_report.yaml
│           │   ├── higuchi_report.yaml
│           │   ├── fukumaru_report.yaml
│           │   └── ichikawa_report.yaml
│           └── approvals/           # 承認リクエスト・レスポンス（オプション）
├── config/
│   └── character_profiles.json     # キャラクタープロファイル
├── commu/                          # 原作コミュ文字起こし（任意）
├── scripts/                        # 起動・セットアップスクリプト
│   ├── start.sh
│   ├── launch_agents.sh
│   ├── compile_instructions.sh
│   └── send_task.sh
├── .claude/skills/                 # Claude Code スキル定義
└── web/                            # Web ダッシュボード（Flask）
```

### タスクとレポートのYAML形式

プロデューサーが書き込むタスク指示：

```yaml
# tasks/asakura.yaml
task_id: "dev_001_asakura"
target: "asakura"
command: "アーキテクチャ判断"
description: |
  新機能の設計方針を判断してほしい。
  A案（シンプルだが拡張性低い）とB案（複雑だが柔軟）、
  どちらがいいか直感で教えて。
deadline: "2026-02-23 23:59:00"
```

エージェントが書き込む完了報告：

```yaml
# reports/asakura_report.yaml
task_id: "dev_001_asakura"
name: "浅倉 透"
status: "完了"
content: |
  A案のほうがいいかな。
  シンプルなほど壊れにくいし、後で変えやすい。
  たぶん、大丈夫だと思う。
timestamp: "2026-02-23 10:30:00"
```

### キャラクタープロファイルとスキルシステム

各エージェントの性格・口調・人間関係は `config/character_profiles.json` に集約されています。

```json
{
  "higuchi": {
    "name": "樋口 円香",
    "口調特徴": ["丁寧だが事務的", "皮肉を交えた言い回し"],
    "禁止表現": ["～だわ", "女性らしい柔らかい語尾"],
    "relationships": {
      "calls": {
        "asakura": "浅倉",
        "fukumaru": "小糸"
      }
    }
  }
}
```

`commu/` ディレクトリに原作コミュの文字起こしを置き、`scripts/compile_instructions.sh` を実行すると、各エージェントのシステムプロンプトに原作のセリフが自動的に組み込まれます。**ファンが口調を育てられる仕組み**です。

スキルシステムも用意されています。`.claude/skills/` 以下に再利用可能なスキルを定義しています。

| スキル名 | 用途 |
|---------|------|
| `report-generation` | 報告 YAML の生成パターン |
| `character-tone` | キャラクター口調の適用ガイド |
| `tmux-comm` | エージェント間通信パターン（2回分割ルールなど） |
| `task-analysis` | タスク分析・分配パターン |
| `file-ops` | ファイル操作のベストプラクティス（キュー読み書きなど） |

共通のロジックをスキルに切り出すことで、各エージェントのシステムプロンプトをシンプルに保ちつつ、必要な知識をオンデマンドで読み込む設計になっています。

---

## セットアップ・使い方

「実際に動かしてみたい」という方向けに、インストールから初回タスク実行まで順を追って説明します。

### 前提条件

以下のツールが必要です。

| ツール | 用途 | インストール方法 |
|-------|------|----------------|
| **tmux** | マルチウィンドウ管理（必須） | `sudo apt-get install tmux` |
| **Claude Code** | AIエージェント本体（必須） | `npm install -g @anthropic-ai/claude-code` |
| **Node.js 18+** | Claude Code の実行環境（必須） | [公式サイト](https://nodejs.org/) または `nvm` |
| **Python 3** | Web ダッシュボード用（任意） | `sudo apt-get install python3 python3-pip` |
| **jq** | JSON 処理（任意） | `sudo apt-get install jq` |

**動作環境**: WSL2 + Ubuntu、Linux、macOS で動作確認しています。

### 1. クローン・セットアップ

```bash
# リポジトリをクローン
git clone https://github.com/your-repo/noctchill-agent.git
cd noctchill-agent

# セットアップスクリプトを実行
bash scripts/setup.sh
```

`setup.sh` は以下を自動で行います：

- 必須ツールの存在確認
- 必要ディレクトリ・ファイルの確認
- `.claude/settings.local.json` に Claude Code の権限設定を生成
- `config/web_token` の生成（Web ダッシュボード認証用）

### 2. tmux セッションを起動する

```bash
bash scripts/start.sh
```

これだけで以下が自動的に立ち上がります：

#### 起動オプション

| オプション | 説明 |
|----------|------|
| `--no-web` | Web ダッシュボードを起動しない |
| `--no-agents` | エージェントを自動起動しない（手動で起動する場合） |
| `--target /path/to/repo` | 作業対象リポジトリを指定（noctchill-agent 本体以外のリポジトリで作業させる場合） |
| `--instance <name>` | インスタンス名を指定（複数インスタンスの同時起動が可能） |

たとえば、別のプロジェクトで使いたい場合はこう起動します：

```bash
# 対象リポジトリを指定して起動
bash /path/to/noctchill-agent/scripts/start.sh --target /path/to/my-project

# 複数インスタンスを同時起動する場合
bash scripts/start.sh --instance alpha
bash scripts/start.sh --instance beta
```

```
noctchill-default セッション
├── Window 0: producer    ← プロデューサー（あなたが操作する画面）
├── Window 1: dashboard   ← 進捗ダッシュボード（2秒ごとに自動更新）
├── Window 2: idols       ← 4人のアイドル（4ペイン分割）
│   ├── Pane 0: 浅倉 透
│   ├── Pane 1: 樋口 円香
│   ├── Pane 2: 福丸 小糸
│   └── Pane 3: 市川 雛菜
└── Window 3: web         ← Web ダッシュボードサーバー
```

### 3. タスクを投げる

#### 方法 1: send_task.sh スクリプトを使う（推奨）

```bash
# エディタが開くのでタスクを記入して保存
bash scripts/send_task.sh
```

#### 方法 2: YAML ファイルを直接書いてから通知する

```bash
# ① タスクファイルを書く
cat > instances/default/queue/task_input.yaml << 'EOF'
task_id: "test_001"
command: "テスト実行"
description: |
  test_output/ フォルダに以下を作成してください：
  1. 各自の担当範囲でテストファイルを作る
  2. 簡単な動作確認を行う
  3. 結果を報告する
priority: "normal"
EOF

# ② プロデューサー（Window 0）に [TASK] を送信
tmux send-keys -t noctchill-default:0 "[TASK] 新しいタスクが届きました。instances/default/queue/task_input.yaml を確認してください。"
tmux send-keys -t noctchill-default:0 Enter
```

#### task_input.yaml のフォーマット

```yaml
task_id: "一意なID（例: dev_001）"
command: "タスクの概要（一行で）"
description: |
  タスクの詳細説明。
  具体的な指示を書いてください。
priority: "normal"   # high / normal / low
deadline: ""         # 任意。例: "2026-02-28 18:00:00"
notes: ""            # 補足・備考
```

> **ポイント**: `description` に具体的な指示を書くほど、プロデューサーが適切に4人に振り分けやすくなります。

### 4. 実行の様子を確認する

**Window 1**（`Ctrl+B, 1` で切り替え）で進捗がリアルタイム確認できます。または Web ダッシュボード（`http://localhost:5000`）でもブラウザから確認できます。

各アイドルの作業結果は `reports/` フォルダに書き込まれます：

```bash
# 全員の報告を一覧表示
ls -la instances/default/queue/reports/

# 特定の報告を確認
cat instances/default/queue/reports/higuchi_report.yaml
```

### よくあるトラブルと対処法

#### エージェントが返答しない

```bash
# エージェントを手動で再起動
bash scripts/launch_agents.sh
```

#### tmux セッションに接続できない

```bash
# 実行中のセッション一覧を確認
tmux list-sessions

# セッションに接続
tmux attach-session -t noctchill-default
```

#### Python / Flask がない（Web ダッシュボードが起動しない）

```bash
pip install flask pyyaml
```

> Web ダッシュボードを使わない場合：`bash scripts/start.sh --no-web`

#### tmux ペインの操作方法

```
Ctrl+B, 0    # Window 0（プロデューサー）へ切り替え
Ctrl+B, 1    # Window 1（ダッシュボード）へ切り替え
Ctrl+B, 2    # Window 2（アイドル）へ切り替え
Ctrl+B, ↑↓←→ # ペイン間を移動（Window 2 内）
Ctrl+B, d    # セッションをデタッチ（バックグラウンドで継続）
```

一度動かしてみると、「あ、本当に並列で動いてる」というのが画面で確認できます。4人がそれぞれ別のことをやっているのが tmux のペインで見えるのは、なかなか面白い体験です。

---

## 設計思想と技術的判断

### なぜこの設計を選んだか

#### イベント駆動 vs ポーリング

ポーリングはしない。

理由はシンプルで、何もないときにトークンを消費し続けるのは無駄だから。エージェントが数秒おきにファイルをチェックし続けていたら、何もしていない間もコストが発生する。

Claude Code のセッションはメッセージを受け取ったときだけ動く。それを活かして、tmux send-keys で直接メッセージを送ることをトリガーにした。エージェントは呼ばれたときだけ動く。それで十分。

#### ファイルベースのメッセージパッシング

エージェント間の通信に YAML ファイルを使っている。理由は3つ。

**シンプル**: ファイルの読み書きだけで済む。余計な依存関係がない。

**デバッグしやすい**: 中身を直接見られる。何かおかしいとき、ファイルを開けば状態がすぐわかる。

**結合度が低い**: エージェントは他のエージェントを知らなくていい。自分のタスクファイルを読んで、自分のレポートに書く。それだけ。

#### オーケストレーターの分離

プロデューサーは実行タスクをしない。コーディネーションだけ。

「誰に何を頼むか」を考えるのがプロデューサーの仕事で、「実際に何かをする」のは各エージェントの仕事。これを混ぜると、プロデューサーが何でも屋になって複雑になる。

### シンプルさを保つことへのこだわり

このシステムの構成は「tmux + YAML + bash」だけ。データベースも API サーバーもメッセージキューも使っていない。

なぜかというと、シンプルなほど壊れにくいから。

複雑なインフラを導入すると、それ自体が障害点になる。Redis が落ちた、API サーバーが応答しない、キューが詰まった——そういう問題が発生すると、デバッグの対象がシステム本体ではなくインフラになってしまう。

**トレードオフは正直にある。**

スケーラビリティは高くない。エージェントが10人、20人に増えたとき、tmux のペイン管理やファイルの命名規則が煩雑になる。同時書き込みの競合も考慮が必要になってくる。

でも今のスケール（4エージェント）では十分で、「動くものを手早く作れる」「問題が起きたときすぐ追える」というメリットが勝っている。

複雑にするのはいつでもできる。シンプルに戻すのは難しい。

---

## まとめ

Claude Code を複数組み合わせることで、「役割が明確に分かれたチーム」が作れた。

技術的なポイントをまとめると：

- **イベント駆動**：tmux send-keys を受け取ったときだけ動く。ポーリングはしない
- **ファイルベース通信**：YAML ファイルがエージェント間のメッセージバス。シンプルで見える
- **責任分離**：プロデューサーはコーディネーション専任。実行は各エージェントに委譲
- **tmux 並列実行**：5つの Claude Code が同時に動くのを画面で確認できる
- **キャラクター設定をシステムプロンプトに**：個性が自然に役割になる

面白かったのは、「キャラクターの個性」と「エージェントの役割」が思った以上に自然にマッチしたこと。透のマイペースさは「シンプルな判断」に向いていて、円香のシニカルさは「問題点の指摘」に向いている。

正直に言うと、このシステムを作る中で一番嬉しかった瞬間は、「完成したこと」じゃなくて、**4人のAIが本当に別々のことをやっているのを、画面で見た瞬間**でした。

透はゆっくり、でも迷いなく。円香は速くて鋭い。小糸は着実に。雛菜は楽しそうに。

……なんか、本物のノクチルみたいだった。

### 今後やってみたいこと

- **コミュデータの拡充**：原作コミュの文字起こしをもっと追加して、各キャラクターの「らしさ」を育てたい
- **他ユニットへの展開**：ノクチル以外のシャニマスユニットバージョンも作れるはず
- **タスク依存関係の管理**：今は並列・独立だけど、「透の判断が出てから円香がレビュー」みたいな依存関係も扱えるようにしたい
- **Web UIの強化**：エージェントごとのログ表示やリアルタイムの進捗ストリーミングなど、ダッシュボードをもっとリッチにしたい（スマホからの承認・タスク投入は実現済み）

ソースは公開しています。シャニマスが好きな人は、ぜひ自分のコミュデータを追加してみてください。透のセリフ、円香のセリフを積み上げていくうちに、AIが「なんかほんとっぽい」動き方をするようになっていきます。

「好きなものを作る」って、純粋に楽しい。

---

## 参考

- [Claude Code 公式ドキュメント](https://docs.anthropic.com/ja/docs/claude-code)
- [マルチエージェントシステム（Anthropic 公式解説）](https://www.anthropic.com/research/building-effective-agents)
- [アイドルマスター シャイニーカラーズ 公式サイト](https://idolmaster-official.jp/lp/shinycolors/)

---

*このシステムはファンメイドのプロジェクトです。アイドルマスター シャイニーカラーズはバンダイナムコエンターテインメントの作品です。*
