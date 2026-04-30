# inventory-rule.md

## 适用场景

- 修改入库确认、出库确认、库存调整确认
- 修改库存增减、库存流水、并发扣减
- 新增任何会真实改变库存数量的业务动作

## 核心原则

### 1. 单据驱动库存

当前项目采用“单据驱动库存”的规则：

- 创建草稿：只保存单据和明细，不改库存
- 编辑草稿：只改单据和明细，不改库存
- 删除草稿：允许，不改库存
- 确认单据：一次性改库存，并记录流水
- 已确认单据：不允许编辑，不允许删除

### 2. 唯一库存写入口

库存增减必须统一经过：

```java
inventoryService.applyStockChanges(List<StockChangeBo> changes)
```

禁止：

- 在 `InboundOrderServiceImpl` 中直接修改库存数量
- 在 `OutboundOrderServiceImpl` 中手写扣减 SQL 绕过库存服务
- 在 controller 中直接改库存

## 各类库存变动规则

### 3. 入库确认

- 业务类型：`StockBizTypeConst.INBOUND_ORDER`
- 库存方向：正数
- 默认确认数量：
  - `receivedQty > 0` 使用 `receivedQty`
  - 否则回退 `plannedQty`

### 4. 出库确认

- 业务类型：`StockBizTypeConst.OUTBOUND_ORDER`
- 库存方向：负数
- 默认确认数量：
  - `shippedQty > 0` 使用 `shippedQty`
  - 否则回退 `plannedQty`

### 5. 库存调整确认

- 业务类型：`StockBizTypeConst.INVENTORY_ADJUSTMENT`
- `INCREASE` 转正数
- `DECREASE` 转负数

## 确认前校验

### 6. 入库确认前

- 单据必须存在
- 当前状态必须是草稿
- 明细不能为空
- 明细物料不能为空
- 明细库位不能为空
- 明细库位必须属于当前仓库
- 确认数量必须大于 0

### 7. 出库确认前

- 单据必须存在
- 当前状态必须是草稿
- 明细不能为空
- 明细物料不能为空
- 明细库位不能为空
- 明细库位必须属于当前仓库
- 可用库存必须足够
- 当前实现通过 `OutboundOrderConfirmLockSupport` 避免重复确认和并发扣减冲突

### 8. 库存调整确认前

- 单据必须存在
- 当前状态必须是草稿
- 调整方向只能是 `INCREASE` / `DECREASE`
- 区域必须属于仓库
- 明细不能为空
- 明细物料、库位、调整数量不能为空
- 调整数量必须大于 0
- 明细库位必须同时属于当前仓库和当前区域

## 出库并发与可用库存

### 9. 出库扣减不是简单 `quantity - x`

当前实现语义：

- `available = quantity - lockedQuantity`
- 扣减时必须满足 `available >= deductQty`
- 库存不存在时：
  - 若该库位有其他库存，报“物料不匹配”
  - 若该库位整体无库存，报“库位无库存”

## 库存流水

### 10. 每次成功库存变动后都必须生成流水

当前流水表核心字段：

- `biz_type`
- `biz_id`
- `material_id`
- `warehouse_id`
- `area_id`
- `location_id`
- `change_qty`
- `before_qty`
- `after_qty`
- `operate_time`

规则：

- 正数表示入库 / 调增
- 负数表示出库 / 调减
- `before_qty` 与 `after_qty` 必须真实反映变动前后库存

## 操作人

### 11. 操作人优先取登录态

库存相关服务会优先从 Sa-Token session 中读取：

- `operatorName`
- 或登录 ID

若无法获取，则降级为：

- `"system"`

## 扩展规则

### 12. 新的库存变动业务也必须走统一入口

若未来新增会改变库存的业务能力，例如调拨、盘点差异、其他库存修正动作，必须满足：

1. 先生成 `StockChangeBo`
2. 统一调用 `InventoryService.applyStockChanges(...)`
3. 由库存服务负责改库存和写流水
4. 不得绕过库存服务
