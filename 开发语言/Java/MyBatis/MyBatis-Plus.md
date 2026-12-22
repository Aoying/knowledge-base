---
知识点: MyBatis-Plus
层级: 进阶
适用版本: MyBatis-Plus 3.5.3.2
更新日期: 2026-12-22
关联:
  - Java
  - Spring-Boot
标签:
  - Java
  - 实践
---

# MyBatis-Plus

## 1. 核心概念

MyBatis-Plus（MP）是在 MyBatis 之上做增强的工具层：不改 MyBatis 的 XML/注解 SQL 能力，额外提供通用 CRUD（`BaseMapper` + `IService`）、条件构造器（Wrapper）和插件体系（分页、乐观锁、防全表更新等拦截器）。定位判断：单表 CRUD 与简单条件查询用 MP 省样板代码；复杂多表关联、报表 SQL 仍写 XML，别硬用 Wrapper 拼——拼出来的链式调用可读性还不如 SQL。

实体映射要点：`@TableName` 指定表名（类名与表名不一致时必标）、`@TableField` 处理字段名不一致与「非表字段」（`exist = false`）；字段填充（创建时间、更新时间、创建人）用 `@TableField(fill = FieldFill.INSERT/INSERT_UPDATE)` + 全局 `MetaObjectHandler` 统一赋值，别在每个 Service 里手写 set。

## 2. 插件配置（新版写法）

下图是 MybatisPlusInterceptor 内部拦截器链的组装顺序。

```mermaid
flowchart LR
  mpi[MybatisPlusInterceptor] --> multi[多租户等改写 SQL 的拦截器在前]
  multi --> opt[OptimisticLockerInnerInterceptor 乐观锁]
  opt --> page[PaginationInnerInterceptor 分页在最后]
```

```java
@Configuration
public class MybatisPlusConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor i = new MybatisPlusInterceptor();
        i.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL));
        i.addInnerInterceptor(new OptimisticLockerInnerInterceptor()); // 乐观锁
        return i;
    }
}
```

- 3.4+ 起旧的 `PaginationInterceptor` 已废弃，统一走 `MybatisPlusInterceptor` + 内部拦截器链；拦截器顺序有讲究：分页建议放最后添加（官方建议多租户等改写 SQL 的拦截器在前、分页在后）。
- 注意：PageHelper 和 MP 分页插件**二选一**，混用会出两套 limit。神农项目栈里 PageHelper 1.4.3 与 MP 并存，落点是：存量 XML 查询走 PageHelper，新代码走 MP 分页插件，同一条查询链路上只能出现一种，别叠加。
- OceanBase（MySQL 模式）分页方言按 `DbType.MYSQL` 处理即可（经验：3.5.x 无 OB 专属枚举时用 MYSQL 兼容）。
- 需要防误删/防全表更新时可再加 `BlockAttackInnerInterceptor`，它会拦截无 where 条件的 update/delete；批量维护数据的脚本型任务会被它拦下，评估后再开。

## 3. 条件构造器速记

```java
// lambda 写法，防字段名写错
lambdaQuery().eq(User::getAge, 18).like(User::getName, "张").list();
// 动态条件：第一个参数 boolean
lambdaQuery().eq(StringUtils.isNotBlank(name), User::getName, name);
// update 只更新非 null 字段；想把字段置 null 用 updateWrapper.set("col", null)
```

- 优先 `LambdaQueryWrapper/LambdaUpdateWrapper`：方法引用能在编译期发现字段改名，字符串版 Wrapper 的列名写错要到运行时才炸。
- 链式条件默认 AND；`or()` 切换下一段为 OR，嵌套条件用 `and(w -> ...)` / `or(w -> ...)` 括起来，别写出 `a AND b OR c` 这种靠 SQL 优先级猜的表达式。
- Wrapper 只在当前查询内有效，不要把 Wrapper 当参数在多层方法间传来传去，条件拼装散掉后没人能一眼看全这条 SQL。
- `list()` 无条件全表拉取是事故高发点：凡是前端可触发的列表查询，必须配分页或强制条件。

## 4. 分页用法

下图是 Page 承载入参与结果、插件在 SQL 层拼 limit 的分页流程。

```mermaid
flowchart TD
  svc[Service 层 Page 当前页 每页数] --> plug[分页插件在 SQL 层拼 limit]
  plug --> res[结果 total records]
  plug --> count[复杂查询可关闭自动 count 后手写]
  res --> resp[转成项目统一分页响应结构]
```

```java
// Service 层：Page 同时承载入参（当前页/每页数）与结果（total/records）
Page<Order> page = new Page<>(current, size);
orderService.page(page, Wrappers.<Order>lambdaQuery().eq(Order::getStatus, status));
// 物理分页由插件在 SQL 层拼 limit；注意 count 优化：复杂查询可关闭自动 count 后手写
```

分页对象传到 Controller 返回时，把 MP 的 `Page` 转成项目统一的分页响应结构，不要让前端直接依赖 MP 的 JSON 结构，升级时会被绑住（经验）。

## 5. 常见坑

1. **逻辑删除**：`@TableLogic` 字段，查询自动带 `deleted=0`；自定义 SQL 要自己拼条件。恢复数据、查已删数据的场景要绕开自动条件（手写 SQL 或临时方案），别改全局配置迁就个例。
2. **主键策略**：`@TableId(type = IdType.ASSIGN_ID)` 雪花算法；OceanBase 下自增主键行为跟 MySQL 有差异，优先用 ASSIGN_ID。AUTO（自增）只在单库简单场景用；INPUT 是自己赋值，导入历史数据时常用。
3. **`updateById` 忽略 null**：默认字段策略下 null 字段不更新，这是为防误清空；全量更新用 `update(entity, wrapper)`，或调字段策略 / 用 lambdaUpdate 的 `set` 显式赋值（含置 null）。
4. **乐观锁**：实体加 `@Version` 且注册乐观锁拦截器才生效；更新行数为 0 表示版本冲突，要给业务一个明确的冲突提示与重试策略，而不是笼统报「更新失败」。Flowable 的表不要乱加 MP 乐观锁，引擎自己管版本。
5. **大批量插入**：`saveBatch` 默认 1000 一批，调大 batchSize；超大批量考虑原生 JDBC batch。注意 MP 的 saveBatch 本质是攒批提交预编译语句，别期待它和 rewriteBatchedStatements 的驱动级批处理完全等价，百万级导入先小批量实测再定方案。
6. **枚举映射**：`@EnumValue` 标在存库的字段上，别标错；或实现 `IEnum`。前端要展示文案时另做转换，别把文案存进库。
7. **自动填充不生效**：`MetaObjectHandler` 里用 `strictInsertFill` 时字段名/类型对不上会静默跳过，新增填充字段后先写个单测验证真的填上了。

## 6. 与 Flowable 共存的注意点

神农项目里 MP 与 Flowable 6.7.2 同用一个数据源：Flowable 的表（ACT_*）由引擎自己的 MyBatis 管理，不要用 MP 的 BaseMapper 去套 ACT_* 表，也不要给引擎的表加逻辑删除/自动填充这类全局拦截行为；全局拦截器（如字段填充）要确认只作用于业务实体，`MetaObjectHandler` 对没有对应字段的对象不处理，一般无碍，但防全表更新插件这类 SQL 级拦截要评估对引擎 SQL 的影响。

## 实战案例（项目沉淀）

- [解抵押平台](项目沉淀/解抵押平台.md)：MyBatis-Plus 与 MySQL → Oracle SQL 迁移
- [神农-e贷-法人版](项目沉淀/神农-e贷-法人版.md)：企业级数据访问实战

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新命令/参数，不补新数字，数字一律复用原文已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

- **增强不替代的定位机制**：MyBatis-Plus 是在 MyBatis 之上做增强的工具层，不改 MyBatis 的 XML、注解 SQL 能力，额外提供通用 CRUD（`BaseMapper` 加 `IService`）、条件构造器（Wrapper）和插件体系（分页、乐观锁、防全表更新等拦截器）。定位判断：单表 CRUD 与简单条件查询用 MP 省样板代码；复杂多表关联、报表 SQL 仍写 XML，别硬用 Wrapper 拼，拼出来的链式调用可读性还不如 SQL（原文第 1 节）。
- **拦截器链的组装机制**：3.4+ 起旧的 `PaginationInterceptor` 已废弃，统一走 `MybatisPlusInterceptor` 加内部拦截器链；拦截器顺序有讲究，分页建议放最后添加（官方建议多租户等改写 SQL 的拦截器在前、分页在后）。PageHelper 和 MP 分页插件二选一，混用会出两套 limit；神农项目栈里 PageHelper 1.4.3 与 MP 并存，落点是存量 XML 查询走 PageHelper、新代码走 MP 分页插件，同一条查询链路上只能出现一种，别叠加（原文第 2 节）。
- **Lambda 包装器的解析机制**：Lambda 包装器能认出 `User::getName` 对应哪个列，靠的是 `SerializedLambda`——方法引用本质上是一个可序列化的 Lambda 对象，MP 通过 `LambdaUtils.extract` 取出它内部记录的实现方法名 `getName`，再按“去 get 首字母小写”的规则还原出属性名 `name`，最后映射到列。理解这一点就明白：Lambda 包装器不是编译期魔法，而是运行期把方法引用“拆开读”；自己写的方法引用必须指向真实的 getter，写成任意 Lambda 表达式它就解析不出来了（原文小技巧节）。
- **分页的承载机制**：Service 层 `Page` 同时承载入参（当前页、每页数）与结果（total、records），物理分页由插件在 SQL 层拼 limit；复杂查询可关闭自动 count 后手写。分页对象传到 Controller 返回时，把 MP 的 `Page` 转成项目统一的分页响应结构，不要让前端直接依赖 MP 的 JSON 结构，升级时会被绑住（原文第 4 节）。
- **逻辑删除与乐观锁的拦截机制**：`@TableLogic` 字段查询自动带 `deleted=0`，自定义 SQL 要自己拼条件；恢复数据、查已删数据的场景要绕开自动条件，别改全局配置迁就个例。乐观锁生效要两个条件缺一不可：实体加 `@Version`，且注册了乐观锁拦截器；更新行数为 0 表示版本冲突，要给业务一个明确的冲突提示与重试策略，而不是笼统报“更新失败”。Flowable 的表不要乱加 MP 乐观锁，引擎自己管版本（原文第 5 节）。
- **批量插入的攒批机制**：`saveBatch` 默认 1000 一批，调大 batchSize；超大批量考虑原生 JDBC batch。MP 的 saveBatch 本质是攒批提交预编译语句，别期待它和 `rewriteBatchedStatements` 的驱动级批处理完全等价，百万级导入先小批量实测再定方案（原文第 5 节）。
- **定量算例复用**：`saveBatch` 默认 1000 一批；`IdType.ASSIGN_UUID` 生成的主键是 32 位无横线的字符串（默认实现 `DefaultIdentifierGenerator.nextUUID()` 用的是 `UUID.randomUUID().toString().replace("-", "")`，不是带 4 个横线的标准 36 位形式），建表时主键列按 `varchar(32)` 留长度就够了（原文小技巧节）。本节不引入新数字。
- **未展开的点**：原文没有给出各拦截器的完整执行顺序表与 Wrapper 生成 SQL 的完整映射规则，本节只拆解了定位、拦截器链、Lambda 解析、分页、逻辑删除与乐观锁、批量插入六条已有结论的机制；具体某条 SQL 为什么这样生成，以 MyBatis 原生篇的插件机制为准。

## 小技巧与冷知识

【小技巧】`getOne` 查到多条会抛异常，想“只取第一条”用第二个参数：`getOne(wrapper, false)`，多条时不抛异常、直接返回第一条。默认的 `getOne(wrapper)` 等价于传 `true`，结果超过一条就抛 `TooManyResultsException`；按业务唯一键查用默认版兜底，查“最新一条”这类本来就可能多条的场景记得传 `false`，别让本该兜底的查询在线上炸掉。

【小技巧】`saveOrUpdate` 默认只按主键判断是新增还是更新，想按业务唯一键判断用带 Wrapper 的重载：`saveOrUpdate(entity, new LambdaQueryWrapper<User>().eq(User::getCode, entity.getCode()))`。同步外部数据、导入时“code 已存在就更新、不存在就插入”的场景就靠它；只传实体时没有主键就永远走新增，重复导入会攒出重复行。

【小技巧】想让某个字段允许置 null，不用改全局字段策略，在字段上单独标：`@TableField(updateStrategy = FieldStrategy.IGNORED)`，该字段更新时 null 也会写进库。原文第 5 节的 `updateById` 忽略 null 是全局默认行为，逐字段放开比全局改策略安全——只对“确实需要清空”的字段开这个口子，其他字段继续受防误清空保护。

【小技巧】只取一列或不固定列时别建实体：`selectObjs(wrapper)` 直接返回第一列的值列表，取一批 id 只要一行代码；`selectMaps(wrapper)` 返回 `List<Map<String, Object>>`，报表、动态列的查询不用为了一次性字段硬造实体类。原文的 `list()` 永远返回实体集合，这两个方法是“只要数据不要实体”的轻量出口。

【小技巧】只想判断“存不存在”别拉整行：`service.exists(wrapper)` 只查存在性，不用 `selectOne` 再判空，也不用 `count` 再比大小。存在性校验、幂等判断、唯一键前置检查都用它，语义一眼就能看懂，SQL 层面也只做到“查到一条就停”。

【小技巧】`last("limit 1")` 是在 SQL 末尾直接拼原生片段，拼什么就原样追加，不做任何转义和占位符处理。只用来拼固定的 `limit 1`、`order by` 这类写死的片段，千万别把用户输入拼进去——它是 Wrapper 里唯一的“裸 SQL 出口”，拼错了就是注入口；需要动态条件时用 `eq`/`like` 这些带占位符的方法。

【小技巧】分页的 count 查询可以单独控制：`page.setSearchCount(false)` 直接跳过 count，适合“总数已知或根本不需要总数”的列表；复杂查询 count 太慢时用 `page.setOptimizeCountSql(false)`，关掉 MP 自动改写 count SQL 的优化，改用原始 SQL 包一层 count。原文第 4 节只说了“复杂查询可关闭自动 count 后手写”，这两个开关就是不用手写也能先省掉 count 开销的办法。

【小技巧】表名前缀统一配全局配置，别每张表写 `@TableName`：`mybatis-plus.global-config.db-config.table-prefix` 配好前缀后，实体类名按默认规则映射会自动带上前缀。项目里表全是 `t_` 或 `biz_` 开头时配一次就够了；只有个别表名不合规则的才单独标 `@TableName`。

【小技巧】类名和字段名默认按驼峰转下划线映射，不用每个字段都标注解：`UserOrder` 默认对应 `user_order` 表，`createTime` 默认对应 `create_time` 列，`@TableName`/`@TableField` 只在名字对不上的时候才需要写。原文第 1 节只说了“不一致时必标”，反过来就是：命名规范的表和字段，实体类可以保持干净、一个映射注解都不用写。

【冷知识】`IdType.ASSIGN_UUID` 生成的主键是 32 位无横线的字符串：默认实现 `DefaultIdentifierGenerator.nextUUID()` 用的是 `UUID.randomUUID().toString().replace("-", "")`，不是带 4 个横线的标准 36 位形式。建表时主键列按 `varchar(32)` 留长度就够了，按 36 位留也不会错，但对不上 32 位去查“为什么少了 4 位”就是白费时间；原文第 5 节只写了 ASSIGN_ID 的雪花算法，UUID 这条的格式细节容易被忽略。

【冷知识】Lambda 包装器能认出 `User::getName` 对应哪个列，靠的是 `SerializedLambda`：方法引用本质上是一个可序列化的 Lambda 对象，MP 通过 `LambdaUtils.extract` 取出它内部记录的实现方法名 `getName`，再按“去 get 首字母小写”的规则还原出属性名 `name`，最后映射到列。理解这一点就明白：Lambda 包装器不是编译期魔法，而是运行期把方法引用“拆开读”；自己写的方法引用必须指向真实的 getter，写成任意 Lambda 表达式它就解析不出来了。

## 面试与自测

1. PageHelper 和 MyBatis-Plus 分页插件为什么不能混用？神农项目里的落点是什么？
2. `updateById` 默认会忽略 null 字段，想把某个字段置 null 有哪几种办法？
3. 乐观锁生效需要哪两个条件？更新行数为 0 说明什么，应该怎么处理？

### 参考答案

1. 混用会在同一条查询链路上出两套 limit。神农项目栈里 PageHelper 1.4.3 与 MP 并存，落点是：存量 XML 查询走 PageHelper，新代码走 MP 分页插件，同一条查询链路上只能出现一种，别叠加。
2. 默认字段策略下 null 字段不更新，这是为防误清空。想置 null 可以用 `update(entity, wrapper)` 做全量更新，或调整字段策略，或用 lambdaUpdate 的 `set` 显式赋值（含置 null）。
3. 两个条件缺一不可：实体加 `@Version`，且注册了乐观锁拦截器。更新行数为 0 表示版本冲突，要给业务一个明确的冲突提示与重试策略，而不是笼统报“更新失败”。

## 关联知识

### 前置知识

- [Spring Boot](开发语言/Java/Spring/Spring-Boot.md)：starter 版本线与 Boot 对齐，MyBatis-Plus、Druid、Flowable 都要换支持 Boot 3（Jakarta）的版本，升级前逐个核对 release notes（原文关联知识节与第 6 节）。
- [多数据源](开发语言/Java/多数据源.md)：同一套 MyBatis-Plus 代码，`@DS` 一标就切库；Mapper 与 SqlSessionFactory 的绑定关系也在该篇（原文关联知识节与第 6 节）。
- [Druid](开发语言/Java/Druid.md)：连接池与慢 SQL 定位，批处理连接参数 `rewriteBatchedStatements` 的落点在该篇（原文关联知识节与第 5 节）。
- [MyBatis 原生](开发语言/Java/MyBatis/MyBatis原生.md)：Plus 覆盖不到的复杂映射、动态 SQL 与插件机制，Wrapper 拼不出来的 SQL 最终都要回 XML（原文关联知识节与第 1 节）。

- [Spring Boot](开发语言/Java/Spring/Spring-Boot.md)
- [多数据源（dynamic-datasource）](开发语言/Java/多数据源.md)
- [Druid 监控与慢 SQL 定位](开发语言/Java/Druid.md)

- [MyBatis 原生](开发语言/Java/MyBatis/MyBatis原生.md)：Plus 覆盖不到的复杂映射、动态 SQL 与插件机制。

## 深化补充（2026-12-22）

### 基础知识补充

原文讲插件与条件构造器，本节补「分页插件的计数查询账」：分页插件默认先发 count 查询再发分页查询，一次翻页两次 SQL。大表深分页时 count 与 offset 扫描都贵：offset 100 万要扫过 100 万行再丢弃。优化分三档：总数可缓存或估算时关 count；深翻页改游标分页（用上次最后 ID 作条件）；列表页限制最大页数。

```mermaid
flowchart TD
    A[分页请求] --> B{需要总数吗}
    B -->|是| C[count加分页两次查询]
    B -->|否| D[只查分页 多查一条判下页]
    C --> E{深分页吗}
    E -->|是| F[改游标分页]
```

### 深化知识

**账一：offset 成本线性增长。** 每页 20 条，第 5 万页 offset 约 100 万，数据库要定位并跳过 100 万行，耗时随页数线性涨；游标分页用索引定位起点，耗时与页数无关。后台导出、滚动加载都应游标化。

**账二：逻辑删除与唯一索引冲突。** 逻辑删除字段进唯一索引后，删后重加同键仍冲突；常见解法是唯一键带删除标记时间戳，或删除时改写唯一键。只加逻辑删除不处理唯一键，是上线后才爆的经典坑。

**反例边界：** 条件构造器拼动态条件时空集合 in 查询要拦截，否则生成非法 SQL 或全表扫。自动填充字段依赖拦截器，批量插入要确认填充是否生效，别假设。

复算代码（标准库 only，扫描行数为明示假设）：

```python
page_size = 20
for page in [1, 100, 10000, 50000]:
    offset = (page - 1) * page_size
    print('页码', page, 'offset跳过行数', offset)
print('游标分页跳过行数恒为0')
```

### 延伸知识

- 与[MyBatis原生](开发语言/Java/MyBatis/MyBatis原生.md)衔接：复杂 SQL 回原生 XML，简单 CRUD 用 Plus。
- 与[慢查询诊断](数据库/MySQL/慢查询诊断.md)衔接：深分页是慢查询常见来源，先查 offset。
- 多租户插件自动加租户条件时，跨租户报表要显式绕过并审计。

### 小技巧与冷知识

- 不需要总数的列表关 count，少一次全表计数。
- 逻辑删除加唯一键必冲突，设计表时一并定方案。

### 面试与自测（新增1问）

1. 深分页为什么慢？怎么优化？

参考答案：offset 分页要扫过并丢弃前面所有行，成本随页数线性增长，且分页插件还要多发一次 count。优化：关 count 或缓存总数、限制最大页数、改游标分页用索引定位起点。

## 深化补充一（2026-12-22）

### 基础知识补充

本节切入分页插件原理：拦截器改写SQL加LIMIT并另发count查询。类比图书馆借书：先数总册数再只取本页20本，而不是把整架书搬到桌上数。概念补齐：Page对象带current与size，插件拼方言分页语句，records回填当前页，total回填总数；不开count时total不准但省一次查询。

```mermaid
flowchart TD
    A[调用分页查询] --> B[拦截器介入]
    B --> C[执行count]
    C --> D[改写加LIMIT]
    D --> E[查当前页]
    E --> F[回填total与records]
```

### 深化知识

**定量账：** 表100万行、每页20行，深分页到第50000页偏移999980行，数据库要扫描约100万行只返回20行；改游标分页用id大于上页末尾加LIMIT 20，只扫20行。**边界反例：** 逻辑删除与租户插件叠加时count与数据查询条件必须一致，否则total对不上；多表join分页count子查询性能差，要评估关count或手写。

复算代码（标准库 only）：

```python
total=1000000
size=20
page=50000
offset=(page-1)*size
print('偏移行数',offset,'实际返回',size)
print('扫描与返回比',round((offset+size)/size))
print('游标分页扫描',size)
```

### 延伸知识

- 与[MySQL-索引与执行计划](数据库/MySQL/MySQL-索引与执行计划.md)衔接：深分页慢的根源在偏移扫描与回表。
- 与[集合框架总览](开发语言/Java/集合/集合框架总览.md)衔接：records是List，选型与遍历成本在此。

### 小技巧与冷知识

- 导出场景关count并用游标翻页，能快一个数量级。
- Page的size设负数在部分版本表示不分页，用前查版本文档。

### 面试与自测（新增1问）

1. 深分页为什么慢，怎么改？

参考答案：偏移越大扫描丢弃行越多；改游标或seek分页，用上页末尾主键作条件加LIMIT，避免大偏移。

## 深化补充二（2026-12-22）

### 基础知识补充

本节换角度看逻辑删除：删数据只打标记不真删，查询自动过滤已删行。生活类比像图书馆下架书，书还在库房，目录里查不到。逐步算：订单表 100 万行，逻辑删除 30 万行后，普通查询自动拼上未删除条件，只扫 70 万行有效数据；但物理表仍是 100 万行，索引体积不减。唯一键场景更麻烦：用户名逻辑删除后重新注册，唯一索引仍占着旧行，新行插入会冲突，需要把删除标记拼进唯一键。

```mermaid
flowchart TD
    A[执行删除] --> B[只更新删除标记]
    B --> C[查询自动过滤]
    C --> D[数据仍可恢复]
```

### 深化知识

定量账：删除比例 30% 时，每次全表扫描多读约 43% 的行数，因为要扫 100 万行才能得到 70 万行结果。定期归档已删行才能回收。边界条件：逻辑删除字段要建进常用索引，否则过滤条件走不了索引；手写原生 SQL 不会自动拼过滤条件，容易查出已删数据。反例：唯一键不含删除标记时，用户注销后同名无法再注册。易错点：以为逻辑删除等于数据不存在，合规要求真删时仍要物理清理。

```python
total, deleted = 1000000, 300000
alive = total - deleted
print("alive", alive, "extra scan pct", round(deleted / alive * 100, 1))
```

### 延伸知识

- [MyBatis原生](开发语言/Java/MyBatis/MyBatis原生.md)：手写 SQL 时的过滤责任。
- [数据库设计与范式](数据库/数据库设计与范式.md)：唯一键与删除策略的设计。

### 小技巧与冷知识

- 唯一键拼上删除标记或删除时间，注销后同名可再注册。
- 逻辑删除行定期归档到历史表，主表体积才真正可控。

### 面试与自测

问题：逻辑删除带来哪些隐藏成本？

**参考答案：** 物理数据不减，扫描与索引体积照付；唯一键会被已删行占用；手写 SQL 容易漏过滤。收益是可恢复与可审计，成本要在设计时一并算清。
