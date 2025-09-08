---
description: "新規作成または上書きでバックアップします"
---

# 💾 会話バックアップ

!mkdir -p ~/claude-backups

## 📋 既存のバックアップ一覧

!find ~/claude-backups -name "*.txt" 2>/dev/null | grep -v temp_ | sort -r

---

## 🔄 バックアップ実行

引数: `$ARGUMENTS`

引数が `new` の場合 - 新規バックアップを作成：

!if [ "$ARGUMENTS" = "new" ]; then echo "新規バックアップファイル: ~/claude-backups/$(date +%Y%m%d_%H%M%S)_合言葉変更とバックアップ機能完成.txt"; fi

引数が `update` + 番号の場合 - 既存ファイルを上書き：

!if echo "$ARGUMENTS" | grep -q "update"; then 
  NUM=$(echo "$ARGUMENTS" | grep -o '[0-9]')
  if [ -n "$NUM" ]; then
    FILE=$(find ~/claude-backups -name "*.txt" 2>/dev/null | grep -v temp_ | sort -r | sed -n "${NUM}p")
    if [ -n "$FILE" ]; then
      echo "上書き対象ファイル: $FILE"
    else
      echo "エラー: ${NUM}番目のファイルが見つかりません"
    fi
  fi
fi

---

**使用方法:**
- `/backup` - 一覧表示と使い方確認
- `/backup new` - 新規作成
- `/backup update 1` - 1番目のファイルを上書き
- `/backup update 2` - 2番目のファイルを上書き

**手動手順:**
1. 上記で表示されたファイルパスを確認
2. Ctrl+R で会話全体を表示・コピー
3. 指定されたファイルに内容を保存