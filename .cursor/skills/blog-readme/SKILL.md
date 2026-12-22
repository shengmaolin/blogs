---
name: blog-readme
description: >-
  维护个人博客仓库根目录 README.md 文章索引：按时间倒序排列、统一条目格式、同步文章移动/新增/删除。
  在完善 README、新增博客、移动文章目录、整理博客目录，或用户提到博客索引/文章列表时使用。
---

# 个人博客 README 索引

维护根目录 `README.md` 作为博客目录页。先读现有 `README.md`，再改；勿重写引言。

根目录 `<ol>` 同时是个人主页 [shengmaolin/shengmaolin](https://github.com/shengmaolin/shengmaolin)「最新文章」的同步源；索引更新并推送后，由主页仓库拉取前 5 篇。

## 页面结构（必须保持）

1. 标题：`# 个人博客`，后接空行
2. 引言——**原文保留，勿改写**；以 [references/readme-intro.md](references/readme-intro.md) 为准
3. 空行后接单个 `<ol>`，每项一条 `<li>…</li>`：主链接 `<a href="...">YYYY-MM · 标题</a>`；同一项内可再附 ` · <a href="...">标题</a>`

## 条目规则

| 项 | 约定 |
|----|------|
| 排序 | **时间倒序**（新 → 旧） |
| 文案 | **必须** `YYYY-MM · 标题`（禁止仅写 `YYYY · 标题`） |
| 链接 | 相对路径，自仓库根起，如 `./2026/11/foo.md` |
| 缩进 | 制表符 `\t`（与现有 README 一致） |

示例：

```html
<li><a href="./2026/11/cursor_mcp-github.md">2026-11 · Cursor MCP 实战：以 GitHub 为例打通所有 MCP</a></li>
```

## 收录范围

**收录**：有独立阅读价值的笔记/文章（`.md` / `.txt`）、主题资源汇总（如 `mobile/`、`repository/`）。

**不收录**（除非用户明确要求）：HTML demo、入学测试卷、词表、纯图片/资源目录、与正文重复的副本（如 `2021/README.md` 与 `2021/01/README.md` 重复时只留一处）。

## 目录约定

- 文章路径统一为 `YYYY/MM/文件名`（`MM` 为两位月份）
- 月份推断优先级：路径中的 `YYYY/MM` → 文件系统创建日期（birth）→ git 首次提交时间 → 用户指定
- 移动或重命名文章后，**立刻**更新 README 中对应 `href` 与 `YYYY-MM` 前缀
- 新增文章：写入 `YYYY/MM/` → 用 `YYYY-MM · 标题` 插入 `<ol>` 正确位置（倒序）

## 操作清单

```
- [ ] 扫描仓库，确认新增/移动/删除的文章
- [ ] 推断并确认 YYYY-MM（不足则查创建日期 / git）
- [ ] 文章放入 YYYY/MM/ 目录
- [ ] 更新 README 链接与文案为 YYYY-MM · 标题
- [ ] 确认整表仍为时间倒序
- [ ] 确认引言未改动
```

## 禁止

- 把 README 改成纯 Markdown 列表（保持现有 HTML `<ol>` 风格）
- 索引文案只用年份（必须带月份 `YYYY-MM`）
- 打乱倒序或漏改移动后的死链
- 把 demo/测试文件批量塞进目录
