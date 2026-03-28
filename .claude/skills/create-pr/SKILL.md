---
name: create-pr
description: PR作成スキル。ブランチ作成からgh pr createまでの手順、フォーマット、ベストプラクティス
---

# Create PR Skill

ブランチ作成からPull Request作成までの標準手順。

## 前提条件

- `git` がインストール済みであること
- `gh` (GitHub CLI) がインストール・認証済みであること
- リモートリポジトリが設定済みであること

## PR作成の全体フロー

```
1. ベースブランチの確認
2. 新規ブランチ作成
3. 変更のステージング
4. コミット作成
5. リモートへプッシュ
6. gh pr create でPR作成
7. PR URLの確認
```

## 手順詳細

### 1. ベースブランチの確認

```bash
# デフォルトブランチを確認
gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'

# 現在のブランチを確認
git branch --show-current

# リモートの最新状態を取得
git fetch origin
```

**注意**: PRのベースブランチは通常 `main` または `master`。タスクで指定がある場合はそちらを使用。

### 2. 新規ブランチ作成

```bash
# ベースブランチから新規ブランチを作成
git checkout -b <branch-name>
```

**ブランチ命名規則**:

| 種別 | プレフィックス | 例 |
|------|-------------|-----|
| 新機能 | `feature/` | `feature/add-login` |
| バグ修正 | `fix/` | `fix/null-pointer` |
| ドキュメント | `docs/` | `docs/update-readme` |
| リファクタリング | `refactor/` | `refactor/cleanup-utils` |
| 設定・CI | `chore/` | `chore/update-ci` |

### 3. 変更のステージング

```bash
# 特定のファイルをステージ（推奨）
git add file1.md file2.ts src/component.tsx

# 変更内容の確認
git diff --cached --stat
```

**⚠ ステージング時の注意**:
- `git add .` や `git add -A` は避ける（意図しないファイルが含まれるリスク）
- 秘密情報を含むファイル（`.env`, `credentials.json` 等）は絶対にステージしない
- タスクの対象ファイルのみをステージする

### 4. コミット作成

```bash
git commit -m "$(cat <<'EOF'
コミットメッセージの1行目（概要）

詳細な説明（必要に応じて）

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

**コミットメッセージのガイドライン**:

- **1行目**: 変更の概要（50文字以内が理想）
- **2行目**: 空行
- **3行目以降**: 詳細な説明（必要に応じて）
- **最終行**: Co-Authored-By（Claude Codeで作業した場合）

**1行目の書き方**:

| 変更内容 | プレフィックス例 |
|---------|---------------|
| 新規追加 | `〇〇を追加` / `Add ...` |
| 既存機能改善 | `〇〇を改善` / `Update ...` |
| バグ修正 | `〇〇を修正` / `Fix ...` |
| リファクタリング | `〇〇をリファクタ` / `Refactor ...` |
| 削除 | `〇〇を削除` / `Remove ...` |

### 5. リモートへプッシュ

```bash
# 新規ブランチをリモートにプッシュ（-u でトラッキング設定）
git push -u origin <branch-name>
```

### 6. gh pr create でPR作成

```bash
gh pr create --title "PRタイトル" --body "$(cat <<'EOF'
## Summary
- 変更内容のサマリー1
- 変更内容のサマリー2

## Test plan
- [ ] テスト項目1
- [ ] テスト項目2

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

## PRタイトル・本文テンプレート

### PRタイトル

- 70文字以内
- 変更内容を簡潔に表現
- 詳細はタイトルではなく本文に記載

### PR本文フォーマット

```markdown
## Summary
- 変更概要を箇条書き（1〜3行）
- なぜこの変更が必要かを簡潔に

## Changes
- 具体的な変更内容
- 追加・変更・削除したファイルやコンポーネント

## Test plan
- [ ] テスト方法・確認手順

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

### PR本文（軽微な変更の場合）

```markdown
## Summary
- 変更内容を1行で

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

## gh pr create の主要オプション

| オプション | 説明 | 例 |
|-----------|------|-----|
| `--title` | PRタイトル | `--title "機能Aを追加"` |
| `--body` | PR本文 | `--body "## Summary\n..."` |
| `--base` | ベースブランチ指定 | `--base develop` |
| `--draft` | ドラフトPRとして作成 | `--draft` |
| `--label` | ラベル付与 | `--label "bug,urgent"` |
| `--reviewer` | レビュワー指定 | `--reviewer "user1,user2"` |
| `--assignee` | 担当者指定 | `--assignee "@me"` |

**ベースブランチ省略時**: デフォルトブランチ（通常 `main`）が自動で選択される。

## エラーハンドリング

### 認証エラー

```bash
# gh の認証状態を確認
gh auth status

# 再認証が必要な場合
gh auth login
```

エラー例: `gh: Not logged in to any GitHub hosts.`
→ レポートに「gh CLIの認証が必要です」と報告し、status: "失敗" で終了。

### プッシュ時のコンフリクト

```bash
# リモートの変更を取り込む
git fetch origin
git rebase origin/<base-branch>

# コンフリクト解消後
git add <resolved-files>
git rebase --continue
git push -u origin <branch-name>
```

エラー例: `! [rejected] ... (non-fast-forward)`
→ rebase で解消を試みる。解消困難な場合はレポートで報告。

### ブランチ名の重複

```bash
# 既存ブランチ一覧を確認
git branch -a | grep <branch-name>
```

エラー例: `fatal: A branch named 'feature/xxx' already exists.`
→ 別の名前を使用するか、既存ブランチの状態を確認。

### リモートリポジトリの問題

```bash
# リモート設定を確認
git remote -v
```

エラー例: `fatal: 'origin' does not appear to be a git repository`
→ レポートで「リモートリポジトリが設定されていません」と報告。

## ベストプラクティス

1. **PRの粒度を適切に**
   - 1つのPRで1つの目的に集中
   - 関連しない変更は別PRに分離
   - 差分が大きすぎる場合は分割を検討

2. **ステージング前に差分を確認**
   - `git diff` で変更内容を確認
   - `git diff --cached --stat` でステージ済みファイルを確認
   - タスクの対象外ファイルが含まれていないか確認

3. **コミットメッセージは明確に**
   - 「何を変更したか」ではなく「なぜ変更したか」を重視
   - HEREDOCを使ってフォーマットを守る

4. **PR作成後の確認**
   - `gh pr view` でPRの状態を確認
   - PR URLをレポートに含める

5. **ドラフトPRの活用**
   - レビュー前の作業中PRには `--draft` を使用
   - 準備完了後に `gh pr ready` で正式PRに変更

6. **秘密情報の取り扱い**
   - `.env`, `credentials.json`, APIキー等を絶対にコミットしない
   - ステージ前に `git diff` で内容を確認
