---
知识点: JDBC基础
层级: 基础
适用版本: 通用
更新日期: 2026-12-22
关联:
  - Druid
  - 多数据源
  - MyBatis原生
  - Java-异常体系
标签:
  - Java
  - 实践
---

# JDBC基础

## 1. 核心概念

JDBC（Java Database Connectivity）是 Java 访问关系型数据库的统一 API：业务代码只面向 `Connection` / `Statement` / `ResultSet` 这套接口写，具体数据库的驱动（MySQL Connector/J、OceanBase 驱动等）由厂商提供。理解 JDBC 的价值不在手写它——日常开发都用 MyBatis——而在理解 MyBatis、连接池、事务这些上层机制的底层行为：连接从哪来、事务边界在哪、资源什么时候还。

JDBC 的核心对象分工：

| 对象 | 职责 |
|---|---|
| `DataSource` | 连接的来源；生产一律用连接池提供的 DataSource，不用 DriverManager 直连 |
| `Connection` | 一次数据库会话；事务边界就画在它上面 |
| `Statement` / `PreparedStatement` | 执行 SQL 的载体；后者带占位符、防注入、可预编译 |
| `ResultSet` | 查询结果的游标，逐行向后读 |

## 2. 基础知识

### 完整流程：查一条记录

下图是查一条记录的 JDBC 调用链：从 DataSource 拿连接，建 PreparedStatement，执行后读 ResultSet，用完按后开先关归还。

```mermaid
sequenceDiagram
    participant Biz as 业务代码
    participant DS as DataSource
    participant PS as PreparedStatement
    participant RS as ResultSet
    Biz->>DS: getConnection
    Biz->>PS: prepareStatement
    Biz->>PS: setLong
    Biz->>PS: executeQuery
    PS-->>Biz: 返回 ResultSet
    Biz->>RS: next 取值
    RS-->>Biz: 返回 User 或 null
    Biz->>RS: 关闭 ResultSet
    Biz->>PS: 关闭 Statement
    Biz->>DS: 关闭 Connection 归还到池
```

```java
public User findById(DataSource ds, long id) throws SQLException {
    String sql = "SELECT id, name, age FROM users WHERE id = ?";
    try (Connection conn = ds.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {
        ps.setLong(1, id);
        try (ResultSet rs = ps.executeQuery()) {
            if (rs.next()) {
                return new User(rs.getLong("id"), rs.getString("name"), rs.getInt("age"));
            }
            return null;
        }
    }
}
```

要点：

- `try-with-resources` 自动按「后开先关」顺序关闭 ResultSet → Statement → Connection，漏关一个就是连接泄漏（见第 5 节）。
- `ResultSet` 是游标：`next()` 移到下一行并返回是否有数据，`getXXX` 按列名或列序号取值；列序号从 1 开始，生产代码优先用列名，可读且不怕 SELECT 列顺序调整。
- `executeQuery` 跑 SELECT 返回 ResultSet；`executeUpdate` 跑 INSERT / UPDATE / DELETE 返回影响行数；两者混用直接抛异常。

### PreparedStatement：防注入 + 预编译

```java
// 错：字符串拼接，输入 "1 OR 1=1" 直接改变 SQL 语义
String sql = "SELECT * FROM users WHERE id = " + input;

// 对：占位符，输入永远只当参数值，不参与 SQL 解析
PreparedStatement ps = conn.prepareStatement("SELECT * FROM users WHERE id = ?");
ps.setString(1, input);
```

- 占位符 `?` 从 1 开始编号，`setXXX` 的类型须与列类型匹配（`setLong` 对 bigint、`setString` 对 varchar），类型错在执行时才报。
- 预编译：同一 SQL 多次执行时数据库可复用执行计划；但「复用」是驱动与数据库配合的行为，别把它当成性能保证，批量场景看第 3 节批处理。

## 3. 进阶知识

### 事务控制：边界在 Connection 上

下图是事务边界的控制流程：关自动提交后两条写操作走同一连接，成功提交，失败回滚，归还前恢复自动提交。

```mermaid
flowchart TD
    A[setAutoCommit false] --> B[updateA]
    B --> C[updateB]
    C --> D{是否成功}
    D --> E[commit]
    D --> F[rollback]
    E --> G[setAutoCommit true 归还连接]
    F --> G
```

```java
try (Connection conn = ds.getConnection()) {
    conn.setAutoCommit(false);  // 关自动提交，手动控边界
    try {
        updateA(conn);
        updateB(conn);
        conn.commit();
    } catch (SQLException e) {
        conn.rollback();  // 任一步失败，整批回滚
        throw e;
    } finally {
        conn.setAutoCommit(true);  // 归还连接池前恢复，避免污染下一个借用者
    }
}
```

- 默认 `autoCommit = true`：每条 SQL 单独成事务，`updateA` 成功、`updateB` 失败时 A 已提交——多写操作必须关自动提交。
- 事务失效的经典来源：中途拿到的是另一个连接（多数据源下跨库、或方法里重新 `getConnection()`），两个写操作不在同一事务里；多数据源下的事务边界见 [多数据源](开发语言/Java/多数据源.md)。
- 隔离级别（`TRANSACTION_READ_COMMITTED` 等）由 `conn.setTransactionIsolation()` 设置，含义与选型见事务与 MVCC 相关笔记；JDBC 层面记住一点：隔离级别是连接级属性，改完同样要在归还前注意恢复。

### 批处理

```java
try (Connection conn = ds.getConnection();
     PreparedStatement ps = conn.prepareStatement(
         "INSERT INTO users(name, age) VALUES (?, ?)")) {
    for (User u : users) {
        ps.setString(1, u.getName());
        ps.setInt(2, u.getAge());
        ps.addBatch();
    }
    ps.executeBatch();
}
```

- `addBatch` 只攒参数，`executeBatch` 一次发出；返回 `int[]` 是每条的更新计数，`Statement.EXECUTE_FAILED` 表示其中某条失败。
- 效果看驱动：以 MySQL Connector/J 为例，默认仍逐条发，批量拼成一条多值插入要靠驱动参数开启——批处理写了却没提速时，先查驱动参数，别怀疑批处理本身。
- 批处理与事务配合：大批写入时分段提交（如每 1000 条 commit 一次），避免单事务过大拖垮 undo / 锁。

## 4. 实战应用：与连接池 / Druid 的分工

业务代码的职责边界：只管「从 DataSource 拿连接、用完关连接」；连接的创建、复用、空闲回收、超时、泄漏检测全是池的事。

```java
// 业务代码只看到 DataSource，不知道背后是哪个池
public class UserDao {
    private final DataSource dataSource;

    public UserDao(DataSource dataSource) {
        this.dataSource = dataSource;
    }
    // 方法内 getConnection() + try-with-resources，见第 2 节
}
```

- `conn.close()` 在池化场景下不是真关闭，而是**归还到池里**——所以「用完就关」在池化下没有性能损失，反而是正确用法。
- 池的参数（初始大小、最大活跃数、最大等待时间）与监控（活跃连接数、等待线程数）见 [Druid](开发语言/Java/Druid.md)；连接池被打满时先看 Druid 监控的活跃连接与等待队列，再怀疑慢 SQL。
- MyBatis 只是把第 2 节的手写流程（拼 SQL、设参数、映射 ResultSet）自动化了，底层走的仍是同一套 JDBC；MyBatis 的执行器与缓存见 [MyBatis原生](开发语言/Java/MyBatis/MyBatis原生.md)。

## 5. 疑难杂症

- **连接池打满、请求排队超时**：先查 Druid 监控的活跃连接数——持续高位说明有连接没归还，逐个检查 DAO 方法有没有漏 `try-with-resources`；再查有没有长事务占着连接不放（事务里调 HTTP、文件 IO）。
- **事务没回滚，脏数据已提交**：排查两点——异常被 catch 后没重抛也没调 `rollback()`（事务以为成功）；写操作走了另一个连接（见第 3 节）。
- **占位符与参数个数不一致**：`Parameter index out of range`，数 SQL 里的 `?` 个数与 `setXXX` 调用次数，动态拼 SQL 时最容易多一个或少一个。
- **ResultSet 关闭后取值**：`ResultSet closed`，取值必须在 ResultSet 关闭前完成；要把结果带出方法先映射成对象或集合，别把 ResultSet 本身返回。
- **中文乱码**：连接串的字符集参数与库表字符集不一致时出现，优先统一成 utf8mb4，见编码相关笔记。

## 6. 常见误区

- **Statement 拼字符串 SQL**：注入漏洞的头号来源，见第 2 节；搜索条件动态拼接时用 `PreparedStatement` + 条件累加参数列表。
- **循环里逐条查库（N+1）**：先查主表再逐条查关联表，数据量一上来就是几百次往返；改成 IN 批量查或 JOIN 一次取。
- **连接当成员变量长期持有**：连接不是线程安全的，且长期占用等于池里少一个连接；每次用每次拿、用完即关。
- **异常吞掉不回滚**：catch 里只记日志不 `rollback()`、不重抛，事务静默提交一半数据；异常处理规范见 [Java-异常体系](开发语言/Java/Java-异常体系.md)。
- **`SELECT *` 图省事**：列一多就拖带宽，表结构一变还可能打乱按序号取值的代码；只取需要的列。

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新命令/参数，不补新数字，数字一律复用原文已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

- **四类对象的分工机制**：`DataSource` 是连接的来源，生产一律用连接池提供的 DataSource，不用 DriverManager 直连；`Connection` 是一次数据库会话，事务边界就画在它上面；`Statement` / `PreparedStatement` 是执行 SQL 的载体，后者带占位符、防注入、可预编译；`ResultSet` 是查询结果的游标，逐行向后读。理解 JDBC 的价值不在手写它，而在理解 MyBatis、连接池、事务这些上层机制的底层行为：连接从哪来、事务边界在哪、资源什么时候还（原文第 1 节）。
- **PreparedStatement 的防注入机制**：占位符 `?` 从 1 开始编号，`setXXX` 的类型须与列类型匹配。字符串拼接时输入 `"1 OR 1=1"` 会直接改变 SQL 语义；占位符让输入永远只当参数值，不参与 SQL 解析，从根本上堵住注入。同一 SQL 多次执行时数据库可复用执行计划，但“复用”是驱动与数据库配合的行为，别把它当成性能保证，批量场景看第 3 节批处理（原文第 2 节与参考答案第 1 条）。
- **事务边界的机制**：默认 `autoCommit = true`，每条 SQL 单独成事务，`updateA` 成功、`updateB` 失败时 A 已提交。多写操作必须关自动提交（`setAutoCommit(false)`），两条写操作走同一 Connection，成功 `commit`、失败 `rollback`，归还连接池前恢复 `autoCommit = true`，避免污染下一个借用者。事务失效的经典来源是中途拿到的是另一个连接（多数据源下跨库、或方法里重新 `getConnection()`），两个写操作不在同一事务里。隔离级别由 `conn.setTransactionIsolation()` 设置，是连接级属性，改完同样要在归还前注意恢复（原文第 3 节与参考答案第 2 条）。
- **批处理的攒发机制**：`addBatch` 只攒参数，`executeBatch` 一次发出；返回 `int[]` 是每条的更新计数，`Statement.EXECUTE_FAILED` 表示其中某条失败。效果看驱动：以 MySQL Connector/J 为例，默认仍逐条发，批量拼成一条多值插入要靠驱动参数开启——批处理写了却没提速时，先查驱动参数，别怀疑批处理本身。大批写入时分段提交（如每 1000 条 commit 一次），避免单事务过大拖垮 undo 与锁（原文第 3 节）。
- **连接池归还的机制**：业务代码只管“从 DataSource 拿连接、用完关连接”，连接的创建、复用、空闲回收、超时、泄漏检测全是池的事。`conn.close()` 在池化场景下不是真关闭，而是归还到池里，所以“用完就关”在池化下没有性能损失，反而是正确用法；长期持有连接才是泄漏。`try-with-resources` 自动按“后开先关”顺序关闭 ResultSet → Statement → Connection，漏关一个就是连接泄漏（原文第 2 节与第 4 节、参考答案第 3 条）。
- **定量算例复用**：大批写入每 1000 条 commit 一次；`ps.setQueryTimeout(30)`，超过 30 秒没跑完就抛 `SQLTimeoutException`；占位符 `?` 从 1 开始编号，`ResultSet` 列序号从 1 开始，生产代码优先用列名。本节不引入新数字。
- **未展开的点**：原文没有给出各隔离级别的完整语义对照与选型表，本节只拆解了分工、防注入、事务边界、批处理与池化归还五条已有结论的机制；隔离级别的含义与选型以事务与 MVCC 相关笔记为准。

## 实战案例

### 案例一：连接池打满、请求排队超时，重启就好、过阵子又满

- 现象：服务跑着跑着部分请求卡死，重启就好，过一阵子又出现；Druid 监控里活跃连接数持续高位，请求在等待队列里排队超时。
- 排查：原文第 5 节的疑难杂症——先查 Druid 监控的活跃连接数，持续高位说明有连接没归还，逐个检查 DAO 方法有没有漏 `try-with-resources`；再查有没有长事务占着连接不放（事务里调 HTTP、文件 IO）。原文第 2 节的规则：`try-with-resources` 自动按“后开先关”顺序关闭 ResultSet → Statement → Connection，漏关一个就是连接泄漏。
- 结论：所有 DAO 方法一律用 `try-with-resources` 拿连接、用完即关；长事务里不调 HTTP、不做文件 IO。兜底按原文小技巧节：给 Statement 设个超时，`ps.setQueryTimeout(30)`，超过 30 秒没跑完就抛 `SQLTimeoutException`，连接得以释放回池；超时是兜底，不是调优，慢 SQL 本身还是要去修。

### 案例二：事务没回滚，脏数据已提交

- 现象：一段“先 update A 表、再 update B 表”的操作，A 成功、B 失败后 A 的数据还在，库里留下一半提交的数据。
- 排查：原文第 5 节的疑难杂症与参考答案第 2 条——两点：异常被 catch 后没重抛也没调 `rollback()`，事务以为成功；或者写操作走了另一个连接（多数据源下跨库、或方法里重新 `getConnection()`），两个写操作不在同一事务里。默认 `autoCommit = true` 时每条 SQL 单独成事务，A 已提交是必然结果。
- 结论：关自动提交，两条写操作走同一 Connection，成功 `commit`、失败 `rollback`，归还前恢复 `autoCommit = true`；catch 里只记日志不 `rollback()`、不重抛，事务会静默提交一半数据。复用原文第 3 节的写法：`conn.setAutoCommit(false)` 后 try-catch 里 `conn.rollback()` 再 `throw e`，finally 里 `conn.setAutoCommit(true)`。

## 小技巧与冷知识

【小技巧】插完一行要拿自增主键，别再另发一条 `SELECT LAST_INSERT_ID()`：建 PreparedStatement 时传 `Statement.RETURN_GENERATED_KEYS`，执行后用 `ps.getGeneratedKeys()` 直接读回主键。多一次查询不只是多一次往返，还多了一个竞态窗口——两次查询之间另一条插入进来，拿到的就可能是别人的 id；主键和插入在同一次往返里回来，才是原子的。

【小技巧】MySQL 下查大结果集别默认全量拉内存：Connector/J 默认把整个 ResultSet 一次性读进客户端内存，几十万行直接 OOM。改成流式读——`createStatement(ResultSet.TYPE_FORWARD_ONLY, ResultSet.CONCUR_READ_ONLY)` 再 `setFetchSize(Integer.MIN_VALUE)`，驱动就一行一行地流式返回。代价是读完或关闭它之前，不能在同一个连接上再发别的 SQL，流式读期间这个连接是被占住的。

【小技巧】批处理写了却没提速，先查连接串里有没有 `rewriteBatchedStatements=true`：MySQL Connector/J 默认是 false，`executeBatch` 仍逐条发 INSERT，只是省了几次方法调用；开了这个参数，驱动才会把多条 INSERT 合并成一条多值插入发出去。原文第 3 节只说了“批量拼成一条多值插入要靠驱动参数开启”，参数名就是这个；改连接串之前先确认它，别怀疑批处理本身。

【小技巧】给 Statement 设个超时，别让一条慢 SQL 拖住连接：`ps.setQueryTimeout(30)`，超过 30 秒没跑完就抛 `SQLTimeoutException`，连接得以释放回池。原文第 5 节的“连接池打满”很多时候就是几条慢 SQL 占着连接不放；超时是兜底，不是调优——设了超时能保住池子，但慢 SQL 本身还是要去修。

【小技巧】大事务里只想撤销其中一段，用 Savepoint 别整单回滚：`Savepoint sp = conn.setSavepoint()` 打个点，出问题时 `conn.rollback(sp)` 只回滚到这个点，之前已执行的写操作还留着。原文第 3 节的事务是“全成功或全回滚”二选一，Savepoint 是中间态——比如主流程已落库、后续一段可选逻辑失败时，只撤掉那一段，主流程不用重跑。

【小技巧】SQL 里写了别名，取值要用列标签：`SELECT name AS user_name` 之后，`rs.getString("user_name")` 按别名取才稳。ResultSetMetaData 里 `getColumnLabel()` 返回的是别名，`getColumnName()` 返回的是底层真实列名，两者不是一回事；原文只说了“优先用列名”，写了 AS 别名时，认准的是标签不是原列名。

【小技巧】驱动的警告不会抛异常，要主动查：数据被截断、精度丢失这类问题，驱动只挂一个 `SQLWarning`，程序不查就悄悄过去了。`conn.getWarnings()`、`stmt.getWarnings()`、`rs.getWarnings()` 是一条警告链，执行完关键写操作后扫一眼，能提前发现“值存进去了、但被截断了”这类静默损坏；查完记得 `clearWarnings()`，否则下次查到的还是旧警告。

【冷知识】JDBC 4.0（随 Java 6 发布）之后不用再写 `Class.forName("com.mysql.cj.jdbc.Driver")`：驱动 jar 里的 `META-INF/services/java.sql.Driver` 让 DriverManager 通过 SPI 自动发现并注册驱动，老代码里那行 Class.forName 只是历史遗留。看到新项目里还在写它，可以直接删掉；删不掉的场景只有一个——驱动 jar 不在 classpath 里，那时报的也不是“驱动没加载”，而是“No suitable driver found”。

【冷知识】JDBC 1.0 是 1997 年随 JDK 1.1 一起发布的，比 MyBatis、比连接池这些上层东西都早一代：它最初只是一套“Java 怎么跟关系库说话”的接口规范，厂商各自实现驱动。理解这段历史就明白原文第 1 节的定位——JDBC 从来不是让你天天手写的，它是所有 Java 数据访问技术的地基，MyBatis、Spring JDBC、连接池全是站在它上面搭的。

## 7. 面试与自测

1. 为什么生产代码必须用 PreparedStatement 而不是 Statement 拼字符串？除防注入外还有什么收益？
2. 一段「先 update A 表、再 update B 表」的操作，A 成功、B 失败后 A 的数据还在，为什么？怎么改？
3. 连接池场景下 `conn.close()` 到底做了什么？为什么「用完就关」反而是正确用法？

### 参考答案

1. 占位符让输入只当参数值、不参与 SQL 解析，从根本上堵住注入；同时同一 SQL 可预编译复用执行计划。Statement 拼字符串既改变 SQL 语义，又每次都要重新解析。
2. 因为默认 `autoCommit = true`，每条 SQL 单独成事务，A 已提交。改法：关自动提交（`setAutoCommit(false)`），两条写操作走同一 Connection，成功 `commit`、失败 `rollback`，归还前恢复 `autoCommit = true`。
3. 池化场景下 `close()` 不是真关闭物理连接，而是归还到连接池供复用。所以「用完就关」没有建连开销，反而是及时归还、避免池被打满的正确用法；长期持有连接才是泄漏。

## 关联知识

- [Druid](开发语言/Java/Druid.md)
- [多数据源](开发语言/Java/多数据源.md)
- [MyBatis原生](开发语言/Java/MyBatis/MyBatis原生.md)
- [Java-异常体系](开发语言/Java/Java-异常体系.md)

## 深化补充（2026-12-22）

前文已讲 JDBC 与连接池分工，本节换角度：连接池参数的定量账——池子开多大、等待队列多长，用吞吐与延迟算出来。

### 基础知识补充

生活类比：银行窗口数。窗口太少客户排长队，窗口太多柜员闲置且互相抢资料。数据库连接同理：连接数超过数据库处理能力后，排队从应用层转移到数据库内部，吞吐不再涨、延迟反而恶化。

逐步算（假设值）：单条 SQL 平均占用连接 20 毫秒，目标吞吐每秒 1000 次请求，则平均同时占用连接数等于 1000 乘 0.02 等于 20。池子开 20 到 30 量级够用；开到 200 并不会让吞吐变 10 倍，只会让数据库线程争抢与上下文切换变重。这是利特尔法则：并发量等于吞吐乘延迟。

```mermaid
flowchart TD
    A[目标吞吐与单请求占用时长] --> B[利特尔法则算平均并发]
    B --> C[池大小取并发的1到1.5倍量级]
    C --> D{请求超过池容量}
    D -->|是| E[等待队列排队 设超时]
    D -->|否| F[直接借连接执行]
    E --> G[超时快速失败 保护下游]
```

### 深化知识

**账一：等待超时的账。** 池 20 个连接、每个占用 20 毫秒，排队第 100 个请求约等 100 除以 20 乘 20 毫秒等于 100 毫秒。等待超时设太长，请求在队列里耗尽调用方超时，拿到连接也来不及用；设太短，突发时误杀。超时应与上游剩余预算对齐。

**账二：连接泄漏的识别。** 借了不还的连接让可用池慢慢缩水，表现为吞吐渐降、等待变长。防线是借还配对、泄漏检测阈值告警、以及连接最大存活时间强制回收。

复算代码（标准库 only，假设值）：

```python
throughput, hold_ms = 1000, 20
concurrency = throughput * hold_ms / 1000
print('平均同时占用连接', concurrency)
print('排队第100个约等毫秒', 100 / 20 * hold_ms)
assert concurrency == 20
```

### 延伸知识

- 慢 SQL 拉长占用时长，等效于缩小连接池，先治慢 SQL 再扩池，见 [慢查询诊断](数据库/MySQL/慢查询诊断.md)。
- 多数据源时各池独立定容，防一个库的故障拖垮全部连接。
- 连接池监控看活跃连接、等待线程、等待时长三件套。

### 小技巧与冷知识

- 池大小先用利特尔法则估，再压测微调，不要拍脑袋开 200。
- 等待超时与上游超时对齐，排队耗尽预算的请求直接快速失败。

### 面试与自测（新增1问）

1. 连接池是不是开得越大吞吐越高？池大小怎么估？

参考答案：不是。连接数超过数据库处理能力后吞吐不涨、争抢与延迟恶化。用利特尔法则估：平均并发等于目标吞吐乘单请求占用时长，池大小取其 1 到 1.5 倍量级，再压测微调。

## 深化补充一（2026-12-22）

### 基础知识补充

本节从批量插入切入。导入1000行数据：逐行执行要1000次网络往返，每次2毫秒共2秒；攒成一批一次提交，往返降到个位数。类比寄快递，逐件跑驿站与攒一箱寄走，差距全在往返次数而非打包本身。

```mermaid
flowchart TD
    N0[导入一千行] --> N1[逐行一千次往返]
    N1[逐行一千次往返] --> N2[每次两毫秒]
    N2[每次两毫秒] --> N3[攒批一次提交]
    N3[攒批一次提交] --> N4[耗时大幅下降]
```

### 深化知识

**边界：** 批大小不是越大越好，超大批次占内存且失败重试成本高，常见取500到1000。**易错点：** 批量执行要关自动提交，整批一个事务，中途失败可回滚。**反例：** 拼字符串 SQL 既防不住注入，也让数据库无法复用执行计划。

复算代码（标准库 only）：

```python
rows=1000; rtt_ms=2
print('逐行耗时毫秒',rows*rtt_ms)
print('攒批往返次数',1,'量级耗时毫秒',rtt_ms)
print('往返减少倍数',rows)
```

### 延伸知识

- 与[Java](开发语言/Java/Java.md)衔接：JDBC 是 Java 访问关系数据库的标准接口。
- 与[Spring-Boot](开发语言/Java/Spring/Spring-Boot.md)衔接：连接池与事务管理由框架统一托管。

### 小技巧与冷知识

- 占位符预编译加批量执行，导入速度与安全一起拿。
- 连接用完即还池，泄漏会拖垮整个应用。

### 面试与自测（新增1问）

1. 1000行逐行插入与攒批插入的主要差距在哪？

参考答案：在网络往返次数：逐行1000次，攒批可降到个位数次。

## 深化补充二（2026-12-22）
### 基础知识补充
本节从流式读取切入：查十万行数据若一次性全装进内存，堆会被撑爆，分批拉取才是正道。逐步算账：第一步每行约二百字节，十万行全量约二十兆字节，看似不大，但并发十个导出任务就是二百兆；第二步把抓取批次设为五百行，内存里只留约一百千字节；第三步代价是网络往返变成二百次。像搬仓库用小推车来回运，车上永远只有一车货，代价是多跑几趟。导出报表、数据迁移这类场景最吃这一招。
```mermaid
flowchart TD
    A[全量加载撑内存] --> B
    B[设置抓取批次] --> C
    C[分批拉取逐行处理] --> D
    D[往返换内存]
```
### 深化知识
定量账：批次太小往返次数爆炸，太大内存又涨，五百到一千行是常见甜点；每行越大批次应越小。边界条件：流式读取期间连接被独占，处理慢会长时间占用连接，池子小的系统要慎用或单独开导出连接。易错点：不同驱动开启流式的开关不同，有的要同时设只读与正向游标才生效，只设批次可能仍全量加载。反例：分页查询用偏移量越翻越慢，流式游标没有这个问题但不能跳页。
```python
rows, row_bytes, batch = 100000, 200, 500
print(rows * row_bytes // 1000000, batch * row_bytes // 1000, rows // batch)
```
复算输出 20 100 200，与手算一致。
### 延伸知识
- [MySQL-索引与执行计划](数据库/MySQL/MySQL-索引与执行计划.md)：流式读取的前提是执行计划走索引。
- [容量估算](工程实践/容量估算.md)：内存与往返的权衡先算量级。
### 小技巧与冷知识
- 有的驱动把批次设为负一表示逐行流式，是特殊约定。
- 流式导出中途改表结构可能让游标失效，重要导出先落快照。
### 面试与自测
问题：大结果集为什么要用流式读取，代价是什么？
**参考答案**：全量加载会撑爆内存且并发放大；分批拉取把内存压到一批大小，代价是网络往返增多且连接被长时间占用。
