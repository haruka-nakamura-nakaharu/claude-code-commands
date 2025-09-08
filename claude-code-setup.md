# Claude Code カスタムコマンド設定

## backup & restore コマンド

### セットアップ手順

1. `.claude/commands/` ディレクトリを作成
```bash
mkdir -p ~/.claude/commands
```

2. backup.md と restore.md をコピー
```bash
cp .claude/commands/backup.md ~/.claude/commands/
cp .claude/commands/restore.md ~/.claude/commands/
```

### 使用方法

#### バックアップ
- `/backup` - 一覧表示と使い方確認
- `/backup new` - 新規作成
- `/backup update 1` - 1番目のファイルを上書き

#### リストア
- `/restore` - 一覧表示
- `/restore 1` - 最新のバックアップを復元

### 仕組み

- バックアップ先: `~/claude-backups/`
- ファイル形式: `YYYYMMDD_HHMMSS_説明.txt`
- 手動でCtrl+Rで会話をコピーして保存

## Git管理

このディレクトリの`.claude/commands/`フォルダをGitで管理することで、
設定を複数環境で共有できます。