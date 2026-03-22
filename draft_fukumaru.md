# セットアップ・使い方

> このセクションは **zenn_article.md** の「セットアップ・使い方」パートとして執筆した原稿です。
> アーキテクチャ・実装詳細・設計思想のセクションは別途 zenn_article.md にあります。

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
| **jq** | JSON 処理（任意・コミュ分析に使用） | `sudo apt-get install jq` |
| **inotify-tools** | ntfy 通知ウォッチャー用（任意） | `sudo apt-get install inotify-tools` |

**動作環境**: WSL2 + Ubuntu、Linux、macOS で動作確認しています。

---

### 1. クローン・セットアップ

```bash
# リポジトリをクローン
git clone https://github.com/your-repo/noctchill-agent.git
cd noctchill-agent

# セットアップスクリプトを実行
bash scripts/setup.sh
```

`setup.sh` は以下を自動で行います：

- 必須ツール（tmux, Claude Code, Python3 など）の存在確認
- 必要ディレクトリ・ファイルの確認
- `.claude/settings.local.json` に Claude Code の権限設定を生成
- `config/ntfy.conf` の初期化（プッシュ通知設定ファイル）
- `config/web_token` の生成（Web ダッシュボード認証用）

実行例：

```
ノクチル マルチエージェント開発システム
セットアップを開始します...

必須ツールの確認中...
[OK] tmux
[OK] Claude Code
[OK] python3
[OK] flask
...
セットアップ完了！
```

> **補足**: 途中で `[WARN]` が出たツールは任意です。ntfy 通知・Web ダッシュボードを使わないなら無視して構いません。

---

### 2. tmux セッションを起動する

セットアップが完了したら、セッションを起動します。

```bash
# noctchill-agent ディレクトリで起動
bash scripts/start.sh
```

これだけで以下が自動的に立ち上がります：

```
noctchill-default セッション
├── Window 0: producer    ← プロデューサー Claude Code（あなたが操作する画面）
├── Window 1: dashboard   ← 進捗ダッシュボード（2秒ごとに自動更新）
├── Window 2: idols       ← 4人のアイドル（4ペイン分割）
│   ├── Pane 0: 浅倉 透
│   ├── Pane 1: 樋口 円香
│   ├── Pane 2: 福丸 小糸
│   └── Pane 3: 市川 雛菜
└── Window 3: web         ← Web ダッシュボードサーバー（Python）
```

> **別のリポジトリで使いたい場合**:
> 対象プロジェクトのディレクトリで `start.sh` を呼び出してください。エージェントはそのディレクトリで作業します。
>
> ```bash
> cd /path/to/your/project
> bash /path/to/noctchill-agent/scripts/start.sh
> ```

#### 初回起動時の注意点

初回は Claude Code の認証が必要な場合があります。各ペインで Anthropic アカウントへのログインが求められたら、指示に従って認証してください。

```bash
# 認証確認（Claude Code が使えるか確認）
claude --version
```

---

### 3. タスクを投げる

起動が完了したら、実際にタスクを送ってみましょう。

#### 方法 1: send_task.sh スクリプトを使う（推奨）

別のターミナルから以下を実行：

```bash
# エディタが開くのでタスクを記入して保存
bash scripts/send_task.sh
```

または YAML ファイルを直接指定：

```bash
bash scripts/send_task.sh my_task.yaml
```

#### 方法 2: task_input.yaml を直接書いてから通知する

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
  複数行 OK。
priority: "normal"   # high / normal / low
deadline: ""         # 任意。例: "2026-02-28 18:00:00"
notes: ""            # 補足・備考
```

> **ポイント**: `description` に具体的な指示を書くほど、プロデューサーが適切に4人に振り分けやすくなります。「何を作ってほしいか」「どこにアウトプットするか」を明記しましょう。

---

### 4. 実行の様子を確認する

タスクが送られると、自動的に以下の流れで処理されます：

```
[TASK] を受信
    ↓
プロデューサーが task_input.yaml を読む
    ↓
各アイドル用の tasks/*.yaml を生成
    ↓
4つのペインに [TASK] を送信（並列起動）
    ↓
各アイドルがタスク実行
    ↓
reports/*_report.yaml に報告を書き込む
    ↓
プロデューサーに [REPORT:名前] を送信
    ↓
プロデューサーが集約・ダッシュボード更新・あなたへ報告
```

#### ダッシュボードで確認する

**Window 1**（`Ctrl+B, 1` で切り替え）で進捗がリアルタイム確認できます：

```
Ctrl+B, 1    # Window 1 (dashboard) へ切り替え
```

または手動で確認：

```bash
cat instances/default/status/dashboard.md
```

#### 報告ファイルで確認する

各アイドルの作業結果は `reports/` フォルダに書き込まれます：

```bash
# 全員の報告を一覧表示
ls -la instances/default/queue/reports/

# 特定の報告を確認
cat instances/default/queue/reports/fukumaru_report.yaml
```

報告ファイルの例：

```yaml
task_id: "test_001"
name: "福丸 小糸"
status: "完了"
content: |
  丁寧に確認しました……!
  test_output/ にテストファイルを作成しました。
  大丈夫だと思います……!
timestamp: "2026-02-23 12:00:00"
```

#### Web ダッシュボードで確認する

ブラウザから `http://localhost:5000` にアクセスすると、Web UI でも確認できます。

```bash
# 手動で Web ダッシュボードを起動（start.sh 経由なら自動起動）
bash scripts/start_web.sh
```

スマートフォンからも操作可能です（同一ネットワーク内、または Tailscale 経由）。

---

### 5. 設定のカスタマイズ

#### 各アイドルの役割・口調を変える

`instructions/` フォルダの Markdown ファイルが各エージェントのシステムプロンプトです：

```
instructions/
├── producer.md    # プロデューサーの役割定義
├── asakura.md     # 浅倉 透の役割・口調
├── higuchi.md     # 樋口 円香の役割・口調
├── fukumaru.md    # 福丸 小糸の役割・口調
└── ichikawa.md    # 市川 雛菜の役割・口調
```

このファイルを直接編集することで、各エージェントの役割・得意分野・話し方を変えられます。

#### 原作コミュデータを追加して口調を育てる

`commu/` フォルダに原作コミュの文字起こしを置くと、エージェントの口調が原作に近づきます：

```bash
# 例: 透のコミュを追加
echo '透「うん、いいんじゃない」' > commu/asakura/001_my_commu.txt

# コンパイルして instructions に反映
bash scripts/compile_instructions.sh
```

#### プッシュ通知を設定する（ntfy）

`config/ntfy.conf` を編集するとスマートフォンに通知が届きます：

```bash
# config/ntfy.conf を編集
NTFY_URL="https://ntfy.sh"
NTFY_TOPIC="your-unique-topic-name"   # ← ユニークな文字列を設定
NTFY_TOKEN=""                          # 認証トークン（任意）
DASHBOARD_URL="http://your-host:5000"  # Web ダッシュボードの URL
```

スマートフォンに [ntfy アプリ](https://ntfy.sh) をインストールして、同じ `NTFY_TOPIC` を登録すると、タスク完了時に通知が届きます。

#### 別のリポジトリをターゲットにする

noctchill-agent を「別プロジェクトの開発チーム」として使えます：

```bash
# 対象プロジェクトのディレクトリで起動するだけ
cd /path/to/your/project
bash /path/to/noctchill-agent/scripts/start.sh

# インスタンス名を指定することもできる
bash /path/to/noctchill-agent/scripts/start.sh --instance myproject
```

インスタンスごとに独立したキュー・ダッシュボードが生成されるので、複数プロジェクトを並行して管理できます。

---

### よくあるトラブルと対処法

#### エージェントが返答しない

```bash
# Claude Code が正しくインストールされているか確認
which claude
claude --version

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

#### ファイル権限エラー

```bash
# スクリプトに実行権限を付与
chmod +x scripts/*.sh
```

#### Python / Flask がない（Web ダッシュボードが起動しない）

```bash
# 必要なパッケージをインストール
pip install flask pyyaml
```

> **Web ダッシュボードを使わない場合**: `start.sh` に `--no-web` オプションをつけることで省略できます。
>
> ```bash
> bash scripts/start.sh --no-web
> ```

#### tmux ペインの操作方法

```bash
Ctrl+B, 0    # Window 0（プロデューサー）へ切り替え
Ctrl+B, 1    # Window 1（ダッシュボード）へ切り替え
Ctrl+B, 2    # Window 2（アイドル）へ切り替え
Ctrl+B, ↑↓←→ # ペイン間を移動（Window 2 内）
Ctrl+B, d    # セッションをデタッチ（バックグラウンドで継続）
```

---

> **一度動かしてみると、「あ、本当に並列で動いてる」というのが画面で確認できます。**
> 4人がそれぞれ別のことをやっているのが tmux のペインで見えるのは、なかなか面白い体験です。
