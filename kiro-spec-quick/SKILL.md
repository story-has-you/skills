---
name: kiro-spec-quick
description: 当用户要用 Quick Spec 一次生成需求、设计和任务，中间不设审批门时使用。
---

# Quick Spec

开始前先读取 `../kiro-spec-shared/conventions.md`、`../kiro-spec-shared/ears.md` 和三份功能规格模板。共享目录缺失则停下，请用户先按仓库 README 安装。

1. 先提出澄清问题，等用户回答后再生成文件。不要在问题未澄清时直接写三份文件。
2. 在 `.codex/specs/<名称>/` 创建 `spec.yaml`（workflow 为 `quick-spec`），并一次写入 `requirements.md`、`design.md`、`tasks.md`。需求用 EARS。中间不要插入审批门。
3. 生成后把三份文件全文交给用户。说明可以在对话里直接改；改需求或设计后应使用 `$kiro-spec-sync` 同步任务。
4. 未得到可以开始实现的确认前，不要改代码。用户明确要求接着实现时，再交由 `$kiro-spec-run`。

不要把 Quick Spec 与 Vibe 式直接改代码混用：本技能必须把正式文件写入 `.codex/specs/<名称>/`。
