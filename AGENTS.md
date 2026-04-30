# AGENTS.md

## 适用场景

- 任何 AI / Codex 进入 `AetherFlow` 根目录后，先读取本文件决定后续要加载哪些文档。
- `AetherFlow` 是平台项目，不是只服务于 WMS 的单一仓库。
- WMS 是当前最主要、最完整的业务子系统之一，后续可能继续扩展 ERP / WCS / TMS。
- 目标是做“按需路由”：先识别任务，再读取最少、最相关的知识文件。

## 入口阅读顺序

1. 必读当前文件 `AGENTS.md`
2. 必读 `CODEX.md`
3. 先判断任务类型，再按需读取 1-2 个最相关文档
4. 只在需要时再读取具体代码文件

## 文档加载原则

- 每次任务只强制读取 `AGENTS.md` 和 `CODEX.md`。
- `docs/codex/*.md` 必须按需读取，不默认读取。
- 禁止为了“保险”全量加载 `docs/codex/*.md`。
- 禁止在任务类型尚未判断前批量读取多份专项文档。
- 默认只选 1-2 个最相关文档；如果执行中发现任务实际跨域，再补读新的必要文档。
- 若只是在回答概念问题，优先读文档；若要修改代码，再按需读具体代码文件。

## 当前项目结构

```text
AetherFlow/
├─ AGENTS.md
├─ CODEX.md
├─ LOCAL.example.md     # 团队共享的本地环境模板
├─ LOCAL.md             # 本地私有文件，默认不提交
├─ AetherFlow-server/   # Spring Boot 3 单体后端，按模块演进
├─ AetherFlow-web/      # Vue 3 + TypeScript 前端
└─ docs/
   └─ codex/
      ├─ platform.md
      ├─ wms-dev.md
      ├─ inventory-rule.md
      ├─ db-liquibase.md
      ├─ validation.md
      ├─ permission.md
      └─ agent-workflow.md
```

## 当前项目事实

- `AetherFlow-server` 和 `AetherFlow-web` 是两个独立 repo，在同一个总目录下协作。
- 当前后端最明确、最主要的业务实现集中在 `system` 和 `wms`。
- 后端命名空间里已经有 `erp`、`wcs` 目录占位，但当前不应把它们当成已完成子系统。
- `tms` 目前仍属于未来扩展方向，不要主动假设它已经落地。
- 前端当前主要业务页面集中在 WMS；新增 WMS 功能应尊重现有集中式结构，而不是预设未来目录形态。

## 按需文档路由

先判断任务类型，再按下表选择最相关的 1-2 个文档。

### 平台定位、仓库边界、模块演进不清

读取：

- `docs/codex/platform.md`

适用：

- 判断 AetherFlow 平台边界
- 判断 server / web 双 repo 职责
- 判断 system / wms / 未来 erp / wcs / tms 的关系

### WMS 页面、接口、领域对象、前后端联动

读取：

- `docs/codex/wms-dev.md`

### 库存增减、并发扣减、库存调整、库存流水、单据确认动作

读取：

- `docs/codex/inventory-rule.md`

可按需搭配：

- 涉及 WMS 页面或接口时，再读 `docs/codex/wms-dev.md`

### 数据库、Liquibase、表结构、seed 数据、变更 SQL

读取：

- `docs/codex/db-liquibase.md`

可按需搭配：

- 新增权限 seed 时，再读 `docs/codex/permission.md`
- 新增库存表或库存流水字段时，再读 `docs/codex/inventory-rule.md`

### 参数校验、`@Validated`、`@Valid`、分组校验、查询参数约束

读取：

- `docs/codex/validation.md`

可按需搭配：

- 参数属于 WMS 接口时，再读 `docs/codex/wms-dev.md`

### 登录、角色、权限码、Sa-Token、菜单权限、前端路由鉴权

读取：

- `docs/codex/permission.md`

可按需搭配：

- 权限 seed 或菜单 seed 需要落库时，再读 `docs/codex/db-liquibase.md`

### 本地环境、Maven、PowerShell、代理、本地配置约定

读取：

- `LOCAL.md`

### 多 Agent 并行开发、写入边界、冲突处理、集成 owner

读取：

- `docs/codex/agent-workflow.md`

## 常见组合建议

- 平台级任务、跨仓库任务、模块边界判断不清：`platform.md`
- 只改 WMS 页面样式或页面交互：`wms-dev.md`
- 改入库 / 出库 / 库存调整确认逻辑：优先 `inventory-rule.md` + `wms-dev.md`
- 加库存相关新表或新流水字段：优先 `db-liquibase.md` + `inventory-rule.md`
- 加新后台菜单 / 新接口权限：优先 `permission.md` + `db-liquibase.md`
- 加新查询接口并扩前端：优先 `wms-dev.md` + `validation.md`
- 只处理本地启动、代理、环境变量：`LOCAL.md`
- 多 Agent 并行、冲突处理、集成 owner：`agent-workflow.md`

规则：

- 上述是路由建议，不是默认全读清单。
- 超过 2 个文档前，先确认任务确实跨越多个规则域。
- 若任务中途扩大范围，再补读新增范围对应的文档。

## 执行前必须确认

开始修改前，先确认：

- 当前任务属于哪个模块
- 允许修改哪些文件
- 是否涉及数据库变更
- 是否涉及权限变更
- 是否涉及共享文件或平台级入口文件

若任务需要触碰共享文件，默认先在 `TODO.md` 记录影响面；若任务已经明确要求修改该共享文件，则可以直接修改，但必须控制范围。

## 示例

### 示例 1：新增平台级说明文档

应读取：

- `CODEX.md`
- `docs/codex/platform.md`

### 示例 2：修改入库页面并新增确认接口字段

应读取：

- `CODEX.md`
- `docs/codex/wms-dev.md`
- `docs/codex/inventory-rule.md`

### 示例 3：新增权限码 `wms:shipment:view`

应读取：

- `CODEX.md`
- `docs/codex/permission.md`
- `docs/codex/db-liquibase.md`
