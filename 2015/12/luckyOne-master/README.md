# LuckyOne

2015 年的前端小 demo：在照片墙里抽「Lucky One」。黑底网格展示头像，点 **Go** 开始滚动抽选，点 **Stop** 定格中奖者。

## 怎么玩

1. 用浏览器直接打开 `index.html`（或起一个本地静态服务）。
2. 页面加载后会铺满 6×10 共 60 格照片墙；空闲时格子会偶尔弹跳并换图。
3. 点击 **Go**（或按 `Enter` / `空格`）开始抽选：高亮焦点快速跳格，图片高速刷新。
4. 再点一次按钮（变为 **Stop**）停止；当前带 `focus` 的格子会放大定格，即为抽中结果。

## 目录结构

```
luckyOne-master/
├── index.html      # 入口页
├── css/
│   ├── style.css   # 照片墙布局与加载/悬停动画
│   ├── animate.css # Animate.css（bounce 等）
│   └── buttons.css # Buttons 按钮样式库
├── js/
│   ├── index.js    # 抽选逻辑（核心）
│   ├── jquery.js
│   └── buttons.js  # Buttons 配套脚本
└── photo/          # 1.jpg ~ 43.jpg，候选头像池
```

## 实现要点

核心逻辑在 `js/index.js`：

| 配置 | 含义 |
|------|------|
| `file_num = 43` | `photo/` 下可用图片数量 |
| `photo_row = 6` / `photo_col = 10` | 网格行数与列数（共 60 格） |

流程概览：

1. **初始化**：从 1～43 中随机取图填满 60 个 `<li>`；图片 `onload` 后依次加上 `loaded`，触发 3D 翻入效果。
2. **空闲态**：`timer_small_slow` 每隔 100ms 随机选一格做 `bounce`，结束后换一张随机图。
3. **抽选中（Go）**：清除空闲定时器；`timer_big`（100ms）随机切换 `focus`；`timer_small`（1ms）疯狂换图制造滚动感。
4. **停止（Stop）**：清掉两个定时器，给当前 `focus` 格加上 `hover`，靠 CSS `scale(1.5)` 突出中奖者。

样式上：未加载为 `rotateX(90deg)` 立着，加载后翻平；中奖/悬停时放大并加白边阴影。

## 依赖

- jQuery
- [Animate.css](https://animate.style/)（`bounce`）
- [Buttons](https://github.com/alexwolfe/Buttons)（立体 Go/Stop 按钮）

纯前端、无构建、无后端；换图只需增减 `photo/` 并同步改 `file_num`。
