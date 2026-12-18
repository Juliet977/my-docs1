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

第一次执行时实际输出为：

```text
added 333 packages in 1m

57 packages are looking for funding
  run `npm fund` for details
```

安装退出码为 `0`，`node_modules` 已创建；安装前后 `git status --short` 都没有输出，说明锁文件没有被改动。为了取得原始终端截图，安装完成后再次执行同一条命令，画面显示 `changed 2 packages in 2s`，退出码仍为 `0`。第一次安装过程中有两条 `deprecated` 警告：

- `node-domexception@1.0.0`：提示改用平台自带的 `DOMException`
- `prebuild-install@7.1.3`：提示该包已不再维护

这两条是依赖弃用警告，不是安装失败。输出中还有 npm 新版本提示，但本次不需要升级 npm。

![S4：npm install 结束输出和退出码](images/05-install-result.png)

关于漏洞审计，我另外执行了 `npm audit`。当前配置的 `registry.npmmirror.com` 返回 `404 Not Found`，并提示安全审计接口 `/-/npm/v1/security/*` 尚未实现。尝试临时改用 npm 官方审计接口时，在当前网络下等待约一分钟仍无响应，已中断。因此本次实验不能写成“发现 0 个漏洞”，也没有执行可能改变依赖版本的 `npm audit fix --force`。

![依赖审计接口不可用时的实际输出](images/06-audit-unavailable.png)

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

### 2. 补齐同版本模型数据并完成构建

项目文档说明模型目录数据不是大模型权重，而是构建时使用的模型配置数据；`npm run build` 会刷新这些数据，`npm run build:offline` 会复用已经准备好的数据。当前 npm 镜像可以正常下载同版本 `@earendil-works/pi-ai@1.5.2`，因此我下载了这个版本的发布包，确认其中包含 `dist/providers/data` 和 `.manifest.json`，再把 44 个数据文件补齐到 `packages/ai/src/providers/data`。该目录是构建数据目录，`git status` 仍然干净，没有修改课程源码。

补齐后执行：

```powershell
npm run check:model-data
```

输出 `Generated model data is valid.`。随后执行：

```powershell
npm run build:offline
```

11 个子包全部重新编译成功，最终输出：

```text
Built packages\coding-agent\dist\bundle (84 files, 9.3 MiB)
```

本次 `build:offline` 退出码为 `0`。这里需要如实记录：普通 `npm run build` 的联网模型目录刷新在本机网络下没有完成，实际完成这次本地编译的是同版本官方发布数据校验通过后的 `npm run build:offline`。

![同版本发布包与模型数据校验的原始终端输出](images/09-build-workaround.png)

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

![S5：构建成功、退出码、入口文件和版本号](images/07-build-success.png)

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

> 源码是人类可读、可编辑的文本形式程序；编译产物是由编译器或构建工具从源码生成、供机器直接执行（如二进制、字节码、打包后的 JS 等）的文件。

对话过程中没有执行修改文件的工具，也没有提交任何 API Key、`auth.json` 或授权回调地址。

![S6：.\pi-test.bat 的本地源码版 Pi 界面、提示词和模型回复](images/11-pi-local-session.png)

### 3. 如何确认运行的是本地源码

这一次没有直接输入全局命令 `pi`，而是明确在仓库根目录执行 `.\pi-test.bat`。从 `pi-test.bat`、`pi-test.ps1` 和源码解析器的调用过程可以确认，实际执行的是当前仓库 `packages/coding-agent/src/cli.ts`，并加载当前仓库的 `.pi` 扩展资源。`.\pi-test.bat --version` 返回 `1.5.2`，随后启动的交互界面也显示同一版本并成功完成模型对话。

源码入口和构建产物入口的用途不同：

- `.\pi-test.bat` 适合开发、调试和修改源码后验证改动，它直接加载 TypeScript 源码和源码解析器，不经由最终 bundle。
- `packages\coding-agent\dist\bundle\cli.js` 是构建后供发布或独立运行验证的产物，已经聚合依赖和静态资源；运行时使用它更接近最终交付形式，不适合直接拿它当源码修改。

## 七、困难与解决过程总结

本次最主要的困难是首次 `npm run build` 在 `ai` 包下载 `models.dev` 模型目录时长时间没有返回。我先保留错误位置，再用单独的 Node 请求和 `curl.exe -4` 分段验证：接口偶尔能返回 `200`，但大文件下载极慢并超时，说明问题在网络，不在本地 TypeScript 源码。

解决时没有修改课程仓库的任何跟踪文件，也没有用空目录伪装模型数据。我从 npm 镜像取得同版本 `@earendil-works/pi-ai@1.5.2` 发布包，使用其中的模型数据补齐被 Git 忽略的数据目录，先通过 `npm run check:model-data` 校验，再运行文档中提供的 `npm run build:offline` 完成全部子包编译。最后通过 `Test-Path`、`node ...\dist\bundle\cli.js --version` 和 `.\pi-test.bat --version` 三种方式确认产物与源码入口的版本一致。

第二个问题是当前 npm 镜像不支持 `npm audit` 安全审计接口，而 npm 官方审计接口在当前网络下也无法及时返回。我在报告中保留了实际错误输出，没有把“审计不可用”写成“没有漏洞”。

## 八、实验小结

通过本次实验，我确认了项目源码位于 `D:\xu\Pi-Homework\pi-hunnu-2026`，依赖安装在根目录的 `node_modules` 并通过 npm workspaces 链接各子包，根构建脚本按顺序调用 11 个子包的构建命令，最终产物位于 `packages\coding-agent\dist\bundle`。本地源码入口 `.\pi-test.bat` 和构建产物入口 `dist/bundle/cli.js` 都能返回版本 `1.5.2`，本地源码版 Pi 也实际完成了模型对话。

同时，本次实验记录了两个真实问题：外网模型目录下载不稳定，以及 npm 镜像审计接口不可用。它们分别影响首次联网构建和漏洞审计，但不能混同为源码编译失败。以后遇到网络受限时，应先判断失败发生在哪个子包、哪条命令和哪个网络请求，再采用文档允许的离线数据校验方式继续完成本地构建，并把实际执行过的命令如实写进报告。
