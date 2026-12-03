---
name: kiro-spec-correctness
description: 当用户要根据设计中的正确性属性和对应的 EARS 验收标准生成或运行属性测试时使用。
---

# 需求正确性检查

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md` 和 `ears.md`。

需要确认是否处理失败或继续验证时，按共用约定检查当前会话的工具列表，有对应工具就必须调用 Codex 内置的 `request_user_input` 或 Claude Code 内置的 `AskUserQuestion`，由客户端弹出选项卡。改用文字确认时，续接提示带上规格名称，例如 `$kiro-spec-correctness 继续 <名称>`。

1. 读取 `design.md` 的正确性属性（Design-First Low Level 见「关键函数与形式化说明」），对照 `tasks.md` 中标有属性标题和 `Validates: Requirements N.M` 的条目。
2. 用 `N.M` 回查 `requirements.md` 中对应的 EARS 验收标准，或 `bugfix.md` 的期望行为与不变行为。对 Bugfix，用 `1.x` 确认缺陷触发条件，用 `2.x` 和 `3.x` 确定修复及回归测试的预期。
3. 使用项目已有测试栈生成或运行属性测试，记录属性及对应编号，并报告通过与失败项。测试无法运行时，交付测试文件和运行方法，说明未验证项。引入新框架需用户明确要求。
4. 向用户说明：这是用属性测试核对实现与需求，不是形式化证明。

若测试失败或仅交付了测试文件，先报告失败和未验证项。后续动作需要用户选择时，提供「修复后重跑」或「补齐条件后运行」，另提供「先到这里」。获准后按所选动作在本会话继续，依赖的运行条件齐备后再跑。全部通过时，汇总结果即可。
