---
name: kiro-spec-plan
description: 当用户要用 Plan mode：先澄清并写出计划，批准后再改代码，且不生成正式三份规格文件时使用。适合大约一次可完成的中小改动。
---

# Plan mode

开始前先读取 `../kiro-spec-shared/conventions.md`。共享目录缺失则停下，请用户先按仓库 README 安装。

1. 先提出澄清问题，并只读查看相关代码，不要在计划批准前改文件。
2. 写出完整计划交给用户，不要摘要或裁剪。计划不是 `.codex/specs/` 下的正式规格，不要生成 `requirements.md`、`design.md`、`tasks.md`。
3. 用户要求留档时，写到 `.codex/plans/<名称>.md`。
4. 未获明确批准前不改代码。批准后按计划实现；若用户要求修改计划，先改计划并再次停下确认。
5. 若改动范围已明显超过一次可完成的中小改动，建议改用 `$kiro-spec-new` 或 `$kiro-spec-quick`，不要把正式三份文件悄悄写进本流程。
