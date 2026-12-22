---
知识点: MySQL binlog
层级: 进阶
适用版本: MySQL 5.7 / 8.x
更新日期: 2026-12-22
关联:
  - MySQL-数据库
  - RocketMQ
  - 数据库知识点地图
标签:
  - 数据库
  - 实践
---

# MySQL binlog

## binlog 基础与实战

### 是什么

- binlog（二进制日志）是 MySQL **Server 层**的逻辑日志，记录所有数据变更（DML 的实际改动 + DDL）。所有存储引擎通用，与引擎层的 redo log 不是一回事。
- 三大日志分工：

| 日志 | 层级 | 记录内容 | 用途 |
| --- | --- | --- | --- |
| binlog | Server 层 | 逻辑变更（语句或行镜像） | 主从复制、数据恢复、CDC 订阅 |
| redo log | InnoDB 层 | 页的物理变更 | 崩溃恢复（WAL） |
| undo log | InnoDB 层 | 修改前的数据版本 | 事务回滚、MVCC |

- 一致性靠**两阶段提交**：事务提交时先写 redo（prepare）→ 写 binlog → redo 标记 commit，保证 binlog 和 redo 要么都有要么都没有——主从数据一致、崩溃恢复不丢已提交事务的前提。

下图是两阶段提交的三步。

```mermaid
flowchart TD
    A[写 redo prepare] --> B[写 binlog]
    B --> C[redo 标记 commit]
```
- 从库侧对应的是 **relay log**（中继日志）：从库 IO 线程把主库 binlog 拉回来落盘成 relay log，SQL 线程再重放。

### 三种格式

| 格式 | 记录内容 | 优点 | 问题 |
| --- | --- | --- | --- |
| STATEMENT | 原始 SQL 语句 | 体积小、可读 | `NOW()`、`UUID()`、无序 LIMIT 等不确定语句主从可能执行出不同结果 |
| ROW | 每行变更前/后镜像 | 主从基本一致（自增列、时区、触发器等边界仍有例外），可做闪回 | 体积大，SQL 本身不可见（需 mysqlbinlog 解码） |
| MIXED | 自动切换，遇不确定语句用 ROW | 折中 | 判断逻辑复杂；8.0 仍支持，并未淘汰，新项目默认 ROW，不必选它 |

- MySQL 8.x 默认 ROW，新项目不要改。ROW 下还有 `binlog_row_image`：FULL（完整行镜像，默认，闪回靠它）/ MINIMAL（只记主键 + 变更列，省空间但闪回信息不足）/ NOBLOB。
- ROW 格式的事件链：`GTID_EVENT` → `QUERY_EVENT`(BEGIN) → `TABLE_MAP_EVENT` → `WRITE/UPDATE/DELETE_ROWS_EVENT` → `XID_EVENT`(COMMIT)。

下图是 ROW 格式的事件链。

```mermaid
flowchart LR
    A[GTID_EVENT] --> B[QUERY_EVENT BEGIN]
    B --> C[TABLE_MAP_EVENT]
    C --> D[WRITE UPDATE DELETE ROWS EVENT]
    D --> E[XID_EVENT COMMIT]
```

### 关键参数（my.cnf demo，逐行注释）

```ini
[mysqld]
server_id = 1                          # 每台实例必须唯一，从库/Canal 伪装从库时也要有自己的 id
log_bin = mysql-bin                    # 开启 binlog，文件名前缀（mysql-bin.000001, 000002...）
binlog_format = ROW                    # 8.x 默认 ROW，不要用 STATEMENT
binlog_row_image = FULL                # 完整行镜像：闪回、CDC 拿变更前数据都靠它
sync_binlog = 1                        # 每个事务都刷盘 binlog；与 innodb_flush_log_at_trx_commit=1 合称“双1”，最安全但最慢
gtid_mode = ON                         # 开 GTID（全局事务ID：server_uuid:序号），主从切换免找位点
enforce_gtid_consistency = ON          # 开 GTID 必须同时开
binlog_expire_logs_seconds = 604800    # binlog 保留 7 天，过期自动删；太短会影响 PITR 恢复窗口
```

### 常用命令 demo

```sql
-- 查看 binlog 是否开启、格式、GTID
SHOW VARIABLES LIKE 'log_bin';          -- ON 才有 binlog
SHOW VARIABLES LIKE 'binlog_format';    -- 应为 ROW
SHOW BINARY LOG SOURCE STATUS;          -- 当前正在写的 binlog 文件、位点、已执行 GTID 集合（8.0.22 起替代 SHOW MASTER STATUS，8.4 已移除后者）
SHOW REPLICA STATUS;                      -- 从库侧看复制状态用这条（8.0.22 前叫 SHOW SLAVE STATUS）
SHOW BINARY LOGS;                       -- 所有 binlog 文件及大小
SHOW BINLOG EVENTS IN 'mysql-bin.000042' LIMIT 10;  -- 粗看事件（ROW 数据是 base64，看不懂细节）
```

```bash
# 解码 ROW 格式 binlog（运维/排查主力命令）
# --base64-output=decode-rows -v：把行事件解码成伪 SQL，### 开头的是变更前/后行数据
mysqlbinlog --base64-output=decode-rows -v mysql-bin.000042 | head -100

# 按时间窗口导出（定位误删、做 PITR 时用）
mysqlbinlog --start-datetime="2026-10-22 13:59:00" --stop-datetime="2026-10-22 14:01:00" \
  mysql-bin.000042 > /tmp/check.sql

# 远程拉取（binlog 不在本机时，加 --read-from-remote-server 和连接参数）
mysqlbinlog --read-from-remote-server -h 10.0.0.8 -u repl -p mysql-bin.000042 > /tmp/remote.sql
```

解码后 UPDATE 事件长这样（闪回和 CDC 都是按这个结构解析的）：

```text
### UPDATE `shop`.`orders`
### WHERE
###   @1=1001 /* id，主键，变更前 */
###   @2=2    /* status，变更前 */
### SET
###   @1=1001
###   @2=3    /* status，变更后 */
```

### 实际开发应用

**1. 主从复制**：binlog 是复制的数据源。从库 IO 线程拉 binlog → relay log → SQL 线程重放；8.0 支持多线程回放（按库/按逻辑时钟并行），延迟成因与对策见 [MySQL-主从复制与读写分离](数据库/MySQL/MySQL-主从复制与读写分离.md) 第 4 节；binlog 侧的延迟判断见下方「主从延迟 binlog 侧」一节。开 GTID 后主从切换自动定位，不再手工算 file+position。

**2. CDC 增量同步（业务零侵入）**：订阅 binlog 把变更同步到 ES / Redis / 数仓 / 下游系统。

```bash
# canal.properties 关键（Canal 伪装成从库拉 binlog）
canal.serverMode = kafka               # 变更事件投递到 Kafka，也可直连 RocketMQ/TCP
canal.mq.topic = db_sync
```

- 场景：MySQL → ES（搜索）、MySQL → Redis（缓存更新）、MySQL → 数仓，业务代码零侵入。
- Canal 伪装成从库拉 binlog，挂了从上次位点续拉，不丢（前提是位点还在且对应 binlog 未被 purge；位点丢了或 binlog 已过期删除，续拉就断档，只能重做快照；下游消费必须做幂等）。
- 典型链路：binlog → Canal → [RocketMQ](消息队列/RocketMQ.md) → 消费者更新 [Elasticsearch](数据库/ES/Elasticsearch.md) / [Redis](数据库/Redis/Redis.md)。

下图是 CDC 的典型链路。

```mermaid
flowchart LR
    A[binlog] --> B[Canal]
    B --> C[RocketMQ]
    C --> D[消费者]
    D --> E[Elasticsearch]
    D --> F[Redis]
```
- OceanBase 也有自己的增量同步（OMS），MySQL 那套照搬过去先看兼容性。
- 同类工具：Debezium（Kafka Connect 生态）、Flink CDC（流处理一体）。

**3. 误删恢复 / 按时间点恢复（PITR）**：全量备份只能回到备份时刻，中间的增量靠重放 binlog。

```bash
# 场景：14:00 误删 orders 表数据，14:02 发现；昨夜全量备份已恢复到临时库
# 1) 先解码确认误删语句的准确时间点（见上方解码命令），假设 DELETE 发生在 14:00:30
# 2) 把备份点之后、误删之前的 binlog 重放进临时库 —— 停在误删前一刻
mysqlbinlog --stop-datetime="2026-10-22 14:00:29" mysql-bin.000042 | mysql -h 临时库 -uroot -p
# 3) 从临时库把丢失数据导回生产（mysqldump 按条件导出或 INSERT INTO ... SELECT 跨实例）
```

- **闪回（flashback）**：ROW + FULL 镜像下，DELETE 事件里带着被删行的完整数据，反着生成 INSERT 即可回滚，不用全量重放。工具：binlog2sql（原理就是解码行事件后反向拼 SQL）。UPDATE 同理：WHERE 用变更后镜像、SET 用变更前镜像。
- 前提：误删之后 binlog 还没过期删除（看 `binlog_expire_logs_seconds`），所以保留期别设太短。

**4. Java 直接订阅 binlog demo**（mysql-binlog-connector-java，不依赖 Canal，适合自研小工具/审计）：

```xml
<!-- pom.xml -->
<dependency>
    <groupId>com.zendesk</groupId>
    <artifactId>mysql-binlog-connector-java</artifactId>
    <version>0.30.3</version>
</dependency>
```

- 坐标说明：shyiko 原库最后版本是 0.21.0（2020-06），之后维护在 osheroff fork（com.zendesk 坐标，Maven Central 已核实最新为 0.30.3，2026-01-05）；osheroff 仓库有 v0.31.0 标签（2026-07），但未核实 Central 发布，暂不用。包名仍是 com.github.shyiko.mysql.binlog.*，代码不用改。原文 com.github.shyiko:0.31.0 无发布记录，不要用。

```sql
-- 先建专用账号：只需要复制权限，别用 root
CREATE USER 'repl'@'%' IDENTIFIED BY 'repl123';
GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'repl'@'%';
```

```java
// 原理与 Canal 相同：把自己伪装成一个从库，连上主库后 binlog 事件会源源不断推过来
BinaryLogClient client = new BinaryLogClient("127.0.0.1", 3306, "repl", "repl123");
client.setServerId(1001); // 伪装从库的 server_id，必须和主库、其他从库都不同

// ROW 格式下先收到 TableMap（表结构映射），再收到行事件；
// connector 已把 tableId -> 表名 的映射处理好，这里只关心行变更
client.registerEventListener(event -> {
    EventData data = event.getData();
    if (data instanceof WriteRowsEventData) {          // INSERT
        WriteRowsEventData d = (WriteRowsEventData) data;
        d.getRows().forEach(row -> System.out.println("新增行: " + Arrays.toString(row)));
    } else if (data instanceof UpdateRowsEventData) { // UPDATE：每项是 (变更前, 变更后) 一对
        UpdateRowsEventData d = (UpdateRowsEventData) data;
        d.getRows().forEach(pair ->
            System.out.println("变更前: " + Arrays.toString(pair.getKey())
                             + " -> 变更后: " + Arrays.toString(pair.getValue())));
    } else if (data instanceof DeleteRowsEventData) { // DELETE：拿到的是被删行的完整镜像（FULL 时）
        DeleteRowsEventData d = (DeleteRowsEventData) data;
        d.getRows().forEach(row -> System.out.println("删除行: " + Arrays.toString(row)));
    }
});
client.connect(); // 阻塞式连接；断线后 connector 按最后位点自动续拉
```

- 生产注意：消费端必须幂等（位点是“至少一次”语义）；只订阅需要的库表（connector 支持按事件过滤，但 binlog 本身全量推送，量大时优先用 Canal + MQ 削峰）。

**5. 审计与变更追溯**：binlog 是全量变更的事实来源，可离线解析生成“谁在什么时候改了哪行数据”的审计流水（合规、扯皮对账时用）；注意 binlog 里没有“业务操作人”，要和应用日志按时间/事务对齐才有意义。

## 生产纵深补齐

### 组提交与刷盘策略全谱

- `sync_binlog` 三档：0 = 只写 OS 缓存、由 OS 刷盘，崩溃可能丢已提交事务；1 = 每事务 fsync，最安全、最慢；N = 每 N 组事务 fsync 一次，折中。文中示例用 1，与 `innodb_flush_log_at_trx_commit=1` 合称“双 1”。
- 组提交：`binlog_group_commit_sync_delay`（微秒级等待，把多次提交合并成一次 fsync）+ `binlog_group_commit_sync_no_delay_count`（攒够多少事务不等了直接刷），用延迟换吞吐；延迟敏感业务别把 delay 开大。
- 关键风险：两阶段提交下 redo 先 prepare 再写 binlog；`sync_binlog=0` 时崩溃可能出现 redo 已提交、binlog 未落盘——主库有这条事务、从库没有，主从静默不一致。只放宽 sync_binlog、不放宽 redo 侧，丢的是 binlog 不是数据，但复制关系会因此断档。

### 保留时长与磁盘风险

- 8.0 默认 `binlog_expire_logs_seconds=2592000`（30 天），过期自动 purge；文中示例 604800（7 天）只是示例，保留期要按 PITR 窗口倒推，别照抄。
- `max_binlog_size`（默认 1GB）只是单个文件上限，不是总量上限；总量 ≈ 保留期 × 写入速率，大库很容易超出预期。
- 磁盘打满的后果：binlog 写不下去，事务无法提交，主库停写。监控水位三件套：磁盘使用率、最早 binlog 文件时间、`SHOW BINARY LOGS` 的总大小；保留期缩短前先确认 PITR 窗口还能接受。

### 大事务 / 长事务危害

- 事务提交时才一次性写 binlog，提交前事件攒在 binlog cache 里：大事务会让 cache 溢出到磁盘临时文件（`binlog_cache_size` 默认 32KB，超了就落盘），提交瞬间产生大 IO。
- 从库侧：一个大事务要一口气回放完才推进位点，延迟陡增；CDC 下游会一次性收到巨量事件，下游容易被打爆。
- 治理：批量 DML 拆小事务分批提交、长事务及时提交；先治源头，再谈加从库或并行回放。

### GTID 纵深

- `gtid_executed` 是本机已执行 GTID 集合，排障先看主从差集，别只看 file+position。
- PURGE 风险：已执行 GTID 对应的 binlog 被 purge 后，从库再接入可能报 1236（找不到位点/GTID），只能重做快照或换位点。
- 孤儿事务：主库有、从库缺的 GTID，切换主库（CHANGE MASTER 到新主）时可能冲突，切换前先对齐 GTID 集合。
- `RESET MASTER` 会清空本机 GTID 集合与全部 binlog，是高危操作，只在重建复制关系时用，用前先确认没有从库还指着它。

### ROW 体积与压缩

- ROW 下批量更新、大字段行的体积膨胀最明显；先看 `binlog_row_image`：FULL 保闪回与 CDC 旧镜像，MINIMAL 省空间但闪回信息不足、CDC 拿不到完整旧镜像，两者取舍见文中三种格式一节。
- 8.0.20+ 事务压缩：`binlog_transaction_compression=ON`（+ zstd）把整个事务压成 `TRANSACTION_PAYLOAD` 事件，CPU 换空间与带宽；压缩率看 workload，OLTP 小事务收益有限，大事务收益明显。
- JSON 列部分更新：8.0 支持 JSON 列只记变更部分，能省体积，但仍要关注单行过大时的复制与回放成本。

### CDC 生产要点

- 位点管理：位点（文件+position 或 GTID 集合）要持久化到外部存储，重启续拉；位点推进与下游落库尽量放同一原子操作，否则不是重复就是丢失——位点语义是“至少一次”，下游必须幂等。
- DDL 与 schema history：表结构变了，旧事件按旧结构解析会错位；Debezium/Canal 都要配 schema 适配（schema history 主题或 Canal 的 schema 同步），DDL 变更后先验证消费端解析再放量。
- 延迟监控：打点源库写入时间 vs 消费端处理时间，别只看队列长度；队列空不代表无延迟（消费端卡住时队列也可能是空的）。
- 跨表顺序：单表内事件有序，多表之间不保证全局顺序，别跨表拼事务；需要跨表一致性的场景走下游对账而不是依赖 binlog 顺序。

### ROW 审计盲区

- ROW 事件只有行镜像，没有原始 SQL 文本；也没有“业务操作人”（哪个用户、哪个接口触发的），单靠 binlog 做不到“谁改的”。
- MINIMAL 下变更前镜像不全，审计更残；FULL 是审计的前提，不是可选项。
- 补法：应用层审计日志（操作人 + 接口 + 业务主键 + 时间）+ binlog 按时间/事务对齐；别为审计切回 STATEMENT——8.0 默认 ROW，且不确定语句在 STATEMENT 下有主从不一致风险。

### 闪回与 PITR 补全

- 定位优先用 `--stop-position` / GTID 集合，不用秒级 datetime：同一秒多个事务、时钟 skew 都会让 datetime 边界切错，误删边缘的一条事务最容易漏。
- 跨多个 binlog 文件时按文件顺序重放，别只导一个文件；恢复前先停写保护（只读或停业务写），防止恢复期间新写入又被覆盖。
- 恢复后必校验：行数 + 抽样 + 校验和，三者都对才算恢复完成；只看“命令跑完了”等于没验。
- 定期演练：备份 + binlog 恢复链路每季度至少跑一次，没演练过的恢复链路等于不存在；异地备份要和 binlog 备份对齐策略，否则异地恢复时缺增量。

### 主从延迟 binlog 侧

- 判断 relay 堆积：从库 `SHOW REPLICA STATUS` 看 `Relay_Log_File` / `Relay_Log_Pos` 与 `Master_Log_File` / `Exec_Master_Log_Pos` 的差；`Seconds_Behind_Source` 只是粗略口径（无流量时恒为 0），准确延迟看 GTID 差或心跳表打点。
- relay 相关参数：`relay_log_space_limit`（relay 总量上限，超了 IO 线程暂停拉取，防从库磁盘打满）；`relay_log_purge=ON`（自动清理已回放 relay）；`relay_log_recovery=ON`（崩溃后从主库重新拉 relay，防 relay 损坏导致回放错位）。
- 并行回放：`replica_parallel_workers`（8.0 按 WriteSet 并行，行不冲突即可并行回放）；workers 数按 CPU 与写冲突率调，不是越大越好，冲突高的 workload 开多 workers 也并行不起来。
- 延迟根因先看回放段：成因与对策见 [MySQL-主从复制与读写分离](数据库/MySQL/MySQL-主从复制与读写分离.md) 第 4 节。

### MySQL 8.0 / 8.4 版本注记

- `expire_logs_days` 在 8.0 已废弃，统一用 `binlog_expire_logs_seconds`；旧脚本里写前者的要改。
- `SHOW MASTER STATUS` / `SHOW SLAVE STATUS` 在 8.0.22 起弃用、8.4 已移除，改 `SHOW BINARY LOG SOURCE STATUS` / `SHOW REPLICA STATUS`（见常用命令一节）。
- 8.0 默认 `binlog_format=ROW`、默认按 WriteSet 并行回放；8.0.20+ 支持事务压缩（见 ROW 体积一节）；GTID 默认仍是 OFF，开 GTID 要显式设 `gtid_mode=ON` + `enforce_gtid_consistency=ON`。

## 实际应用场景与 demo 展示

### 前置知识

- [MySQL-数据库](数据库/MySQL/MySQL-数据库.md)：先分清 Server 层 binlog 与 InnoDB 层 redo log / undo log 的分工，再读本篇（引用原文 `## binlog 基础与实战` / `### 是什么`）。
- [MySQL-事务与MVCC](数据库/MySQL/MySQL-事务与MVCC.md)：本篇两阶段提交（redo 先 prepare 再写 binlog、再标记 commit）的前提是理解事务提交与 MVCC（引用原文 `## binlog 基础与实战` / `### 是什么`）。
- [MySQL-主从复制与读写分离](数据库/MySQL/MySQL-主从复制与读写分离.md)：binlog 是复制的数据源，主从延迟的成因与对策见该篇第 4 节，本篇只讲 binlog 侧的判断（引用原文 `## binlog 基础与实战` / `### 实际开发应用` 第 1 点；`## 生产纵深补齐` / `### 主从延迟 binlog 侧`）。
- [RocketMQ](消息队列/RocketMQ.md)：CDC 典型链路是 binlog → Canal → RocketMQ → 消费者更新下游，读该篇可接上消息投递一环（引用原文 `## binlog 基础与实战` / `### 实际开发应用` 第 2 点）。
- [Elasticsearch](数据库/ES/Elasticsearch.md)：CDC 同步的目标之一是 ES（MySQL → ES 做搜索），读该篇可接上消费端落库一环（引用原文 `## binlog 基础与实战` / `### 实际开发应用` 第 2 点）。
- [Redis](数据库/Redis/Redis.md)：CDC 同步的目标之一是 Redis（缓存更新），读该篇可接上消费端落库一环（引用原文 `## binlog 基础与实战` / `### 实际开发应用` 第 2 点）。
- [故障恢复](工程实践/故障恢复.md)：误删恢复 / PITR 是本篇第 3 类应用，全量备份 + binlog 重放的恢复链路需结合该篇的恢复演练口径（引用原文 `## binlog 基础与实战` / `### 实际开发应用` 第 3 点；`## 生产纵深补齐` / `### 闪回与 PITR 补全`）。
- [数据库迁移与Schema演进](数据库/数据库迁移与Schema演进.md)：表结构变了，旧事件按旧结构解析会错位，DDL 与 schema history 是 CDC 生产要点的前提（引用原文 `## 生产纵深补齐` / `### CDC 生产要点`）。

本地可跑演示：Docker 起 MySQL 8.0、开 binlog、写几行数据、解码查看、GTID 定位恢复、最小 CDC 思路验证。端口用 3307，避免与本机 MySQL 冲突；演示完 `docker rm -f` 清理。

```ini
# /tmp/binlog-demo/my.cnf（挂载到 /etc/mysql/conf.d）
[mysqld]
server_id = 1
log_bin = mysql-bin
binlog_format = ROW
binlog_row_image = FULL
gtid_mode = ON
enforce_gtid_consistency = ON
binlog_expire_logs_seconds = 604800
```

```bash
# 1) 起库
docker run --name mysql-binlog-demo -e MYSQL_ROOT_PASSWORD=demo123 \
  -p 3307:3306 -v /tmp/binlog-demo/my.cnf:/etc/mysql/conf.d/my.cnf -d mysql:8.0

# 2) 写几行数据
mysql -h 127.0.0.1 -P 3307 -uroot -pdemo123 -e \
  "CREATE DATABASE demo; USE demo; \
   CREATE TABLE t(id INT PRIMARY KEY, name VARCHAR(20)); \
   INSERT INTO t VALUES(1,'a'),(2,'b'); \
   UPDATE t SET name='a2' WHERE id=1; DELETE FROM t WHERE id=2;"

# 3) 看当前 binlog 与 GTID 集合（记下误删前的 GTID，后面恢复用）
mysql -h 127.0.0.1 -P 3307 -uroot -pdemo123 -e "SHOW BINARY LOG SOURCE STATUS\G"

# 4) 解码查看：应看到 TABLE_MAP + WRITE_ROWS / UPDATE_ROWS / DELETE_ROWS，DELETE 行带完整旧镜像
mysqlbinlog --read-from-remote-server -h 127.0.0.1 -P 3307 -uroot -pdemo123 \
  --base64-output=decode-rows -v mysql-bin.000001 | grep -A6 'UPDATE\|DELETE'
```

验证点：

- 解码输出里 `### UPDATE` / `### DELETE` 的 WHERE / SET 行与第 2 步的写操作一一对应，DELETE 的旧镜像就是被删的 `(2,'b')`。
- GTID 定位恢复：误删后用 `mysqlbinlog --exclude-gtids='<误删事务的 GTID>'` 重放，或用 `--stop-position` 停在误删前；恢复后 `SELECT COUNT(*)` 与误删前一致才算通。
- 最小 CDC 思路验证：跑文中第 4 节的 connector demo（server_id 换一个不冲突的值、账号用 repl 专用账号），控制台应依次打印新增行、变更前/后、删除行三类事件；只看到一类或顺序错乱，先查 binlog_row_image 是不是 FULL。

```bash
# 清理
docker rm -f mysql-binlog-demo
```

## binlog 体量与恢复时间定量

本节所有数字都是估算：先给换算公式，再代入一个具体算例；
换用自己的表结构与写入量时，把行宽、行数、TPS 换成实测值重算一遍。

### 单条更新的 binlog 体量

ROW + `binlog_row_image=FULL` 时，一条 UPDATE 要写变更前、变更后两份
完整行镜像；INSERT 只写后镜像一份，DELETE 只写前镜像一份。
单行事件体量约等于行镜像字节数 × 镜像份数，再加事件头约 19 B，以及每事务分摊的 GTID / BEGIN / XID 开销（小事务下不可忽略）。

算例 1：表 `orders(id INT, name VARCHAR(20), status TINYINT,
amount DECIMAL(10,2), updated_at DATETIME)`，`name` 平均 12 B。
单行镜像约 4 + 12 + 1 + 5 + 5 = 27 B；一条 UPDATE 写前后双镜像，
约 2 × 27 + 19 ≈ 73 B/行。批量 UPDATE 1,000 行约 71 KB，100,000 行约 7.0 MB；
同一条语句改的行数翻 10 倍，binlog 体量也翻 10 倍。

行宽是体量的第一决定因素：大字段（TEXT / BLOB / 长 VARCHAR、大 JSON）会让单行镜像从几十字节膨胀到 KB 级；批量更新体量基本等于“行数 × 单行镜像 × 镜像份数”，与 SQL 文本长度无关。

`binlog_row_image=MINIMAL` 只记主键 + 变更列：上例只改 `status` 时，
单行 UPDATE 约 2 × (4 + 1) + 19 ≈ 29 B/行，10 万行约 2.8 MB，约为 FULL 的 40%。
省空间的代价是闪回与 CDC 拿不到完整旧镜像，取舍见前文三种格式一节；无主键表用 MINIMAL 也省不了空间：没有主键或非空唯一键可定位行时，实际会退化为记全行。

### 写入速率与每天 binlog 体量

每天 binlog 体量 = 每秒事务数 × 每事务平均行数 × 单行事件体量 × 86,400。
先在业务高峰取样实测三个输入，再套公式，不要凭感觉拍一个总数。

算例 2：高峰 100 TPS，每事务平均改 5 行，单行事件约 80 B，
写入速率约 100 × 5 × 80 = 40,000 B/s ≈ 39 KB/s，每天 binlog 约 40,000 × 86,400 ≈ 3.2 GB/天。
TPS 或单事务行数翻倍，每天体量同比例翻倍；夜间低峰要按全天加权平均算，不能拿高峰速率直接乘 24 小时。

实测口径：用 `SHOW BINARY LOGS` 看一天内文件总大小的变化，或用 `mysqlbinlog` 解码抽样一段时间再除以时长；`Binlog_cache_disk_use` 涨得快说明大事务多，平均值会低估峰值日的磁盘占用。

### 保留窗口与磁盘换算

保留窗口磁盘占用 = 每天 binlog 体量 × 保留天数，再留 20% 左右余量。
`binlog_expire_logs_seconds` 的单位是秒：7 天 = 604,800，30 天（8.0 默认值 2,592,000）= 2,592,000。

算例 3：沿用算例 2 的 3.2 GB/天，保留 7 天需约 3.2 × 7 ≈ 22.5 GB，留 20% 余量约 27 GB；
保持 8.0 默认 30 天则需约 96.6 GB，留余量后约 116 GB。保留期从 7 天改到 30 天，磁盘需求直接乘以 30/7 ≈ 4.3 倍，改保留期前先按这个倍数核对磁盘。

`max_binlog_size` 默认 1 GB，只是单个文件上限，不是总量上限：3.2 GB/天意味着每天约产生 3~4 个 binlog 文件；总量只受保留期与写入速率控制。磁盘打满时 binlog 写不下去、事务无法提交，所以保留窗口要按 PITR 窗口倒推，而不是先定一个顺眼的天数。

### PITR 重放耗时估算

恢复总耗时 ≈ 全量备份恢复耗时 + binlog 重放耗时，其中重放耗时 = 待重放 binlog 体量 ÷ 实测重放速度。
重放速度没有官方定值：它取决于行宽、索引多少、单线程还是并行回放、目标库硬件，必须在演练环境实测，不能抄别人的数字。

算例 4：待重放 binlog 10 GB，实测重放速度 5 MB/s 时约 34 分钟，20 MB/s 时约 8.5 分钟；重放速度每差 4 倍，恢复窗口就差 4 倍，先实测再承诺 RTO，顺序不能反。
单线程串行重放通常不会明显快于当初的写入速度——Percona 的一个 100 GB 库案例中，重放 1 天 binlog 约需 19 小时 48 分钟，基本等于原写入耗时量级；并行回放（`replica_parallel_workers`，按 WriteSet 并行）能提速，但写冲突高的 workload 并行不起来，仍要以实测为准。

### STATEMENT 与 ROW 的体量倍数

量级对比，不要编造精确倍数：STATEMENT 只记一条 SQL 文本，体量与行数无关；ROW 按行记镜像，体量与行数成正比。
批量 UPDATE 10 万行：STATEMENT 约一条百字节级 SQL，ROW + FULL 约 7.0 MB，两者相差约 4~5 个数量级（本算例约 7 万倍）。
单行点查更新时两者同量级（STATEMENT 约几十字节，ROW 约 73 B），ROW 并不吃亏；体量差距只在批量 DML 上拉开，评估时要分场景，不要笼统说“ROW 比 STATEMENT 大 N 倍”。

### 边界条件

- 以上算例都按 `binlog_row_image=FULL`、无压缩算；开 `binlog_transaction_compression=ON`（8.0.20+，zstd，默认 OFF）后体量会缩小，压缩率看 workload，OLTP 小事务收益有限，大事务收益明显，压缩后体量仍需实测，不能按固定折扣估算。
- 大事务提交瞬间才一次性写 binlog，体量会集中在单个文件里：单个事务可能超过 `max_binlog_size`，文件会被撑大，不要拿“每天 3~4 个文件”反推“每小时体量均匀”。
- `binlog_row_event_max_size` 默认 8,192 B，是行事件的软上限，大行会被拆成多个事件，事件头开销占比上升，超大行场景下“行数 × 单行镜像”的估算会低估实际体量。
- 保留期与 PITR 窗口是同一笔账：误删发生在保留期外、binlog 已被 purge，再精确的体量估算也恢复不了；缩短保留期省磁盘之前，先确认恢复窗口还能接受。

## 实战案例

### 案例一：一条批量 UPDATE 让 binlog 体量翻了几个量级

**现象：** 对原文定量节算例 1 的那张 `orders(id INT, name VARCHAR(20), status TINYINT, amount DECIMAL(10,2), updated_at DATETIME)` 表做批量 UPDATE，改的行数从 1,000 行涨到 100,000 行时，binlog 体量跟着从约 71 KB 涨到约 7.0 MB（出处：`## binlog 体量与恢复时间定量` / `### 单条更新的 binlog 体量`，算例 1）。同一条语句改的行数翻 10 倍，binlog 体量也翻 10 倍。

**排查：** 先按原文的换算口径算账，不另编数字。ROW + `binlog_row_image=FULL` 时，一条 UPDATE 要写变更前、变更后两份完整行镜像；INSERT 只写后镜像一份，DELETE 只写前镜像一份；单行事件体量约等于行镜像字节数 × 镜像份数，再加事件头约 19 B（出处：同节算例 1 前文）。算例 1 里单行镜像约 4 + 12 + 1 + 5 + 5 = 27 B，一条 UPDATE 约 2 × 27 + 19 ≈ 73 B/行（出处：同节算例 1）。再用原文命令核对实际落盘量：

```sql
SHOW BINARY LOGS;
```

```bash
mysqlbinlog --base64-output=decode-rows -v mysql-bin.000042 | head -100
```

`SHOW BINARY LOGS` 看文件总大小的变化，是原文给出的实测口径之一；解码后应看到行事件的变更前/后镜像，与 `### UPDATE` 伪 SQL 的结构一致（出处：`## binlog 体量与恢复时间定量` / `### 写入速率与每天 binlog 体量`；`## binlog 基础与实战` / `### 常用命令 demo`）。若想省空间，原文只给了一个方向：`binlog_row_image=MINIMAL` 只记主键 + 变更列，上例只改 `status` 时单行 UPDATE 约 2 × (4 + 1) + 19 ≈ 29 B/行，10 万行约 2.8 MB，约为 FULL 的 40%（出处：同节算例 1）。具体某次批量更新的真实行宽、真实落盘体量，原文未展开，需按原文口径用 `SHOW BINARY LOGS` 或解码抽样实测，不作定论。

**结论：** 批量 DML 的 binlog 体量基本等于“行数 × 单行镜像 × 镜像份数”，与 SQL 文本长度无关；行宽是体量的第一决定因素，大字段会让单行镜像从几十字节膨胀到 KB 级（出处：同节算例 1）。同是批量 UPDATE 10 万行，STATEMENT 只记一条百字节级 SQL，ROW + FULL 约 7.0 MB，两者相差约 4~5 个数量级（本算例约 7 万倍）；单行点查更新时两者同量级，ROW 并不吃亏，评估时要分场景（出处：`## binlog 体量与恢复时间定量` / `### STATEMENT 与 ROW 的体量倍数`）。改 MINIMAL 省空间的代价原文已写明：闪回与 CDC 拿不到完整旧镜像；无主键表用 MINIMAL 也省不了空间，没有主键或非空唯一键可定位行时实际会退化为记全行（出处：同节算例 1）。

### 案例二：保留期一改、PITR 演练的重放时间跟着翻倍

**现象：** 沿用原文算例 2 的口径——高峰 100 TPS，每事务平均改 5 行，单行事件约 80 B，写入速率约 100 × 5 × 80 = 40,000 B/s ≈ 39 KB/s，每天 binlog 约 3.2 GB/天（出处：`## binlog 体量与恢复时间定量` / `### 写入速率与每天 binlog 体量`，算例 2）。按这个速率，保留 7 天需约 3.2 × 7 ≈ 22.5 GB，留 20% 余量约 27 GB；保持 8.0 默认 30 天则需约 96.6 GB，留余量后约 116 GB；保留期从 7 天改到 30 天，磁盘需求直接乘以 30/7 ≈ 4.3 倍（出处：同节 `### 保留窗口与磁盘换算`，算例 3）。PITR 侧同样按算例算：待重放 binlog 10 GB，实测重放速度 5 MB/s 时约 34 分钟，20 MB/s 时约 8.5 分钟；重放速度每差 4 倍，恢复窗口就差 4 倍（出处：同节 `### PITR 重放耗时估算`，算例 4）。

**排查：** 先核对保留窗口与恢复窗口是不是同一笔账。`binlog_expire_logs_seconds` 的单位是秒：7 天 = 604,800，30 天（8.0 默认值 2,592,000）= 2,592,000；`max_binlog_size` 默认 1 GB，只是单个文件上限，不是总量上限，3.2 GB/天意味着每天约产生 3~4 个 binlog 文件，总量只受保留期与写入速率控制（出处：同节 `### 保留窗口与磁盘换算`）。再核对重放速度的口径：重放速度没有官方定值，取决于行宽、索引多少、单线程还是并行回放、目标库硬件，必须在演练环境实测，不能抄别人的数字；恢复总耗时 ≈ 全量备份恢复耗时 + binlog 重放耗时（出处：同节 `### PITR 重放耗时估算`）。原文还引了一个参照：Percona 的一个 100 GB 库案例中，重放 1 天 binlog 约需 19 小时 48 分钟，基本等于原写入耗时量级；并行回放（`replica_parallel_workers`，按 WriteSet 并行）能提速，但写冲突高的 workload 并行不起来，仍要以实测为准（出处：同节算例 4）。本案例目标库的实测重放速度、全量备份恢复耗时，原文未展开，不能把算例 4 的 5 MB/s / 20 MB/s 当作本库的速度直接承诺 RTO；误删发生在保留期外、binlog 已被 purge 时，再精确的体量估算也恢复不了，缩短保留期省磁盘之前先确认恢复窗口还能接受（出处：同节 `### 边界条件`）。

**结论：** 改保留期前先按 4.3 倍这类倍数核对磁盘，保留窗口要按 PITR 窗口倒推，而不是先定一个顺眼的天数；磁盘打满时 binlog 写不下去、事务无法提交（出处：同节 `### 保留窗口与磁盘换算`）。承诺 RTO 的顺序不能反：先在演练环境实测重放速度，再按“待重放体量 ÷ 实测重放速度”算重放耗时；单线程串行重放通常不会明显快于当初的写入速度，并行回放不是万能药（出处：同节 `### PITR 重放耗时估算`）。定位恢复边界时，原文 `### 闪回与 PITR 补全` 已写明优先用 `--stop-position` / GTID 集合，不用秒级 datetime，恢复后必校验行数 + 抽样 + 校验和；恢复链路每季度至少演练一次，没演练过的恢复链路等于不存在。

## 小技巧与冷知识

【小技巧】删 binlog 文件别直接 `rm`，用 `PURGE BINARY LOGS`：binlog 文件有个索引文件（`mysql-bin.index`）记录了所有文件列表，手动删文件不会更新索引，复制和恢复都会因为“索引里有、磁盘上没”而报错。想删就用 `PURGE BINARY LOGS BEFORE '2026-10-20 00:00:00'` 或 `PURGE BINARY LOGS TO 'mysql-bin.000042'`，让 MySQL 自己同时更新文件和索引。

【小技巧】备份前先 `FLUSH BINARY LOGS` 再记位点：这条命令强制轮换出一个新 binlog 文件，备份开始那一刻的“当前文件+位点”就固定了，恢复时从这个位点往后重放 binlog 即可，不用再猜备份进行中途写进了哪个文件。mysqldump 的 `--master-data` / `--source-data` 也是这个思路，只不过它帮你自动做了轮换和记录。

【小技巧】大事务有没有把 binlog cache 写满磁盘，看 `SHOW STATUS LIKE 'Binlog_cache%'`：`Binlog_cache_disk_use` 每次 +1 都代表一个事务的 cache 溢出到磁盘临时文件了，`Binlog_cache_use` 是总事务数，两者一对比就知道“大事务占比”。这个值一直在涨时，先拆大事务、再考虑调大 `binlog_cache_size`，只调参数不治源头，cache 早晚还是会溢。

【小技巧】`mysqlbinlog` 解码时多加一个 `v` 能看到列名：`--base64-output=decode-rows -v` 只给伪 SQL 和 `@1`、`@2` 这种列序号；`-vv` 会把列的类型信息也打出来，定位“到底改了哪一列”时更直观。日常排障 `-v` 够用，写闪回或 CDC 解析逻辑之前，先用 `-vv` 对照一遍列类型，避免把 `@2` 认错字段。

【小技巧】表被 DROP 之后再解码旧 binlog，行事件就只剩 `@1`、`@2`：ROW 事件解码成伪 SQL 时，列名来自当时的表结构（TABLE_MAP 事件），表删了、结构没了，`mysqlbinlog` 只能按序号显示。想保留可读的解码能力，误删表恢复前别急着清 binlog，闪回工具也是同理——它需要“当时的表结构”才能把镜像拼回 SQL。

【小技巧】混合引擎事务里 MyISAM 的部分无法回滚，binlog 也救不了它：同一个事务里既改 InnoDB 表又改 MyISAM 表，事务回滚时 InnoDB 的改动能撤回，MyISAM 的改动已经落盘了；binlog 里这条事务照样按提交记录。别在需要原子性的事务里混用 MyISAM，发现一张 MyISAM 表混进核心事务，先改引擎再谈一致性。

【小技巧】`mysqlbinlog --database` 的过滤依据是事件当时的默认库，不是行所属的库：ROW 格式下，一条跨库写的事务里，行事件按行所属的表归属，但 `--database` 只看事件发生时的默认数据库，跨库操作很容易被漏掉。想按库过滤 ROW 格式 binlog，别依赖这个参数，解码后按 `### UPDATE \`库\`.\`表\`` 里的库名再过滤才可靠。

【小技巧】把备份恢复到新实例时，`GTID_PURGED` 要先手工设好：mysqldump 出来的备份里，`gtid_executed` 集合存在备份文件头部的 `SET @@GLOBAL.GTID_PURGED` 里；恢复到一台全新实例时，如果这台机器的 GTID 集合是空的，直接恢复会因为“备份里的 GTID 不在新实例的已执行集合里”而报错或导致后续复制错乱。恢复前确认备份文件里这行存在且已执行，跳过它等于埋了一个复制隐患。

【小技巧】从库的位点信息默认存在表里，崩溃后才不会丢：8.0 默认 `relay_log_info_repository=TABLE` 和 `master_info_repository=TABLE`，位点随事务一起写进 `mysql.slave_relay_log_info` / `mysql.slave_master_info`，从库崩溃重启后能从表里恢复位点继续回放。老版本或手工改成 FILE 的实例，崩溃后位点可能停在“已读未回放”的中间态，重启后要先对位点再放量。

【小技巧】`RESET MASTER` 之前先想想有没有更轻的办法：8.0.23 起可以用 `RESET BINARY LOGS AND GTIDS`，它只清空本机的 binlog 和 GTID 集合，语义比 `RESET MASTER` 更明确；`RESET MASTER` 还会清掉本机其他复制相关的状态。两种都是高危操作，只在重建复制关系时用，用前先确认没有从库还指着这台机器的旧位点。

【小技巧】怀疑 binlog 文件损坏时，先校验 checksum 再怀疑磁盘：默认 `binlog_checksum=CRC32`，每个事件都带校验和，`mysqlbinlog --verify-binlog-checksum` 能逐事件校验，发现损坏的事件就停在那里并报错。恢复前跑一遍校验，比“直接重放到一半才发现文件坏了”省得多；校验通过但内容仍不对，再往“写错了、删错了”的方向查。

【冷知识】binlog 文件开头 4 个字节是魔数 `0xfe 0x62 0x69 0x6e`，也就是 `FE 'b' 'i' 'n'`：`hexdump -C mysql-bin.000001 | head -1` 就能看到，之后才是一个接一个的事件。拿它可以快速判断一个文件“是不是 binlog”，而不是靠文件名猜；备份目录里混进别的文件时，这个魔数是最可靠的鉴别方式。

【冷知识】binlog 可以加密：8.0.14 起 `binlog_encryption=ON` 会对 binlog 文件和 relay log 做加密，需要先配好 keyring 插件存主密钥。加密后直接 `cat` 或 `mysqlbinlog` 都读不出明文，必须经过 MySQL 自己的密钥才能解；主密钥轮换时要按官方流程走，丢了主密钥等于丢了整段 binlog 的恢复能力。

【冷知识】`binlog_order_commits` 默认是 ON，意思是“事务提交顺序必须和写进 binlog 的顺序一致”：组提交时多个事务一起刷盘，提交顺序被强制对齐到 binlog 顺序，这样从库按 binlog 顺序回放才不会看到“后面的事务先提交了”的乱序。关掉它能换一点并发，但依赖“binlog 顺序即提交顺序”的工具（CDC、闪回）就可能读到错乱的顺序，生产上别动它。

【冷知识】ROW 格式下触发器本身不会进 binlog：触发器触发后，真正被记录的是它改动的那几行的行镜像，触发器的定义、触发逻辑都不会出现在 binlog 里。主从之间触发器要事先在两边都建好，只靠同步 binlog 同步不了触发器；同理，存储过程在 ROW 格式下也只记录它改的行，不记录调用本身。

## 面试与自测

1. 为什么新项目默认 ROW 格式，而不必选 MIXED？
2. `binlog_row_image=MINIMAL` 相比 FULL 会丢掉什么能力？
3. Canal 伪装成从库拉 binlog，断线后在什么情况下续拉会断档、只能重做快照？

4. 业务高峰 100 TPS、每事务平均改 5 行、单行 UPDATE 事件约 80 B，保留 7 天需要多少磁盘？并说明保留期改到 30 天时磁盘需求怎么变。

### 参考答案

1. STATEMENT 记录原始 SQL，体积小、可读，但 `NOW()`、`UUID()`、无序 LIMIT 等不确定语句主从可能执行出不同结果；ROW 记录每行变更前/后镜像，主从基本一致；MIXED 虽自动切换，但判断逻辑复杂。MySQL 8.x 默认 ROW，新项目不要改。
2. FULL 是完整行镜像，闪回、CDC 拿变更前数据都靠它；MINIMAL 只记主键 + 变更列，省空间但闪回信息不足、CDC 拿不到完整旧镜像。ROW 下批量更新、大字段行的体积膨胀最明显时，先看的就是 `binlog_row_image` 的取舍。
3. 位点丢了，或对应 binlog 已过期删除（`binlog_expire_logs_seconds` 到了就自动 purge），续拉就断档，只能重做快照。所以位点要持久化到外部存储，下游消费必须做幂等，因为位点语义是“至少一次”。

4. 100×5×80≈40,000 B/s，每天 3.2 GB，7 天 22.5 GB，留余约 27 GB；30 天约 96.6 GB，为 7 天的 4.3 倍。

## 深化补充一（2026-12-22）

### 基础知识补充

本节算 binlog 三种格式的体积账。STATEMENT 格式记 SQL 原文，一句批量更新 100 万行只记一句话，几百字节；ROW 格式记每行变更前后镜像，100 万行每行 100 字节就是 100MB。逐步算差距：同一句更新，STATEMENT 约 200 字节，ROW 约 1 亿字节，差约 50 万倍。但配方重放有风险：用了 NOW、RAND 或 LIMIT 无序更新，主从重放结果可能不一致；照片重放无歧义，这就是默认推荐 ROW 的原因，体积换确定性。

```mermaid
flowchart TD
    A[一条批量更新] --> B{binlog格式}
    B -->|STATEMENT| C[记SQL原文 约200字节]
    B -->|ROW| D[记每行镜像 约100MB]
    C --> E[重放可能不一致]
    D --> F[重放确定 主从一致]
```

### 深化知识

**账一：ROW 格式的磁盘与带宽账。** 每天变更 1 亿行、每行镜像平均 200 字节，binlog 日增约 20GB；保留 7 天就是 140GB。从库拉取 binlog 占带宽 20GB 每天，平均约 1.85Mbps，峰值时段翻几倍。调 binlog_row_image 为 minimal 只记主键与变更列，可把体积砍掉三到五成，是大表场景的常用开关。

**账二：刷盘策略的可靠性账。** sync_binlog 等于 1 时每次事务提交都刷盘，宕机不丢 binlog，但吞吐受磁盘 fsync 限制，机械盘约每秒几百次；等于 0 时靠操作系统刷，吞吐高但宕机可能丢尾部事务，主从数据不一致且无法靠 binlog 恢复。双 1 配置是金融场景标配，代价是写入延迟。

**反例边界：** ROW 格式下大事务的 binlog 在提交时一次性写入，超大事务会造成主从延迟尖峰；拆小事务比调格式更有效。

复算代码（标准库 only）：

```python
rows = 1000000
row_bytes = rows * 100
stmt_bytes = 200
daily_gb = 100000000 * 200 / 1e9
print('ROW字节', row_bytes, 'STATEMENT字节', stmt_bytes, '倍数', row_bytes//stmt_bytes)
print('日增GB', daily_gb, '平均Mbps', round(daily_gb*8*1000/86400, 2))
```

### 延伸知识

- 与[MySQL-主从复制与读写分离](数据库/MySQL/MySQL-主从复制与读写分离.md)衔接：binlog 是复制的数据源头。
- 与[MySQL-事务与MVCC](数据库/MySQL/MySQL-事务与MVCC.md)衔接：redo 与 binlog 两阶段提交保证一致。

### 小技巧与冷知识

- binlog_row_image 设 minimal 前确认从库不需要完整前镜像做冲突检测。
- 闪回恢复靠 ROW 格式的反向解析，STATEMENT 格式做不了精确闪回。

### 面试与自测（新增1问）

1. 为什么默认推荐 ROW 格式 binlog，尽管体积大得多？

参考答案：ROW 记录行级变更镜像，重放结果确定、主从一致；STATEMENT 重放含不确定函数或无序 LIMIT 的语句可能产生不一致。
