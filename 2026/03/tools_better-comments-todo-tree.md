# 实用工具 · Better Comments / Todo Tree

除了满仓库的 `TODO`，注释里还可以用更有语义的标签：一眼看出是坏了、该重构、该补测还是该写文档。配合高亮与侧边栏树，这些标记会变成可扫读的待办，而不是沉在代码里的灰字。

## 站点

- [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments) — 按前缀给注释上色（`!` / `?` / `TODO` 等）
- [Todo Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree) — 高亮 + 把标签汇总成可跳转的 Tree

## 术语（比裸 TODO 更有描述性）

| 术语 | 描述 |
| --- | --- |
| `FIXME:` | 这里已经坏了 / 行为不对，需要修 |
| `HACK:` / `OPTIMIZE:` | 能跑但不理想，该重构或优化 |
| `BUG:` | 已知缺陷（可附复现或影响面） |
| `CHECKME:` / `REVIEW:` | 这段需要再审一眼或找人 review |
| `DOCME:` | 缺文档（代码内注释或外部文档） |
| `TESTME:` | 缺测试，或选中这段需要补测 |

团队约定统一拼写即可；扩展侧把标签加进配置后，高亮与 Tree 才会识别。

## 主要功能与特点

- **Better Comments**：按 tag 着色；可配粗体、删除线等，适合「在编辑器里立刻分出轻重」
- **Todo Tree**：同样可高亮；侧边栏汇总全仓（或当前范围）命中标签，点击跳到行；状态栏可显示数量
- **可分工**：装饰类前缀（如 `-` / `>`）可 `hideFromTree`，只把 `TODO` / `FIXME` 等进 Tree
- **可并存或二选一**：两者都能高亮；若只要一套，Todo Tree 往往够用（删线 / 粗体等细节以 Better Comments 更全）

## 怎么用

| 步骤 | 说明 |
| --- | --- |
| 安装 | Marketplace 搜 `Better Comments`、`Todo Tree`；扩展 ID：`aaron-bond.better-comments`、`Gruntfuggly.todo-tree` |
| 写标签 | 注释里写 `// FIXME: …`、`// TESTME: …` 等（语言注释语法随文件类型） |
| 配 Todo Tree | 在 `todo-tree.general.tags` 里登记要用的词，再在 `customHighlight` 里设颜色 / 是否进 Tree |
| 配 Better Comments | Settings 里改 `better-comments.tags`（颜色、删除线等） |
| 扫待办 | 打开 Todo Tree 视图，按标签浏览并跳转；需要时在状态栏开 `todo-tree.general.statusBar` |

## 演示：注释前缀怎么写

装好后，前缀决定颜色与语义。一套常见分工（装饰用符号 + 待办用词）：

```js
// - 一般说明：这段在干什么
// ! 复杂逻辑：过几天自己可能看不懂，先写清楚
// ? 待对齐：需要和协作者确认的点
// > 目录索引：多用于 CSS / 长文件里标「当前章节」
// // 备份废代码：暂时留着，但视觉上划掉
// TODO: 还没做完的功能点
// FIXME: 这里已经坏了，优先修
```

CSS 长文件里，用 `>` 标「我现在在哪一节」，比反复改 `<<< HERE` 更省事：

```css
/* ==========================
> 1. 功能介绍一
2. 功能介绍二
3. 元件样式
=============================*/

.a { }
.b { }

/* ==========================
1. 功能介绍一
> 2. 功能介绍二
3. 元件样式
=============================*/

#a { }
#b { }
```

语义标签示例（与上文术语表对应）：

```ts
// HACK: 先硬编码超时，等网关统一配置后再抽
// OPTIMIZE: N+1 查询，列表页再压一轮
// BUG: Safari 下滚动回弹丢位置，复现：… 
// CHECKME: 权限分支是否覆盖「只读成员」
// DOCME: 对外 API 缺错误码表
// TESTME: 边界：空数组 / 超长 token
```

## Better Comments 配置示例

Settings（`settings.json`）里按 tag 配颜色；需要「备份代码划掉」时给 `//` 开删除线：

```json
"better-comments.tags": [
  {
    "tag": "!",
    "color": "#d9444a",
    "backgroundColor": "transparent",
    "bold": true
  },
  {
    "tag": "?",
    "color": "#f5c018",
    "backgroundColor": "transparent"
  },
  {
    "tag": ">",
    "color": "#fff",
    "backgroundColor": "transparent"
  },
  {
    "tag": "-",
    "color": "#6D8CB4",
    "backgroundColor": "transparent"
  },
  {
    "tag": "//",
    "color": "#474747",
    "strikethrough": true,
    "backgroundColor": "transparent"
  }
]
```

## Todo Tree 配置示例

先把要用的词写进 `todo-tree.general.tags`，再在 `customHighlight` 里设样式；装饰类可 `hideFromTree: true`，只让真正的待办进侧边栏：

```json
"todo-tree.general.tags": [
  "-", "!", "?", ">",
  "TODO", "FIXME", "BUG", "HACK", "OPTIMIZE",
  "CHECKME", "REVIEW", "DOCME", "TESTME"
],
"todo-tree.general.statusBar": "tags",
"todo-tree.highlights.customHighlight": {
  "-": {
    "foreground": "#6D8CB4",
    "type": "text-and-comment",
    "hideFromTree": true
  },
  "!": {
    "foreground": "#d9444a",
    "type": "text-and-comment",
    "hideFromTree": true
  },
  "?": {
    "foreground": "#f5c018",
    "type": "text-and-comment",
    "hideFromTree": true
  },
  ">": {
    "foreground": "#fff",
    "type": "text-and-comment",
    "hideFromTree": true
  },
  "TODO": {
    "background": "#f5c018",
    "foreground": "#000",
    "type": "text-and-comment"
  },
  "FIXME": {
    "background": "#d9444a",
    "foreground": "#000",
    "type": "text-and-comment"
  }
}
```

`statusBar` 可选 `none` / `total` / `tags` / `top three` / `current file`；设成 `tags` 时底部能看到各标签数量。

两插件都开时：装饰与待办分工清楚即可；若不需要删除线 / 粗体，只留 Todo Tree 通常够用。

## 常见使用场景

- 自审 / Code Review：`CHECKME` / `REVIEW` 标出「别略过这段」
- 技术债记账：`HACK` / `OPTIMIZE` / `DOCME` / `TESTME` 比笼统 `TODO` 更好排期
- 修缺陷时：`FIXME` / `BUG` 留下现场说明，避免只记得「这里有问题」
- 长样式表导航：用 `>` 当「当前章节」高亮，少翻滚定位

## 注意事项

- 标签再细，不清理也会腐烂：合入前扫一眼 Tree，或约定谁负责清
- 两插件同时开时，高亮可能叠色；装饰用 tag 与待办用 tag 分开更清晰
- 自定义 tag 必须写进配置，否则不会进 Tree / 不上色
- 新增 Todo Tree 的 tag 前，记得同时改 `todo-tree.general.tags` 与 `customHighlight`

## 顺带一提

- [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) — 诊断画在行尾，和注释高亮互补
- [Turbo Console Log](../../2025/03/tools_turbo-console-log.md) — 调试日志一键插入；注释标签管「要做什么」，它管「临时看什么」

## 参考文献

- [VSCode 的好用注解套件，高亮注解颜色，将注解变成 TODO 待办事项（MUKI space）](https://muki.tw/vscode-extensions-better-comments-todo-tree/) — Better Comments / Todo Tree 设定示例、前缀约定与两插件取舍
