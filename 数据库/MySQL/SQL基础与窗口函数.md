---
知识点: SQL基础与窗口函数
层级: 基础
适用版本: MySQL 8.0+
更新日期: 2026-12-22
关联:
  - MySQL-数据库
  - MySQL-索引与执行计划
  - SQL调优实战
标签:
  - 数据库
  - 实践
---

# SQL基础与窗口函数

> 分工说明：本篇只管“怎么写对”——语法、语义、易错点。写得对之后怎么变快（索引、执行计划、慢查询闭环）见专题篇，不在本篇重复。DML 四件套、JOIN 三连、聚合分组的速记版在总纲篇，[MySQL 数据库](数据库/MySQL/MySQL-数据库.md)；本篇是在速记版之上的完整讲法与边界情况。

示例表（虚构电商库 shop，全篇共用）：

下图是全篇共用的三张示例表的关系。

```mermaid
erDiagram
    t_user {
        BIGINT id
        VARCHAR name
        VARCHAR city
    }
    t_order {
        BIGINT id
        BIGINT user_id
        VARCHAR order_no
        DECIMAL amount
        TINYINT status
        DATETIME create_time
    }
    t_order_item {
        BIGINT id
        BIGINT order_id
        VARCHAR product_name
        INT qty
        DECIMAL price
    }
    t_user ||--o{ t_order : has
    t_order ||--o{ t_order_item : has
```

```sql
CREATE TABLE t_user (
  id   BIGINT PRIMARY KEY,
  name VARCHAR(64) NOT NULL,
  city VARCHAR(32) NOT NULL
);

CREATE TABLE t_order (
  id          BIGINT PRIMARY KEY,
  user_id     BIGINT NOT NULL,
  order_no    VARCHAR(32) NOT NULL,
  amount      DECIMAL(10,2) NOT NULL,
  status      TINYINT NOT NULL DEFAULT 0,
  create_time DATETIME NOT NULL
);

CREATE TABLE t_order_item (
  id           BIGINT PRIMARY KEY,
  order_id     BIGINT NOT NULL,
  product_name VARCHAR(64) NOT NULL,
  qty          INT NOT NULL,
  price        DECIMAL(10,2) NOT NULL
);
```

## 1. 核心概念

- SQL 分四类：DML（INSERT/UPDATE/DELETE/SELECT，改数据查数据）、DDL（CREATE/ALTER/DROP，改结构）、DCL（GRANT/REVOKE，管权限）、TCL（事务，START TRANSACTION/COMMIT/ROLLBACK）。
- 本篇的“写对”有三个检验标准：结果集对（行、列、值都没多没少）、语义稳（换数据量、换边界值结果依然对）、可维护（别人接手能看懂意图）。
- 一条 SQL 的语义由逻辑执行顺序决定，不是由书写顺序决定——第 7 节是全篇的地基。

## 2. DML 基础

### INSERT：三种形态

```sql
-- 单行
INSERT INTO t_order (user_id, order_no, amount, create_time)
VALUES (1001, 'NO2026001', 99.00, NOW());

-- 多行一次写（比循环单条快得多）
INSERT INTO t_order (user_id, order_no, amount, create_time) VALUES
  (1001, 'NO2026002', 59.00, NOW()),
  (1002, 'NO2026003', 199.00, NOW());

-- INSERT ... SELECT：从查询结果批量导数
INSERT INTO t_order_archive (id, user_id, amount)
SELECT id, user_id, amount FROM t_order WHERE create_time < '2025-01-01';

-- 存在则更新（order_no 有唯一键时才有效）：幂等写入的常用写法
-- 8.0.19+ 用行别名写法，老 VALUES() 函数已废弃
INSERT INTO t_order (user_id, order_no, amount, create_time)
VALUES (1001, 'NO2026001', 99.00, NOW()) AS new
ON DUPLICATE KEY UPDATE amount = new.amount;
```

### UPDATE / DELETE：先 SELECT，再执行

```sql
-- 危险写法：忘 WHERE = 全表遭殃（总纲易错点第 1 条）
UPDATE t_order SET status = 1;              -- 别这样写

-- 安全写法：先用相同 WHERE 跑 SELECT 确认行数，再执行
SELECT COUNT(*) FROM t_order WHERE id = 10 AND status = 0;
UPDATE t_order SET status = 1 WHERE id = 10 AND status = 0;

-- 批量改：用主键或唯一键分批，避免一次锁太多行
UPDATE t_order SET status = 2 WHERE status = 1 AND id BETWEEN 1000 AND 1999;
DELETE FROM t_order WHERE status = 9 AND create_time < '2024-01-01' LIMIT 1000;
```

### SELECT 基本形态

```sql
SELECT id, order_no, amount
FROM t_order
WHERE user_id = 1001 AND status = 1
ORDER BY create_time DESC
LIMIT 20;
```

- 按需列字段，别用 `SELECT *`：多取无用列、表结构一变调用方就可能炸，覆盖索引也失效。
- `LIMIT n` 不带 `ORDER BY` 时返回顺序不保证：要“最新 20 条”必须显式 `ORDER BY`。

## 3. JOIN 类型与选择

### 五种 JOIN，一张决策表

| 类型 | 语义 | 典型用途 |
|---|---|---|
| INNER JOIN | 两边都匹配才出 | 取“有关联”的数据，如已下单用户 |
| LEFT JOIN | 左表全出，右表缺失补 NULL | 取“全部左表 + 尽量补右表”，如全部用户及其订单 |
| RIGHT JOIN | 右表全出 | 少用，一般改写成 LEFT JOIN（把表换边） |
| CROSS JOIN | 笛卡尔积 | 极少直接用，常见于“每行配全部维度”的构造查询 |
| 自连接 | 自己连自己 | 查层级、查“同一表内两行的关系”，如员工与上级 |

```sql
-- 内连接：只要有订单的用户
SELECT DISTINCT u.name
FROM t_user u
INNER JOIN t_order o ON o.user_id = u.id;

-- 左连接：全部用户，没有订单的也出（订单字段为 NULL）
SELECT u.name, o.order_no
FROM t_user u
LEFT JOIN t_order o ON o.user_id = u.id;

-- 自连接：同一订单下的商品两两配对（找“一起买过”的组合）
SELECT a.product_name, b.product_name
FROM t_order_item a
JOIN t_order_item b
  ON a.order_id = b.order_id AND a.id < b.id;
```

### MySQL 没有 FULL JOIN，用 UNION 模拟

```sql
-- 全外连接 = 左连接 UNION 右连接（UNION 去重，列数与类型必须一致）
SELECT u.name, o.order_no
FROM t_user u
LEFT JOIN t_order o ON o.user_id = u.id
UNION
SELECT u.name, o.order_no
FROM t_user u
RIGHT JOIN t_order o ON o.user_id = u.id;
```

### 左连接最容易错的一点：条件放错位置

```sql
-- 错：右表条件写进 WHERE，左连接退化成内连接（没有订单的用户被滤掉了）
SELECT u.name, o.order_no
FROM t_user u
LEFT JOIN t_order o ON o.user_id = u.id
WHERE o.status = 1;

-- 对：右表条件写进 ON，过滤的是“匹配规则”不是“结果行”
SELECT u.name, o.order_no
FROM t_user u
LEFT JOIN t_order o ON o.user_id = u.id AND o.status = 1;
```

- 口诀：ON 定“怎么连”，WHERE 定“连完留哪些行”。左连接下，右表条件放 WHERE 会把右表为 NULL 的行（即左表无匹配的行）一起滤掉。

下图是左连接下条件放 ON 与放 WHERE 的区别。

```mermaid
flowchart TD
    A[左连接条件] --> B[放 ON 定怎么连]
    A --> C[放 WHERE 定连完留哪些行]
    B --> D[左表全保留 右表补 NULL]
    C --> E[右表为 NULL 的行被滤掉 退化成内连接]
```
- 多表连接时先想驱动关系：从“必须全出”的表出发画 LEFT 链；能用内连接就不用左连接（内连接给优化器的选择更多）。

### 半连接与反连接：IN / EXISTS 的选择

```sql
-- 半连接：只要“存在订单”的用户（不关心订单本身）
SELECT * FROM t_user u WHERE EXISTS (
  SELECT 1 FROM t_order o WHERE o.user_id = u.id
);

-- 反连接：只要“从没下过单”的用户
SELECT * FROM t_user u WHERE NOT EXISTS (
  SELECT 1 FROM t_order o WHERE o.user_id = u.id
);
```

- `IN (子查询)` 与 `EXISTS` 语义接近时优先 `EXISTS`：子查询表大时 `EXISTS` 找到一行就停；`IN` 要注意子查询结果含 NULL 时整个 `IN` 判定会变 UNKNOWN（见第 8 节）。
- 只查“有没有”，不要 `JOIN` 后再 `DISTINCT` 去重：JOIN 会先把行数乘出来再压回去，又慢又容易错。

## 4. 聚合与 GROUP BY / HAVING

```sql
-- 分组统计：每种状态的订单数与总金额
SELECT status, COUNT(*) AS cnt, SUM(amount) AS total
FROM t_order
GROUP BY status
HAVING COUNT(*) > 10        -- 过滤“分组结果”，不是过滤行
ORDER BY total DESC;

-- WITH ROLLUP：分组结果后追加一行总计（status 为 NULL 的那行就是总计）
SELECT status, COUNT(*) AS cnt, SUM(amount) AS total
FROM t_order
GROUP BY status WITH ROLLUP;
```

- **WHERE 与 HAVING 的分工**：WHERE 在分组前过滤行（能写 WHERE 的绝不写 HAVING）；HAVING 在分组后过滤分组（只能用分组列和聚合函数）。
- **ONLY_FULL_GROUP_BY**：MySQL 5.7.5 起默认开启，8.0 延续。GROUP BY 后 SELECT 只能出分组列和聚合结果——想出非分组列要么加进 GROUP BY，要么用聚合函数包起来（如 `MAX(name)`），要么用 `ANY_VALUE()` 显式声明“随便取一行”。
- **COUNT 的三种写法**：`COUNT(*)` 计行数（含 NULL 行）；`COUNT(col)` 只计该列非 NULL 的行；`COUNT(1)` 与 `COUNT(*)` 等价。想统计“有多少用户下过单”用 `COUNT(DISTINCT user_id)`，别用 `COUNT(*)`。
- **聚合 + 明细混写是错的**：`SELECT user_id, SUM(amount) FROM t_order` 在 ONLY_FULL_GROUP_BY 下直接报错；既要明细又要汇总，用窗口函数（第 6 节）或两条查询。

## 5. 子查询与 CTE

### 子查询的三种位置

```sql
-- 标量子查询：出现在 SELECT 里，一次返回一个值
SELECT id, order_no,
  (SELECT name FROM t_user WHERE id = o.user_id) AS user_name
FROM t_order o;

-- 表子查询：出现在 FROM 里，当成一张临时表（必须起别名）
SELECT t.city, AVG(t.avg_amount) AS city_avg
FROM (
  SELECT u.city, o.user_id, AVG(o.amount) AS avg_amount
  FROM t_order o JOIN t_user u ON o.user_id = u.id
  GROUP BY u.city, o.user_id
) t
GROUP BY t.city;

-- 条件子查询：出现在 WHERE 里（见第 3 节 EXISTS）
SELECT * FROM t_order WHERE user_id IN (SELECT id FROM t_user WHERE city = '深圳');
```

- 子查询第一反应应该是“能不能改成 JOIN”：JOIN 通常更易读、优化器选择更多；子查询留给“确实需要先算出一个集合再过滤”的场景。
- `IN (子查询)` 的 NULL 坑：子查询结果含 NULL 时，`x IN (...)` 对不匹配的 x 返回 UNKNOWN 而非 FALSE，`NOT IN` 会直接查不出任何行——反连接优先用 `NOT EXISTS`。

### CTE：给子查询起名字

```sql
-- 普通 CTE：多段逻辑拆成可读的步骤，MySQL 8.0+
WITH user_total AS (
  SELECT user_id, SUM(amount) AS total FROM t_order GROUP BY user_id
)
SELECT u.name, t.total
FROM user_total t
JOIN t_user u ON u.id = t.user_id
WHERE t.total > 1000;

-- 递归 CTE：查层级/链条，如组织架构、分类树，MySQL 8.0+
WITH RECURSIVE org AS (
  SELECT id, name, manager_id FROM t_employee WHERE id = 1   -- 锚点：起点行
  UNION ALL
  SELECT e.id, e.name, e.manager_id
  FROM t_employee e JOIN org o ON e.manager_id = o.id        -- 递归步：沿关系向下
)
SELECT * FROM org;
```

- CTE vs 派生表：CTE 可读性更好、可复用（同一 CTE 在一条语句里引用多次）、支持递归；派生表适合只用一次的简单场景。
- 递归 CTE 必须有终止条件（锚点 + 递进条件），否则会一直递归到 `cte_max_recursion_depth` 报错；`UNION ALL` 保留重复行，`UNION` 会去重（层级查询一般用 `UNION ALL`）。

## 6. 窗口函数

窗口函数（MySQL 8.0+）是“分组计算但不压行”：聚合函数会把一组压成一行，窗口函数算完后每一行都还在，算出的值挂在行上。

### 语法骨架

```sql
<窗口函数> OVER (
  [PARTITION BY 列]              -- 分组：不写 = 全表一个组
  [ORDER BY 列]                  -- 组内排序：排名类函数必须写
  [ROWS | RANGE BETWEEN ...]    -- 窗口帧：算到哪几行，默认到当前行
)
```

### 排名函数：三者的区别是核心考点

```sql
SELECT user_id, amount,
  ROW_NUMBER() OVER (ORDER BY amount DESC) AS rn,   -- 1,2,3,4：绝不并列
  RANK()       OVER (ORDER BY amount DESC) AS rk,   -- 1,2,2,4：并列占位，后面跳号
  DENSE_RANK() OVER (ORDER BY amount DESC) AS dr    -- 1,2,2,3：并列不占位，后面不跳号
FROM t_order;
```

- 分组取 Top N 的标准写法（先排名、再外层过滤，窗口函数不能直接写进 WHERE）：

```sql
-- 每个用户金额最大的 3 笔订单
SELECT * FROM (
  SELECT o.*,
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount DESC) AS rn
  FROM t_order o
) t
WHERE t.rn <= 3;
```

### 聚合窗口：明细与汇总同屏

```sql
-- 每行挂上“该用户累计金额”和“该用户订单总额”，行数不变
SELECT id, user_id, amount,
  SUM(amount) OVER (PARTITION BY user_id) AS user_total,
  SUM(amount) OVER (
    PARTITION BY user_id ORDER BY create_time
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  ) AS running_total
FROM t_order;
```

- **ROWS 与 RANGE 的区别**：ROWS 按物理行数切帧（前 N 行）；RANGE 按 ORDER BY 的值切帧（值相同的行同进同出）。`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` 在有并列值时会把并列行一起算进累计，ROWS 则不会——累计值要求“逐行递增”时用 ROWS。
- 不写帧子句时默认帧是 `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`（到当前行，含并列值），不是“整组”。

### 偏移与分布函数

```sql
SELECT id, user_id, amount, create_time,
  LAG(amount)  OVER (PARTITION BY user_id ORDER BY create_time) AS prev_amount,
  LEAD(amount) OVER (PARTITION BY user_id ORDER BY create_time) AS next_amount,
  amount - LAG(amount) OVER (PARTITION BY user_id ORDER BY create_time) AS diff_prev,
  NTILE(4)     OVER (ORDER BY amount DESC) AS quartile,   -- 均分 4 档：1 最好
  PERCENT_RANK() OVER (ORDER BY amount DESC) AS pct_rank, -- 相对位置 0~1
  CUME_DIST()    OVER (ORDER BY amount DESC) AS cum_dist  -- 小于等于当前值的比例
FROM t_order;
```

- LAG/LEAD 的典型场景：环比/同比（上一行 vs 本行）、相邻行差值、状态变化检测（本行状态 ≠ 上一行状态即变化点）。
- LAG/LEAD 的第二个参数是偏移量（默认 1）、第三个参数是越界默认值：`LAG(amount, 1, 0)` 表示第一行没有上一行时取 0。
- NTILE 分档不均匀时前面的档多分一行；PERCENT_RANK 的 0 不代表“最差”，只代表“排第一”。

### 窗口函数的执行位置

- 窗口函数在 WHERE、GROUP BY 之后执行，所以不能直接写进 WHERE 或 GROUP BY——要过滤窗口结果必须包一层子查询或 CTE（见分组 Top N 的写法）。
- 一个 SELECT 里可以有多个窗口函数、不同 PARTITION，互不干扰。

## 7. SQL 执行顺序

书写顺序：SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT。

逻辑执行顺序（决定语义的顺序）：

下图是 SQL 的逻辑执行顺序。

```mermaid
flowchart TD
    A[FROM JOIN] --> B[ON]
    B --> C[WHERE]
    C --> D[GROUP BY]
    D --> E[HAVING]
    E --> F[SELECT]
    F --> G[DISTINCT]
    G --> H[ORDER BY]
    H --> I[LIMIT]
```

```
FROM / JOIN → ON → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

由此推出的三条铁律：

1. **WHERE 里不能用 SELECT 别名**（别名在 SELECT 阶段才产生，WHERE 在它之前）；ORDER BY 可以用别名（ORDER BY 在 SELECT 之后）。MySQL 对 GROUP BY / HAVING 用别名做了宽松处理，但别依赖它，跨库不通用。
2. **WHERE 里不能用聚合函数和窗口函数**（它们分别在 GROUP BY / SELECT 之后才产生）；聚合条件走 HAVING，窗口结果走外层过滤。
3. **LIMIT 在最后执行**：`ORDER BY ... LIMIT 20` 是“先排好序再取前 20”，不是“取 20 再排”；分页越往后越慢是性能问题（见调优篇），不是语义问题。

## 8. 常见误区

1. **`x = NULL` 永远查不到**：NULL 不是值，是“未知”，判空用 `IS NULL` / `IS NOT NULL`；`NULL = NULL` 也是 UNKNOWN。
2. **WHERE 里写聚合或窗口函数**：见第 7 节铁律 2，聚合条件用 HAVING，窗口结果包一层再过滤。
3. **左连接条件放错位置**：右表条件放 WHERE 会退化成内连接（第 3 节），放 ON 才保住左表全量。
4. **GROUP BY 后 SELECT 非分组列**：ONLY_FULL_GROUP_BY 下报错；要么进 GROUP BY，要么包聚合函数，要么改用窗口函数。
5. **NOT IN 遇 NULL 全灭**：子查询含 NULL 时 `NOT IN` 返回空集；反连接用 `NOT EXISTS`。
6. **`BETWEEN` 是闭区间**：`BETWEEN 100 AND 500` 含 100 和 500；日期区间用 `>= 开始 AND < 结束` 更稳（`BETWEEN '2026-01-01' AND '2026-01-31'` 会漏掉 31 号当天的时分秒部分）。
7. **字符串列用数字查**：`WHERE order_no = 2026001`（order_no 是 VARCHAR）会触发隐式转换，索引可能失效且结果可能错位——类型对齐是写对的一部分，完整讲法见调优篇。
8. **LIKE 前导 `%` 走不了索引**：`LIKE '张%'` 可走索引，`LIKE '%张'` 不行；要全文检索需求用全文索引或 ES，别硬拼 LIKE。
9. **UPDATE / DELETE 忘 WHERE**：见第 2 节，先 SELECT 确认行数再执行；生产删改优先逻辑删除。
10. **把“能跑”当成“写对”**：小数据量下错的 SQL 也能跑出看似正确的结果（排序不稳定、NULL 判定、帧语义），上线前用边界数据（NULL、并列值、空组、单行组）各测一遍。

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新命令/参数，不补新数字，数字一律复用原文已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

### 为什么 WHERE 里不能用别名、聚合函数、窗口函数

原文第 7 节执行顺序一共 9 步：FROM/JOIN → ON → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT。WHERE 在第 3 步，SELECT 在第 6 步：别名是在 SELECT 阶段才产生的，WHERE 执行时别名还不存在，所以 `WHERE total > 100` 里 total 这个别名找不到。聚合函数同理：聚合在 GROUP BY 之后才算出来，WHERE 阶段还没有聚合结果，想过滤聚合结果要用 HAVING（第 5 步，在 GROUP BY 之后）。窗口函数更晚：原文第 6 节原话是"窗口函数是在 SELECT 之后执行的"，所以 WHERE 里既不能用窗口函数，也不能在 WHERE 里直接过滤窗口函数的结果，要包一层子查询或 CTE 再过滤。三条铁律原文第 7 节已经给了：SELECT 里才能用别名，WHERE 里不能用聚合函数，聚合结果过滤用 HAVING。

### 为什么 RANK 并列跳号、DENSE_RANK 不跳号

原文第 6 节给的三组序列是：ROW_NUMBER 1,2,3,4；RANK 1,2,2,4；DENSE_RANK 1,2,2,3。拆开讲计数规则：ROW_NUMBER 不管并列，每行一个唯一序号；RANK 按"前面有几行"编号——两个并列第 2 名占了第 2 位和第 3 位，下一名前面已经有 3 行，所以是第 4 名，中间跳过第 3 名；DENSE_RANK 按"前面有几个不同值"编号——并列第 2 名只算一个不同值，下一名前面只有 2 个不同值，所以是第 3 名，不跳号。用 SQLite 实测验证，演示取值金额 300、200、200、100 四行：ROW_NUMBER 得 1,2,3,4；RANK 得 1,2,2,4；DENSE_RANK 得 1,2,2,3，三组输出与原文第 6 节的序列逐字一致。NTILE(4) 是另一类：把结果集尽量平均分成 4 档，不是排名。

### 为什么 LEFT JOIN 条件放 WHERE 会退化成内连接

原文第 3 节原话分两句：ON 是"匹配规则"，WHERE 是"结果行过滤"。拆开讲：条件写在 ON 里时，不满足的右表行补 NULL，但左表行保留，这就是 LEFT JOIN"左表全保留"的语义；条件写在 WHERE 里时，过滤发生在连接之后，右表补 NULL 的行在 `右表.列 = 值` 这一关上结果是 NULL 而不是 TRUE，被滤掉了——左表没有匹配的行全部消失，LEFT JOIN 就退化成了内连接。原文第 3 节给的坑位原话是"LEFT JOIN 的条件放错位置（WHERE vs ON）"，属于 5 种 JOIN 里最容易踩的坑。实测见本篇实战案例二：3 个用户、2 人有订单，条件放 WHERE 只剩 2 行，放 ON 才是 3 行。

### 为什么 NOT IN 遇 NULL 全灭

原文第 5 节原话是"NOT IN 遇到 NULL 时结果是 UNKNOWN 而不是 FALSE，整行被滤掉"，第 8 节第 9 条是同一条误区。拆开讲：`x NOT IN (1, 2, NULL)` 要逐个比 `x <> 1 AND x <> 2 AND x <> NULL`，`x <> NULL` 的结果永远是 UNKNOWN，整条 AND 变成 UNKNOWN，WHERE 只保留 TRUE 的行，所以整行被滤掉——不是"有一行不符合"，而是"所有行都算不出来"。解法原文给了两个：改用 NOT EXISTS，或先排除 NULL。同一条线上的另一处：`COUNT(*)` 与 `COUNT(列名)` 的区别也在第 4 节，COUNT(列名) 不计 NULL 行；GROUP BY 里 NULL 会被归为一组，ORDER BY 里 NULL 默认排最前（升序时）。

## 实战案例

### 案例一：窗口函数三者排名实测，RANK 跳号、DENSE_RANK 不跳

- **现象**：要给销售额排名，并列第二的两行在 RANK 下一名直接是第 4 名，业务以为排名算错了；换成 DENSE_RANK 后下一名是第 3 名，业务又以为少算了一名。
- **排查**：用 SQLite 实测，演示取值金额 300、200、200、100 四行（演示数据，金额本身不是原文数据；三组输出与原文第 6 节给出的序列逐字一致）：

```sql
WITH amt(v) AS (VALUES (300),(200),(200),(100))
SELECT v,
  ROW_NUMBER() OVER (ORDER BY v DESC) AS rn,
  RANK() OVER (ORDER BY v DESC) AS rk,
  DENSE_RANK() OVER (ORDER BY v DESC) AS dr
FROM amt;
```

| v | rn | rk | dr |
|---|---|---|---|
| 300 | 1 | 1 | 1 |
| 200 | 2 | 2 | 2 |
| 200 | 3 | 2 | 2 |
| 100 | 4 | 4 | 3 |

- **结论**：三组序列分别是 1,2,3,4 / 1,2,2,4 / 1,2,2,3，和原文第 6 节逐字一致。RANK 按"前面有几行"编号所以跳号，DENSE_RANK 按"前面有几个不同值"编号所以不跳；ROW_NUMBER 每行唯一，不管并列。选哪个看业务口径：要"第几名"用 RANK，要"第几档"用 DENSE_RANK，分页取 Top N 用 ROW_NUMBER。

### 案例二：LEFT JOIN 条件放 WHERE，王五整行消失

- **现象**：查"所有用户及其订单"，用了 LEFT JOIN，但没有订单的王五整行不见了，结果只有 2 行，业务以为王五这条用户数据丢了。
- **排查**：用 SQLite 实测，演示数据取自原文第 2 节的示例表与金额（用户张三、李四、王五；订单 NO2026001 金额 99.00、NO2026002 金额 59.00，王五无订单）：

```sql
-- 错：条件放 WHERE，左表没有匹配的行被滤掉
SELECT u.name, o.order_no FROM t_user u
LEFT JOIN t_order o ON u.id = o.user_id WHERE o.amount > 0;
-- 对：条件放 ON，不满足的右表行补 NULL，左表行保留
SELECT u.name, o.order_no FROM t_user u
LEFT JOIN t_order o ON u.id = o.user_id AND o.amount > 0;
```

实测结果：WHERE 版返回 2 行（张三、李四），ON 版返回 3 行（张三、李四、王五，王五的 order_no 是 NULL）。2 行与 3 行只差王五这一行，正好是 LEFT JOIN"左表全保留"的语义差。
- **结论**：LEFT JOIN 的条件放 WHERE 会退化成内连接，原文第 3 节的坑位原话就是"LEFT JOIN 的条件放错位置（WHERE vs ON）"。规则是 ON 定匹配规则、WHERE 定结果行；想"左表全保留、右表按条件匹配"就把条件写进 ON。同一类错误还有第 3 节的另一条：UNION 模拟 FULL JOIN 时别漏了右表独有的行。

## 小技巧与冷知识

【小技巧】派生表（FROM 里的子查询）必须起别名，否则直接报错：MySQL 要求每个派生表都有自己的别名，报错是 1248 "Every derived table must have its own alias"。原文第 5 节的表子查询示例里 `) t` 就是这个别名，删掉它语句立刻跑不起来；CTE 反而不用每次起别名，这是 CTE 比派生表省事的一点。

【小技巧】想取“每组最后一行”的值时，`LAST_VALUE` 默认帧会坑你：不写帧子句时默认帧是到当前行，`LAST_VALUE(amount) OVER (PARTITION BY user_id ORDER BY create_time)` 返回的其实是当前行的 amount，不是组内最后一行。要显式写 `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` 把帧扩到整组，`LAST_VALUE` 才真正拿到最后一行。`FIRST_VALUE` 不受这个坑影响，因为它取的是帧的第一行。

【小技巧】同一个 SELECT 里多个窗口函数共用分组时，用 `WINDOW` 子句只写一次定义：`SELECT ROW_NUMBER() OVER w, RANK() OVER w FROM t_order WINDOW w AS (PARTITION BY user_id ORDER BY amount DESC)`。窗口定义改了只改一处，多个函数也不会因为各写一份而悄悄写岔；MySQL 8.0 支持这种写法。

【小技巧】分页查询的 `ORDER BY` 列如果不唯一，翻页会丢行或重复：`ORDER BY amount DESC LIMIT 20, 20` 里 amount 有并列值时，同一批并列行在两页之间可能被分到不同页，也可能两次都出现。稳妥做法是在排序末尾加唯一键做 tiebreaker，比如 `ORDER BY amount DESC, id DESC`，分页边界就固定了。

【小技巧】NULL 在 MySQL 排序里被当成最小值：`ORDER BY amount ASC` 时 NULL 排最前面，`DESC` 时排最后面。想让 NULL 固定出现在末尾，用 `ORDER BY amount IS NULL, amount ASC`；想让它固定在最前面则反过来写。写“按金额排序、空值沉底”时别靠默认行为，显式写出来才稳。

【小技巧】判“两个值相等、NULL 也算相等”用 `<=>`（NULL 安全等于）：`NULL <=> NULL` 返回 1，而 `NULL = NULL` 返回 UNKNOWN。写 JOIN 条件或去重逻辑时，字段可能为 NULL 又想把 NULL 当成同一类，用 `<=>` 一行搞定，不用再写 `a = b OR (a IS NULL AND b IS NULL)`。

【小技巧】`SELECT DISTINCT a, b` 去重的是 `(a, b)` 组合，不是单列：它去掉的是两列完全相同的行，a 单独重复、b 不同时照样保留。只想对某一列去重时用 `GROUP BY a` 或 `COUNT(DISTINCT a)`，别指望 DISTINCT 只盯住第一列。

【小技巧】`GROUP_CONCAT` 拼分组内字符串时留意默认长度上限：`group_concat_max_len` 默认是 1024，拼出来的字符串超过这个长度会被悄悄截断，不报错。拼订单商品名、标签列表这类字段时，先 `SET SESSION group_concat_max_len = 100000;` 再跑，否则截断了都不知道。

【小技巧】CTE 可以强制物化或强制合并：MySQL 8.0 支持在 CTE 定义后写 `AS MATERIALIZED` 或 `AS NOT MATERIALIZED`。被多次引用的 CTE 写成 MATERIALIZED 只算一次；只引用一次、希望优化器把它合并进主查询时写 NOT MATERIALIZED。默认让优化器自己选，大多数场景不用干预，性能分析时再显式指定。

【小技巧】`CASE WHEN` 按顺序匹配、第一个命中的分支胜出：写多档位判断时把最窄的条件放前面，`WHEN amount >= 1000 THEN '大' WHEN amount >= 100 THEN '中' ELSE '小'`；顺序写反了（先写 `>= 100`）大额订单会先落进“中”档。分支里没写 ELSE 时，不匹配的行返回 NULL，不是报错。

【小技巧】聚合函数会忽略 NULL，但全是 NULL 时结果也是 NULL：`SUM(amount)` 会跳过 NULL 行求和，`AVG` 同理；如果一组里所有值都是 NULL，`SUM` 返回 NULL 而不是 0。下游拿这个结果再算占比会一路变 NULL，记得包一层 `COALESCE(SUM(amount), 0)`。

【小技巧】`ROW_NUMBER() OVER ()` 不写 `ORDER BY` 也能跑，但行号顺序不保证：排名函数（RANK、DENSE_RANK）必须写 ORDER BY，没写会报错；ROW_NUMBER 不强制，但没排序依据的行号每次跑都可能不一样。想“给每行随便编个号”时可以这样写，别把它当成稳定排序用。

【冷知识】MySQL 8.0 之前 `GROUP BY` 会隐式排序，8.0 取消了：5.7 及之前，`GROUP BY status` 的结果默认按 status 排好序返回；8.0 起不再保证这个顺序，想要有序必须显式写 `ORDER BY`。老代码里靠 GROUP BY 顺带排序的写法，升级 8.0 后结果顺序会变，这是升级后最容易踩的静默变化之一。

【冷知识】窗口函数来自 SQL:2003 标准，MySQL 直到 8.0（2018 年）才支持：之前想实现“分组取 Top N”“累计求和”，只能用用户变量 `@rownum := @rownum + 1` 这种 trick 模拟，又难读又容易错。读 8.0 之前的老代码时看到 `@变量` 模拟排名的写法，别以为是某种高级技巧，那只是窗口函数出现之前的权宜之计。

【冷知识】标准 SQL 里判断“NULL 也算不同”有 `IS DISTINCT FROM`，MySQL 不支持它：标准写法 `a IS DISTINCT FROM b` 在 NULL 和非 NULL 之间返回 true，MySQL 里没有这个运算符，对应写法是 `NOT (a <=> b)`。跨库抄 SQL 时见到 `IS DISTINCT FROM`，搬到 MySQL 要先翻译，别直接粘贴。

【冷知识】`LIMIT` 是 MySQL 的方言，不是标准 SQL：标准 SQL 的分页写法是 `OFFSET 20 ROWS FETCH FIRST 20 ROWS ONLY`（Oracle、PostgreSQL、SQL Server 各有自己的方言：SQL Server 用 `TOP`）。所以 `LIMIT 20, 20` 这种写法换到别的数据库要重写，原文第 7 节说的“执行顺序”才是跨库通用的部分，分页语法本身不是。

【冷知识】SQL 的名字原本是 SEQUEL：1970 年代 IBM System R 项目里，它叫 SEQUEL（Structured English Query Language），后来因为商标问题改成 SQL。两种读音“sequel”和“S-Q-L”至今都在用，MySQL 官方读法是“My-S-Q-L”，和 SQL 的读音是两回事。

## 面试与自测

1. 左连接里把右表条件写进 WHERE 和写进 ON，结果有什么不同？为什么？
2. ROW_NUMBER、RANK、DENSE_RANK 在并列值上的行为各是什么？分组取 Top N 为什么要包一层子查询？
3. WHERE、HAVING、窗口函数结果过滤三者的执行位置关系是什么？`SELECT user_id, SUM(amount) FROM t_order WHERE SUM(amount) > 1000` 为什么报错？

### 参考答案

1. 不同。条件写进 ON 时，过滤的是“匹配规则”，左表无匹配的行仍保留（右表字段为 NULL）；条件写进 WHERE 时，过滤的是“连接后的结果行”，右表为 NULL 的行会被 `WHERE 右表条件` 滤掉，左连接退化成内连接。
2. ROW_NUMBER 绝不并列（1,2,3,4）；RANK 并列占位、后面跳号（1,2,2,4）；DENSE_RANK 并列不占位、后面不跳号（1,2,2,3）。分组取 Top N 要包一层子查询，是因为窗口函数在 WHERE 之后执行，不能直接写进 WHERE，只能先算出排名再在外层过滤。
3. 执行顺序是 WHERE（分组前过滤行）→ GROUP BY → HAVING（分组后过滤分组）→ SELECT（含窗口函数计算）→ ORDER BY → LIMIT。`WHERE SUM(amount) > 1000` 报错是因为 WHERE 执行时聚合还没算出来，聚合条件必须写进 HAVING；同理窗口函数的结果也不能直接进 WHERE，要包一层子查询或 CTE 再过滤。

## 关联知识

- [MySQL 数据库](数据库/MySQL/MySQL-数据库.md)：DML 速记、JOIN 三连、聚合分组速记、事务四句、类型速选。
- [MySQL 索引与执行计划](数据库/MySQL/MySQL-索引与执行计划.md)：写对之后怎么变快，EXPLAIN 完整读法。
- [SQL调优实战](数据库/MySQL/SQL调优实战.md)：慢 SQL 闭环、隐式转换、深分页等性能侧讲法。

## 深化补充一（2026-12-22）

### 基础知识补充

本节补「窗口帧 ROWS 与 RANGE」：窗口函数算到哪几行，由帧定义决定，两者默认行为常坑人。生活类比：算移动平均，ROWS 数的是物理行数（最近 3 行），RANGE 数的是值域范围（与当前行排序值相差在界内的行）。逐步看：按日期排序求累计和，默认帧是 RANGE 从首行到当前行所有同值行——同一天的多行会拿到相同的累计值，仿佛同时入账；想要逐行累加必须显式写 ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW。

```mermaid
flowchart TD
    A[窗口函数] --> B{帧类型}
    B -->|ROWS| C[按物理行数划界]
    B -->|RANGE| D[按排序值范围划界 同值同结果]
    C --> E[逐行累计用ROWS]
    D --> F[同值并列语义用RANGE]
```

### 深化知识

**账一：去重账。** ROW_NUMBER 按业务键分区、按更新时间倒序编号，取编号 1 即每组最新一条，是去重与取最新状态的标准写法。相比自连接加最大值子查询，窗口写法一次扫描完成，执行计划通常更稳。注意排序键并列时结果不确定，加唯一键做次级排序保证可复现。

**账二：排名函数账。** RANK 并列跳号（1、1、3），DENSE_RANK 并列不跳号（1、1、2），ROW_NUMBER 不并列强行编号。报表要第几名用 RANK，取每组前三行用 ROW_NUMBER，混用会在并列数据上悄悄多行或少行。

**反例边界：** 窗口函数不能直接写在 WHERE 里过滤，要套子查询或 CTE 先算后筛；分区键选错（漏了租户字段）会跨租户串数据，是多租户系统的事故源。

复算代码（标准库 only）：

```python
# 模拟 ROW_NUMBER 分区取最新
rows = [('u1','2026-12-20','A'),('u1','2026-12-22','B'),('u2','2026-12-21','C')]
best = {}
for uid, day, val in rows:
    if uid not in best or day > best[uid][0]:
        best[uid] = (day, val)
print('每用户最新', best)
print('RANK示例', [1,1,3], 'DENSE_RANK示例', [1,1,2])
```

### 延伸知识

- 与[SQL调优实战](数据库/MySQL/SQL调优实战.md)衔接：窗口函数的排序成本靠索引消除时最划算。
- LAG 与 LEAD 取前后行，做环比、间隔天数不必自连接。
- 累计占比、移动平均、连续登录天数都是窗口函数的标准题型。

### 小技巧与冷知识

- 累计和写显式 ROWS 帧，别赌默认行为。
- 窗口排序加唯一键兜底，分页结果才稳定。

### 面试与自测（新增1问）

1. ROWS 与 RANGE 帧的区别是什么？累计和为什么常要显式写 ROWS？

参考答案：ROWS 按物理行数划界，RANGE 按排序值范围划界且同值行同结果；默认 RANGE 会让同值行拿到相同累计值，逐行累计须显式指定 ROWS 帧。
