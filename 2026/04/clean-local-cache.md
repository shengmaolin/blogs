# 清理包管理器缓存：npm / pnpm / yarn

重装依赖仍像在用旧包时，先清包管理器的本机缓存，再删掉项目里的 `node_modules` 后重新安装。缓存里是下载过的包；已经装进项目的文件在 `node_modules`。

### 三条命令

按你平时用的工具选一条即可：

| 工具 | 命令 | 清的是什么 |
| ---- | ---- | ---------- |
| npm | `npm cache clean --force` | 本机 npm 缓存（默认 `~/.npm`） |
| pnpm | `pnpm store prune` | store 里当前没有任何项目引用的包 |
| Yarn | `yarn cache clean` | Yarn 缓存（Classic 清全局；Berry 默认只清当前项目） |

```bash
# npm
npm cache clean --force

# pnpm
pnpm store prune

# yarn
yarn cache clean
```

npm 从 v5 起必须带 `--force`，否则不会真正清空。日常更常见的是 `npm cache verify`：校验并回收损坏、多余的缓存，不必整库清空。

### 避免「之前安装过」

只清缓存，项目目录里的旧依赖还在。要按当前 lock / `package.json` 重装：

```bash
rm -rf node_modules

npm install
# 或
pnpm install
# 或
yarn
```

需要连 lock 一起重算时，再删对应的 `package-lock.json` / `pnpm-lock.yaml` / `yarn.lock`（会改锁定版本，确认后再做）。

### Yarn 版本差别

先看版本：`yarn -v`。

```bash
# Yarn Classic（1.x）：清全局缓存
yarn cache clean
yarn cache clean lodash          # 只清某一个包

# Yarn Berry（2+）：默认只清当前项目缓存
yarn cache clean
yarn cache clean --mirror        # 清全局 mirror
yarn cache clean --all           # 项目缓存 + 全局 mirror
```

### 注意

- 清缓存后，下次安装会重新下载，速度会慢一阵
- `pnpm store prune` 清的是「没项目再用」的包；仍被某项目引用的包会留下。prune 完可用 `pnpm store path` 看 store 位置
- 同一版本号被重新发布过时，旧缓存更容易让人装到旧包；这时清缓存再装更有用
- 全局 CLI 不在项目 `node_modules` 里，重装项目依赖不会动全局包

### 相关

- [npm 与 npx：差别与常用场景](../../2026/12/npm-npx.md)
- [npm | yarn | nvm | nrm 常用命令](../../2021/01/README.md)

## 参考文献

- [npm-cache | npm Docs](https://docs.npmjs.com/cli/v11/commands/npm-cache/) — `clean` 需 `--force`、缓存自愈与目录位置
- [pnpm store](https://pnpm.io/cli/store) — `prune` 删除未被引用的包
- [yarn cache clean | Yarn](https://yarnpkg.com/cli/cache/clean) — Berry 的项目缓存 / `--mirror` / `--all`
- [yarn cache | Yarn Classic](https://classic.yarnpkg.com/lang/en/docs/cli/cache/) — 1.x 全局缓存与按包清理

<br>
<br>

---
>**手留余香，静候相逢**

浏览至此，谢谢你把这篇读完。

若它曾帮你省下一点时间、理清一点思路，欢迎给 [shengmaolin/blogs](https://github.com/shengmaolin/blogs) 点个 Star，并 [Follow @shengmaolin](https://github.com/shengmaolin)。你留下的是一点回声，我收下的是继续写下去的陪伴。

Thank you for reading this far.

If these lines saved you a little time or made something clearer, a Star on [shengmaolin/blogs](https://github.com/shengmaolin/blogs) and a Follow for [@shengmaolin](https://github.com/shengmaolin) would be welcome. What you leave is a small echo; what I receive is company to keep writing.
