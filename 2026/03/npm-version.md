# 用 npm version 升级版本号

改 `package.json` 里的 `version`，手改容易漏 `package-lock.json`，也容易和 git tag 对不上。`npm version` 一次改版本、写回文件；在 git 仓库且工作区干净时，还会自动打 commit 和 tag。

### 正式号

语义化版本是 `major.minor.patch`（大.中.小）。从 `0.0.0` 起，三条命令刚好对应下表：

| 升完后的号 | 命令 | 说明 |
| ---------- | ---- | ---- |
| `0.0.1` | `npm version patch` | 小版本号：修 bug、不改对外接口 |
| `0.1.0` | `npm version minor` | 中版本号：加功能，尽量兼容旧用法 |
| `1.0.0` | `npm version major` | 大版本号：不兼容变更 |

```bash
npm version              # 不带参数：看当前包 / npm / node 等版本
npm version patch        # 0.1.3 → 0.1.4
npm version minor        # 0.1.3 → 0.2.0
npm version major        # 0.1.3 → 1.0.0
npm version 1.2.3        # 直接钉到指定号
```

升 `minor` 会把 patch 归零；升 `major` 会把 minor、patch 都归零。

### 预发布：组件研发期间

组件还在联调、不宜占正式号时，用预发布号（`alpha` / `beta` / `rc`）。`npm version alpha` **不是**合法写法，会报 `Invalid version: alpha`。标识要用 `--preid`：

```bash
# 下一档正式号先挂预发布
npm version prepatch --preid=alpha    # 1.0.0 → 1.0.1-alpha.0
npm version preminor --preid=beta     # 1.0.0 → 1.1.0-beta.0
npm version premajor --preid=rc       # 1.0.0 → 2.0.0-rc.0

# 同一预发布线上继续加一
npm version prerelease --preid=alpha  # 1.0.1-alpha.0 → 1.0.1-alpha.1
npm version prerelease                # 已在预发布线上时，可省略 --preid

# alpha 转 beta
npm version prerelease --preid=beta   # 1.0.1-alpha.1 → 1.0.1-beta.0

# 预发布转正式：按当初升的那一档收口
npm version patch                     # 1.0.1-beta.0 → 1.0.1
npm version minor                     # 1.1.0-beta.1 → 1.1.0
npm version major                     # 2.0.0-rc.0 → 2.0.0
```

从正式号直接 `npm version prerelease --preid=alpha`，效果接近先升 patch 再挂 alpha：`1.0.0` → `1.0.1-alpha.0`。

发布到 registry 时，预发布不要占 `latest`：

```bash
npm publish --tag alpha
npm publish --tag beta
# 使用方：npm install pkg@beta
```

### 命令实际改了什么

在包目录执行后，默认会：

1. 改 `package.json` 的 `version`
2. 若存在，同步改 `package-lock.json` / `npm-shrinkwrap.json`
3. 若在 git 仓库：提交这些文件，并打 `v` 前缀的 tag（如 `v1.0.1`）

常用开关：

```bash
npm version patch --no-git-tag-version   # 只改文件，不 commit、不打 tag
npm version patch -m "chore: release %s" # 自定义 commit 说明，%s 是新版本号
```

工作区有未提交改动时，带 git 的 `npm version` 会失败；先提交或暂存，或临时加 `--no-git-tag-version`。

### 注意

- `npm version` 有官方别名 `npm verison`（历史拼写），日常仍写 `version`
- 当前已是预发布号时，`npm version patch` 会去掉预发布后缀、**不再加一**：`1.2.0-5` → `1.2.0`，不是 `1.2.1`
- `alpha` / `beta` 是约定俗成的预发布标识，SemVer 本身不规定必须用这两个词；`rc` 同样常见

### 相关

- [npm 与 npx：差别与常用场景](../12/npm-npx.md)
- [npm | yarn | nvm | nrm 常用命令](../../2021/01/README.md)

## 参考文献

- [npm-version | npm Docs](https://docs.npmjs.com/cli/v11/commands/npm-version/) — 命令语法、`--preid`、git tag 与 lock 文件行为
- [Semantic Versioning](https://semver.org/) — `major.minor.patch` 与预发布号约定

<br>
<br>

---
>**手留余香，静候相逢**

浏览至此，谢谢你把这篇读完。

若它曾帮你省下一点时间、理清一点思路，欢迎给 [shengmaolin/blogs](https://github.com/shengmaolin/blogs) 点个 Star，并 [Follow @shengmaolin](https://github.com/shengmaolin)。你留下的是一点回声，我收下的是继续写下去的陪伴。

Thank you for reading this far.

If these lines saved you a little time or made something clearer, a Star on [shengmaolin/blogs](https://github.com/shengmaolin/blogs) and a Follow for [@shengmaolin](https://github.com/shengmaolin) would be welcome. What you leave is a small echo; what I receive is company to keep writing.
