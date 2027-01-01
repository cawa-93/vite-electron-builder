
> [!Important]
> 本项目由来自乌克兰的开发者 🇺🇦 维护
> 
> 我已尽力而为，但由于俄罗斯对乌克兰的全面入侵仍在持续，我几乎没有精力维护开源项目。
>
> 如果我的工作对你有帮助，请考虑[支持乌克兰](https://stand-with-ukraine.pp.ua/)或[支持我个人](https://send.monobank.ua/6SmojkkR9i)。即使只有 **1 美元**，也能带来改变！

![IMG_0875](https://github.com/user-attachments/assets/590de304-e2c4-4935-9814-c18ade52fd8e)


# Vite Electron Builder Boilerplate

[English](README.md) | 简体中文

![GitHub last commit](https://img.shields.io/github/last-commit/cawa-93/vite-electron-builder?label=last%20update)
![GitHub package.json dev/peer/optional dependency version](https://img.shields.io/github/package-json/dependency-version/cawa-93/vite-electron-builder/dev/electron) 
![GitHub package.json dev/peer/optional dependency version](https://img.shields.io/github/package-json/dependency-version/cawa-93/vite-electron-builder/dev/electron-builder)
![GitHub package.json dev/peer/optional dependency version](https://img.shields.io/github/package-json/dependency-version/cawa-93/vite-electron-builder/dev/vite?filename=packages%2Fmain%2Fpackage.json)
![GitHub package.json dev/peer/optional dependency version](https://img.shields.io/github/package-json/dependency-version/cawa-93/vite-electron-builder/dev/playwright)

这是一个安全的 Electron 应用模板。它遵循最新的安全要求、建议和最佳实践编写。

## 快速开始

按照以下步骤开始使用本模板：

1. 点击 **[Use this template](https://github.com/cawa-93/vite-electron-builder/generate)** 按钮（需要先登录），或直接克隆本仓库。
2. 进入项目目录，运行 `npm run init`。
3. 用 `npm start` 以开发模式启动应用。
4. 用 `npm run compile` 编译可执行文件。
 
就这些。😉

> [!TIP]
> 你可以在 [Deployment](https://github.com/cawa-93/vite-electron-builder/deployments) 板块中体验不同框架和操作系统的演示应用。
> 这能让你看到应用在不同环境下的表现。
> 此外，你还可以安装旧版本应用来验证自动更新功能。

❤️ **如果你喜欢这个模板，给个 ⭐ 或[赞助支持](https://www.buymeacoffee.com/kozack/)！**

## 特性

### 轻量
设计这个模板时，我尽量保持精简：最大限度地使用平台原生能力，把第三方依赖的数量降到最少。

### Electron

- 本模板使用最新的 Electron 版本，包含所有最新的安全补丁。
- 应用架构按照 Electron 的安全[指南](https://www.electronjs.org/docs/tutorial/security)和最佳实践构建。
- 使用最新版的 [electron-builder] 打包应用。

### 自动化测试

- 端到端测试放在根目录的 [`tests`](tests) 目录下，使用 [playwright]。
- 你可以在每个包里编写任意单元测试，使用任何你~~想要~~需要的工具。

### 持续集成

- 配置好的工作流会在每次 push 和 PR 时检查类型。
- 支持代码签名。参见[代码签名文档](https://www.electron.build/code-signing.html)。

### 自动更新

每次你向 `main` 分支推送改动时，
[`ci`](.github/workflows/ci.yml) 工作流都会开始构建并发布一个新版本的应用，随后每个应用实例都会下载并应用该更新。

## 项目结构

本项目按 monorepo 设计：应用的每个部分都是独立的包。
每个包都可以有自己的技术栈、测试、依赖、框架等。
所有内部包名都以 `@app/*` 为前缀。
这样做没有技术上的原因，
只是为了让你更容易理解整体架构。

仓库初始只包含少数几个包。

### 构建工具相关的包：

- [`packages/integrate-renderer`](packages/integrate-renderer) —— 一个不会进入运行时环境的辅助包。
  它在 `npm run init` 中用于配置一个新的界面包。
- [`packages/electron-versions`](packages/electron-versions) —— 一组获取 Electron 内部各组件版本号的辅助函数。

### 应用逻辑相关的包：

- [`packages/main`](packages/main) —— Electron 的[**主脚本（main script）**](https://www.electronjs.org/docs/tutorial/quick-start#create-the-main-script-file)实现。
- [`packages/preload`](packages/preload) —— Electron 的[**预加载脚本（preload scripts）**](https://www.electronjs.org/docs/latest/tutorial/tutorial-preload)实现。

### 不包含渲染进程（Renderer）

你可能已经注意到，仓库**不**包含实现应用界面的包。
原因是整个应用是一个 monorepo，
你可以使用任何基于任意框架或打包工具的 Web 应用作为界面包。

唯一的约定是：模板期望以 `@app/renderer` 这个名称导入 renderer。

> [!TIP]
> 你可以通过 `npm run init` 以交互方式创建新的 renderer 包。

> [!NOTE]
> 如果你使用的打包工具不是 Vite，
> 可能需要稍微修改 [dev-mode.js](packages/dev-mode.js) 脚本才能正常运行。

## 工作原理

### 编译可执行文件

当应用准备好发布时，需要把它编译成可执行文件。
我们用 [electron-builder] 来做这件事。

- 你可以在本地用 `npm run compile` 编译应用。
  这样得到的可执行文件可以分享给别人，但默认不支持自动更新。
- 如果需要自动更新，应编译应用并发布到一个或多个支持的发布源。这样所有应用实例都会下载并应用新更新。这一步由 GitHub Action 在 [release.yml](.github/workflows/release.yml) 中完成。

> [!TIP]
> 本模板已配置使用 GitHub Releases 分发更新，但你可以按需改成其他方式。
> 更多内容见 [electron-builder 文档](https://www.electron.build/configuration/publish)。


### 处理第三方依赖

由于 `renderer` 的运行和构建方式与*普通 Web 应用*一样，所以只能使用支持浏览器或能编译成浏览器友好格式的依赖。

这意味着在 `renderer` 中你可以自由使用任何前端依赖，例如 Vue、React、lodash、axios 等。但是，你**不能**使用任何原生 Node.js API，比如 `systeminformation`。这些 API *只*在 Node.js 运行时环境中可用，在 `renderer` 层使用会导致应用崩溃。如果你确实需要在前端访问 Node.js 运行时 API，请从 `preload` 包中导出一个函数。

所有需要 Node.js API 的依赖都可以在 [`preload` 脚本](https://www.electronjs.org/docs/latest/tutorial/process-model#preload-scripts)中使用。

#### 暴露到主世界（main world）

举个例子：假设你需要在 renderer 中从文件系统或数据库读取数据。

在 preload 上下文中创建一个读取并返回数据的函数。为了让这个函数在 renderer 中可用，通常需要调用
[`electron.contextBridge.exposeInMainWorld`](https://www.electronjs.org/ru/docs/latest/api/context-bridge)。

不过，本模板的设计目标是充分利用 ES 模块的能力。
你可以直接在 `renderer` 中从 `preload` 导入任何东西。
所有数据都会通过 `electron.contextBridge.exposeInMainWorld()` 悄悄传递，你无需为此操心。

```ts
// preload/src/index.ts
import {readFile} from 'node:fs/promises';

// Encapsulate types if you use typescript
interface UserData {
  prop: string
}

// Will call `electron.contextBridge.exposeInMainWorld('getUserData', getUserData)`
export function getUserData(): Promise<UserData> {
  return readFile('/path/to/file/in/user/filesystem.json', {encoding: 'utf8'}).then(JSON.parse);
}
```

现在你可以在 renderer 中导入并调用这个方法：

```ts
// renderer/src/anywere/component.ts
import {getUserData} from '@app/preload'

// Method will came from exposed context
// const userData = globalThis['getUserData']
const userData = await getUserData()
```

> [!TIP]
> 更多内容见
> [上下文隔离（Context Isolation）教程](https://www.electronjs.org/docs/tutorial/context-isolation#security-considerations)。

### 使用 Electron API

尽管 preload 可以访问全部 Node.js API，但它**仍然运行在 BrowserWindow 上下文中**，所以只有有限的 Electron 模块在 preload 中可用。

> [!TIP]
> 完整的可用方法列表请查看 [Electron 文档](https://www.electronjs.org/ru/docs/latest/api/clipboard)。

其他所有 Electron 方法都可以在主进程（`main`）中调用。

因此，各模块之间的交互架构如下：

```mermaid
sequenceDiagram
renderer->>+preload: Read data from file system
preload->>-renderer: Data
renderer->>preload: Maximize window
activate preload
preload-->>main: Invoke IPC command
activate main
main-->>preload: IPC response
deactivate main
preload->>renderer: Window maximized
deactivate preload
```

> [!TIP]
> 更多内容见[进程间通信（IPC）教程](https://www.electronjs.org/docs/latest/tutorial/ipc)。

### 模式与环境变量

所有环境变量都会作为 `import.meta` 的一部分注入，因此你可以通过
`import.meta.env` 访问它们。

> [!NOTE]
> 如果你使用 TypeScript 并且想要代码补全，
> 必须把所有环境变量添加到 [`types/env.d.ts` 中的 `ImportMetaEnv`](types/env.d.ts)。

mode 选项用于指定 `import.meta.env.MODE` 的值，以及需要加载的对应环境变量文件。

默认有两种模式：

- 默认使用 `production`（生产）
- `npm start` 脚本使用 `development`（开发）

运行构建脚本时，环境变量会从项目根目录下的以下文件加载：

```
.env                # loaded in all cases
.env.local          # loaded in all cases, ignored by git
.env.[mode]         # only loaded in specified env mode
.env.[mode].local   # only loaded in specified env mode, ignored by git
```

> [!WARNING]
> 为了防止环境变量意外泄漏到客户端，只有以 `VITE_` 为前缀的变量才会暴露给经过 Vite 处理的代码。

例如，假设有如下 `.env` 文件：

```
DB_PASSWORD=foobar
VITE_SOME_KEY=123
```

只有 `VITE_SOME_KEY` 会作为 `import.meta.env.VITE_SOME_KEY` 暴露给客户端源码，`DB_PASSWORD` 不会。

> [!TIP]
> 你可以修改这个前缀，也可以再添加一个前缀。参见 [`envPrefix`](https://vitejs.dev/config/shared-options.html#envprefix)。

### NPM 脚本

```sh
npm start
```
以开发模式启动应用，支持热重载。

---
```sh
npm run build
```
在所有工作区（workspace）中运行 `build` 命令（如果存在）。

---
```sh
npm run compile
```
先运行 `build` 脚本，
然后使用 `electron-builder` 按指定配置把项目编译成可执行文件。

---
```sh
npm run compile -- --dir -c.asar=false
```
与 `npm run compile` 相同，但会向 `electron-builder` 传递额外参数：禁用 asar 归档并跳过安装包生成。
用于调试编译后的应用。

---
```sh
npm run test
```
使用 Playwright 对**编译后的应用**执行端到端测试。

---
```sh
npm run typecheck
```
在所有工作区中运行 `typecheck` 命令（如果存在）。

---
```sh
npm run create-renderer
```
初始化一个名为 `renderer` 的新 Vite 项目，基本等同于 `npm create vite`。

---
```sh
npm run integrate-renderer
```
开始使用 Vite Electron builder 集成 renderer 的流程。

---
```sh
npm run init
```
创建新的 renderer、完成集成并安装所需软件包，以此初始化运行环境。

## 贡献

参见[贡献指南](CONTRIBUTING.md)。


[vite]: https://github.com/vitejs/vite/

[electron]: https://github.com/electron/electron

[electron-builder]: https://github.com/electron-userland/electron-builder

[playwright]: https://playwright.dev
