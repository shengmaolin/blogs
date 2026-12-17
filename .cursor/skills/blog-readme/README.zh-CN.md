<!-- Header -->
<p align="right">
  <a href="./README.md">English</a> · <b>中文</b>
</p>

<h1 align="center"><strong>blog-readme</strong></h1>

个人博客**根目录索引** skill：维护仓库根 `README.md` 的文章目录——时间倒序、统一 `YYYY-MM · 标题`、同步新增 / 移动 / 删除。

面向 Agent 的逐步指令见 [SKILL.md](SKILL.md)；本文件供人读，说明职责边界与目录约定。

## 何时用

- 完善 / 校对根目录 README 文章列表
- 文章已写好，只需上架或调整索引位置
- 移动、重命名、删除文章后，修 `href` 与 `YYYY-MM` 前缀、清死链
- 整理博客目录：补漏收、去重复副本、核对倒序
- 用户提到「博客索引」「文章列表」「更新 README 目录」

需要写正文、选模板、压配图时，用 [blog-write](../blog-write/SKILL.md)（写完会按本 skill 规则更新索引）。

## 效果演示

目标文件：[仓库根 README.md](../../../README.md)。页面结构固定为：标题 → 引言（勿改）→ 单个 `<ol>`。

| 你怎么说 | 索引里发生什么 |
|----------|----------------|
| 把 npm-npx 上架到 README | 在 `<ol>` 顶部插入 `2026-12 · npm 与 npx：…` |
| 文章从 `2024/09/` 挪到 `2026/12/` | 改对应 `href` 与 `YYYY-MM`，并调到倒序正确位置 |
| 删掉某篇 / 去掉重复目录项 | 去掉对应 `<li>`，其余顺序不变 |

条目长这样：

```html
<li><a href="./2026/12/npm-npx.md">2026-12 · npm 与 npx：差别与常用场景</a></li>
```

## 与 blog-write 的分工

| 职责 | 本 skill | blog-write |
|------|----------|------------|
| 根目录 `README.md` `<ol>` 索引格式与更新 | ✅ 唯一定义方 | 写完后**调用本规则**更新 |
| 引言原文（勿改写） | ✅ | — |
| 文体、模板、正文、配图压缩 | — | ✅ |

索引格式、倒序、引言「勿改」只维护在本 skill；blog-write 不另起一套。

## 目录结构

```
blog-readme/
├── README.md                 # 英文说明
├── README.zh-CN.md           # 本说明（中文）
├── SKILL.md                  # Agent 操作清单与硬约束
└── references/
    └── readme-intro.md       # 根 README 引言原文（勿改）
```

## 流程概览

1. **先读**现有根 `README.md`，再改；勿重写引言
2. **扫描**仓库：确认新增 / 移动 / 删除的文章
3. **推断 `YYYY-MM`**：路径中的 `YYYY/MM` → 创建日期 → git 首次提交 → 用户指定
4. **更新条目**：`YYYY-MM · 标题` + 相对路径 `href`；插入倒序正确位置
5. **自检**：整表时间倒序、无死链、引言与 [readme-intro.md](references/readme-intro.md) 一致

## 条目规则（摘要）

| 项 | 约定 |
|----|------|
| 排序 | 时间倒序（新 → 旧） |
| 文案 | 必须 `YYYY-MM · 标题`（禁止仅 `YYYY · 标题`） |
| 链接 | 相对路径，自仓库根起，如 `./2026/11/foo.md` |
| 缩进 | 制表符 `\t` |
| 列表形态 | 保持 HTML `<ol>` / `<li>`，不要改成纯 Markdown 列表 |

## 收录范围（摘要）

- **收录**：有独立阅读价值的笔记 / 文章（`.md` / `.txt`）、主题资源汇总
- **默认不收录**：HTML demo、入学测试卷、词表、纯图片目录、与正文重复的副本（除非用户明确要求）

## 维护提示

- 改索引格式 / 排序 / 禁止项 → 改 `SKILL.md`
- 改根 README 引言文案 → 改 `references/readme-intro.md`，再同步根 `README.md`（须用户明确要求改引言）
- 写作全流程 / 配图 → 见 [blog-write](../blog-write/README.zh-CN.md)
