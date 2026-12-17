# blog-write

个人博客**写作全流程** skill：文体判断 → 模板起草 → 落盘 `YYYY/MM/` → 配图压缩 → 同步根目录 README 索引。

面向 Agent 的逐步指令见 [SKILL.md](SKILL.md)；本文件供人读，说明职责边界与目录约定。英文：[README.md](README.md)。

## 何时用

- 写新文 / 改写旧文 / 起草笔记
- 整理资源汇总类文章
- 处理博客配图压缩（单篇落盘或查询未压缩清单）

只改索引、不动正文时，用 [blog-readme](../blog-readme/SKILL.md)。

## 效果演示

![](./WX20261217-175045@2x.png)

对 Agent 说一句需求，跑完后仓库里大致是这样：

| 你怎么说 | 落盘 | 索引里长这样 |
|----------|------|----------------|
| 写一篇 npm 和 npx 的差别 | [`2026/12/npm-npx.md`](../../../2026/12/npm-npx.md) | `2026-12 · npm 与 npx：差别与常用场景` |
| 记一下 Cursor 图片压缩 MCP | [`2026/12/cursor-mcp-image-compress.md`](../../../2026/12/cursor-mcp-image-compress.md) | `2026-12 · Cursor MCP 实战：图片压缩——…` |
| 实用工具：caniuse | [`2026/12/tools_caniuse.md`](../../../2026/12/tools_caniuse.md) | `2026-12 · 实用工具 · caniuse` |

有配图时还会：压进 `assets/` → 更新 `state/image-compress-manifest.json` → 再按 blog-readme 插进根目录 README 的 `<ol>` 顶部。

## 与 blog-readme 的分工

| 职责 | 本 skill | blog-readme |
|------|----------|-------------|
| 文体、模板、正文内容 | ✅ | — |
| 路径 / 文件名 / 配图 | ✅ | — |
| 根目录 `README.md` `<ol>` 索引 | 写完后**调用其规则**更新 | ✅ 唯一定义方 |

索引格式、倒序、引言「勿改」等规则只维护在 blog-readme，此处不另起一套。

## 目录结构

```
blog-write/
├── README.md                 # 英文说明
├── README.zh-CN.md           # 本说明（中文）
├── SKILL.md                  # Agent 操作清单与硬约束
├── references/
│   ├── templates.md          # 文体 → 模板索引
│   ├── template-tech-cheatsheet.md
│   ├── template-essay.md
│   ├── template-resources.md
│   └── image-compress.md     # 配图压缩细则
└── state/
    └── image-compress-manifest.json   # 已压缩图片标记（随仓库提交）
```

## 流程概览

1. **确认文体与月份**：技术速查 / 随笔 / 资源汇总；`YYYY-MM` 不明则问用户
2. **按模板起草**：见 `references/templates.md`
3. **落盘**：`YYYY/MM/英文文件名.md`；配图进同级 `assets/`
4. **配图压缩**（有图时）：按 `references/image-compress.md` 判定 → MCP `image-tools` → 写回 manifest
5. **上架索引**：按 blog-readme 更新根 `README.md`，自检倒序 / 死链 / 引言未改

## 命名与路径（摘要）

- 路径：`YYYY/MM/文件名.md`（`MM` 两位）
- 文件名：**英文**小写 + 短横线（如 `npm-npx.md`）；正文标题可用中文
- 「实用工具」系列：必须以 `tools_` 开头（如 `tools_caniuse.md`）
- 配图相对路径：`./assets/xxx.jpg`

## 配图压缩

- 细则：[references/image-compress.md](references/image-compress.md)
- 依赖：MCP **image-tools** → `compress_local_image`（原地覆盖，不改扩展名）
- 已压标记：`state/image-compress-manifest.json`（sha256 一致则跳过）
- 全库批量压缩须先列清单并**等用户确认**；仅查询未压缩时只判定、不调用压缩

## 依赖

| 依赖 | 用途 |
|------|------|
| [blog-readme](../blog-readme/SKILL.md) | README 索引格式与更新规则 |
| MCP `user-image-tools` | 本地图片压缩 |

## 维护提示

- 改写作流程 / 命名 / 禁止项 → 改 `SKILL.md`
- 改压缩算法或跳过范围 → 改 `references/image-compress.md`
- 改索引列表样式 → 改 blog-readme，勿在本 skill 重复定义
