# Cursor User Rules：设置中文回复

### 2026-12 · Cursor 内置对话：User Rules（推荐）

旧版「Custom Chat Instructions」已收敛到 **Rules**。全局偏好用 User Rules（所有项目生效，随账号同步）：

1. 打开侧边栏 **自定义 → 规则**（或 `Cursor Settings` → Rules）
2. 在 **User Rules** 中写入偏好，例如：

```
Always respond in Simplified Chinese.
```

也可写：`使用中文回答` / `Always respond in 中文`。

![](./WX20261217-151602@2x.png)

项目级约定用 `.cursor/rules/`（命令面板搜 `New Cursor Rule` / `Open Rules`），可纳入 Git 与团队共享；根目录旧版 `.cursorrules` 已不推荐。

---

### 2024-12 · 插件 Codeium Chat / Custom Chat Instructions

- 扩展里搜索 Codeium
- [使用AI工具Codeium提高编码效率](https://juejin.cn/post/7366062210932867126)
- 如何将回复内容设置为中文：
[VS code 插件 Codeium 有办法设置默认中文回答嘛？](https://linux.do/t/topic/194227)

  在 Cursor 聊天面板打开 Advanced / CONTEXT：

  Step 1: 点击 Advanced

  ![](./1734329823809.jpg)

  Step 2: 找到 Custom Chat Instructions，点 Edit

  ![](./1734330117533.jpg)

  Step 3: 添加
  ```
  All responses are in Simplified Chinese.
  ```
