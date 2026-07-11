# dev-loop 完了契約

## done の定義
- PR を作成し `Closes #<Issue番号>` を本文に含める
- SKILL.md の変更は「原則 → 手順 → 判断基準 → アンチパターン」の構造を維持する
- マージは人間ゲート

## VERIFY ゲート
CI 必須。ローカルで push 前に実行すべきコマンド:
```bash
# Markdown lint（将来導入予定）
# 現時点では構造チェックのみ
find skills/ -name "SKILL.md" | while read f; do
  head -1 "$f" | grep -q "^#" || echo "WARN: $f missing h1 header"
done
```

## 副作用の境界
- Vault への書き込み: なし（スキル定義のみ）
- 外部サービスへの送信: なし
- その他の制約: なし
