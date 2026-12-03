---
name: kiro-spec-sync
description: 当功能或缺陷规格的需求或设计改动之后，需要同步更新 tasks.md（以及仍须与需求对齐的设计）时使用。
---

# 同步规格文件

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md` 和 `ears.md`。

1. 读取 `spec.yaml` 和全部已有正式文件。对照当前验收标准或 `bugfix.md` 的编号，检查设计属性和任务是否仍与行为一致，找出过时、缺失或不一致的任务，以及需要同步的设计段落。
2. 先把完整 diff 交给用户，说明哪些已完成任务会保留状态，哪些任务将新增、修改或删除。未获确认前不写文件。
3. 确认后写入，保持顶级任务和子任务的编号及嵌套关系符合实施顺序。验收标准重新编号时，按实际行为更新设计属性、`_Requirements: N.M_` 和 `**Validates: Requirements N.M**` 的引用，保留仍适用的完成状态和可选标记。同步的改动限于规格文件。

交出 diff 时，在回复末尾请用户确认同步改动，并提示确认后的下一步。写入后确认同步结果，按写入后的规格状态再次提示下一步。调用提示都带上规格名称。任务已获批时，提示调用 `$kiro-spec-run` 实现。仍需推进规格时，Requirements-First 或 Design-First 调用 `$kiro-spec-new`，缺陷规格调用 `$kiro-spec-bugfix`。Quick Spec 可调用 `$kiro-spec-quick` 处理开始实现前的确认，再调用 `$kiro-spec-run`。

不要在其他技能里悄悄重写 `tasks.md` 来代替本技能。
