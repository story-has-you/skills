# 开发技能集合

本仓库提供可在 Codex 和 Claude Code 中使用的开发技能。`java-dev` 用于 Java 开发和审查，`code-simplifier` 用于在保持原有行为的前提下精炼代码，`kiro-spec-*` 用于在 Codex 和 Claude Code 中复刻 Kiro Spec 工作流。

## 技能列表

| 技能 | 适用场景 |
| --- | --- |
| [`java-dev`](java-dev/SKILL.md) | 编写、审查和重构 Java 代码，检查分层依赖、接口契约、MySQL、ORM 和工程设计，或查阅手册条文与示例。 |
| [`code-simplifier`](code-simplifier/SKILL.md) | 精炼最近修改的代码，减少不必要的嵌套和重复，遵循项目规范并保持原有功能、输出和行为。需要扩大范围时请在任务中指定。 |
| [`kiro-spec-new`](kiro-spec-new/SKILL.md) | 当用户要为新功能创建规格、按 Requirements-First 或 Design-First 推进需求、设计、任务，或继续已有功能规格的下一阶段时使用。不用于修 bug、Quick Spec 或只做计划。 |
| [`kiro-spec-quick`](kiro-spec-quick/SKILL.md) | 当用户要用 Quick Spec 一次生成需求、设计和任务，中间不设审批门时使用。 |
| [`kiro-spec-bugfix`](kiro-spec-bugfix/SKILL.md) | 当用户要用规格方式修 bug，先写当前错误、期望行为和不变行为，再出设计和任务时使用。 |
| [`kiro-spec-plan`](kiro-spec-plan/SKILL.md) | 当用户要用 Plan mode：先澄清并写出计划，批准后再改代码，且不生成正式三份规格文件时使用。适合大约一次可完成的中小改动。 |
| [`kiro-spec-run`](kiro-spec-run/SKILL.md) | 当用户要按已批准的 tasks.md 实现规格，并按顶级任务序号分波执行时使用。 |
| [`kiro-spec-analyze`](kiro-spec-analyze/SKILL.md) | 交叉检查功能规格的需求是否一致、完整、有无歧义，适用时点随工作流而定。不用于 Bugfix 或设计审阅。 |
| [`kiro-spec-sync`](kiro-spec-sync/SKILL.md) | 当功能或缺陷规格的需求或设计改动之后，需要同步更新 tasks.md（以及仍须与需求对齐的设计）时使用。 |
| [`kiro-spec-correctness`](kiro-spec-correctness/SKILL.md) | 当用户要根据规格中的 EARS 需求生成或运行属性测试，核对实现是否符合需求时使用。 |

`kiro-spec-shared` 仅供其他 `kiro-spec-*` 技能引用，安装套件时须一并安装，请勿单独调用。

## 安装与使用

### 用 Skills CLI 安装 kiro-spec 套件

在目标项目的仓库根目录（例如 `resite`）运行：

```sh
pnpx skills add https://github.com/story-has-you/skills --skill 'kiro-spec-*'
```

`npx skills` 同样可用。请保留 `'kiro-spec-*'` 的引号，避免 shell 提前展开通配符。项目级安装会将 `kiro-spec-shared` 和 8 个可调用技能放到 `./.agents/skills/` 下的同层目录，供各技能通过 `../kiro-spec-shared/` 读取共享文件。

请从仓库根地址安装整套技能。即使 `kiro-spec-shared` 已有 `SKILL.md`，只用 `.../tree/master/kiro-spec-shared` 或指向该子目录的本地路径也不会装上 8 个可调用技能。只装 kiro-spec 套件时，请保留上述筛选条件。省略 `--skill`，或使用 `--skill '*'`、`--all`，会把 `java-dev` 和 `code-simplifier` 一并装上。

如需装到 Codex 的个人技能目录 `~/.agents/skills/`，附加 `-g -a codex`。

```sh
pnpx skills add https://github.com/story-has-you/skills --skill 'kiro-spec-*' -g -a codex
```

安装后，按任务调用 `$kiro-spec-new` 等可调用技能。请勿单独调用 `kiro-spec-shared`。

### 已克隆本仓库时使用软链接

在 macOS 或 Linux 上，从本仓库根目录运行下面的命令。默认安装到 Codex 的个人技能目录。如果使用 Claude Code，将第一行改为 `skills_dir="$HOME/.claude/skills"`。

```sh
skills_dir="$HOME/.agents/skills"
repo_dir="$(pwd -P)"
mkdir -p "$skills_dir"

for skill in java-dev code-simplifier kiro-spec-shared kiro-spec-new kiro-spec-quick kiro-spec-bugfix kiro-spec-plan kiro-spec-run kiro-spec-analyze kiro-spec-sync kiro-spec-correctness; do
  target="$skills_dir/$skill"
  if [ ! -f "$repo_dir/$skill/SKILL.md" ]; then
    printf '找不到所需文件：%s\n' "$repo_dir/$skill/SKILL.md" >&2
  elif [ -e "$target" ] || [ -L "$target" ]; then
    printf '已存在，未覆盖：%s\n' "$target"
  else
    ln -s "$repo_dir/$skill" "$target"
  fi
done
```

软链接指向本地仓库，无需运行安装器。仓库更新后，链接会指向更新后的内容；如果移动了仓库，请重建链接。遇到同名技能时，先检查现有目录或链接指向，再决定是否替换。

| 客户端 | 显式调用示例 |
| --- | --- |
| Codex CLI | `$java-dev 审查这个接口的分层和分页兼容性`；`$code-simplifier 精炼本次修改，不改变现有行为`<br>`$kiro-spec-new 为导出 CSV 建一份 Requirements-First 规格` |
| Claude Code | `/java-dev 审查这个接口的分层和分页兼容性`；`/code-simplifier 精炼本次修改，不改变现有行为`<br>`/kiro-spec-new 为导出 CSV 建一份 Requirements-First 规格` |

也可以直接描述任务，由客户端按技能描述匹配。若未找到技能，请确认目标目录下可读取对应的 `SKILL.md`，再重启客户端。目录与调用方式见 [Codex 文档](https://developers.openai.com/codex/skills)和 [Claude Code 文档](https://code.claude.com/docs/en/skills)。

## 如何使用 kiro-spec

完整说明见 [`kiro-spec-shared/usage.md`](kiro-spec-shared/usage.md)。在目标项目仓库中新开一轮客户端后调用；正式规格写在项目根目录的 `.codex/specs/<名称>/`。不要单独调用 `kiro-spec-shared`。

交付后需要选择或批准时，只要当前会话的工具列表中有对应工具，技能就必须调用 Codex 内置的 `request_user_input` 或 Claude Code 内置的 `AskUserQuestion`，由客户端弹出自己的选项卡。批准后在同一会话继续。仅当对应工具未列出、调用被拒绝或调用失败时，技能才会在回复里说明原因并列出待确认事项和可选项，例如「当前会话没有 Codex 的 `request_user_input`，请直接回复下列选项」。也可按提示带上规格目录名续接，例如批准需求后输入 `$kiro-spec-new 继续 csv-export`。

|情景|调用示例（Codex）|
| --- | --- |
|新建功能规格|`$kiro-spec-new 为导出 CSV 建一份 Requirements-First 规格`|
|一次生成三份文件|`$kiro-spec-quick 为导出 CSV 一次生成需求、设计和任务`|
|修 bug|`$kiro-spec-bugfix 修复导出 CSV 时金额丢失精度`|
|只做计划|`$kiro-spec-plan 计划如何给导出增加进度提示`|
|按任务实现|`$kiro-spec-run 实现 csv-export`|
|分析需求|`$kiro-spec-analyze 检查 csv-export 的需求`|
|同步任务|`$kiro-spec-sync 同步 csv-export 的任务`|
|属性测试|`$kiro-spec-correctness 为 csv-export 运行属性测试`|

Claude Code 将 `$` 换成 `/` 即可。

## Java 参考资料

`java-dev` 以《Java 开发手册》嵩山版（v1.7.0）为依据，引用时区分【强制】【推荐】【参考】，并注明章节、条号和原书页码。项目补充约定与手册条文分开维护；涉及实体、Controller、Service、Mapper、分页或重构时，先查看项目补充规约，再按需查阅手册。

| 主题 | 参考资料 |
| --- | --- |
| 项目约定 | [项目补充规约](java-dev/references/project-conventions.md) |
| 编码 | [命名风格](java-dev/references/naming-conventions.md)、[编码规约](java-dev/references/coding-standards.md)、[集合处理](java-dev/references/collections.md)、[并发处理](java-dev/references/concurrency.md) |
| 质量与安全 | [异常日志](java-dev/references/exception-logging.md)、[单元测试](java-dev/references/testing.md)、[安全规约](java-dev/references/security.md) |
| 接口与架构 | [前后端规约](java-dev/references/frontend-backend.md)、[MySQL 数据库](java-dev/references/database.md)、[工程结构](java-dev/references/engineering.md)、[设计规约](java-dev/references/design.md) |
| 查阅 | [手册附录](java-dev/references/appendix.md) |

手册示例用于理解条文。反例、伪代码、截断片段和旧框架配置不应直接复制执行；落地时以目标项目的版本和接口契约为准。

## 维护约定

- 每个技能使用独立目录，目录名与 `SKILL.md` 中的 `name` 一致，采用 `kebab-case`。
- 在 `SKILL.md` 的 `description` 中说明触发场景，入口保留必要步骤与边界；较长的参考资料放在 `references/`，通过相对路径按需查阅。
- 新增、删除或重命名技能时，同步更新本页的技能列表、安装命令和调用示例。

## 许可证

MIT License
