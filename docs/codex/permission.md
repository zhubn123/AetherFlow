# permission.md

## 适用场景

- 新增后台接口
- 新增角色权限码
- 修改登录 / 刷新 / 登出逻辑
- 修改用户、角色、权限、菜单相关页面
- 修复前端路由鉴权或接口 401 / 403 行为

## 当前权限体系

### 1. 后端接口权限

- Sa-Token 负责登录校验
- `SaTokenConfig.java` 负责按路径匹配权限
- 权限码常量集中在 `PermissionConstants.java`

### 2. 前端页面权限

- 路由守卫在 `AetherFlow-web/src/router/index.ts`
- 用户登录态和角色在 `AetherFlow-web/src/stores/user.ts`
- token 刷新与 401 / 403 处理在 `AetherFlow-web/src/utils/request.ts`

## 权限码命名规则

### 3. 权限码格式

当前权限码格式：

```text
module:resource:action
```

示例：

- `wms:warehouse:view`
- `wms:warehouse:manage`
- `system:user:view`
- `system:user:manage`
- `wms:stock-transaction:view`

规则：

- 模块名使用当前真实模块名，例如 `system`、`wms`
- 未来 ERP / WCS / TMS 只有在真实落地后，才引入对应模块前缀
- 资源名优先使用英文中划线语义
- 动作优先使用 `view`、`manage`

## 新增接口时必须同步检查

### 4. 至少检查四处

新增一个需要鉴权的接口时，至少检查：

1. `PermissionConstants.java`
2. `SaTokenConfig.java`
3. Liquibase 权限 seed SQL
4. 前端是否需要菜单 / 页面可见性控制

缺少任一环节，可能导致：

- 接口无权限控制
- 接口永远 403
- 前端可见但后端拒绝
- 后端已放开但前端始终不可见

## Sa-Token 路径规则

### 5. `/api/**` 默认需要登录

白名单例外包括：

- `/api/auth/login`
- `/api/auth/register`
- `/api/auth/refresh`
- `/api/health`
- Swagger / OpenAPI 文档路径

当前 WMS 路径再按资源分发到：

- `wms:warehouse:view/manage`
- `wms:area:view/manage`
- `wms:location:view/manage`
- `wms:material:view/manage`
- `wms:inbound-order:view/manage`
- `wms:outbound-order:view/manage`
- `wms:inventory-adjustment:view/manage`
- `wms:inventory:view`
- `wms:stock-transaction:view`

## 读写权限判定

### 6. 按逻辑读写，不只看 HTTP 方法

当前实现中：

- `GET / HEAD / OPTIONS` 视为读取
- `POST .../page` 也视为读取

例如：

```text
POST /api/wms/warehouses/page
```

它仍走 `view` 权限，而不是 `manage`。

## 前端路由与菜单

### 7. 登录态规则

- `meta.requiresAuth: true` 表示必须登录
- `meta.requiresGuest: true` 表示登录后不能访问

### 8. 角色规则

- 当前系统管理页显式使用 `meta.roles`
- WMS 页面当前主要依赖后端接口权限，不是前端 route role 白名单

### 9. 菜单 / 导航可见性

- 若新增页面或模块入口，除接口权限外，还要检查前端导航与页面可见性逻辑
- 不要只配后端权限，不管前端入口
- 也不要只改前端菜单，不补后端鉴权

## token 刷新与请求链路

### 10. 统一复用现有鉴权链路

前端请求统一经过 `request.ts`：

- 自动带 `Authorization: Bearer {token}`
- 401 时尝试 `/auth/refresh`
- refresh 成功后写回 token、refresh token、user info、roles
- refresh 失败则跳转 `/login`

规则：

- 不要在单个页面里自行处理 refresh
- 不要创建第二套鉴权请求工具

## seed 数据规则

### 11. 权限、角色、角色权限映射都走 Liquibase

新增权限时：

1. 在 `sys_permission` 插入权限
2. 按需要给默认角色补 `sys_role_permission`
3. 使用 `on duplicate key update`

## 常见新增权限流程

### 12. 示例流程

若新增 `wms:shipment:view` 和 `wms:shipment:manage`：

1. 改 `PermissionConstants`
2. 改 `SaTokenConfig` 中对应路径权限分发
3. 新增 Liquibase seed
4. 若前端有新页面，再补 route / menu 可见性判断
