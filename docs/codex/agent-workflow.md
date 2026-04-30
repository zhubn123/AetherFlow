# agent-workflow.md

## 适用场景

- 多个 agent / AI 并行处理同一需求
- 需要切分写入边界
- 需要处理共享文件冲突
- 需要明确谁负责集成与最终落地

## 角色定义

### 1. 集成 owner

- 负责拆分任务
- 负责分配写入边界
- 负责修改共享文件
- 负责最终集成、自检、交付说明

### 2. 模块 owner

- 负责自己被分配的单一模块或文件集
- 只改自己拥有的写入范围
- 交付时明确列出修改文件和假设

## 任务切分规则

### 3. 先按写入边界拆，再按功能拆

优先按以下方式切分：

- 后端 `system/**`
- 后端 `wms/**`
- 前端单个页面文件或单一视图范围
- 文档文件集

不要这样拆：

- 两个 agent 同时改同一个文件
- 一个 agent 只改 controller，另一个 agent 同时改同一个功能的 service 和 query，但两人都需要回写共享常量

### 4. 共享文件由集成 owner 统一处理

以下内容默认不要分给多个 agent 并行写：

- `AGENTS.md`
- `CODEX.md`
- `LOCAL.md`
- `docs/codex/*.md`
- `db.changelog-master.yaml`
- `PermissionConstants.java`
- `SaTokenConfig.java`
- `src/api/wms.ts`
- `src/types/wms.ts`
- `src/router/index.ts`
- `src/utils/request.ts`
- `src/views/wms/wms-page.css`

规则：

- 共享文件若必须修改，优先由集成 owner 统一落地
- 其他 agent 可以提出修改建议，但不要各自直接回写同一文件

### 5. Liquibase 变更的并行边界

数据库变更可以按“迁移文件”和“主清单”拆开：

- feature owner 可以新增自己独立的 Liquibase SQL / YAML 文件
- module owner 负责修改 `db/changelog/modules/*.yaml`
- integration owner 负责修改 `db.changelog-master.yaml`
- 普通业务变更不直接追加到 `db.changelog-master.yaml`
- feature owner 若未修改模块 changelog，必须在交付说明或 `TODO.md` 中标出待 include 路径
- 同一业务依赖多个 changeset 时，由 module owner 或 integration owner 决定最终 include 顺序

## 冲突处理

### 6. 同一文件冲突时先停手

若发现两个 agent 需要修改同一个文件：

1. 立刻停止并行回写
2. 重新指定唯一 owner
3. 由集成 owner 合并逻辑

### 7. 遇到未知改动先读再写

- 若文件里出现自己未预期的内容，先重新读取最新版本
- 不要覆盖其他 agent 或人工刚写入的内容
- 不要把“我这里的旧副本”当成最终真相

## 集成规则

### 8. 每个 agent 的交付最少要包含

- 修改了哪些文件
- 自己负责的边界是什么
- 有没有依赖其他 agent 的前置结果
- 有没有共享文件建议但未直接修改

### 9. 集成 owner 的最终职责

- 合并各 agent 成果
- 处理共享文件变更
- 跑必要验证
- 更新文档或 TODO
- 输出最终变更说明

## 仓库协作边界

### 10. 三类仓库边界

- 根目录作为平台工作区 / 知识库 repo
- `AetherFlow-server` 是独立后端 repo
- `AetherFlow-web` 是独立前端 repo

规则：

- 改平台知识库、AI 入口、跨 repo 规划时，在根目录工作区处理
- 改后端业务代码、后端 Liquibase、后端配置时，进入 `AetherFlow-server`
- 改前端页面、路由、请求工具、前端配置时，进入 `AetherFlow-web`
- 不要从根目录 repo 直接提交两个子仓库里的业务代码
- 根目录 `.gitignore` 应忽略 `/AetherFlow-server/` 和 `/AetherFlow-web/`

### 11. git 操作位置

- 运行 `git status`、`git diff`、`git commit` 前先确认当前目录属于哪个仓库
- 根目录 git 只反映平台文档和工作区文件状态
- 子仓库内的变更必须在对应子仓库检查状态，不要只看根目录

### 12. 平台级任务优先减少并行写共享入口

- 文档入口整理
- 权限骨架变更
- Liquibase 主清单变更
- 路由 / 请求链路变更

这些任务更适合由单一集成 owner 收口，而不是多人同时写。
