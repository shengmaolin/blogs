# 实用工具 · caniuse

查 HTML / CSS / JS / Web API 等特性在各浏览器的支持情况。定兼容基线、写 polyfill / fallback 前，先打开它看一眼。

## 站点

- [Can I use](https://caniuse.com/) · [🇨🇳中国](https://caniuse.cn/) — 按特性查看桌面 / 移动端支持表；绿支持、红不支持、黄绿部分支持、灰未知

## 主要功能与特点

- 支持矩阵：按浏览器与版本一览支持度，可切换「Usage relative」按全球（或自定义）份额缩放格子
- 数据覆盖：自有特性库 + 集成 [MDN Browser Compat Data](https://github.com/mdn/browser-compat-data)，搜索结果远多于早期几百条
- 份额可调：Settings 里可改「低于多少占比的旧版不展示」，也可导入地区数据或 Google Analytics 访问数据
- 生态可嵌：有 Embed / CLI 等第三方封装，构建链路里常间接用到同一套数据（见下）

## 怎么用

| 步骤 | 说明 |
| --- | --- |
| 搜特性 | 顶栏搜索，如 `flexbox`、`webp`、`:has()`、`container queries` |
| 读色块 | 按浏览器版本看支持度；部分支持时点开格子看备注（前缀、flag、限制） |
| 调份额 | Settings 收窄旧版、换地区，或导入自家 GA，再结合 Usage relative 判断值不值得上 |
| 定策略 | 全绿可放心用；有红/黄则准备 fallback、渐进增强，或推迟启用 |

## 常见使用场景

- 上新特性前：确认目标用户浏览器是否已覆盖，避免上线后才发现 Safari / 旧 Chromium 缺口
- 定 browserslist / 构建目标：对照支持面，再落到 `browserslist`、Autoprefixer、Babel 等配置
- 评审兼容方案：和产品 / 测试对齐「不支持时怎么办」，用色块当共同语言

## 生态与关联

- [browserslist](https://github.com/browserslist/browserslist) — 用份额 / 版本查询定「要支持哪些浏览器」；可与 caniuse 数据联动（如 `supports` 类查询）
- [Autoprefixer](https://github.com/postcss/autoprefixer) — 按 browserslist 自动补 CSS 前缀，数据侧同源思路
- [CanIUse Embed](https://caniuse.bitsofco.de/) — 把支持表嵌进文档或博客
- [@bramus/caniuse-cli](https://www.npmjs.com/package/@bramus/caniuse-cli) — 终端离线查 caniuse + MDN 兼容数据

## 注意事项

- 「部分支持」不等于能用：务必看备注（需前缀、需开启实验 flag、仅部分子能力）
- 全局份额 ≠ 你的用户：对内网、政企、特定地区产品，优先导入真实访问数据再决策
- 与 MDN 粒度不同：caniuse 偏「整特性一眼看懂」；要极细的 API / 子特性时，可再对照 [MDN 兼容表](https://developer.mozilla.org/)
- 数据会滞后于日更浏览器：关键路径仍以真机 / 目标环境抽测为准

## 顺带一提

- [Can I email](https://www.caniemail.com/) — 邮件客户端里的 HTML / CSS 支持
- [Accessibility Support](https://a11ysupport.io/) — 辅助技术对无障碍特性的支持
- [Can I Webview](https://caniwebview.com/) — 各端 WebView 能力与限制

<br>
<br>

---

浏览至此，谢谢你把这篇读完。 -- **手留余香，静候相逢**

若它曾帮你省下一点时间、理清一点思路，欢迎给 [shengmaolin/blogs](https://github.com/shengmaolin/blogs) 点个 Star，并 [Follow @shengmaolin](https://github.com/shengmaolin)。你留下的是一点回声，我收下的是继续写下去的陪伴。

Thank you for reading this far.

If these lines saved you a little time or made something clearer, a Star on [shengmaolin/blogs](https://github.com/shengmaolin/blogs) and a Follow for [@shengmaolin](https://github.com/shengmaolin) would be welcome. What you leave is a small echo; what I receive is company to keep writing.

