---
description: "バックアップファイルを選択して復元します"
---

# 📚 バックアップ復元

## 📋 利用可能なバックアップ

!ls ~/claude-backups/*.txt | grep -v temp_ | sort -r

**使用方法:**
- `/restore` - 一覧表示
- `/restore 1` - 最新のバックアップを復元
- `/restore 2` - 2番目のバックアップを復元

引数が指定された場合、該当するファイルの内容を表示します。

引数: `$ARGUMENTS`