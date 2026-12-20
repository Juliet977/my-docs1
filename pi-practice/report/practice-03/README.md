# 实践课3：Pi Agent 源码安装与编译实验报告

## 基本信息

- 姓名：许俊
- 学号：202430224061
- GitHub 登录名：Juliet977
- 个人作业仓库：https://github.com/Juliet977/my-docs1
- 个人报告地址：https://github.com/Juliet977/my-docs1/blob/main/pi-practice/report/practice-03/README.md
- 小组代码仓库：https://github.com/wzryqidong666/pi-hunnu-2026

本次实验是在实践课2已经获取源码的基础上，继续检查开发工具、安装依赖、完成本地编译，并实际运行本地源码版 Pi。

## 一、实验准备：检查开发工具

在 PowerShell 中执行以下命令：

```powershell
node --version
npm --version
git --version
```

实际结果为：

- Node.js：`v24.21.0`
- npm：`11.19.0`
- Git：`git version 2.55.0.windows.5`

另外执行 `node -e "console.log('Hello, Node.js!')"`，正常输出 `Hello, Node.js!`。

根项目 `package.json` 要求 Node.js `>=22.19.0`，当前使用的 `v24.21.0` 满足要求并属于 Node.js 24 LTS，因此本次不需要重新安装或切换 Node.js，也没有额外安装 fnm。npm 使用 Node.js 安装时附带的版本，没有单独升级。

![S1：Node.js、npm 和 Git 实际版本](images/01-tool-versions.png)

## 二、确认课程源码来源和版本

本次继续使用实践课2获取的小组代码仓库：

https://github.com/wzryqidong666/pi-hunnu-2026

在仓库根目录执行以下命令：

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

实际结果如下：

- 本地路径：`D:\xu\Pi-Homework\pi-hunnu-2026`
- `origin` fetch 地址：`https://github.com/wzryqidong666/pi-hunnu-2026.git`
- `origin` push 地址：`https://github.com/wzryqidong666/pi-hunnu-2026.git`
- 当前分支：`main`
- 当前提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- `git status --short` 无输出，工作区没有未提交修改

源码确实位于本地实验目录中，后续安装、构建和运行都在这个仓库根目录完成。

![S2：本地仓库路径、远端、分支和当前提交](images/02-source-version.png)

## 三、阅读配置，确认安装与编译依据

先查看根目录的 `README.md`。其中 `Development` 部分给出的主要开发命令是：

```powershell
npm install --ignore-scripts
npm run build
npm run build:offline
```

再查看 `package.json`。根项目的 `scripts.build` 定义在第 15 行，它从 `packages/telemetry` 开始，依次进入多个子包调用 `npm run build`，前一个命令成功后才执行后一个 `&&` 后的命令。`scripts.build` 本身只是一条调度各个子包的命令，具体编译内容仍由子包的 `package.json` 和 `tsconfig.build.json` 决定。

根项目的 `engines` 定义在第 69—71 行：

```json
"engines": {
  "node": ">=22.19.0"
}
```

所以 Node.js 的最低版本要求来自根目录 `package.json` 的 `engines.node`，不是从某张截图中的版本号推测出来的。`workspaces` 把 `packages/*`、`apps/*` 等目录纳入同一个 monorepo；`devDependencies` 中安装了 TypeScript、esbuild、Biome 等开发工具；`package-lock.json` 用于锁定当前依赖版本和依赖关系。

`packages/` 下有多个工作区子包。以 `packages/coding-agent/package.json` 为例，它的版本是 `1.5.2`，`bin.pi` 指向 `dist/bundle/cli.js`，`scripts.build` 会先执行非打包构建，再调用 `scripts/build-coding-agent-bundle.mjs` 生成最终 CLI 包。

![S3：根 package.json 中的 engines.node](images/03-package-engines.png)

![S3：根 package.json 中的 scripts.build](images/04-build-script.png)

## 四、安装项目依赖

确认当前目录为仓库根目录后执行：

```powershell
npm install --ignore-scripts
```

这条命令会在根目录解析 `package.json` 和 `package-lock.json`，下载依赖并建立 `node_modules`，同时链接 monorepo 中的本地工作区包。因为命令中使用了根目录而不是 `-g`，安装的是当前项目自己的依赖，不会把本地 Pi 覆盖安装成全局命令。`--ignore-scripts` 用于跳过安装阶段的生命周期脚本，避免在安装依赖时自动运行 `postinstall`、`prepare` 等脚本。

在全新的干净检出目录中第一次执行时，实际输出包含以下内容：

```text
npm warn deprecated prebuild-install@7.1.3: No longer maintained...
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead

added 333 packages in 32s

57 packages are looking for funding
  run `npm fund` for details

NPM_INSTALL_EXIT_CODE=0
```

安装退出码为 `0`，`node_modules` 已创建；安装前后 `git status --short` 都没有输出，说明锁文件没有被改动。截图中两条 `deprecated` 警告分别是：

- `node-domexception@1.0.0`：提示改用平台自带的 `DOMException`
- `prebuild-install@7.1.3`：提示该包已不再维护

这两条是依赖弃用警告，不是导致安装失败的错误；随后明确显示 `added 333 packages`、funding 汇总和退出码 `0`。S4 截图来自全新目录的第一次安装，不是安装完成后的重复执行。

![S4：npm install 结束输出和退出码](images/05-install-result.png)

关于漏洞审计，当前配置的 `registry.npmmirror.com` 不提供 `/-/npm/v1/security/*` 审计接口；让 npm 显式使用本机 FlClash 代理并临时指定 npm 官方 registry 后，真实执行了：

```powershell
npm audit --registry=https://registry.npmjs.org
```

审计实际报告 `8 vulnerabilities (1 moderate, 5 high, 2 critical)`，涉及 `cross-spawn`（critical）、`minimatch`（high）、`semver`（moderate）、`vite`（critical）和 `ws`（high，并包含 `miniflare`、`@cloudflare/vitest-plugin`、`wrangler` 依赖链）。因为没有漏洞时才是 0，本次审计返回 `NPM_AUDIT_EXIT_CODE=1`，这表示发现了漏洞，不是安装或构建失败。

本次没有执行 `npm audit fix` 或 `npm audit fix --force`，因为输出提示部分修复会安装超出当前锁定范围的版本，可能改变课程依赖。这里只如实记录审计结果。

![使用 FlClash 代理访问 npm 官方审计接口后的实际漏洞报告和退出码](images/06-audit-result.png)

## 五、本地编译与构建产物验证

### 1. 首次构建遇到的问题

按照文档，在根目录首先执行：

```powershell
npm run build
```

前面的 `telemetry`、`schema`、`chord`、`tui`、`codemode`、`mcp` 均由 `tsc -p tsconfig.build.json` 正常编译。到了 `ai` 包的联网步骤时，输出停在：

```text
> @earendil-works/pi-ai@1.5.2 generate-models
> node catalog/generate.ts --strict

Fetching models.dev catalog...
```

等待数分钟仍没有返回，我手动中断了进程；之后再次执行普通 `npm run build` 也停在同一位置。为判断是程序错误还是网络问题，我单独用 Node 请求 `https://models.dev/experimental/v2.0/api.json`，15 秒后出现 `TimeoutError`；使用 `curl.exe -4` 虽然偶尔能收到 `HTTP/1.1 200 OK` 响应头，但下载完整正文时 30 秒只收到 `139389 / 13666196` 字节便超时。这说明当前网络到 `models.dev` 的大文件下载不稳定，不是编译器或源码报错。

![首次构建停在 models.dev 模型目录下载阶段](images/08-build-network-problem.png)

### 2. 配置代理后重新执行普通构建

继续排查后发现，本机 Windows 的系统代理已经开启，地址为 `127.0.0.1:7890`，FlClash 的本地端口也在监听。浏览器和 curl 会使用系统代理，但 Node.js 的 `fetch` 不会自动读取 Windows 的“Internet 选项”代理设置；当前 PowerShell 也没有设置 `HTTP_PROXY`、`HTTPS_PROXY` 或 `NODE_USE_ENV_PROXY`，所以构建脚本仍然直接连接外网并超时。

在当前 PowerShell 会话中显式配置同一个代理，并启用 Node.js 24 的环境变量代理支持：

```powershell
$env:HTTP_PROXY='http://127.0.0.1:7890'
$env:HTTPS_PROXY='http://127.0.0.1:7890'
$env:NODE_USE_ENV_PROXY='1'
```

配置后先验证 Node `fetch` 能返回 `models.dev` 的 `200` 响应，然后重新执行文档规定的普通构建：

```powershell
npm run build
```

这一次模型目录生成完整通过，日志中出现：

```text
Generated provider catalogs and src/models.generated.ts
Generated JSON model values under src/providers/data/
```

随后全部子包继续构建，最终输出：

```text
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
BUILD_EXIT_CODE=0
```

因此，最终完成 S5 的是普通 `npm run build`，退出码为 `0`。排查过程中还验证过同版本 `@earendil-works/pi-ai@1.5.2` 发布包中的模型数据和 `npm run build:offline` 可以作为离线备用方案，但它不是最终 S5 所用的构建方式。

![S5a：配置代理后普通 npm run build 的模型目录生成和编译过程](images/07a-build-progress.png)

![S5b：普通 npm run build 完成，退出码为 0，入口存在且版本为 1.5.2](images/07b-build-success.png)

### 3. 检查构建产物并运行

继续执行：

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

实际结果是：

- `Test-Path` 输出 `True`
- 通过本地构建入口运行输出版本号 `1.5.2`，退出码为 `0`
- 该入口与 `packages/coding-agent/package.json` 中 `bin.pi` 的配置一致

`dist` 中保存的是构建生成的文件，以后修改程序应修改 `src` 下的源码，再重新运行构建；直接修改 `dist` 可能在下次构建时被覆盖。

上述 `Test-Path` 和版本号检查已显示在 S5b 同一张真实终端截图中。

## 六、启动本地源码版本并完成一次会话

### 1. 验证源码入口

在仓库根目录执行：

```powershell
.\pi-test.bat --version
```

实际输出为 `1.5.2`，退出码为 `0`。

`pi-test.bat` 不是执行完整测试套件，而是调用 `pi-test.ps1`。脚本使用 Node.js 的 `--import` 参数加载 `packages/coding-agent/src/experimental/source-resolver.ts`，再直接运行 `packages/coding-agent/src/cli.ts`。所以这里的 `1.5.2` 来自本地源码入口，而不是第一次实践课安装的全局 `pi` 命令。

![S6：pi-test.bat --version 返回 1.5.2](images/10-pi-test-version.png)

### 2. 启动交互界面并发送问题

继续在根目录执行：

```powershell
.\pi-test.bat
```

本地源码版复用了当前用户的 `~/.pi/agent` 配置，因此已经有可用模型，无需重新登录。启动后的界面显示 `v1.5.2`、当前项目 `.pi` 资源与扩展，以及工作目录 `D:\xu\Pi-Homework\pi-hunnu-2026 (main)`。

我发送的问题是：

> 请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。

本次截图会话中实际收到的模型回复是：

> 源码是人类可读、可维护的原始代码，而编译产物是经过编译器转换后、由机器直接执行的二进制或优化文件，两者功能对应但后者不可直接编辑。

对话过程中没有执行修改文件的工具，也没有提交任何 API Key、`auth.json` 或授权回调地址。

本次 S6 截图从同一个 Windows Terminal 缓冲区滚动到顶部后截取，画面同时包含 `PS D:\...> .\pi-test.bat` 启动命令、本地 Pi 的 `v1.5.2` 界面、示例提示词、实际模型回复，以及退出后的会话恢复提示。

![S6：.\pi-test.bat 启动命令、Pi 界面、提示词和模型回复](images/11-pi-local-session.png)

### 3. 如何确认运行的是本地源码

这一次没有直接输入全局命令 `pi`，而是明确在仓库根目录执行 `.\pi-test.bat`。从 `pi-test.bat`、`pi-test.ps1` 和源码解析器的调用过程可以确认，实际执行的是当前仓库 `packages/coding-agent/src/cli.ts`，并加载当前仓库的 `.pi` 扩展资源。`.\pi-test.bat --version` 返回 `1.5.2`，随后启动的交互界面也显示同一版本并成功完成模型对话。

源码入口和构建产物入口的用途不同：

- `.\pi-test.bat` 适合开发、调试和修改源码后验证改动，它直接加载 TypeScript 源码和源码解析器，不经由最终 bundle。
- `packages\coding-agent\dist\bundle\cli.js` 是构建后供发布或独立运行验证的产物，已经聚合依赖和静态资源；运行时使用它更接近最终交付形式，不适合直接拿它当源码修改。

## 七、困难与解决过程总结

本次最主要的困难是首次 `npm run build` 在 `ai` 包下载 `models.dev` 模型目录时连接超时。我先保留错误位置，再检查 DNS、IPv4/IPv6、curl 和 Node 请求，最后定位到：FlClash 已在本机 `127.0.0.1:7890` 开启系统代理，curl 和浏览器可以访问外网，但 Node.js 的 `fetch` 不会自动读取 Windows 系统代理，终端又没有设置代理环境变量，所以构建脚本走的是直连，10 秒后连接超时。

解决时先验证代理端口能返回 `models.dev` 的 `200` 响应，再在当前 PowerShell 会话设置 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NODE_USE_ENV_PROXY=1`，重新执行普通 `npm run build`。这次 11 个子包完整构建成功，退出码为 `0`。排查过程中还验证了同版本官方模型数据和 `npm run build:offline` 可作为备用方案，但最终仍以普通 `npm run build` 的结果满足 S5。最后通过 `Test-Path`、`node ...\dist\bundle\cli.js --version` 和 `.\pi-test.bat --version` 三种方式确认产物与源码入口的版本一致。

第二个问题是当前 npm 镜像不支持 `npm audit` 安全审计接口。在让 npm 显式使用 FlClash 代理并指定 npm 官方 registry 后，审计能够正常返回：实际发现 8 个漏洞，并保留完整报告截图。由于 `npm audit fix --force` 可能跨越锁定范围升级依赖，本次只记录结果，没有自动修复。

## 八、实验小结

通过本次实验，我确认了项目源码位于 `D:\xu\Pi-Homework\pi-hunnu-2026`，依赖安装在根目录的 `node_modules` 并通过 npm workspaces 链接各子包，根构建脚本按顺序调用 11 个子包的构建命令，最终产物位于 `packages\coding-agent\dist\bundle`。在配置 Node 使用本机 FlClash 代理后，普通 `npm run build` 成功完成，退出码为 `0`。本地源码入口 `.\pi-test.bat` 和构建产物入口 `dist/bundle/cli.js` 都能返回版本 `1.5.2`，本地源码版 Pi 也实际完成了模型对话。

同时，本次实验记录了两个真实问题：Node `fetch` 不会自动读取 Windows 系统代理导致构建直连超时，以及 npm 镜像不提供审计接口。前者通过设置 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NODE_USE_ENV_PROXY=1` 后重新执行普通构建解决；后者通过显式使用代理和 npm 官方 registry 得到真实审计报告，报告了 8 个漏洞。本次没有自动升级依赖。这次排查也说明，判断网络问题时需要分别核对浏览器/curl、Node 运行时和具体子包的网络请求路径。
