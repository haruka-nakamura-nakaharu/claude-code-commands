# Claude Code カスタムコマンド

Claude Code用のカスタムコマンド設定です。

## 含まれるコマンド

- **backup** - 会話をバックアップ
- **restore** - バックアップを復元

## セットアップ

1. このリポジトリをクローン
```bash
git clone <repository-url>
cd claude-code-commands
```

2. コマンドファイルをホームディレクトリにコピー
```bash
mkdir -p ~/.claude/commands
cp .claude/commands/*.md ~/.claude/commands/
```

3. バックアップディレクトリを作成
```bash
mkdir -p ~/claude-backups
```

## 使用方法

### バックアップ
- `/backup` - 一覧表示と使い方確認
- `/backup new` - 新規作成
- `/backup update 1` - 1番目のファイルを上書き

### リストア
- `/restore` - 一覧表示
- `/restore 1` - 最新のバックアップを復元

## ファイル構成

```
.claude/
└── commands/
    ├── backup.md    # バックアップコマンド
    └── restore.md   # リストアコマンド
```

詳細は `claude-code-setup.md` を参照してください。