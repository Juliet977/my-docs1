# 实践课2：组织建仓与源码分析实验报告

## 基本信息

- 姓名：许俊
- 学号：202430224061
- GitHub 登录名：Juliet977
- 个人作业仓库：https://github.com/Juliet977/my-docs1

## 一、实验目的

这次实验主要分为两部分：一是确认小组代码仓库、下载个人工作副本，并记录实际使用的分支和提交版本；二是阅读 `pi-hunnu-2026` 的构建配置、模块说明和依赖声明，弄清根工程如何组织 11 个子模块的构建，以及各模块在项目中的分工和依赖关系。

本人重点分析的是根目录构建入口、模块依赖关系，以及 `ai`、`durable`、`env`、`coding-agent` 四个模块；其他模块也逐一核对了 `README.md`、`package.json` 和构建配置。

## 二、实验环境与仓库信息

以下信息来自 2026 年 12 月 18 日在本地仓库执行的命令：

| 项目 | 实际结果 |
|---|---|
| 操作系统与终端 | Windows，PowerShell |
| 本地仓库路径 | `D:\xu\Pi-Homework\pi-hunnu-2026` |
| `origin` 远端 | `https://github.com/wzryqidong666/pi-hunnu-2026.git` |
| 当前分支 | `main` |
| 当前提交 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 工作区状态 | `git status --short` 无输出，工作区干净 |
| Node.js | `v24.21.0`，满足根 `package.json` 中的 `>=22.19.0` |
| npm | `11.19.0` |
| 项目结构 | npm Workspaces 管理的 Node.js、TypeScript Monorepo |

使用的检查命令如下：

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
node -v
npm -v
```

## 三、源码获取过程

### 3.1 小组 Organization 代码仓库

小组代码仓库地址为：

https://github.com/wzryqidong666/pi-hunnu-2026

仓库位于 `wzryqidong666` Organization 下，GitHub 页面显示它 fork 自课程仓库 `hunnuOpenSourceSoftware2026/pi-hunnu-2026`，默认页面中的当前分支为 `main`。

![小组 Organization 代码仓库页面](https://raw.githubusercontent.com/Juliet977/my-docs1/main/pi-practice/report/practice-02/images/organization-repository.png)

### 3.2 本人 clone 后的仓库信息

实际使用的 clone 地址为：

```text
https://github.com/wzryqidong666/pi-hunnu-2026.git
```

在 PowerShell 中获取并检查源码后，`origin` 的 fetch 和 push 地址都指向该仓库，当前处于 `main` 分支，完整提交编号为 `c3cc91632d0a1950fb122605b190233f2aa0006e`，工作区没有未提交修改。

![本人 clone 后的仓库信息截图](https://raw.githubusercontent.com/Juliet977/my-docs1/main/pi-practice/report/practice-02/images/local-repository-info.png)

### 3.3 本地源码目录

下图为本地仓库根目录和 `packages` 子目录的实际命令输出。根目录中有 `packages`、`apps`、`scripts` 等目录；`packages` 下除本次构建链涉及的 11 个模块外，还存在 `evals` 目录。

![本地源码目录截图](https://raw.githubusercontent.com/Juliet977/my-docs1/main/pi-practice/report/practice-02/images/project-structure.png)

## 四、项目结构与构建顺序

根目录的 `package.json` 把 `packages/*` 和 `apps/*` 等目录声明为 npm Workspaces。根脚本 `npm run build` 通过连续切换目录并调用各子包的 `npm run build` 来组织构建，顺序如下：

```text
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

这里的箭头仅表示执行先后，不表示模块依赖。

根目录还提供 `npm run build:offline`。它同样按上述顺序构建，区别在于调用的是 `ai` 的 `build:offline`，因此不会执行 `generate-models` 重新生成模型目录；其余模块仍调用各自的 `build`。

11 个模块中，大多数模块的 `build` 都是执行：

```text
tsc -p tsconfig.build.json
```

它们继承根目录的 `tsconfig.base.json`，把各模块 `src` 下的 TypeScript 源码编译到对应的 `dist` 目录，生成 JavaScript、类型声明文件和映射文件。`ai` 和 `coding-agent` 有额外步骤，详见下一节的模块分析表。

当前仓库的 `packages/evals` 是私有评估包，没有 `build` 脚本，也没有被根目录的 `build` 链调用，所以本次报告分析的是根构建链实际包含的 11 个模块。

## 五、11 个模块分析

下表的依赖列只统计各子包 `package.json` 中 `dependencies` 声明的、同一仓库内的直接运行依赖。`devDependencies` 和可选的 `peerDependencies` 不计入箭头。

| 子文件夹 | 主要功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
|---|---|---|---|---|
| `telemetry` | 提供不绑定具体后端的遥测契约，用显式的 `TelemetryContext`、Span 和指标记录程序行为；包含 `NOOP_TELEMETRY_CONTEXT`、内存实现以及跨进程 Trace Context 传递。 | `tsc -p tsconfig.build.json`。把 `src/**/*.ts` 编译到 `dist`，生成 JS、`.d.ts` 和映射文件。 | 无 | `packages/telemetry/README.md` 开头及 “Core Context API”；`packages/telemetry/package.json` 的 `scripts.build`、`dependencies`；`packages/telemetry/tsconfig.build.json` |
| `schema` | 用构建器描述 JSON Schema，并把 Schema 编译成普通闭包来校验数据，支持 Draft 2020-12 和 Draft 7；提供 `compile`、`check`、`errors`、`validate` 等接口以及 TypeScript 类型推导。 | `tsc -p tsconfig.build.json`。把 `src/**/*.ts` 编译到 `dist`，生成 JS、类型声明和映射文件。 | 无 | `packages/schema/README.md` 开头及 “Usage”；`packages/schema/package.json`；`packages/schema/tsconfig.build.json` |
| `chord` | 面向多进程应用的对象运行时；用 Contract 和 Facet 描述对象与插件，通过 Reference 访问对象，支持 Documents、Store、Jobs、链接、插件热重载，以及 HTTP、Workers、Web、TUI 等入口。 | `tsc -p tsconfig.build.json`。把 `src/**/*.ts` 编译到 `dist`，生成 JS、类型声明和映射文件。 | `schema`、`telemetry` | `packages/chord/README.md` 开头及 “Entry points”；`packages/chord/package.json` 的 `dependencies`；`packages/chord/tsconfig.build.json` |
| `tui` | 提供终端界面框架和差量渲染能力，包含 Text、Input、Editor、Markdown、SelectList 等组件，支持焦点、滚动、鼠标、覆盖层、主题和真实/虚拟终端接口。 | `tsc -p tsconfig.build.json`。把 `src/**/*` 中需要的源码编译到 `dist`，生成 JS、类型声明和映射文件；普通 `build` 不执行原生模块的 `build:native:*` 脚本。 | 无 | `packages/tui/README.md` “Features”“Core API”“Built-in Components”；`packages/tui/package.json`；`packages/tui/tsconfig.build.json` |
| `codemode` | 让模型编写的 JavaScript 在 QuickJS WebAssembly 沙箱中运行；脚本能调用的宿主能力主要来自注入的工具，而不是直接访问系统资源，并提供超时、中断和结果返回等控制。它不是文件替换或 Patch 工具。 | `tsc -p tsconfig.build.json`。编译 `src/**/*.ts` 并复制构建所需的声明，输出 JS、类型声明和映射文件到 `dist`。 | 无 | `packages/codemode/README.md` 开头、“Usage on Node and Bun”“Usage on Cloudflare Workers”；`packages/codemode/package.json`；`packages/codemode/tsconfig.build.json` |
| `mcp` | 提供独立的 Model Context Protocol 客户端，包含与传输方式解耦的客户端核心、stdio、Streamable HTTP、内存测试传输、请求关联、超时、取消、工具发现与调用，以及 OAuth 相关能力。 | `tsc -p tsconfig.build.json`。把 `src/**/*.ts` 编译到 `dist`，生成 JS、类型声明和映射文件。 | 无 | `packages/mcp/README.md` 开头、“Tools for an LLM”“OAuth”“Supported protocol surface”；`packages/mcp/package.json`；`packages/mcp/tsconfig.build.json` |
| `ai` | 提供统一的大模型调用接口，集中处理不同服务商的 Provider、模型目录、鉴权、Token 与费用记录、流式/普通调用、工具调用、上下文序列化及跨模型交接。 | 先执行 `npm run generate-models`，再执行 `npm run build:offline`。前者运行 `catalog/generate.ts --strict`，生成 Provider 目录、`src/models.generated.ts` 和 `src/providers/data/` 下的模型 JSON；后者校验模型数据、用 `tsc -p tsconfig.build.json` 编译到 `dist`，再把 Provider 数据复制到 `dist/providers/data`。 | `schema`、`telemetry` | `packages/ai/README.md` 开头、“Providers and Models”“Auth”“Tools”“Telemetry”；`packages/ai/package.json` 的 `scripts`；`packages/ai/catalog/generate.ts`；`packages/ai/tsconfig.build.json` |
| `durable` | 提供持久化的 Agent 对话与任务运行时。它把对话、模型轮次、工具调用和业务状态先提交到存储，进程中断后可恢复未完成工作；它建立在 `ai` 和 `chord` 之上，并提供 Code Mode 等扩展。 | `tsc -p tsconfig.build.json`。编译 `src/**/*.ts` 到 `dist`，生成 JS、类型声明和映射文件；该包不直接依赖 `chord`、`ai` 的源码路径，而是在构建配置中映射到它们已经生成的 `dist` 类型声明。 | `chord`、`ai`、`codemode`、`schema`、`telemetry` | `packages/durable/README.md` 开头、“Concepts”“Persist and Resume”“Code Mode”；`packages/durable/package.json`；`packages/durable/tsconfig.build.json` |
| `env` | 为 `durable` 提供远程执行环境：远端通常通过 SSH 运行一个小型 Rust daemon，本地由 `RemoteExecutionEnv` 通过 Connection 调用，使文件和命令工具能在另一台机器执行。它不是加载 `.env` 配置文件的模块。 | 普通 `npm run build` 只执行 `tsc -p tsconfig.build.json`，编译 TypeScript 客户端到 `dist`；Rust daemon 由单独的 `npm run build:daemon` 构建，不在根 `npm run build` 链内。 | `chord`、`durable` | `packages/env/README.md` 开头及 “Development”；`packages/env/package.json` 的 `scripts.build`、`scripts.build:daemon`、`dependencies`；`packages/env/tsconfig.build.json` |
| `agent` | 提供有状态的 Agent 核心，管理消息、状态、模型调用和工具执行循环；支持事件流、工具并行或顺序执行、上下文转换与裁剪、`continue`、steer、follow-up 以及工具执行前后的钩子。 | `tsc -p tsconfig.build.json`。编译 `src/**/*.ts` 到 `dist`，生成 JS、类型声明和映射文件；构建配置中把 `ai` 的类型解析路径指向已经构建好的 `dist`。 | `ai`、`schema` | `packages/agent/README.md` 开头、“Core Concepts”“Event Flow”“Agent State”“Tools”；`packages/agent/package.json`；`packages/agent/tsconfig.build.json` |
| `coding-agent` | 面向用户的 Pi 编程助手应用，整合 Agent、模型、MCP、Codemode 和终端界面，提供交互式 CLI、print/JSON 模式、RPC 和 TypeScript SDK，并支持 extensions、skills、prompt templates、themes 等扩展。 | 执行 `npm run build:unbundled && node ../../scripts/build-coding-agent-bundle.mjs`。前半段先运行 `tsc -p tsconfig.build.json` 生成 `dist` 中的非打包文件，为 CLI 入口添加可执行权限并复制主题、图片、HTML 模板等资源；后半段用 esbuild 把入口及依赖打包到 `dist/bundle`，同时生成惰性加载分块、OAuth 分块和 Codemode worker。`package.json` 的 `bin.pi` 指向 `dist/bundle/cli.js`。 | `agent`、`ai`、`codemode`、`mcp`、`tui` | `packages/coding-agent/README.md` 开头；`packages/coding-agent/package.json` 的 `scripts`、`dependencies`、`bin`；`packages/coding-agent/tsconfig.build.json`；`scripts/build-coding-agent-bundle.mjs` |

## 六、模块依赖关系图

下图按职责把模块分为应用模块、业务支撑模块、中间基础设施与能力模块、底层通用基础模块。职责分层只是为了便于阅读，不等同于严格的构建顺序。

![pi-hunnu-2026 模块依赖关系图](https://raw.githubusercontent.com/Juliet977/my-docs1/main/pi-practice/report/practice-02/diagrams/module-dependencies.png)

箭头统一采用“使用方 → 被依赖方”，并且只画 `dependencies` 中声明的直接内部运行依赖。图中没有加入 `devDependencies`，也没有把未声明为直接依赖的间接关系额外连成边。例如 `coding-agent` 没有直接连向 `schema` 或 `telemetry`，但它们可以沿着 `coding-agent → agent → ai → telemetry` 等路径间接到达。

可编辑的 Mermaid 图源和矢量版本分别保存在：

- [Mermaid 图源 `module-dependencies.mmd`](./diagrams/module-dependencies.mmd)
- [SVG 矢量图 `module-dependencies.svg`](./diagrams/module-dependencies.svg)

## 七、三个问题的回答

### 1. 根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？

在仓库根目录执行 `npm run build` 时，npm 读取根目录的 `package.json`，执行其中 `scripts.build` 对应的长命令。该命令本身不直接把所有模块一次性交给 `tsc`，而是按固定顺序进入 `packages/telemetry`、`packages/schema` 等目录，逐个调用各模块的 `npm run build`。

进入某个子模块后，`npm run build` 读取的是该模块自己的 `package.json` 中的 `scripts.build`。对于多数模块，这条脚本会执行 `tsc -p tsconfig.build.json`；TypeScript 再读取该模块的 `tsconfig.build.json`，并按它继承的 `tsconfig.base.json` 设置，把源码编译成 `dist` 下的 JS、类型声明和映射文件。

`ai` 和 `coding-agent` 并不是只做一次 TypeScript 编译。`ai` 还会先生成模型目录，再校验模型数据、编译并复制 Provider 数据；`coding-agent` 先完成非打包构建和资源复制，再调用 esbuild 脚本把应用打成 `dist/bundle` 下的可执行入口。根脚本虽然统一发起构建，但每个子模块仍然决定自己实际执行的工作。

### 2. 构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

构建顺序把基础能力安排在依赖它的模块之前。就本仓库这 11 个模块而言，每条直接依赖边都指向构建顺序中更靠前的位置，因此到了构建上层模块时，下层模块的 `dist` 和类型声明已经存在。例如 `chord` 依赖 `schema`、`telemetry`，所以后两者排在它前面；`coding-agent` 依赖 `agent`、`ai`、`codemode`、`mcp`、`tui`，所以它们全都在 `coding-agent` 之前构建。

但是，构建顺序中相邻的两个模块不一定有直接依赖。例如 `telemetry` 和 `schema` 是最先构建的两个相邻模块，但它们的 `package.json` 都没有内部运行依赖，二者之间没有箭头；`tui` 后面紧接 `codemode`，两者也没有直接依赖。构建顺序是整个仓库的统一安排，是否依赖仍要以各模块 `package.json` 的 `dependencies` 为准。

### 3. 选择一条涉及至少三个模块的依赖路径，说明这些模块如何分工。

选择路径：

```text
coding-agent → agent → ai → telemetry
```

- `coding-agent` 是用户直接使用的 Pi 编程助手应用，负责提供终端交互、非交互模式和扩展入口，并把底层能力组合成完整的编程任务流程。
- `agent` 是它的直接依赖之一，负责有状态的对话循环、消息上下文和工具调用调度。用户发出请求后，Agent 根据模型返回的内容决定是否调用工具，再把工具结果放回下一轮请求。
- `agent` 通过 `ai` 调用模型。`ai` 屏蔽不同模型服务商的接口差异，统一处理 Provider、鉴权、流式响应、工具调用和用量记录。
- `ai` 又依赖 `telemetry`。`telemetry` 提供显式的 Span、指标和 Trace Context 契约，使模型调用等操作可以记录诊断信息，同时不要求上层绑定某个具体遥测后端。

这条路径体现了从用户应用、Agent 核心、模型调用抽象到基础遥测能力的分工关系。同时还存在 `coding-agent → codemode`、`coding-agent → mcp`、`coding-agent → tui` 等直接依赖，说明最终应用会直接整合多种能力，而不是只经过一条单链。

## 八、实验总结

通过这次源码阅读，我确认了 Monorepo 的根构建脚本只是统一调度入口，真正执行什么工作仍由每个子包的 `package.json` 和 `tsconfig.build.json` 决定。`ai` 的模型目录生成与离线构建、`coding-agent` 的非打包构建和 esbuild 打包是两个容易忽略的特殊点；`durable` 是持久化 Agent 运行时，`env` 是面向 `durable` 的远程执行环境，也不能只根据文件夹名称猜测功能。

整理依赖时，我区分了直接运行依赖、间接依赖和开发依赖。依赖关系图以“使用方 → 被依赖方”为统一方向，只保留 `dependencies` 中有依据的内部模块。构建顺序大体上让被依赖模块先完成，但相邻构建不等于互相依赖，这一点需要回到配置文件逐项核对。
