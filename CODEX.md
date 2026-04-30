# CODEX.md

## 适用场景

- 任何 AI / Codex 在 `AetherFlow` 项目里执行分析、编码、重构、联调、补文档时都适用。
- 本文件定义平台级行为规则、写入边界和协作约束。
- 领域细节由 `docs/codex/*.md` 补充。

## 基本原则

### 1. 先识别任务边界，再读取最少上下文

- 先判断任务落点：
  - 纯后端
  - 纯前端
  - 前后端联动
  - 平台级文档 / 协作规则
- 先读 `AGENTS.md` 指向的文档，再读必要代码。
- 若代码与旧文档冲突，优先以当前实际代码为准。

### 2. 尊重当前真实结构，不预设未来形态

- `AetherFlow-server` 与 `AetherFlow-web` 是两个独立仓库。
- 当前平台的主要实现仍集中在 `system` 与 `wms`。
- 后端虽已有 `erp`、`wcs` 目录占位，但不要把它们当成已完成模块。
- `tms` 目前仍属未来扩展方向，不要主动补业务代码或虚构目录体系。
- 除非任务明确要求“重构目录”或“平台重构”，否则新增内容必须落到现有真实结构。

## 写入边界

### 3. 单 owner 文件

默认按模块就近修改，以下文件或目录可视为单 owner 范围：

- `AetherFlow-server/src/main/java/com/berlin/aetherflow/system/**`
- `AetherFlow-server/src/main/java/com/berlin/aetherflow/wms/**`
- `AetherFlow-web/src/views/wms/*.vue`
- 未来真正落地的 `erp` / `wcs` / `tms` 模块目录

规则：

- 单 owner 文件只在当前任务需要时修改。
- 不要跨模块顺手修无关问题。
- 一个任务若只落在 WMS 页面，不要顺手改平台骨架。

### 4. 共享 / 公共文件

以下文件或目录属于共享骨架，改动前必须判断是否真的必要：

#### 根目录共享文档

- `AGENTS.md`
- `CODEX.md`
- `LOCAL.md`
- `docs/codex/*.md`

#### 后端共享文件

- `AetherFlow-server/pom.xml`
- `AetherFlow-server/src/main/resources/application.yml`
- `AetherFlow-server/src/main/resources/application-*.yml`
- `AetherFlow-server/src/main/resources/db/changelog/db.changelog-master.yaml`
- `AetherFlow-server/src/main/java/com/berlin/aetherflow/common/**`
- `AetherFlow-server/src/main/java/com/berlin/aetherflow/config/**`
- `AetherFlow-server/src/main/java/com/berlin/aetherflow/exception/**`
- `AetherFlow-server/src/main/java/com/berlin/aetherflow/system/user/constant/PermissionConstants.java`
- `AetherFlow-server/src/main/java/com/berlin/aetherflow/system/auth/config/SaTokenConfig.java`

#### 前端共享文件

- `AetherFlow-web/src/router/index.ts`
- `AetherFlow-web/src/utils/request.ts`
- `AetherFlow-web/src/stores/user.ts`
- `AetherFlow-web/src/api/wms.ts`
- `AetherFlow-web/src/types/wms.ts`
- `AetherFlow-web/src/views/wms/wms-page.css`
- `AetherFlow-web/src/components/WmsNav.vue`
- `AetherFlow-web/src/components/AppTopbar.vue`
- `AetherFlow-web/src/style.css`

规则：

- 默认先把影响面记录到 `TODO.md`，不要直接扩散修改。
- 若任务已经明确要求修改共享文件，可以直接改，但必须最小化变更并在交付中说明影响面。
- 共享文件不要被多个并行 agent 同时改。

## 变更约束

### 5. 不要随意重构

- 不做与任务无关的大范围重命名。
- 不把现有 WMS 结构强行拆成 `wms/inbound/**`、`wms/outbound/**` 等新目录，除非任务明确要求。
- 不把当前单体后端想当然拆成多服务。
- 不在没有明确需求时，预建 ERP / WCS / TMS 的整套业务代码或前端页面。

### 6. 不要跨模块乱改

- 只因为某个字段或工具“看起来可以共用”，不代表要立刻做平台抽象。
- WMS 需求优先在 WMS 现有边界内解决。
- 只有当任务明确要求跨模块联动，才同时动 `system`、`wms` 或前后端共享骨架。

### 7. 不要修改历史 Liquibase changeset

- 已进入 `db.changelog-master.yaml` 的历史 changeset 默认不可回写改内容。
- 新数据库变更一律新增新的 Liquibase 文件。
- 日常模块变更优先追加到 `db/changelog/modules/*.yaml`。
- `db.changelog-master.yaml` 只用于接入新的模块级 changelog 或平台级结构调整，由 integration owner 统一维护。
- `AetherFlow-server/sql/aether-flow.sql` 不是持续迭代的唯一真实入口。

### 8. 公共文件修改默认先走 TODO

- 若任务本身不是在修改公共文件，却发现必须改公共文件，先把计划记到 `TODO.md`。
- 只有用户或集成 owner 已经明确要求时，才直接改公共文件。
- 改公共文件时，要把“为什么必须改”和“影响到哪些模块”说清楚。

## 文档与代码的一致性

### 9. 文档允许描述“当前事实”和“推荐方向”

- 文档可以同时记录“当前代码事实”和“新增代码应遵守的规则”。
- 但文档更新不能反向假设代码已经完成重构。
- 如发现旧规范已过期，应修正文档，而不是顺手重构大量旧代码来迎合文档。

## 计划与任务管理

### 10. 本地计划文件

- 项目计划文件为 `docs/plan.md`。
- 计划写法采用“阶段简述 + 代办驱动”。
- 阶段只描述方向，不展开实现细节。
- 实施细节统一写到代办池，按任务推进开发。

### 11. 代办规则

- 代办状态统一使用 `[TODO]`、`[DOING]`、`[DONE]`。
- 代办不可删除。
- 完成后只改状态，并补完成说明、对应提交或 PR。
- 编号使用稳定任务编号，例如 `TODO-A001`、`TODO-A002`。
- 需要协作或追踪时，可将单条 TODO 迁移为 GitHub Issue，标题建议保留原编号。

## 不允许的行为

- 不新增接口而不补权限规则与前端鉴权判断。
- 不复制一套新的请求工具、分页对象、统一返回结构。
- 不直接改 `sql/aether-flow.sql` 代替 Liquibase 增量变更。
- 不在 controller 中承载业务规则、库存改写或复杂组装逻辑。
