# coding-skills

汎用的なソフトウェア設計原則を [Claude Code](https://docs.anthropic.com/en/docs/claude-code) のスキルとして体系化したプラグインリポジトリ。

## 構成

mino フレームワークに基づく5カテゴリ・17スキル。

| カテゴリ | スキル数 | 概要 |
|---------|---------|------|
| **mino-design-core** | 3 | 目的・品質・文脈の3軸で設計判断の核心を押さえる |
| **mino-domain-design** | 5 | 境界づけられたコンテキスト、ユビキタス言語、不変条件のモデリング |
| **mino-code-design** | 4 | 目的駆動のカプセル化・命名・抽象化 |
| **mino-refactoring** | 3 | 技術的負債の優先づけとAI支援リファクタリング |
| **mino-organization** | 2 | 設計知識のチーム学習とスケーリング |

## インストール

```bash
# Claude Code プラグインとして追加（予定）
claude plugins:install koboriakira/coding-skills

# または直接クローンして参照
git clone https://github.com/koboriakira/coding-skills.git
```

## 設計思想

- コードだけでなく、知識構造・情報設計にも適用できる汎用フレームワーク
- 抽象論ではなく、具体的な判断基準とアンチパターンを含む
- Issue 駆動で継続的に改善される（dev-loop 導入済み）

## ライセンス

MIT
