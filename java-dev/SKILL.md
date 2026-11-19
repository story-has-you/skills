---
name: java-dev
description: 按《Java 开发手册》嵩山版及项目补充约定编写、审查和重构 Java 代码，检查 MySQL 与 ORM、分层依赖、接口契约和工程设计；也用于按原书条文查找正例、反例和示例代码。
---

# Java 开发规约

依据用户提供的《Java 开发手册》嵩山版（v1.7.0，2020-08-03）。引用时注明章节、条号和原书页码，区分【强制】【推荐】【参考】，不把推荐项当成阻断项。

## 如何使用

1. 先检查目标仓库的约定、JDK 和相关框架版本，再按实际改动选择参考章节，不必通读全部。
2. 实现时以仓库规则和实际接口契约为准；审核时指出触发的条文、具体风险和最小修复，区分违反手册与违反项目约定。
3. 参考文件保留原书正例、反例、说明中的行内代码和独立代码块。反例、伪代码、截断片段及旧框架或服务器配置用于查阅，不直接复制执行。示例与条文范围不同或不适用于项目版本时，结合上下文判断，不把示例升格为新规约。

## 项目补充约定

涉及实体、Controller、Service、Mapper、分页或重构时，先读取[项目补充规约](references/project-conventions.md)，再按主题查阅原书。该文件整理曦在开发中明确补充的要求，覆盖实体不加 `DO` 后缀、单表 Mapper、Service 接口与 `Impl`、Controller 单一服务入口、依赖命名、Spring 事件、分页兼容及 IDEA 重构。

这些是项目约定，不标注为原书条文；与手册默认示例不同时，以用户明确约定为准，并保留原书内容供查阅。只在当前任务范围内落实，不据此扩大为无关模块的全量整改。

## 按主题查阅

| 改动范围 | 参考资料 |
| --- | --- |
| 项目补充的分层、命名、分页及重构要求 | [项目补充规约](references/project-conventions.md) |
| 类、方法、变量、接口与领域对象命名 | [命名风格](references/naming-conventions.md) |
| 常量、格式、OOP、日期时间、控制语句、注释及其他编码约定 | [编码规约](references/coding-standards.md) |
| 泛型、集合与数组转换、流式收集、集合遍历 | [集合处理](references/collections.md) |
| 线程、线程池、锁、`ThreadLocal`、可见性和原子性 | [并发处理](references/concurrency.md) |
| API 契约、响应错误、JSON 大整数、分页和缓存 | [前后端规约](references/frontend-backend.md) |
| 错误码、异常捕获与传播、日志 | [异常日志](references/exception-logging.md) |
| 测试独立性、覆盖率、AIR 与 BCDE | [单元测试](references/testing.md) |
| 鉴权、参数验证、脱敏、注入防护及防重放 | [安全规约](references/security.md) |
| MySQL 建表、索引、SQL 和 ORM 映射 | [MySQL 数据库](references/database.md) |
| 应用分层、Maven 二方库及服务器配置 | [工程结构](references/engineering.md) |
| 状态机、边界、容错、可扩展性和无障碍 | [设计规约](references/design.md) |
| 查错误码含义、术语或版本历史 | [手册附录](references/appendix.md) |
