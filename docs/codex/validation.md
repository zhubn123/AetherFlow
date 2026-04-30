# validation.md

## 适用场景

- 新增或修改 BO / Query / Controller 参数
- 需要决定 `@Valid`、`@Validated`、分组校验怎么写
- 修复参数错误返回不一致问题

## 当前项目校验入口

### 1. 统一走全局异常处理

当前后端使用 Jakarta Validation，统一异常出口在：

```text
AetherFlow-server/src/main/java/com/berlin/aetherflow/exception/GlobalExceptionHandler.java
```

它会处理：

- `MethodArgumentNotValidException`
- `BindException`
- `ConstraintViolationException`

规则：

- 不要在 controller 里手写拼接参数错误消息
- 让校验框架抛异常，统一走全局异常处理

## Controller 参数校验

### 2. `@RequestBody`

- 单对象入参优先使用 `@Valid` 或 `@Validated(...)`

### 3. Query / Form 参数

- 方法参数对象优先使用 `@Validated`

示例：

```java
@GetMapping("/page")
public Result<PageResult<UserManageVo>> queryUserPage(@Validated UserManageQuery query) {
    return Result.success(userManageService.queryUserPage(query));
}
```

## 分组校验

### 4. 创建与更新优先使用分组

当前项目已经定义：

- `CreateGroup`
- `UpdateGroup`

规则：

- 创建和更新约束不一致时，优先使用分组
- 不要为了区分 create / update 复制两份几乎相同的 BO

推荐写法：

```java
@Null(message = "创建入库单时ID必须为空", groups = CreateGroup.class)
private Long id;

@NotNull(message = "仓库不能为空", groups = CreateGroup.class)
private Long warehouseId;
```

## 集合与嵌套对象

### 5. 明细列表要做双层校验

如果 BO 中有明细列表：

- 列表本身要校验非空
- 明细项要加 `@Valid`
- 元素级可以继续加 `@NotNull`

推荐写法：

```java
@NotNull(message = "入库单明细不能为空", groups = CreateGroup.class)
@Size(min = 1, message = "入库单明细不能为空", groups = {Default.class, CreateGroup.class})
private List<
    @NotNull(message = "入库单明细项不能为空", groups = {Default.class, CreateGroup.class})
    @Valid
    InboundOrderItemBo
> orderItemsBo;
```

## Query 对象规则

### 6. Query 负责结构合法性

- 页码、页大小、状态值、时间范围等应在 Query 层校验
- 若老代码未补齐校验，新增字段时要补
- 不要求顺手做全项目校验风格大重构

## 错误消息

### 7. 错误消息直接面向调用方

- 使用中文
- 要明确、可执行
- 不要只写“参数错误”

优先写成：

- “仓库不能为空”
- “备注长度不能超过255个字符”
- “角色标识必须以小写字母开头”

## 当前项目的现实情况

### 8. 旧代码风格并不完全统一

例如：

- `InboundOrderBo` 已经使用 `CreateGroup`
- `WarehouseBo` 仍偏早期风格

规则：

- 新代码优先向分组校验风格靠拢
- 修改旧代码时，只在当前任务范围内局部规范化
- 不做无关的全项目校验大重构

## Service 层二次校验

### 9. Bean Validation 不能替代业务校验

必须在 service 层继续做：

- 单据状态校验
- 库位归属校验
- 区域归属校验
- 库存充足校验
- 调整方向合法性校验

规则：

- 结构合法性交给 Validation
- 业务合法性交给 Service
