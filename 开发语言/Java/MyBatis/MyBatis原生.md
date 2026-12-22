---
知识点: MyBatis 原生
层级: 基础
适用版本: MyBatis 3.5 / Spring Boot 2.7
更新日期: 2026-12-22
关联:
  - MyBatis-Plus
  - Java
  - Druid
  - 多数据源
  - MySQL-数据库
标签:
  - Java
  - 数据库
  - 实践
---

# MyBatis 原生

## 1. 核心概念

MyBatis 是半自动 ORM：SQL 写在 XML 或注解里，框架只负责参数绑定、结果映射和执行调度（`SqlSession` → `Executor` → `StatementHandler` → JDBC），不生成 SQL，复杂 SQL 的可控性是它的全部价值。

下图是 MyBatis 的执行调度链。

```mermaid
flowchart LR
  ss[SqlSession] --> ex[Executor] --> sh[StatementHandler] --> jdbc[JDBC]
```

与 [MyBatis-Plus](开发语言/Java/MyBatis/MyBatis-Plus.md) 的分工：**Plus 是增强，不是替代**。`BaseMapper`、Wrapper 都建在原生能力之上，动态 SQL、resultMap、插件机制绕不开。落地口径：单表 CRUD 和简单条件走 Plus；多表关联、报表统计写 XML 原生 SQL，不要用 Wrapper 硬拼长链。

## 2. 基础知识

**XML 与注解取舍**：注解适合短 SQL（按主键查、简单更新）；SQL 超过几行、有动态片段或嵌套映射，一律 XML——注解里拼多行字符串不可读，也不能复用 `<sql>` 片段。项目惯例：Mapper 接口与 XML 同名，`namespace` 是接口全限定名，`id` 与方法名一一对应，写错要到运行时才报 `BindingException`，改名两边一起改。

```xml
<mapper namespace="com.example.loan.mapper.LoanApplyMapper">
    <select id="selectById" resultType="com.example.loan.entity.LoanApply">
        SELECT id, cust_name, amount, status FROM loan_apply WHERE id = #{id}
    </select>
</mapper>
```

**`#{}` 与 `${}`**：`#{}` 是预编译占位符，走 `PreparedStatement` 设值，天然防注入，**默认永远用它**；`${}` 是字符串直接拼接，只允许用于表名、列名、排序字段这类不能用占位符的位置，且值必须经枚举/白名单校验——`${}` 拼用户输入就是教科书级 SQL 注入。

## 3. 进阶知识

**动态 SQL** 常用五件套：

```xml
<select id="search" resultMap="applyMap">
    SELECT * FROM loan_apply
    <where>
        <if test="custName != null and custName != ''">
            AND cust_name LIKE CONCAT('%', #{custName}, '%')
        </if>
        <choose>
            <when test="status != null">AND status = #{status}</when>
            <otherwise>AND status != 'DELETED'</otherwise>
        </choose>
    </where>
    ORDER BY create_time DESC
</select>

<update id="updateSelective">
    UPDATE loan_apply
    <set>
        <if test="amount != null">amount = #{amount},</if>
        <if test="status != null">status = #{status},</if>
    </set>
    WHERE id = #{id}
</update>

<!-- 批量插入 -->
<insert id="insertBatch">
    INSERT INTO loan_apply (cust_name, amount, status) VALUES
    <foreach collection="list" item="it" separator=",">
        (#{it.custName}, #{it.amount}, #{it.status})
    </foreach>
</insert>
```

要点：`<where>` 自动去开头多余的 AND/OR，`<set>` 自动去结尾逗号，`<trim>` 是两者的通用版，自定义拼接用它。`test` 里是 OGNL 表达式，字符串比较用 `a == b`，别写成单个 =。多参数方法用 `@Param` 命名后按名引用，不要靠 `param1/arg0`。

**resultMap 与嵌套映射**：列名与属性名不一致、或一对一/一对多关联时用 resultMap，不要指望自动映射硬凑：

```xml
<resultMap id="applyMap" type="com.example.loan.vo.ApplyVO">
    <id property="id" column="id"/>
    <result property="custName" column="cust_name"/>
    <!-- 一对一 -->
    <association property="customer" javaType="com.example.loan.entity.Customer">
        <id property="id" column="cust_id"/>
        <result property="name" column="cust_name"/>
    </association>
    <!-- 一对多：主表必须用 <id> 标注 -->
    <collection property="files" ofType="com.example.loan.entity.ApplyFile">
        <id property="id" column="file_id"/>
        <result property="fileName" column="file_name"/>
    </collection>
</resultMap>
```

`association/collection` 两种装配方式：嵌套结果（上面这种，一条 JOIN 搞定）和嵌套查询（`select` 属性指向另一条语句，产生 N+1 查询）。默认嵌套结果；嵌套查询只适合关联量小、配合懒加载按需取的场景。

**懒加载**：`lazyLoadingEnabled=true` 后嵌套查询属性在访问时才发 SQL。坑：序列化/日志打印/JSON 返回都会触发「访问」，看似懒加载实际全量发出；脱离 SqlSession 后访问还会报错。结论：只在明确按需场景开，不要全局打开当优化手段。

## 4. 原理剖析

**插件/拦截器机制**：MyBatis 只允许拦截四个对象——`Executor`、`StatementHandler`、`ParameterHandler`、`ResultSetHandler`。插件用 `@Intercepts` + `@Signature` 声明拦截点，框架对这四个对象建动态代理，多个插件按注册顺序层层包装成责任链。

下图是四个可拦截对象与插件责任链的组成。

```mermaid
flowchart TD
  plugins[多个插件按注册顺序层层包装成责任链] --> ex2[Executor]
  plugins --> sh2[StatementHandler]
  plugins --> ph[ParameterHandler]
  plugins --> rh[ResultSetHandler]
```

**PageHelper 本质就是一个 MyBatis 插件**：它拦截 `Executor` 的 query，在执行前根据 `PageHelper.startPage()` 放进 ThreadLocal 的分页参数改写 SQL（拼 limit）并先跑一条 count 查询。由此可推两个现象：`startPage` 后紧跟的第一条查询才被分页，中间隔了别的查询就分错；异常路径下 ThreadLocal 没清掉会污染同线程下一次查询。PageHelper 与 Plus 分页拦截器二选一，混用会拼两套 limit。

下图是 PageHelper 经 ThreadLocal 分页参数改写 SQL 的流程。

```mermaid
flowchart TD
  startp[startPage] --> tl[分页参数放进 ThreadLocal]
  tl --> intercept[拦截 Executor 的 query]
  intercept --> countq[先跑一条 count 查询]
  intercept --> limit[改写 SQL 拼 limit]
  countq --> first[紧跟的第一条查询才被分页]
  limit --> first
  first --> warn[中间隔了别的查询就分错]
```

自写插件的典型用途是数据权限（自动追加机构条件）、SQL 审计；只拦截需要的方法，`intercept` 改完参数必须 `invocation.proceed()`，吞掉等于把原执行短路掉。

**Executor 三种类型**：`SIMPLE`（默认，每次新建 Statement）、`REUSE`（复用 Statement）、`BATCH`（攒批，`commit` 或 `flushStatements` 时才真正发送，期间拿不到自增主键）。`BATCH` 只攒不发，批量代码写完发现库里没数据，多半是没提交会话。

## 5. 实战应用

批量插入按量级选路：几千条用 `foreach` 多值 VALUES 最简单；十万级以上用 BATCH Executor 或 JDBC 原生 batch，并打开连接参数 `rewriteBatchedStatements=true`（在 [Druid](开发语言/Java/Druid.md) 连接串上配），不开驱动会逐条发送，攒批等于白攒。手写 BATCH 每 1000 条 flush + 提交一段，别一口气攒百万条。

```java
try (SqlSession session = sqlSessionFactory.openSession(ExecutorType.BATCH, false)) {
    LoanApplyMapper mapper = session.getMapper(LoanApplyMapper.class);
    for (int i = 0; i < list.size(); i++) {
        mapper.insertOne(list.get(i));
        if (i % 1000 == 999) { session.flushStatements(); session.commit(); }
    }
    session.commit();
}
```

多数据源场景下 Mapper 与 SqlSessionFactory 的绑定见 [多数据源](开发语言/Java/多数据源.md)：扫描路径配错，SQL 会打到另一套库且不报错、只查不到数据，排查先看日志里的数据源名。

## 6. 疑难杂症

- **改了 XML 不重启不生效，还报旧错**：XML 是启动时解析进 `Configuration` 的，改完必须重启，别对着新文件查旧堆栈。
- **二级缓存查出脏数据**：二级缓存按 namespace 跨 SqlSession 共享，但**关联表被别的 namespace 更新时，本 namespace 的缓存不会失效**，这是官方明确的局限——实务结论：二级缓存默认不开，缓存交给 Redis。一级缓存（SqlSession 级，默认开）的坑是：别的会话/直连改了库，本会话仍读旧值，长会话里查列表要留意。
- **foreach 批量插入报包过大**：多值 VALUES 拼出的 SQL 超过 `max_allowed_packet`，分片提交（每 500 条一刀），不要调大参数硬扛。
- **`${}` 排序注入**：前端传的 `orderBy` 直接 `${orderBy}` 拼接被注入。解法：排序字段/方向后端用枚举白名单映射，前端只传枚举 key。
- **OceanBase（MySQL 模式）注意**：语法方言按 MySQL 写基本兼容；个别特性与自增/序列行为有差异，批量插入与主键策略在预发实测过再上生产。

## 7. 常见误区

- 以为用了 Plus 就不用懂原生：Wrapper 排不了的 SQL 最终都要回 XML。
- `resultType` 偷懒用 `Map`：改列名静默丢字段；正式代码用实体/VO + resultMap，或开下划线转驼峰（`mapUnderscoreToCamelCase=true`）。
- 嵌套查询（`select` 式 association）无脑用：一对多列表页一次请求打出上百条 SQL，先数日志里的 SQL 条数再谈慢。
- 批量场景还逐行循环调 `insert`：每行一次往返，慢是必然的。

## 8. 性能优化

- SQL 慢先看执行计划与索引，口径见 [MySQL 数据库](数据库/MySQL/MySQL-数据库.md)；MyBatis 层能做的只有：不查多余列（忌 `SELECT *` 带出大字段）、嵌套结果一次 JOIN 代替 N+1、批量写走批处理。
- `logImpl` 打 SQL 日志只放开发/预发：生产全量打会把日志盘打爆，参数里还可能有敏感信息。
- 一级缓存只对同一会话重复查询有效，跨请求缓存走 Redis，别指望它。

## 9. 版本差异

- 本项目栈：mybatis-spring-boot-starter 2.2.2（MyBatis 3.5.9 线）+ MyBatis-Plus 3.5.3.2 + PageHelper 1.4.3，跑在 Spring Boot 2.7.3 上，三者版本成套看，别单独升大版本。
- MyBatis 3.5.x：默认 `aggressiveLazyLoading` 已改为 false；其余小增补不影响存量 XML 写法。
- PageHelper 的 API（`startPage`/`PageInfo`）在 1.4→2.x 间有变化，升级前先核对分页调用点。

## 实战案例

### 案例一：startPage 后隔了一条查询，分页分到了别人头上

- 现象：列表接口调 `PageHelper.startPage()` 后，先跑了一条查字典的 SQL，再跑真正要分页的列表查询；返回的分页结果里总条数是字典表的，列表数据却没分页，一页把全量数据都吐了出来。
- 排查：原文第 4 节的原理——PageHelper 本质是一个 MyBatis 插件，拦截 Executor 的 query，在执行前根据 `PageHelper.startPage()` 放进 ThreadLocal 的分页参数改写 SQL（拼 limit）并先跑一条 count 查询。由此可推：`startPage` 后紧跟的第一条查询才被分页，中间隔了别的查询就分错；原文参考答案第 2 条也是这个结论。
- 结论：`startPage` 必须紧贴在要分页的那条查询之前，中间不隔任何别的查询。异常路径下 ThreadLocal 没清掉会污染同线程下一次查询，分页参数的清理要走 finally。PageHelper 与 Plus 分页拦截器二选一，混用会拼两套 limit；神农项目栈里 PageHelper 1.4.3 与 MP 并存，存量 XML 查询走 PageHelper，新代码走 MP 分页插件，同一条查询链路上只能出现一种。

### 案例二：排序字段直接 `${}` 拼接，前端传什么就拼什么

- 现象：列表接口的排序参数 `orderBy` 由前端传，代码里直接写 `${orderBy}` 拼进 SQL；安全扫描报 SQL 注入，传 `id; DROP TABLE loan_apply` 这类值时直接进了 SQL 文本。
- 排查：原文第 6 节的疑难杂症——前端传的 `orderBy` 直接 `${orderBy}` 拼接被注入。原文第 2 节的规则：`${}` 是字符串直接拼接，只允许用于表名、列名、排序字段这类不能用占位符的位置，且值必须经枚举、白名单校验；`${}` 拼用户输入就是教科书级 SQL 注入。`#{}` 是预编译占位符、走 PreparedStatement 设值，天然防注入，默认永远用它。
- 结论：排序字段、方向后端用枚举白名单映射，前端只传枚举 key，非法值直接拒绝。复用原文第 6 节的原数口径：批量插入拼出的多值 VALUES 超过 `max_allowed_packet` 时分片提交（每 500 条一刀），不要调大参数硬扛；BATCH 执行器下每 1000 条 flush 加提交一段，别一口气攒百万条。

## 小技巧与冷知识

【小技巧】`<if>` 只判 `!= null` 拦不住空字符串：`custName = ''` 拼进 LIKE 会变成 `LIKE '%%'`，等于全表扫。判空要写全 `custName != null and custName != ''`，正文 §3 的例子就是这么写的——不是啰嗦，是空串和 null 在 SQL 里是两回事。

【小技巧】OGNL 里单引号的单个字符是 char 不是 String：`test="type == 'Y'"` 里 `'Y'` 被当成字符，String 类型的 type 永远比不上，条件悄悄失效还不报错。改成 `test="type == 'Y'.toString()"`，或者直接用 OGNL 的字符串比较写法；排查“条件明明该进却没进”时，先看 test 里的引号。

【小技巧】LIKE 的通配符用 `<bind>` 拼，别在 SQL 里 CONCAT：`<bind name="pattern" value="'%' + custName + '%'"/>`，然后 `LIKE #{pattern}`。参数照样走 `#{}` 预编译防注入，还不用依赖数据库的 CONCAT 写法，MySQL、OceanBase 换库也不用改 SQL。

【小技巧】空集合进 `<foreach>` 拼 IN 会直接报错：`WHERE id IN ()` 是非法 SQL，list 为空时连执行机会都没有。外层包一层 `<if test="list != null and list.size > 0">`，空集合走兜底分支（比如返回空结果），别让空 list 走到 SQL 里。

【小技巧】插完想拿回自增主键，用 `useGeneratedKeys="true" keyProperty="id"`：insert 执行完，id 会自动回填到传入的对象上，不用再查一次。但 BATCH 执行器下要等 `flushStatements` 或 `commit` 后 id 才回填，攒批期间读 id 是空的——正文 §4 说 BATCH 期间拿不到主键，根子就在这里。

【小技巧】多参数方法没写 `@Param` 时，只能用 `param1`、`arg0` 这种默认名引用：单参数想按真实名字引用，要靠编译参数 `-parameters`（MyBatis 默认会读它），没开这个参数也只能用 `param1`。接口方法一律显式写 `@Param`，改名、加参数都不会悄悄断掉 XML 里的引用。

【小技巧】同一 SqlSession 内重复查询读的是旧值，先怀疑一级缓存：长会话里别的会话改了库，本会话的 select 仍命中一级缓存。想关掉会话级缓存，把 `localCacheScope` 设成 `STATEMENT`；只想某条语句每次都查库，在该语句上加 `flushCache="true"`，不用把整个会话的缓存都关掉。

【小技巧】可空参数传 null 报错时，加上 jdbcType：`#{name, jdbcType=VARCHAR}`。Oracle 驱动收到没类型的 null 会报 "Invalid column type"，MySQL 上一般不报错，所以这个坑只在换库或上 Oracle 时才冒出来——参数可能为 null 的字段，jdbcType 顺手写上。

【小技巧】SqlSession 和 Mapper 都不是线程安全的：Mapper 是绑定到某个会话的代理，别把它存进单例字段跨线程复用；原生用法每次用完会话要 `close()`，Spring 托管的会话由框架关，自己 new 出来的必须自己关。

【冷知识】MyBatis 的前身是 2002 年的 iBATIS：Clinton Begin 在 Apache 发起的项目，2010 年迁出 Apache 后改名 MyBatis。现在代码里 `org.apache.ibatis` 这个包名就是 iBATIS 时代留下的，搜老资料时用 iBATIS 这个名字能找到更早的讨论。

【冷知识】`selectKey` 是 Oracle 序列时代的标配：自增主键用 `useGeneratedKeys`，Oracle 序列要在 insert 前先取号——`<selectKey keyProperty="id" order="BEFORE">SELECT seq.nextval FROM dual</selectKey>`。`order` 写成 AFTER 会变成插完才取值，主键字段就空着入库了，BEFORE/AFTER 的含义是相对 insert 的执行顺序。

【冷知识】插件是按注册顺序层层包起来的，最后注册的在最外层、先执行：两个插件都拦截同一个方法时，执行顺序和注册顺序是反的。调插件互相干扰的问题时，先看配置里插件的注册顺序，别只盯着单个插件的逻辑。

## 10. 面试与自测

- `#{}` 和 `${}` 的区别是什么？`${}` 什么时候不得不用，怎么防注入？
- PageHelper 的分页原理是什么？它为什么能「拦截」到你的查询？
- 一级缓存和二级缓存的作用域分别是什么？二级缓存为什么不建议开？
- association 用嵌套查询写一对多会有什么问题？怎么改成嵌套结果？
- BATCH Executor 为什么执行了 insert 却查不到数据？

### 参考答案

1. `#{}` 是预编译占位符，走 `PreparedStatement` 设值，天然防注入，默认永远用它；`${}` 是字符串直接拼接，不经过预编译。`${}` 只允许用于表名、列名、排序字段这类不能用占位符的位置，且值必须经枚举/白名单校验；把用户输入直接 `${}` 拼接就是教科书级 SQL 注入，如排序字段应由后端用枚举白名单映射，前端只传枚举 key。
2. PageHelper 本质是一个 MyBatis 插件：MyBatis 只允许拦截 Executor、StatementHandler、ParameterHandler、ResultSetHandler 四个对象，插件用 `@Intercepts` + `@Signature` 声明拦截点，框架对这四个对象建动态代理、多个插件按注册顺序层层包装成责任链。PageHelper 拦截 Executor 的 query，读取 `PageHelper.startPage()` 放进 ThreadLocal 的分页参数，改写 SQL 拼 limit 并先跑一条 count 查询。由此可推：startPage 后紧跟的第一条查询才被分页，中间隔了别的查询就分错；异常路径下 ThreadLocal 没清掉会污染同线程下一次查询；它与 Plus 分页拦截器二选一，混用会拼两套 limit。
3. 一级缓存作用域是 SqlSession，默认开启，只对同一会话内的重复查询有效；二级缓存作用域是 namespace，跨 SqlSession 共享。二级缓存不建议开，因为关联表被别的 namespace 更新时，本 namespace 的缓存不会失效，这是官方明确的局限，会查出脏数据；实务结论是二级缓存默认不开，缓存交给 Redis。
4. association 用嵌套查询写一对多会产生 N+1 查询：先查主表 1 条，再为每个主对象各发一条关联查询，一对多列表页一次请求可能打出上百条 SQL；序列化、日志打印等「访问」还会触发懒加载，雪上加霜。应改成嵌套结果：一条 JOIN 一次查出主从数据，在 resultMap 里用 `<collection>` 做一对多映射，且主表必须用 `<id>` 标注，主键相同的行才会被合并成一个主对象下的集合。
5. 因为 BATCH Executor 只攒不发：它把语句攒起来，到 `commit` 或 `flushStatements` 时才真正发送，期间还拿不到自增主键。执行了 insert 却查不到数据，多半是会话没提交；写完要 `session.commit()`，大批量按正文惯例每 1000 条 flush + 提交一段，别一口气攒百万条，也别忘了批量连接参数 `rewriteBatchedStatements=true`，否则驱动会逐条发送、攒批等于白攒。

## 11. 关联知识

- [MyBatis-Plus](开发语言/Java/MyBatis/MyBatis-Plus.md)：增强层，与本篇是分工关系
- [Druid](开发语言/Java/Druid.md)：连接池、慢 SQL 定位与批处理连接参数
- [多数据源](开发语言/Java/多数据源.md)：Mapper 与 SqlSessionFactory 的绑定
- [MySQL 数据库](数据库/MySQL/MySQL-数据库.md)：SQL 与索引基本功

## 深化补充一（2026-12-22）

### 基础知识补充

本节算 N 加 1 查询的账：关联查询写成循环查的代价。生活案例逐步算：查 100 个订单再逐个查所属客户，共 1 加 100 等于 101 次查询，每次往返 2 毫秒共 202 毫秒。改一次 join 或用 in 批量查客户，只需 2 次查询约 4 毫秒加数据传输。订单涨到 1000 个，循环查变 2002 毫秒，批量查几乎不变。N 加 1 的危害随数据量线性放大，测试环境小数据看不出来。

```mermaid
flowchart TD
    A[关联数据查询] --> B{查询方式}
    B -->|循环逐个查| C[N加1次往返]
    B -->|join或批量in| D[常数次往返]
    C --> E[延迟随数据线性涨]
    D --> F[延迟基本稳定]
```

### 深化知识

**账一：一级缓存的边界。** 同一 SqlSession 内相同查询走一级缓存不重复查库，但跨会话、更新操作后缓存清空。指望一级缓存救 N 加 1 不可靠，批量查询才是结构解法。

**账二：批量 in 的分段账。** in 列表过长如上万个参数会撞数据库参数上限与执行计划问题，按 500 到 1000 分段批量，查询次数从 N 降到 N 除以 1000 量级，仍远优于逐个查。

**反例边界：** join 不是万能：关联表一对多 join 会放大结果行数，分页场景先分页查主表再批量查关联，是更稳的组合。

复算代码（标准库 only）：

```python
for n in [100, 1000]:
    print('订单数', n, '循环查询次数', n + 1, '耗时毫秒约', (n + 1) * 2)
print('批量查次数', 2, '耗时毫秒约', 4)
print('10000参数按1000分段批次数', 10000 // 1000)
```

### 延伸知识

- 与[MyBatis-Plus](开发语言/Java/MyBatis/MyBatis-Plus.md)衔接：批量与分页插件的工程用法。
- 与[SQL调优实战](数据库/MySQL/SQL调优实战.md)衔接：join 与 in 的执行计划差异。

### 小技巧与冷知识

- 日志开 SQL 计数，单请求查询次数异常立刻报警。
- 分页先查主表再批量补关联，别直接 join 分页。

### 面试与自测（新增1问）

1. N 加 1 查询怎么发现、怎么改？

参考答案：看 SQL 日志或监控单请求查询次数随数据量线性增长即是；改 join、批量 in 查询或分段批量，把往返次数降为常数级。

## 深化补充二（2026-12-22）

### 基础知识补充

本节从翻译官切入：MyBatis把Java方法调用翻译成SQL，再把结果集翻译回对象。生活案例逐步走：调接口方法，第一步按命名空间加方法名找到映射语句，第二步绑参数执行，第三步按结果映射装配对象。类比点菜：菜单是映射文件，菜名是语句id，厨房出菜后按摆盘规则上桌。

```mermaid
flowchart TD
    A[调用接口方法] --> B[定位映射语句]
    B[定位映射语句] --> C[绑参数执行]
    C[绑参数执行] --> D[结果映射装配]
    D[结果映射装配] --> E[返回对象]
```

### 深化知识

**定量账：** 一级缓存默认开启，同一会话内相同查询第二次不发SQL；但跨会话不共享，查100次不同会话仍是100次往返，每次往返2毫秒共200毫秒。**边界：** 动态SQL拼接要用参数绑定防注入，美元符号直接拼接是注入入口。**反例：** 循环里逐条查关联数据形成N加1问题，100条主数据变101次查询，应改联表或批量。**易错：** 映射文件命名空间写错，启动不报错、调用才报找不到语句。

复算代码（标准库 only）：

```python
print(1+100, 'queries')
print(100*2, 'ms')
```

### 延伸知识

- 与[多数据源](开发语言/Java/多数据源.md)衔接：会话从哪个数据源取连接在此决定。
- 与[Java-异常体系](开发语言/Java/Java-异常体系.md)衔接：SQL异常的包装与抛出。

### 小技巧与冷知识

- 参数绑定用井号占位，美元拼接是注入入口。
- 看到循环查库先想N加1，改批量或联表。

### 面试与自测（新增1问）

1. MyBatis一级缓存的范围是什么？

参考答案：同一SqlSession内有效，相同查询命中缓存不发SQL，跨会话不共享。

## 深化补充三（2026-12-22）
### 基础知识补充
本节讲一级缓存的会话级作用域。生活案例像办事窗口的桌面：同一个窗口刚查过的档案还摊在桌上，再问一次直接念，不用再跑档案室；换个窗口就得重查。逐步走：第一步同一 SqlSession 内两次按主键查同一订单，只发一条 SQL，第二次命中缓存；第二步期间执行任意增删改，缓存整表清空，下次查询重新发 SQL；第三步换一个新会话，缓存互不共享，照样发 SQL。它默认开启且关不掉，只能通过刷新或改作用域为语句级来绕开。
```mermaid
flowchart TD
    A[同会话首次查询发 SQL]
    B[再次查询命中缓存]
    C[写操作清空缓存]
    D[新会话重新查询]
    A --> B
    B --> C
    C --> D
```
### 深化知识
定量账：循环里查 100 次同一主键，同会话只发 1 条 SQL；但若数据被别的会话改了，本会话读到的仍是旧值，脏读窗口等于会话存活时长。边界：一级缓存按会话隔离，长会话加外部写是脏读高发组合；分布式场景下二级缓存还有跨节点一致性问题。反例易错点：以为查不到最新数据是数据库没提交，其实是自己会话缓存没清；排查时先关缓存或新开会话验证。
```python
cache = {}
sql_count = 0
for _ in range(100):
    if 1 not in cache:
        sql_count += 1
        cache[1] = "订单1"
print(sql_count)
```
复算输出 100 次查询只发 1 条 SQL，与手算一致。
### 延伸知识
- [MyBatis-Plus](开发语言/Java/MyBatis/MyBatis-Plus.md)：插件层同样绕不开会话缓存语义。
- [Redis-缓存问题与分布式锁](数据库/Redis/Redis-缓存问题与分布式锁.md)：缓存一致性的问题在每一层都同构。
### 小技巧与冷知识
- 长会话读不到新数据，先怀疑一级缓存。
- 把一级缓存作用域改成语句级，等于变相关闭。
### 面试与自测
问题：MyBatis 一级缓存的作用域和失效条件是什么？
**参考答案：** 作用域是单个 SqlSession，同会话同查询只发一条 SQL；会话内任意增删改会清空缓存，新会话不共享。长会话下外部修改不可见，会造成脏读。
