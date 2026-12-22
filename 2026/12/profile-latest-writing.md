# GitHub 主页同步博客新文：思路与落地

想法很直接：把 [shengmaolin/blogs](https://github.com/shengmaolin/blogs) 新写的文章，同步到个人主页 [shengmaolin/shengmaolin](https://github.com/shengmaolin/shengmaolin)。下面是当时的解决思路，以及按这个思路落地后的约定。

### 现状

- `blogs` 已有稳定发布链路：`blog-write` 落盘到 `YYYY/MM/`，`blog-readme` 把根目录 `README.md` 维护成倒序索引（`YYYY-MM · 标题`）。
- 个人主页是双语 README，已有 snake 的 GitHub Action。Projects 里原先只有一张 Blogs 卡片，没有最近文章。
- 文章标题基本是中文；索引里混有 `.md` / `.html` / `.pdf` 等，不能靠扫目录猜「新文章」。

因此同步源应是 **`blogs/README.md` 的 `<ol>` 索引**。文章正文留在写作仓，主页只展示最近文章入口。

### 推荐方案：主页拉索引，Action 写回

```text
blogs 写文章
  → blog-readme 更新 blogs/README.md
  → shengmaolin 定时 / 被触发拉取该 README
  → 取前 N 条，改写 EN/ZH 的 BLOGS 标记区并 commit
```

数据流保持单向：

| 职责 | 仓库 |
|------|------|
| 写文章、维护完整目录 | `blogs` |
| 展示最近 N 篇 + 「查看全部」 | `shengmaolin` |

主页在 Projects 之后、Strengths 之前加一块：

```markdown
## ✍️ Latest writing
<!-- BLOGS:START -->
- [2026-12 · npm 与 npx：差别与常用场景](https://github.com/shengmaolin/blogs/blob/master/2026/12/npm-npx.md)
- …
<!-- BLOGS:END -->
```

中文页用 `## ✍️ 最新文章`。标题与链接保持同一份索引，符合现有双语「结构对齐、文案语义一致」。

### 触发怎么选

三种都能用，落地时按 **推送为主、定时兜底**：

| 方式 | 做法 | 取舍 |
|------|------|------|
| `blogs` 推送触发（主路径） | `master` 且 `README.md` 变更时，向主页发 `repository_dispatch` | 发文后很快更新；跨仓需要单独 token，`GITHUB_TOKEN` 默认不能写别的仓库 |
| 主页定时拉取 | 每日 09:00（UTC+8）跑一次 | 不依赖通知是否成功；博客没更新也会空跑 |
| 手动 / Agent 同步 | `workflow_dispatch` 或本地跑脚本 | 适合第一次铺区块，长期只当补充 |

实际同时开了：`repository_dispatch` + 每日 cron + `workflow_dispatch`。主页同步脚本或 workflow 自己变更时，也会随 `main` 推送重跑。

### 同步规则

- 只解析 `blogs/README.md` 里已上架的条目；没进索引的草稿不同步。
- 条数固定为最近 **5** 篇；全文目录继续看博客仓库。
- 链接改成绝对地址：`https://github.com/shengmaolin/blogs/blob/master/` + 相对路径。
- 标题沿用索引原文；主页区块标题做 EN/ZH，文章名不机翻。
- 用 `<!-- BLOGS:START -->` / `<!-- BLOGS:END -->` 替换，和现有 `PROJECTS` 标记同一套路。
- 内容没变就不 commit。
- 拉不到 README、解析为空、主页缺标记时失败退出，不写空列表。

### 为什么不走另外几条路

| 路线 | 原因 |
|------|------|
| 把文章复制进主页仓库 | 两份正文，和「blogs 是写作仓」冲突 |
| 扫 `YYYY/MM/` 新文件 | 会扫到 html / pdf / js，标题还得再解析；索引已经解决了这些问题 |
| RSS / 第三方 blog-post-workflow | 适合 Medium、Dev.to 这类源；这里的源是自维护 Markdown 索引，直接解析 README 更准、依赖更少 |
| Git submodule | 主页不需要博客仓库的完整历史 |

### 落地顺序

1. 先在 EN/ZH README 加上「最新文章」区块和标记，可先手填当前前 5 篇验证排版。
2. 写脚本：拉 `blogs/README.md` → 解析 `<ol>` → 生成列表 → 替换标记区。
3. 主页加 Action：cron + 手动触发，提交 README。
4. 再给 `blogs` 加推送钩子，新文章上架后主动通知主页。
5. 两边 Skill 补上约定：主页 `shengmaolin-readme` 写 Writing 区块；`blog-readme` 注明索引也是主页同步源。

### 已落地

个人主页 `shengmaolin/shengmaolin`：

- EN / ZH README 在 Projects 后增加 `Latest writing` / `最新文章`
- `scripts/sync-blogs.mjs` 解析 `blogs/README.md` 的 `<ol>`，只取每条 `<li>` 的第一个主链接，写入标记区
- Action：接收 `blogs-updated`、每日兜底、手动触发

博客仓 `shengmaolin/blogs`：

- 根 `README.md` 变更后通知主页同步（`.github/workflows/notify-profile.yml`）
- `blog-readme` Skill 注明：索引也是主页「最新文章」的同步源

主页脚本本地预览：

```bash
cd /path/to/shengmaolin
BLOGS_README_PATH=/path/to/blogs/README.md node scripts/sync-blogs.mjs
```

手动触发：

```bash
gh workflow run "Sync Latest Blogs" --repo shengmaolin/shengmaolin
gh workflow run "Notify Profile Blog Sync" --repo shengmaolin/blogs
```

### 跨仓 token

`blogs` 通知主页时，secret 名是 `PROFILE_REPO_TOKEN`：

```bash
gh secret set PROFILE_REPO_TOKEN --repo shengmaolin/blogs
gh secret list --repo shengmaolin/blogs
```

| 类型 | 最小范围 |
|------|----------|
| Fine-grained | 只授 `shengmaolin/shengmaolin`；**Contents: Read and write** |
| Classic | `repo` |

Fine-grained 调 `POST /repos/{owner}/{repo}/dispatches` 要的是 Contents write。没配这个 secret 时，博客推送不会立刻刷主页，仍会靠每日 cron 补齐。Token 只放 GitHub secret。

### 上线核对

| 检查 | 预期 |
|------|------|
| 两个仓库的 Action 都已进默认分支 | 主页先有同步能力，blogs 的通知才有落点 |
| 主页 EN / ZH 均有对应区块 | 位于 Projects 之后 |
| 主页前 5 篇 | 与当时 `blogs` 索引前 5 篇标题一致 |
| `gh secret list --repo shengmaolin/blogs` | 能看到 `PROFILE_REPO_TOKEN` |
| 之后只改某篇文章、不改根 `README.md` | 主页列表不变 |
| 更新索引并推 `master` | 有 secret 则主页很快刷新；否则等次日 cron |

### 问题与解决

| 现象 | 原因 | 处理 |
|------|------|------|
| 不能靠扫 `YYYY/MM/` 判断「新文章」 | 目录里混有 `.md` / `.html` / `.pdf` / `.js`，标题也不在文件名里 | 只解析 `blogs/README.md` 的 `<ol>`；没进索引的不同步 |
| 一条索引可能有两个链接 | 例如 `2018-04 · 前端面试题目` 后面还挂了「解答」 | 脚本只取每条 `<li>` 的第一个主链接 |
| 中文路径直接拼 URL 会打不开 | blob 地址需要按路径段编码 | `encodeURIComponent` 后再接到 `.../blob/master/` |
| 跨仓通知发不出去 | `GITHUB_TOKEN` 默认只能写当前仓库 | `blogs` 配 `PROFILE_REPO_TOKEN`，向主页发 `repository_dispatch` |
| Fine-grained PAT 权限容易配错 | `repository_dispatch` 不走 Actions write | 对 `shengmaolin/shengmaolin` 开 **Contents: Read and write** |
| 对话里执行 `gh secret set` 写不进去 | 命令要交互粘贴 token，Agent 会话拿不到值 | 本机终端执行；第一次 `^C` 取消后重跑，看到 `✓ Set Actions secret PROFILE_REPO_TOKEN` |
| 本机 `gh` 已登录，仍不能拿来当 secret | CLI 用的是 OAuth token，不是给 Action 跨仓用的 PAT | 单独建 PAT，再写入仓库 secret |
| 通知 workflow 已进 `master`，但 Actions 里还没有记录 | `notify-profile.yml` 只在 `README.md` 变更时触发；只推 workflow 不会跑 | 改一次根索引再推，或 `gh workflow run "Notify Profile Blog Sync"` |
| 没配 secret 时博客推送不刷主页 | workflow 发现 token 为空会 skip，避免失败打断 | 仍靠主页每日 cron 补齐；要即时同步就把 secret 配上 |
| 拉取 `blogs` README 失败时不能写空列表 | 网络错误原先可能变成未处理异常 | `fetch` 包进 try/catch，失败直接退出，不改主页 README |
| 主页 Action 还没上线就先推 blogs | `repository_dispatch` 没有接收方 | 先推主页同步 Action，再推 blogs 通知 workflow |
| Skill 参考文件写入后内容异常 | 编辑器行号被写进 `writing.md` | 全文核对后重写；落地后用脚本断言标记区和 5 条列表 |

本地复现同步、确认幂等：

```bash
# 用本地索引预览
BLOGS_README_PATH=/path/to/blogs/README.md node scripts/sync-blogs.mjs

# 再跑一次，内容不变应不再改文件
BLOGS_README_PATH=/path/to/blogs/README.md node scripts/sync-blogs.mjs

# 索引缺失时应非 0 退出
BLOGS_README_PATH=/tmp/empty-blogs-readme.md node scripts/sync-blogs.mjs
```

### 注意事项

- 主页标记区内的列表由脚本改
- 索引条目保持 `<li><a href="./...">YYYY-MM · 标题</a>`，脚本按这个形状解析
- 中文路径按段做 URL 编码后再写成 blob 链接
- Token 只存在 GitHub secret，勿写入仓库或文章

## 参考文献

- [Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) — 仓库级 secret 的网页与 `gh secret set`
- [Create a repository dispatch event](https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event) — `POST /repos/{owner}/{repo}/dispatches`
- [Permissions required for fine-grained personal access tokens](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens) — 该接口对应 Contents write

<br>
<br>

---
>**手留余香，静候相逢**

浏览至此，谢谢你把这篇读完。

若它曾帮你省下一点时间、理清一点思路，欢迎给 [shengmaolin/blogs](https://github.com/shengmaolin/blogs) 点个 Star，并 [Follow @shengmaolin](https://github.com/shengmaolin)。你留下的是一点回声，我收下的是继续写下去的陪伴。

Thank you for reading this far.

If these lines saved you a little time or made something clearer, a Star on [shengmaolin/blogs](https://github.com/shengmaolin/blogs) and a Follow for [@shengmaolin](https://github.com/shengmaolin) would be welcome. What you leave is a small echo; what I receive is company to keep writing.
