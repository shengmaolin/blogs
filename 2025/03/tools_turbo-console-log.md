# 实用工具 · Turbo Console Log

VS Code / Cursor 扩展：一键插入带上下文的调试日志，少手敲 `console.log`，也少在提交前满仓库搜漏网之鱼。

## 站点

- [Turbo Console Log（Marketplace）](https://marketplace.visualstudio.com/items?itemName=ChakrounAnas.turbo-console-log) — 安装入口
- [官网](https://www.turboconsolelog.io/) — 文档与 Pro 说明
- [GitHub](https://github.com/Chakroun-Anas/turbo-console-log) — 源码与 Issue

## 主要功能与特点

- 一键插日志：选中变量 / 表达式后快捷键插入，省去手写 `console.log`
- 自动带上下文：可附函数名、类名、文件名、行号，方便在控制台里定位
- AST 定位：按语法结构插在合适位置，兼容解构、三元、嵌套表达式等常见写法
- 可定制格式：前缀、引号、分隔符、是否加分号等，贴合自己的调试习惯
- 当前文件管理：注释 / 取消注释 / 删除本文件内日志，重构后可校正文件名与行号
- 多语言（社区版）：JavaScript / TypeScript、Python、PHP（方法名随语言切换）

## 怎么用

| 步骤 | 说明 |
| --- | --- |
| 安装 | Marketplace 搜 `Turbo Console Log`，或命令面板粘贴扩展 ID：`ChakrounAnas.turbo-console-log` |
| 插日志 | 选中变量 → `⌘K ⌘L`（Windows / Linux：`Ctrl+K Ctrl+L`）插入 `console.log`（JS/TS） |
| 换方法 | 如 `⌘K ⌘E` → `console.error`，`⌘K ⌘R` → `console.warn` 等（以扩展当前快捷键为准） |
| 清本文件 | `Alt+Shift+C` 注释、`Alt+Shift+U` 取消注释、`Alt+Shift+D` 删除本文件日志 |
| 调格式 | Settings 搜 `Turbo Console Log`，改前缀、是否带文件名 / 行号 / 函数名等 |

## 常见使用场景

- 追变量值：临时看某个入参、中间态，不想手打一整行日志
- 定位来源：日志里直接带函数名 / 文件位置，控制台多条输出时更好扫
- 收尾清理：调试结束后用本文件「删除 / 注释全部日志」，减少漏删

## 注意事项

- 社区版主打**当前文件**插删；跨仓库批量清理、提交时自动摘除等属 **Pro**（以官网为准）
- 快捷键可能与其它扩展冲突，可在 Keyboard Shortcuts 里改绑
- 提交前仍建议扫一眼 diff：自动化不能替代「别把调试日志推上主分支」的习惯

## 顺带一提

- [VS Code：JavaScript Debugger](https://marketplace.visualstudio.com/items?itemName=ms-vscode.js-debug) — 断点调试，适合需要单步、调用栈时
- [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) — 把诊断直接画在行尾，排错时常一起用
