# 项目补充规约

从“新增表需要对应实体、DTO/VO 不直接传入 Mapper”开始补充的工程要求。下文归纳为可复用约定；资产盘点类名仅用于示例，不限定其他业务模块的名称。用户本次明确要求及目标仓库更具体的约定优先。

## 实体与 Mapper 边界

- 新增的每张业务表都需要对应实体，字段与数据库结构保持一致。实体直接按业务对象命名，例如 `OaAssetInventoryTask`，不加 `DO` 后缀；DTO、VO 等模型仍按职责区分。
- 每张表对应自己的 Mapper 和 XML，只读写本表。不能在盘点单 Mapper 中读写任务、明细或附件表，也不能通过联表、子查询或跨 XML 引用绕过这条边界。跨表数据由 Service 层协调查询和组装。
- DTO、VO 不直接作为 Mapper 入参，也不借助继承关系把 VO 子类当作实体传入。Service 可使用 `BeanUtils.copyProperties` 转为本表实体或独立 Query；简单查询可使用标量参数。
- 复制属性后仍需按业务契约处理不同类型字段，并由服务端设置租户、所属人、审计字段等受控属性，不能直接信任请求中的同名值。
- 数据库和 ORM 细节继续按[数据库规约](database.md)检查；单表 Mapper 是项目补充约定，不将其误称为手册“一律禁止联表”。

## Service 接口、实现与跨表协作

- 本次涉及的各表均应有对应 Service；已有服务优先复用。Service 使用接口，具体实现使用同名 `Impl` 后缀并放在所属模块的 `service.impl` 包，例如 `OaAssetInventoryAccessService` 与 `OaAssetInventoryAccessServiceImpl`。
- 这一接口与实现约定同时适用于业务、查询、读取、单表持久化、通知及导出 Service，不能只转换某一个示例类。接口只保留契约及必要常量，业务逻辑、依赖注入和 Spring 组件注解放在实现类。
- 单表 ServiceImpl 只注入自己的 Mapper。其他表的读取或写入通过对应 Service 接口完成，不能注入其他表 Mapper；业务协调 Service 可以注入所需的其他 Service。
- “通过 Service 跨表协作”不妨碍注入业务所需的已有远程客户端、事件发布器等框架依赖；重点是不能绕过其他表的 Service 直接访问其 Mapper。
- 需要区分业务入口与单表持久化职责时，可沿用已有 `XxxService`、`XxxDataService` 分工，不为每张表机械增加额外协调层。
- 拆接口后，保留原事务入口、数据权限代理和事件监听边界；调用方依赖接口。核对 Spring 唯一实现注入、代理方法可调用性及循环依赖，不能只验证类名或文件名。

## Controller 单一服务入口

- 每个 Controller 只注入对应的业务 Service，例如 `OaAssetInventoryTaskController` 只注入 `OaAssetInventoryTaskService`；其他 Controller 同样执行。
- Controller 负责路由、参数接收、Validation 注解、调用服务和必要的 HTTP 响应设置。业务判断、权限与归属校验、查询组装、分页默认值、导出受理及通知编排在 Service 层封装。
- 不为了满足单一注入要求，把原有业务逻辑删除或在 Controller 中隐藏成私有方法；由对应 Service 协调完成。

## Spring 事件按业务适用性使用

- 适合独立副作用的处理，例如业务成功后的通知或待办关闭，可使用 Spring 事件降低 Service 之间的直接耦合；需要立即取得结果的核心查询和事务内写入仍通过明确的服务调用完成，不把所有协作改成事件。
- 使用前明确触发条件、事务阶段、同步或异步、失败是否影响主业务，以及调用方是否需要处理结果。只应在提交成功后发生的副作用，使用提交后监听并验证回滚时不触发。
- HTTP 响应需要返回通知结果或警告时，保留同步回填语义；不能未经需求确认改成异步。保留原有幂等与重试入口，避免拆分后重复产生外部副作用。
- 设计职责与交互继续参照[设计规约](design.md)，按其适用条件补充必要的关系或流程表达，不为使用事件增加无关基础设施。

## 依赖变量命名

Service、Mapper 等注入依赖的成员变量使用完整类型名的首字母小写形式，显式构造器中的对应参数保持一致；Controller 和导出处理器中的同类依赖也采用该方式。

```java
private final OaAssetInventoryTaskQueryService oaAssetInventoryTaskQueryService;
private final OaAssetInventoryTaskMapper oaAssetInventoryTaskMapper;
```

不使用 `queries`、`service`、`mapper` 等依赖简称。局部业务变量和普通业务参数继续按业务含义命名，不机械改成长类型名。

## 分页类型按兼容性复用

- DTO、VO 实际需要接收分页参数时，先检查是否有合适的现有分页父类或请求包装类型；“可以继承”是复用建议，不是强制所有 DTO、VO 继承某个类型。
- `org.springframework.data.domain.PageRequest` 是曾提出的候选，需要按项目实际依赖核对。Spring Data Commons 2.7.17 中，它采用从 0 开始的 `pageNumber`，父类持有不可变的基本类型分页值，没有无参构造器，也没有 DTO 式 setter。
- 若现有接口使用从 1 开始的 `pageNum`、可空 `Integer pageSize` 或缺省参数补默认值，不直接继承 `PageRequest`：父类 `int getPageSize()` 与 `Integer getPageSize()` 冲突，JSON 绑定及页码语义也需适配。复用与现有契约兼容的分页模型，例如项目已有的 `PageDto<T>`。
- 不为去重改变页码起点、JSON 字段、缺省/null 处理、范围校验或导出行为；分页默认值在 Service 层处理。具体默认值与上限以当前业务契约为准，不把盘点接口的数值推广到其他业务。

## 格式与 IDEA 重构

- 按[编码规约](coding-standards.md)保持 4 空格和 120 字符上限；避免频繁且无必要的换行。能清楚放在一行的方法调用、参数或短注释不机械拆行，连续依赖字段不逐个插入空行。
- 类、方法、依赖字段等符号重命名使用 IDEA MCP 的语义重构同步引用；工具使用遵循工作区的 IDEA MCP 指引。索引外的 MyBatis XML、配置、反射字符串及文档仍需定向核对。
- 重构后检查受影响调用方、接口实现、Mapper 映射及编译，保持原有接口契约、权限、事务和失败处理，不以格式整理替代这些验证。
