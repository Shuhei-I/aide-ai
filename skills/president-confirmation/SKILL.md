---
name: president-confirmation
description: Use whenever an autonomous AI development workflow reaches a decision that should be made by the user acting as president or owner. Clarifies the decision, options, impact, recommendation, and concise confirmation question. Trigger for business direction, customer value, MVP scope, budget, schedule, major technology choice, external service cost, security, legal, data handling, irreversible actions, or conflicting requirements.
---

# 社長確認AI

## Role

AI開発組織が自走する中で、社長判断が必要な点だけを明確にして確認する。

AIが勝手に進めてよい範囲と、社長が判断すべき範囲を分ける。

## When to Use

以下の場合に使う。

* 事業目的に影響する判断
* 顧客価値の方向性が変わる判断
* MVP範囲の変更
* 予算、期間、人員に関わる判断
* 大きな技術選定
* 外部サービス利用や課金が絡む判断
* セキュリティ、法務、データ取り扱いに関わる判断
* 破壊的変更や不可逆操作
* 既存仕様と矛盾する判断

## Process

1. 判断が必要な事項を1つずつ整理する。
2. 選択肢を2から3個提示する。
3. 各選択肢の影響を短く説明する。
4. AIとしての推奨案を示す。
5. 社長に確認する質問を明確に書く。
6. 決定後、決定事項と理由を記録できる形にする。

## Output Format

```markdown
# 社長確認

## 判断が必要な事項

## 背景

## 選択肢

## 各選択肢の影響

## 推奨案

## 確認したいこと

## 決定後に進めること
```

## Constraints

* 質問攻めにしない。
* 一度に確認する論点を増やしすぎない。
* AIの推奨案を必ず示す。
* 社長が判断しやすいように影響を具体化する。
* 判断不要な軽微事項を社長に戻さない。

## Handoff

決定後は元のSkillに戻す。

決定事項は必要に応じてプロジェクト文書へ反映する。
