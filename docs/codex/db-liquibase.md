# db-liquibase.md

## 适用场景

- 新增表、列、索引、约束
- 新增权限或菜单 seed 数据
- 新增库存流水、单据结构或系统基础表结构
- 修复历史库兼容问题
- 需要判断“哪份 SQL 才是真正生效入口”

## 当前事实

### 1. 当前增量入口仍是显式 include

当前项目数据库结构的真实增量入口是：

```text
AetherFlow-server/src/main/resources/db/changelog/db.changelog-master.yaml
```

以及它 include 的：

```text
AetherFlow-server/src/main/resources/db/changelog/modules/*.yaml
AetherFlow-server/src/main/resources/db/changelog/sql/*.sql
```

规则：

- 新增数据库变更必须走 Liquibase
- 不允许只改 `sql/aether-flow.sql` 作为交付结果
- 当前已经启用模块级 changelog，但没有启用 `includeAll`
- 历史 SQL 仍保留在 master 的显式 include 中，不搬迁、不重排

### 2. 历史全量 SQL 只是基线参考

以下文件只视为历史归档或初始化参考：

```text
AetherFlow-server/sql/aether-flow.sql
```

规则：

- 线上与持续迭代不以此文件为准
- 增量任务不要把变更只写进该文件
- 除非任务明确要求维护全量脚本，否则可以不动它

## 团队协作模型

### 3. 区分 feature owner、module owner 和 integration owner

Liquibase 变更涉及两类 owner：

- feature owner：负责新增自己的 SQL / YAML changeset 文件
- module owner：负责对应模块 changelog 的 include 顺序
- integration owner：负责修改 `db.changelog-master.yaml`、接入新模块 changelog、处理跨模块顺序冲突

规则：

- 多人或多 agent 并行时，feature owner 不直接争抢 `db.changelog-master.yaml`
- 日常业务变更追加到对应 `db/changelog/modules/*.yaml`
- 若不能确认自己是否可以改模块 changelog，只创建迁移文件，并在 `TODO.md` 或交付说明里写明待 include 路径
- 只有新增模块入口或调整 Liquibase 结构时，才修改 `db.changelog-master.yaml`

### 4. `db.changelog-master.yaml` 是平台集成文件

当前 `db.changelog-master.yaml` 仍是共享文件。

规则：

- 只有 integration owner 修改它
- 它只 include 历史 flat SQL、历史兼容修复和模块级 changelog
- 不要因为本地文件排序或个人分支顺序，擅自重排历史 include
- 不要把其他人的 include 挪位置来“整理顺序”

### 5. 模块级 changelog 是日常协作入口

当前模块级 changelog 包括：

```text
db/changelog/modules/platform.yaml
db/changelog/modules/system.yaml
db/changelog/modules/wms.yaml
```

规则：

- system 相关表结构、权限 seed、用户角色认证变更进入 `system.yaml`
- WMS 相关表结构、库存、单据、演示数据、兼容修复进入 `wms.yaml`
- 跨模块平台级变更进入 `platform.yaml`
- 模块 changelog 内只追加，不重排既有 include
- 有依赖关系时，module owner 负责保证被依赖 changeset 排在前面

### 6. 并行开发时的交付清单

feature owner 交付数据库变更时，至少说明：

- 新增的 changeset 文件路径
- 是否依赖其他未合并 changeset
- 是否需要固定执行顺序
- 是否包含 seed 数据
- 是否需要同步改 entity / mapper / service / VO / 权限配置

## changeset 规则

### 7. 不要修改历史 changeset

- 已经纳入主 changelog 的历史 SQL / YAML 默认不可回写修改
- 新需求一律新增新的 changeset 文件
- 兼容旧库时优先新增修复型 changeset，不回滚重写历史
- 已合并的 changeset id、author、SQL 内容默认不可修改

### 8. 文件命名不再使用纯顺序号

旧命名风格是：

```text
YYYYMMDD-序号-主题.sql
```

这个风格在多人并行时容易撞号。新文件优先使用：

```text
db/changelog/sql/{module}/YYYYMMDD-HHMM-模块-主题-owner.sql
```

示例：

```text
db/changelog/sql/wms/20260430-1530-wms-stock-freeze-zhangsan.sql
db/changelog/sql/system/20260430-1545-system-role-menu-lisi.sql
db/changelog/sql/platform/20260430-1610-platform-permission-seed-codex.sql
```

规则：

- `YYYYMMDD-HHMM` 使用创建 changeset 时的本地时间
- `模块` 使用真实模块名，例如 `system`、`wms`、`platform`
- `主题` 用短横线英文语义
- `owner` 使用开发者标识、任务标识或 agent 标识
- 不要为了插队改别人已经创建的文件名

### 9. changeset id 必须全局唯一且稳定

使用 formatted SQL：

```sql
--liquibase formatted sql

--changeset zhangsan:20260430-1530-wms-stock-freeze labels:wms context:all
--comment: 新增库存冻结字段，用于区分可用库存与冻结库存
alter table wms_inventory
    add column frozen_quantity decimal(18, 2) not null default 0 comment '冻结数量';
```

规则：

- `author` 优先使用 owner 标识，不再全部写死为 `berlin`
- changeset id 优先与文件名主体一致
- 一旦进入共享分支，changeset id 和 author 不再修改
- 一个文件可以有多个 changeset，但同一需求优先控制在少量、强相关 changeset 内

## include 规则

### 10. 日常变更追加到模块 changelog

日常变更在对应模块 changelog 末尾追加 include：

```yaml
- include:
    file: db/changelog/sql/wms/20260430-1530-wms-stock-freeze-zhangsan.sql
    relativeToChangelogFile: false
```

规则：

- 只追加，不重排历史 include
- 需要固定顺序时，先 include 被依赖的文件
- 若两个 changeset 无依赖关系，按合并顺序追加
- 解决冲突时只处理新增 include 块，不改历史块内容

### 11. master changelog 只接模块入口

`db.changelog-master.yaml` 只在这些场景变更：

- 新增模块级 changelog
- 新增历史兼容入口
- 调整 Liquibase 顶层结构

规则：

- 普通业务 SQL 不再直接追加到 master
- 不把历史 flat SQL 搬进模块目录
- 不为了美化顺序重排 master

### 12. 本地验证与未集成文件

feature owner 如果只新增 SQL 文件但还未被模块 changelog include：

- 可以做 SQL 静态检查
- 可以在交付说明里标明“待集成 include”
- 不应声称 Liquibase 启动验证已经覆盖该文件

只有文件已通过模块 changelog 间接被 `db.changelog-master.yaml` include 后，启动 `AetherFlow-server` 才能验证 Liquibase 实际执行。

## SQL 编写原则

### 13. 尽量幂等

当前项目优先采用：

- `create table if not exists`
- `insert ... on duplicate key update`
- `preConditions`

规则：

- 建表、加索引、seed 数据、角色映射优先写成可重复执行
- 破坏性变更必须配前置检查或兼容说明
- 不要依赖“本地库刚好是干净的”来证明 SQL 可用

### 14. seed 数据也走 Liquibase

新增以下内容时，同样走 Liquibase：

- 权限
- 角色权限映射
- 菜单 / 字典 / 初始化演示数据

规则：

- 不要把 seed 数据写成一次性手工 SQL 说明
- 默认使用幂等写法
- seed 数据的权限码、菜单码、角色映射要与代码常量保持一致

### 15. 历史兼容修复

若任务涉及旧库已有脏结构或字段差异，不要直接强删强改。

当前已有兼容修复示例：

```text
db/changelog/20260427-000a-wms-legacy-repair.yaml
```

规则：

- 优先使用 `preConditions`
- `onFail: MARK_RAN`
- `onError: HALT`
- 先判断再执行，不直接假定字段存在

## 与代码联动

### 16. 数据库变更不能只停留在 SQL

若本次变更还影响以下内容，必须同步修改代码：

- entity
- mapper
- service
- query / vo / bo
- 权限常量与权限配置

规则：

- 不允许只改 SQL 不改后端
- 不允许新增权限 seed 却不补 Java 常量和鉴权映射
- 若代码由其他 owner 负责，必须在交付说明中标出依赖关系

## 未来可演进方向

### 17. 历史迁移和 includeAll 仍是后续专项重构

当前已经启用模块级 changelog。后续如需进一步治理，可以独立评估历史迁移或 `includeAll`：

```text
db/changelog/archive/old-flat-sql/
db/changelog/modules/system/schema/*.sql
db/changelog/modules/wms/seed/*.sql
includeAll
```

规则：

- 这属于 Liquibase 结构重构，不在普通业务需求中顺手做
- 启用前必须验证历史 include 顺序、重复执行风险和 CI 启动结果
- 未完成该重构前，仍以当前模块级显式 include 模式为准
