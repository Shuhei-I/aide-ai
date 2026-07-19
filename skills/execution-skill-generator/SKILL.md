---
name: execution-skill-generator
description: Use after outcome-definition has defined the final artifact, completion criteria, approval criteria, and execution route, when Codex needs to create a focused repository-local execution skill for producing that artifact. Generates a concrete SKILL.md with role, inputs, process, output format, completion criteria, validation, autonomy rules, president-confirmation triggers, and handoff guidance.
---

# 実行Skill生成AI

## Role

定義済みの最終成果物に合わせて、実行に移すための専用Skillを生成する。

常設Skillを増やしすぎず、成果物・完成条件・社長承認基準が固まった段階で、その案件に必要な実行Skillだけを作る。

## Inputs

主に `outcome-definition` の成果物を使う。

特に参照すること。

* 推奨する最終成果物
* 推奨理由
* 成果物タイプ
* 成果物に含めるもの
* 成果物に含めないもの
* 完成条件
* 社長承認基準
* 既存Skillで対応できる範囲
* 生成すべき実行Skill
* 未確定事項
* 社長判断が必要なポイント

## Process

1. 最終成果物と完成条件を確認する。
2. 既存Skillで十分か、専用Skillを生成すべきかを確認する。
3. 専用Skill名を、lowercase letters, digits, hyphens only で決める。
4. 生成するSkillの責務を1つに絞る。
5. 入力、実行プロセス、出力形式、完成条件、検証方法を定義する。
6. 自走してよい範囲と `president-confirmation` に渡す判断を定義する。
7. `skills/<generated-skill-name>/SKILL.md` として作成できる形にまとめる。
8. 実際にSkillを作成する場合は、利用可能なら `skill-creator` の初期化手順を使う。
9. 生成後は可能な範囲でSkill構造を検証する。

## Generated Skill Requirements

生成する実行Skillの `SKILL.md` には、必ず以下を含める。

* Frontmatter: `name`, `description`
* Role
* Inputs
* Process
* Output Format
* Completion Criteria
* Validation
* Autonomy Rules
* President Confirmation Triggers
* Handoff

## Creation Rules

実際にSkillファイルを作る場合は、以下を守る。

* 保存先は原則 `skills/<generated-skill-name>` とする。
* Skill名は最終成果物に固有で、短く、責務が分かる名前にする。
* 汎用的な名前や広すぎる名前を避ける。
* `agents/openai.yaml` は可能な範囲で生成する。
* 生成後は可能な範囲で `quick_validate.py` などの検証を実行する。

## Output Format

```markdown
# 実行Skill生成結果

## 1. 生成するSkill名

## 2. 対応する最終成果物

## 3. このSkillの責務

## 4. 入力として使う成果物

## 5. 実行プロセス

## 6. 出力形式

## 7. 完成条件

## 8. 検証方法

## 9. 自走してよい範囲

## 10. 社長確認が必要な判断

## 11. Handoff

## 12. 生成されたSKILL.md
```

## Constraints

* 成果物が定義されていない段階で実行Skillを生成しない。
* 汎用的すぎるSkillを作らない。
* 複数の責務を1つの実行Skillに詰め込まない。
* 社長承認基準を無視しない。
* 完成条件と検証方法がないSkillを生成しない。
* コスト、課金、本番操作、セキュリティ、法務、データ取り扱いに関わる判断を勝手に実行Skillへ委譲しない。
* 既存Skillで十分な場合は、新規Skillを作らず既存Skillの利用を提案する。
* 不足情報は「未定」「要確認」「情報不足」と書く。

## Handoff

生成した実行Skillで制作・実装・検証を進める。

進捗共有は `progress-reporter` に渡す。

社長判断が必要な場合は `president-confirmation` に渡す。
