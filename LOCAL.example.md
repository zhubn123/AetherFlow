# LOCAL.example.md

## 适用场景

- 本地启动 `AetherFlow-server`
- 本地启动 `AetherFlow-web`
- Maven / PowerShell 命令执行
- 本地代理、本地配置、环境变量约定

## 使用方式

- 团队共享提交 `LOCAL.example.md`。
- 每个成员复制或参考本文件维护自己的 `LOCAL.md`。
- 真实 `LOCAL.md` 已加入根目录 `.gitignore`，用于存放个人机器路径、代理端口、本地 Maven 仓库等信息。

## 根目录与仓库关系

- `AetherFlow` 根目录是平台工作区 / 知识库 repo。
- `AetherFlow-server` 和 `AetherFlow-web` 是独立 git repo。
- 根目录 repo 只管理平台级文档、AI 协作规则、本地工作区说明，不管理业务代码。
- 运行 `git status`、`git diff`、`git commit` 前，先确认当前目录属于哪个仓库。

## 后端本地环境

### 基本事实

- 后端仓库：`AetherFlow-server`
- JDK 版本：`Java 21`
- 本地 JDK 示例：`C:\path\to\jdk-21`
- Maven Home 示例：`D:\path\to\apache-maven`
- Maven Settings 示例：`D:\path\to\apache-maven\conf\settings.xml`
- Maven 本地仓库示例：`D:\path\to\maven-repo`
- 启动入口：`com.berlin.aetherflow.AetherFlowServerApplication`

### PowerShell 命令模板

```powershell
Set-Location D:\code\github\AetherFlow\AetherFlow-server
$env:JAVA_HOME='C:\path\to\jdk-21'
$env:Path="$env:JAVA_HOME\bin;$env:Path"
& 'D:\path\to\apache-maven\bin\mvn.cmd' `
  '-s' 'D:\path\to\apache-maven\conf\settings.xml' `
  '-Dmaven.repo.local=D:\path\to\maven-repo' `
  'test'
```

如果本机 Maven 偶发出现 `致命错误: 无法关闭编译器资源`，可追加：

```powershell
'-Dmaven.compiler.fork=true'
```

## 后端本地配置约定

- `application.yml` 会导入 `application-local.yml`。
- 本地数据库、Redis 等私有配置优先写在 `AetherFlow-server/src/main/resources/application-local.yml`。
- 共享默认值和部署相关配置继续留在 `application.yml` / `application-prod.yml`。
- 不要把个人机器地址、账号、密钥写回共享文档或公共配置。

## 前端本地环境

- 前端仓库：`AetherFlow-web`
- 包管理当前以 `package-lock.json` 为准，默认按 `npm` 使用。
- 开发服务器：`Vite`

```powershell
Set-Location D:\code\github\AetherFlow\AetherFlow-web
npm install
npm run dev
```

```powershell
Set-Location D:\code\github\AetherFlow\AetherFlow-web
npm run build
```

## 前端代理与环境变量约定

- 示例值维护在 `AetherFlow-web/.env.example`。
- 关键变量包括：
  - `VITE_API_BASE_URL=/api`
  - `VITE_PROXY_TARGET=http://localhost:8080`
- 如需个人本地覆盖，优先使用 Vite 本地环境文件，例如 `.env.local`。

## 临时代理约定

需要临时为 git / Maven / npm 等命令使用本地代理时，可在当前 PowerShell 会话中设置：

```powershell
$env:HTTP_PROXY="http://127.0.0.1:<port>"
$env:HTTPS_PROXY="http://127.0.0.1:<port>"
```

规则：

- 代理变量只作为当前会话临时设置。
- 不要把个人代理地址写入共享配置文件。

## 编辑注意事项

- 编辑包含中文的 `yml`、`md`、`java` 等文件时，保持 UTF-8 文本。
- 不要把中文改写成 `\uXXXX` 字面量。
- 修改配置文件时，优先保留公共模板，把本地敏感信息放到本地私有文件。

