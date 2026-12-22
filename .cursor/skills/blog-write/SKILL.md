---
name: blog-write
description: >-
  个人博客全流程：判断文体、按模板起草、文末追加页脚、资源落盘到 YYYY/MM/、配图经 MCP image-tools 压缩并标记、同步 README 索引。
  在用户要求写博客、新增/改写文章、起草笔记、整理资源汇总，或处理博客配图压缩时使用。
---

# 写博客（全流程）

正文与路径由本 skill 负责；README `<ol>` 索引规则只读并遵循 [blog-readme](../blog-readme/SKILL.md)，勿在此重复或冲突定义。
配图压缩细则见 [references/image-compress.md](references/image-compress.md)。
文末页脚（Footer，即文章页脚）正文块见 [references/footer.md](references/footer.md)。

## 操作清单

```
- [ ] 确认文体与 YYYY-MM（不明则问用户）
- [ ] 按 references/templates.md 选模板并起草
- [ ] 文末按 references/footer.md 原样追加页脚
- [ ] 图片放入同文目录 assets/（若有）
- [ ] 对配图做压缩判定：已标记且内容未变则跳过；否则经 MCP image-tools 压缩并写入 manifest
- [ ] 写入 YYYY/MM/
- [ ] 按 blog-readme 更新索引并自检倒序 / 死链 / 引言未改
```

## 1. 确认文体与时间

先选一类（不确定就问）：

| 文体 | 典型用途 | 仓库参照 |
|------|----------|----------|
| 技术速查 | 步骤、配置、命令、排错 | `2024/12/cursor.md`、`2019/07/git常用操作.md` |
| 随笔 / 思考 | 立意、短段论述、对照表 | `2023/03/沟通、理解、尊重.md` |
| 资源汇总 | 按主题分组的链接/清单 | `2024/09/repository.md`、`2024/09/mobile.md` |

月份：用户指定 → 否则用当前年月 → 改写旧文则沿用原文路径中的 `YYYY/MM`。

## 2. 起草

打开 [references/templates.md](references/templates.md)，选用对应文体模板并遵循。

文风要点：

- 中文；标题短、可扫读
- 技术文：步骤 / 表格 / 命令优先，少空引言
- 随笔：先立意再展开，避免空泛鸡汤
- 不扩写成教程站长文，除非用户要求
- 少用无必要 AI 味 / 营销腔
- **参考文献**：有外链综述 / 出处文时，统一用文末 `## 参考文献`（勿塞进「站点 / 入口」）；正文可先提炼演示与结论，出处集中挂在页脚之前
- **页脚**：Footer 即页脚，是文章最底部的固定收束块，不是正文小节。每篇新文全文最底部必须追加页脚；文案只从 [references/footer.md](references/footer.md) 原样粘贴。顺序：正文 →（可选）参考文献 → 页脚。改写旧文时若文末尚无页脚且用户未叫停，一并补上；是否回填更早历史文，等用户确认

## 3. 落盘

- 路径：`YYYY/MM/文件名.md`（`MM` 两位）
- 文件名：**必须英文**（小写；主题词用短横线，如 `image-compress`）；简短、与主题相关；正文标题可用中文
- 栏目前缀：
  - 「实用工具」系列必须以 `tools_` 开头，如 `tools_caniuse.md`、`tools_image-compress.md`（`tools_` 为栏目标记，其后接主题）
  - 「Cursor」系列必须以 `cursor_` 开头，如 `cursor_mcp-image-compress.md`、`cursor_mcp-github.md`（`cursor_` 为栏目标记，其后接主题；勿写成 `cursor-`）
- 文首 `# 标题` 与 README 展示标题语义一致（实用工具文：`YYYY-MM · 实用工具 · …`；Cursor 文：`YYYY-MM · Cursor …`）
- 配图：相对路径，如 `./assets/xxx.jpg`；目录与文章同级 `YYYY/MM/assets/`；资源文件名同样用英文
- 改写已有文章：默认原地更新；移动/改名后必须立刻改 README 的 `href` 与 `YYYY-MM`

## 3.1 配图压缩（出现图片时必做）

详细规则：[references/image-compress.md](references/image-compress.md)。标记文件：[state/image-compress-manifest.json](state/image-compress-manifest.json)。

流程摘要：

1. **收集**本批涉及的仓库内图片路径（新建、替换、移入）
2. **判定**（对每张）：
   - 命中跳过范围（第三方资源树等）→ 跳过
   - manifest 中有记录，且当前文件 `sha256` 与记录一致 → **已压缩，跳过**
   - 无记录，或 `sha256` 变化（图片已更新）→ **需压缩**
3. **执行**（blog-write 落盘配图时直接做；全库批量须先列出并等用户确认）：
   - 调用 MCP **image-tools** → `compress_local_image`（`imagePath` / `outputPath` 同为绝对路径，原地覆盖，不改扩展名）
   - 成功后写回 manifest：`sha256`（压后）、`bytes_before` / `bytes_after`、`compressed_at`、`tool`
4. **禁止**：未确认全库批量压缩；压成功却不更新 manifest；改格式却不改正文链接

用户只要「查看哪些未压缩」时：只跑判定并汇报，**不要**调用压缩。

## 4. 上架索引

写完或移动后：

1. 读取 `../blog-readme/SKILL.md`
2. 按其中规则更新根目录 `README.md`
3. 自检：时间倒序、`YYYY-MM · 标题`、相对路径、引言未改动

## 禁止

- 跳过文体判断直接套错模板
- 把文章写在仓库根或非 `YYYY/MM/` 路径
- **新文使用中文或非 ASCII 文件名**（历史中文路径改写时可暂保留；新建 / 另存必须英文）
- 「实用工具」新文未使用 `tools_` 前缀（勿写成 `tools-` 或无前缀）
- 「Cursor」新文未使用 `cursor_` 前缀（勿写成 `cursor-` 或无前缀；历史如 `cursor.md` / `cursor-mcp-*.md` 改写时可暂保留）
- 把参考文献 / 出处文混进「站点 / 入口」，或散落在正文中段（应集中在页脚之前的 `## 参考文献`）
- 新文省略页脚，或自行改写 / 只写中文或只写英文（必须原样粘贴 `references/footer.md` 正文块）
- 把页脚写进参考文献，或插在文章中段
- 自行发明另一套 README 列表格式
- 未更新索引就宣称「已上架」
- 未走 3.1 判定就宣称配图「已压缩」；或全库批量压缩未经用户确认
