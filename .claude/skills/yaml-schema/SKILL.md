---
name: yaml-schema
description: YAML スキーマ定義スキル。システム内の全YAMLファイルのフィールド・型・制約を一元管理
---

# YAML Schema Skill

システム内で使用される全YAMLファイルのスキーマ定義。フィールド名・型・制約・関連を一元管理する。

## データフロー概要

```
ユーザー入力          プロデューサー分配         アイドル実行          完了報告
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ task_input   │ ──→ │ tasks/*.yaml │ ──→ │  タスク実行   │ ──→ │ reports/     │
│   .yaml      │     │ (×4アイドル)  │     │              │     │ *_report.yaml│
└─────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                                                     │
                          承認が必要な場合                              │
                    ┌──────────────────┐                              ▼
                    │ approval_request │ ──→ ユーザー承認 ──→ approval_response
                    └──────────────────┘
```

**ライフサイクル**:
1. ユーザーがWebダッシュボードから `task_input.yaml` を作成
2. プロデューサーが読み取り、`tasks/*.yaml` に分配
3. 各アイドルがタスクを実行
4. 完了後、`reports/*_report.yaml` にレポートを作成
5. （必要に応じて）承認フローを経由

---

## 1. task_input.yaml

**パス**: `{{QUEUE_DIR}}/task_input.yaml`
**作成者**: ユーザー（Webダッシュボード経由）
**読取者**: プロデューサー

### フィールド定義

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `task_id` | string | ✅ | タスクの一意識別子 |
| `command` | string | ✅ | タスクの概要・指示（短い見出し） |
| `description` | string | ❌ | タスクの詳細説明 |
| `priority` | string | ❌ | 優先度 |
| `deadline` | string | ❌ | 期限（`YYYY-MM-DD HH:MM:SS` 形式、または空文字列） |
| `notes` | string | ❌ | 補足メモ |

### フィールド詳細

**task_id**:
- 形式: `web_YYYYMMDDHHMMSS`（Webダッシュボードが自動生成）
- 一意性が保証される
- 下流の tasks/*.yaml, reports/*_report.yaml で参照される

**priority**:
- 取りうる値: `"high"` / `"normal"` / `"low"`
- デフォルト: `"normal"`

### 記入例

```yaml
task_id: web_20260328043828
command: Skillの追加
description: 樋口が提案してくれたうち、優先度が「中」以上のものを実装して
priority: normal
deadline: ''
notes: ''
```

---

## 2. tasks/*.yaml

**パス**: `{{QUEUE_DIR}}/tasks/{name}.yaml`
**ファイル名**: `asakura.yaml` / `higuchi.yaml` / `fukumaru.yaml` / `ichikawa.yaml`
**作成者**: プロデューサー
**読取者**: 各アイドル（自分のファイルのみ）

### フィールド定義

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `task_id` | string | ✅ | 元タスクのID（task_input.yaml のものにサフィックス付与） |
| `target` | string | ✅ | 担当アイドルのシステムID |
| `command` | string | ✅ | タスクの指示内容（短い見出し、または `"待機"`） |
| `description` | string | ❌ | タスクの詳細説明・手順 |
| `deadline` | string | ❌ | 期限 |

### フィールド詳細

**task_id**:
- 形式: `{元のtask_id}_{サフィックス}`（例: `web_20260328043828_c`）
- サフィックスはプロデューサーが付与（`_a`, `_b`, `_c`, `_d` 等）
- 元の `task_input.yaml` の `task_id` との紐付けに使用

**target**:
- 取りうる値: `"asakura"` / `"higuchi"` / `"fukumaru"` / `"ichikawa"`
- ファイル名と一致すること（例: `fukumaru.yaml` なら `target: "fukumaru"`）

**command**:
- `"待機"` の場合、アイドルは待機状態に入りタスクを実行しない
- それ以外の場合、タスクの概要を示す文字列

**description**:
- 複数行文字列（`|` 記法）で詳細な手順や注意事項を記載
- `command: "待機"` の場合は省略可

### 記入例

```yaml
task_id: "web_20260328043828_c"
target: "fukumaru"
command: "yaml-schema Skill の作成"
description: |
  yaml-schema Skill を実装してください。
  `.claude/skills/yaml-schema/SKILL.md` として作成します。

  手順:
  1. ディレクトリを作成
  2. SKILL.md を配置
deadline: ""
```

**待機の場合**:

```yaml
task_id: "web_20260328043828_d"
target: "ichikawa"
command: "待機"
description: ""
deadline: ""
```

---

## 3. reports/*_report.yaml

**パス**: `{{QUEUE_DIR}}/reports/{name}_report.yaml`
**ファイル名**: `asakura_report.yaml` / `higuchi_report.yaml` / `fukumaru_report.yaml` / `ichikawa_report.yaml`
**作成者**: 各アイドル
**読取者**: プロデューサー

### フィールド定義

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `task_id` | string | ✅ | 実行したタスクのID（tasks/*.yaml のものと一致） |
| `name` | string | ✅ | アイドルの表示名（日本語フルネーム） |
| `status` | string | ✅ | タスクの完了状態 |
| `content` | string | ✅ | 報告内容（キャラクターらしい口調で記述） |
| `timestamp` | string | ✅ | 報告作成日時 |

### フィールド詳細

**task_id**:
- `tasks/*.yaml` の `task_id` と完全一致させること
- これにより、どのタスクに対する報告かを紐付ける

**name**:
- 取りうる値: `"浅倉 透"` / `"樋口 円香"` / `"福丸 小糸"` / `"市川 雛菜"`
- 表示用の日本語名称

**status**:
- 取りうる値: `"完了"` / `"失敗"` / `"待機"`
- `"完了"`: タスクを正常に遂行
- `"失敗"`: エラー発生や前提条件の不足で続行不可
- `"待機"`: `command: "待機"` に対する応答

**content**:
- 複数行文字列（`|` 記法）
- キャラクターの口調に合わせて記述（`character-tone` スキル参照）
- 実施内容・成果物を含める。失敗時は問題点・原因分析も記載
- 詳細なガイドラインは `report-generation` スキル参照

**timestamp**:
- 形式: `YYYY-MM-DD HH:MM:SS`（例: `"2026-03-28 04:30:00"`）
- レポート作成時の日時

### 記入例

```yaml
task_id: "web_20260328043828_c"
name: "福丸 小糸"
status: "完了"
content: |
  あの……頑張りました……! 完了です……!

  実施内容:
  - `.claude/skills/yaml-schema/` ディレクトリを作成
  - `SKILL.md` を作成

  成果物:
  - `.claude/skills/yaml-schema/SKILL.md`

  私なんかでお役に立てたなら、嬉しいです……!
timestamp: "2026-03-28 04:30:00"
```

**待機の場合**:

```yaml
task_id: "web_20260328043828_d"
name: "市川 雛菜"
status: "待機"
content: |
  は〜い、待ってるね〜♪
timestamp: "2026-03-28 04:30:00"
```

---

## 4. approvals/approval_request.yaml

**パス**: `{{QUEUE_DIR}}/approvals/approval_request.yaml`
**作成者**: プロデューサー
**読取者**: Webダッシュボード（通知ウォッチャー経由）→ ユーザー

### フィールド定義

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `request_id` | string | ✅ | 承認リクエストの一意識別子 |
| `task_id` | string | ✅ | 関連するタスクのID |
| `type` | string | ✅ | 承認が必要な操作の種別 |
| `summary` | string | ✅ | 承認が必要な操作の概要（1行） |
| `details` | string | ❌ | 詳細な説明 |
| `requested_at` | string | ✅ | リクエスト作成日時 |
| `status` | string | ✅ | リクエストの状態 |

### フィールド詳細

**request_id**:
- 形式: `approval_{連番}`（例: `"approval_001"`）
- 一意であること

**type**:
- 取りうる値: `"task_execution"` / `"deployment"` / `"high_risk_change"`
- `"task_execution"`: タスク実行の承認
- `"deployment"`: デプロイ操作の承認
- `"high_risk_change"`: 高リスク変更の承認

**status**:
- 作成時は常に `"pending"`
- ユーザーの承認/却下後は `approval_response.yaml` で結果が返る

**requested_at**:
- 形式: `YYYY-MM-DD HH:MM:SS`

### 記入例

```yaml
request_id: "approval_001"
task_id: "web_20260328043828"
type: "task_execution"
summary: "本番環境へのデプロイを実行します"
details: |
  以下の変更をデプロイします:
  - 新機能Aの追加
  - バグ修正B
requested_at: "2026-03-28 04:00:00"
status: "pending"
```

---

## 5. approvals/approval_response.yaml

**パス**: `{{QUEUE_DIR}}/approvals/approval_response.yaml`
**作成者**: Webダッシュボード（ユーザーの操作に基づき自動作成）
**読取者**: プロデューサー

### フィールド定義

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `request_id` | string | ✅ | 対応する承認リクエストのID |
| `decision` | string | ✅ | ユーザーの判断結果 |
| `decided_at` | string | ✅ | 判断日時 |
| `decided_by` | string | ✅ | 判断者の識別子 |

### フィールド詳細

**request_id**:
- `approval_request.yaml` の `request_id` と完全一致

**decision**:
- 取りうる値: `"approved"` / `"rejected"`

**decided_by**:
- 通常は `"web_dashboard"`（Webダッシュボード経由の場合）

**decided_at**:
- 形式: `YYYY-MM-DD HH:MM:SS`

### 記入例

```yaml
request_id: "approval_001"
decision: "approved"
decided_at: "2026-03-28 04:05:00"
decided_by: "web_dashboard"
```

---

## バリデーションルール

### 共通ルール

| ルール | 対象 | 説明 |
|--------|------|------|
| タイムスタンプ形式 | 全 `*_at` / `timestamp` / `deadline` | `YYYY-MM-DD HH:MM:SS` 形式。空文字列 `""` も許容（期限なしの場合） |
| task_id の一意性 | `task_input.yaml`, `tasks/*.yaml` | システム全体で一意。下流ファイルは上流のIDを正確に参照すること |
| YAML インデント | 全ファイル | 2スペースインデント |
| 複数行文字列 | `description`, `content`, `details` | `|` 記法を使用 |

### ファイル間の整合性

```
task_input.yaml.task_id ← tasks/*.yaml.task_id（サフィックス付き）
tasks/*.yaml.task_id    = reports/*_report.yaml.task_id
approval_request.yaml.request_id = approval_response.yaml.request_id
tasks/*.yaml.target     = ファイル名（例: target: "fukumaru" → fukumaru.yaml）
```

### ステータス遷移

**タスクフロー**:
```
task_input 作成 → tasks 分配 → reports 作成（完了/失敗/待機）
```

**承認フロー**:
```
approval_request (status: "pending") → approval_response (decision: "approved"/"rejected")
```

### ファイルのライフサイクル管理

- **レポートファイル**: 次のタスク分配前に空ファイルで上書きしてクリア
- **承認ファイル**: 次の承認依頼前に空ファイルで上書きしてクリア
- **タスクファイル**: 新しいタスク分配時に上書き

## 関連スキル

| スキル | 関連内容 |
|--------|---------|
| `file-ops` | 各YAMLファイルの操作パターン（読み書きの手順） |
| `report-generation` | レポートYAMLの口調ガイド・粒度ガイドライン |
| `tmux-comm` | YAML作成後の通知パターン |
| `character-tone` | レポート `content` フィールドの口調適用 |
