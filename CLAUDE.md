# coding-skills

汎用的なソフトウェア設計原則を Claude Code のスキルとして体系化したプラグインリポジトリ。

## Overview

mino フレームワークに基づく5カテゴリ・17スキルで構成される設計スキル集。コードに限らず、知識構造・情報設計にも適用できる汎用設計思想。

## Project Structure

```
.
├── CLAUDE.md
├── .claude/
│   ├── settings.json
│   └── dev-loop.md
├── skills/
│   ├── mino-design-core/        # 設計の核心（3スキル）
│   ├── mino-domain-design/      # ドメイン設計（5スキル）
│   ├── mino-code-design/        # コード設計（4スキル）
│   ├── mino-refactoring/        # リファクタリング（3スキル）
│   └── mino-organization/       # 組織（2スキル）
└── README.md
```

## Development Workflow

- Issue 駆動でスキルを改善する（dev-loop 導入済み）
- 各スキルは独立して使える。依存関係は mino-design-core が他の基盤になる
- Commit messages follow conventional commit format

## Conventions

- スキル定義は日本語で記述（対象ユーザーの言語に合わせる）
- 各 SKILL.md は「原則の定義 → 適用手順 → 判断基準 → アンチパターン」の構成
- 抽象論だけでなく、具体的な判断基準とアンチパターンを必ず含める
