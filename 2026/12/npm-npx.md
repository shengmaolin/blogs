# npm 与 npx：差别与常用场景

仓库里已有一篇偏「全家桶」的速查：[npm | yarn | nvm | nrm](../../2021/01/README.md)。本文只钉住两件事：**npm 管什么、npx 干什么**，以及日常该用哪个。

### 一句话对照

| | npm | npx |
|---|-----|-----|
| 是什么 | Node 自带的包管理器 | 随 npm（≥5.2）附带的包执行器 |
| 核心职责 | 安装 / 卸载 / 发布 / 跑 `scripts` | **临时或本地执行**某个包的 CLI |
| 是否改 `node_modules` | 通常会（`install` 等） | 默认尽量不污染项目依赖 |
| 典型心智 | 「把包装进项目或全局」 | 「跑一下这个命令，装不装再说」 |

### npm：管依赖与脚本

`npm` 跟着 Node 一起装。本地项目里最常见的几件事：

```bash
npm init -y                 # 生成 package.json
npm install                 # 按 lock / package.json 装依赖
npm install lodash          # 装到 dependencies
npm install -D typescript   # 装到 devDependencies（-D 同 --save-dev）
npm uninstall lodash
npm update
npm run build               # 跑 package.json → scripts
npm publish                 # 发布到 registry（需登录）
```

简写：`npm i` ≈ `npm install`。

全局装 CLI（会进全局 `bin`，所有项目都能直接敲命令）：

```bash
npm install -g npm-check
```

全局包版本难统一、容易和项目本地版本打架——能不用全局就尽量不用；需要临时跑工具时优先看下面的 `npx`。

### npx：跑包，而不是「先装再说」

`npx` 的目标是：**找到并执行某个包对外暴露的可执行文件**。

查找顺序大致是：

1. 当前项目 `./node_modules/.bin`
2. 否则按规则下载到临时缓存再跑（不写进你的 `package.json`，除非你本来就装了）

常见用法：

```bash
# 用项目本地已安装的 CLI（等价于直接敲 ./node_modules/.bin/eslint）
npx eslint .

# 未安装时临时拉下来跑（脚手架最常见）
npx create-react-app my-app
npx create-next-app@latest
npx degit user/repo my-folder

# 指定版本，避免「装了全局旧版」
npx cowsay@1.5.0 hello

# 明确只要远程包、忽略本地同名（少用，但排错时有用）
npx --ignore-existing <pkg>
```

和 `npm run` 的分工：

| 场景 | 更合适 |
|------|--------|
| 项目约定好的脚本（`build` / `test` / `lint`） | `npm run …` |
| 偶尔用一次的脚手架 / 诊断工具 | `npx …` |
| 依赖里已有 CLI，懒得写进 `scripts` | `npx <本地包名>` |

### 容易混的几点

- **`npm install -g xxx` vs `npx xxx`**：前者永久占全局；后者按次执行，版本可 `@` 钉死，更适合「一次性」和「跟项目走」。
- **`npx` 不是替代 `npm`**：装依赖、改 `package.json`、发版、跑 `scripts`，仍是 `npm` 的活。
- **安全**：`npx` 会从 registry 拉代码执行。对陌生包名、仿冒脚手架保持警惕；生产流水线里优先用已锁定依赖 + `npm ci` / `npm run`。
- **缓存**：多次 `npx` 同一包会走本地缓存，不必每次全量下载；清缓存可用 `npm cache clean --force`（影响面大，按需用）。

### 最小决策树

```
要改项目依赖 / package.json？
  └─ 是 → npm install / uninstall / …
要跑 package.json 里已写的脚本？
  └─ 是 → npm run <script>
只是跑某个 CLI（本地有或临时用一次）？
  └─ 是 → npx <pkg>
长期、全机器统一的自用工具？
  └─ 可以考虑 npm i -g（或改用核心包管理器 / asdf 等）
```

### 相关

- 旧文全家桶速查：[2021-01 · npm \| yarn \| nvm \| nrm](../../2021/01/README.md)
- 官方：[npm docs](https://docs.npmjs.com/) · [npx](https://docs.npmjs.com/cli/v10/commands/npx)

<br>
<br>

---

浏览至此，谢谢你把这篇读完。 -- **手留余香，静候相逢**

若它曾帮你省下一点时间、理清一点思路，欢迎给 [shengmaolin/blogs](https://github.com/shengmaolin/blogs) 点个 Star，并 [Follow @shengmaolin](https://github.com/shengmaolin)。你留下的是一点回声，我收下的是继续写下去的陪伴。

Thank you for reading this far.

If these lines saved you a little time or made something clearer, a Star on [shengmaolin/blogs](https://github.com/shengmaolin/blogs) and a Follow for [@shengmaolin](https://github.com/shengmaolin) would be welcome. What you leave is a small echo; what I receive is company to keep writing.

