# 开发技能集合

本仓库提供两个可在 Codex 和 Claude Code 中使用的技能：`java-dev` 用于 Java 开发和审查，`code-simplifier` 用于在不改变行为的前提下精炼代码。

## 技能列表

| 技能 | 适用场景 |
| --- | --- |
| [`java-dev`](java-dev/SKILL.md) | 编写、审查和重构 Java 代码，检查分层依赖、接口契约、MySQL、ORM 和工程设计，或查阅手册条文与示例。 |
| [`code-simplifier`](code-simplifier/SKILL.md) | 精炼最近修改的代码，减少不必要的嵌套和重复，遵循项目规范并保持原有功能、输出和行为。需要扩大范围时请在任务中指定。 |

## 安装与使用

在 macOS 或 Linux 上，从本仓库根目录运行下面的命令。默认安装到 Codex 的个人技能目录；如果使用 Claude Code，将第一行改为 `skills_dir="$HOME/.claude/skills"`。

```sh
skills_dir="$HOME/.agents/skills"
repo_dir="$(pwd -P)"
mkdir -p "$skills_dir"

for skill in java-dev code-simplifier; do
  target="$skills_dir/$skill"
  if [ ! -f "$repo_dir/$skill/SKILL.md" ]; then
    printf '找不到技能入口：%s\n' "$repo_dir/$skill/SKILL.md" >&2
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
| Codex CLI | `$java-dev 审查这个接口的分层和分页兼容性`；`$code-simplifier 精炼本次修改，不改变现有行为` |
| Claude Code | `/java-dev 审查这个接口的分层和分页兼容性`；`/code-simplifier 精炼本次修改，不改变现有行为` |

也可以直接描述任务，由客户端按技能描述匹配。若未找到技能，请确认目标目录下可读取对应的 `SKILL.md`，再重启客户端。目录与调用方式见 [Codex 文档](https://developers.openai.com/codex/skills)和 [Claude Code 文档](https://code.claude.com/docs/en/skills)。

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
