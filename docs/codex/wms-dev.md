# wms-dev.md

## 适用场景

- 新增或修改 WMS 领域功能
- 修改 WMS 前后端联动页面或接口
- 判断 WMS 代码该落在哪个目录、哪个对象层次

## 当前真实结构

### 后端

当前 WMS 仍是模块级技术分层，而不是按 `wms/inbound/**`、`wms/outbound/**` 这种垂直目录拆分：

```text
com.berlin.aetherflow.wms
├─ constant
├─ controller
├─ domain
│  ├─ bo
│  ├─ entity
│  ├─ query
│  └─ vo
├─ mapper
├─ service
│  └─ impl
└─ support
```

规则：

- 现阶段新增 WMS 能力继续落在这套结构里。
- 不要默认项目已经完成按业务子域拆包。
- 除非任务明确要求目录重构，否则不要大规模调整现有结构。

### 前端

当前 WMS 仍是集中式结构：

```text
AetherFlow-web/src
├─ api/wms.ts
├─ types/wms.ts
├─ views/wms/*.vue
└─ views/wms/wms-page.css
```

规则：

- 新增 WMS API 统一放 `src/api/wms.ts`
- 新增 WMS 类型统一放 `src/types/wms.ts`
- 新增 WMS 页面统一放 `src/views/wms/*.vue`
- 页面共享样式优先复用 `src/views/wms/wms-page.css`

## 命名与落点规则

- Controller / Service / Mapper / Query / BO / VO 命名继续使用领域前缀区分
- 例如：
  - `InboundOrderController`
  - `InboundOrderService`
  - `InboundOrderQuery`
  - `InboundOrderBo`
  - `InboundOrderVo`
- 不要为了“看起来更整洁”而新开一套 `api/inbound.ts`、`types/inbound.ts`、`views/wms/inbound/**`

## 后端接口规则

- WMS 接口统一使用 `/api/wms/**`
- 列表查询优先 `GET` + query 参数
- 当前历史例外需要尊重现状，例如：`POST /api/wms/warehouses/page`
- 新增资源使用 `POST`
- 修改资源使用 `PUT`
- 删除资源使用 `DELETE`
- 动作型接口优先使用 `POST /{id}/actions`

当前已有动作接口模式：

- `/api/wms/inbound-orders/{id}/actions`
- `/api/wms/outbound-orders/{id}/actions`
- `/api/wms/inventory-adjustments/{id}/actions`

## Controller / Service 规则

### Controller

- 返回类型统一为 `Result<?>` 或 `Result<T>`
- 分页接口优先返回 `Result<PageResult<Vo>>`
- Controller 只负责：
  - 接收参数
  - 触发校验
  - 调用 service
  - 返回结果
- 不要在 controller 中直接操作 mapper

### Service

- 业务规则统一进入 service
- 查询补全、状态流转、领域校验、明细组装都放在 service
- 若页面需要额外展示字段，优先在 service 层补全到 VO，而不是把前端需要的信息散落到 controller 或 mapper

## Query / BO / VO 规则

### Query

- 分页查询对象放 `domain/query`
- 统一复用现有分页风格
- 若支持 `sortBy`、`isAsc`，通过 `OrderUtil.addOrder(...)` 注入排序

### BO

- 新增 / 编辑入参放 `domain/bo`
- BO 作为 service 输入对象，不直接暴露数据库细节
- 创建与更新差异优先通过校验分组表达，不复制两份几乎相同的 BO

### VO

- VO 作为前端输出对象
- 页面展示所需的名称、编码、状态文案等补全字段优先放在 VO
- 不要让页面自己拼接一批原始 ID 再二次猜业务含义

## WMS 页面规则

- 页面优先沿用现有 WMS 视觉和交互节奏
- 列表页通常由页头、查询区、列表区、弹窗表单组成
- 共享样式优先在 `wms-page.css` 上增量扩展
- 不要为单个页面复制整套通用 CSS

## 页面与接口对应关系

### 基础资料

- `WarehouseView.vue` -> `/api/wms/warehouses` 和 `/api/wms/warehouses/page`
- `AreaView.vue` -> `/api/wms/areas`
- `LocationView.vue` -> `/api/wms/locations`
- `MaterialView.vue` -> `/api/wms/materials`

### 业务单据

- `InboundOrderView.vue` -> `/api/wms/inbound-orders`
- `OutboundOrderView.vue` -> `/api/wms/outbound-orders`
- `InventoryAdjustmentView.vue` -> `/api/wms/inventory-adjustments`

### 库存

- `InventoryView.vue` -> `/api/wms/stocks`
- 库存流水接口 -> `/api/wms/stock-transactions`

## 不要做的事情

- 不要把现有 `wms/controller` 强行重构成新的垂直业务目录
- 不要把 WMS 新接口散落到多个 `api/*.ts` 文件
- 不要把 WMS 类型拆成多份零散文件，除非任务明确要求结构升级
- 不要在页面里直接拼大量业务常量字符串
