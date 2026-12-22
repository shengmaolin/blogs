# Cursor MCP 实战：图片压缩——选型、排错、Skill 固化

把 TinyPNG 接到 Cursor 的 MCP，再写进 `blog-write`：落盘配图时自动判定、压缩、打标记。通用 MCP 配置见 [Cursor MCP 实战：以 GitHub 为例打通所有 MCP](../11/cursor_mcp-github.md)；在线压图站点另见 [实用工具 · 图片在线压缩](./tools_image-compress.md)。

## 一、按场景选 MCP

图片压缩类 MCP 不少，可按场景挑：

### 本地优先（隐私、不限量）

| 项目 | 特点 |
|------|------|
| [mcp-compressfile](https://github.com/lexusmarchuk/mcp-compressfile) | 功能最全：批量压、转 AVIF/WebP/JPEG/PNG、缩放、去元数据、预估节省等；图不出本机 |
| [py-image-compress-mcp](https://github.com/crper/py-image-compress-mcp) | Python；接口精简（`compress_universal` + `get_image_info`），适合「压一下就完事」 |
| [mcp-image-compression](https://github.com/InhiblabCore/mcp-image-compression) | 离线可用；JPEG/PNG/WebP/AVIF；可调质量、可批量 |

### 云端观感更好（TinyPNG / Tinify）

| 项目 | 特点 |
|------|------|
| [image-tools-mcp](https://github.com/kshern/image-tools-mcp) | 压本地 / URL、取尺寸、可选转格式；需 `TINIFY_API_KEY` |
| [compress-image-mcp](https://github.com/FangHaoming/compress-image-mcp) | 对 Cursor 友好：单图、目录，甚至可压 git 暂存区图片 |
| [tinypng-mcp-server](https://github.com/aiyogg/tinypng-mcp-server) | 专注 TinyPNG：本地 + 远程 URL，接口简单 |

### 托管服务型

| 项目 | 特点 |
|------|------|
| [Blinkimg MCP](https://blinkimg.com/mcp) | 远程 MCP；压缩 / 转换 / 按目标体积；有免费额度 |
| [Smally MCP](https://smally.app/mcp) | 同上思路；本地客户端写出新文件、不覆盖源文件 |

### 怎么选

| 需求 | 更合适 |
|------|--------|
| 博客资源本地压、不想上传 | mcp-compressfile 或 py-image-compress-mcp |
| 要 TinyPNG 那种观感质量 | image-tools-mcp 或 compress-image-mcp |
| 零配置、偶尔用 | Blinkimg / Smally |

## 二、本仓库选用 image-tools-mcp

本仓库选的是 TinyPNG 系的 **`image-tools-mcp`**（Tinify 三方列表有收录）：配图走公网 API，体积下降明显，流程好写进 Agent。

| 工具 | 作用 |
|------|------|
| `compress_local_image` | 压缩本地单张图（博客主路径） |
| `get_local_image_size` | 读本地宽高 / 类型（不耗额度） |
| `compress_image_from_url` | 压远程 URL 并落到本地 |
| `get_image_size` | 读远程图尺寸 |

一次只处理一个文件；目录遍历由 Agent 在仓库侧完成。

## 三、mcp.json 配置与排错

全局配置：`~/.cursor/mcp.json`。需要 `TINIFY_API_KEY`（[tinypng.com/developers](https://tinypng.com/developers)）。

更稳的写法是：**用 nvm 的 Node ≥ 18（建议 22）直接跑已安装的入口**，例如：

```json
{
  "mcpServers": {
    "image-tools": {
      "command": "/usr/local/opt/nvm/versions/node/v22.12.0/bin/node",
      "args": [
        "/usr/local/opt/nvm/versions/node/v22.12.0/lib/node_modules/image-tools-mcp/dist/index.js"
      ],
      "env": {
        "TINIFY_API_KEY": "YOUR_KEY",
        "PATH": "/usr/local/opt/nvm/versions/node/v22.12.0/bin:/usr/bin:/bin",
        "npm_config_registry": "https://registry.npmjs.org/"
      }
    }
  }
}
```

安装示例（先切到 Node 22）：

```bash
nvm use 22
npm install -g image-tools-mcp --registry https://registry.npmjs.org/
```

Key 勿提交进仓库；对话里暴露过则去开发者页轮换。

### 期间遇到的问题

| 现象 | 原因 | 处理 |
|------|------|------|
| `npx` 拉包 **403**（打到阿里云私有源） | 默认 registry 被镜像/策略拦住 | 对该 MCP 设 `npm_config_registry=https://registry.npmjs.org/` |
| `ENOPACKAGEJSON` / 把 registry URL 当包名 | 旧 npx 把 `--registry` 后的 URL 当成要安装的包 | 不要把 registry 写成独立 args；只用环境变量指定源 |
| `npx -y` 报 `You must supply a command` / MCP 启动即退出 | Cursor 默认 PATH 上的 Node 过旧（如系统 12），不认 `-y` | 改用 Node 22 的绝对路径直接跑 `dist/index.js`（见上） |
| 新开 Cursor 终端 `node -v` 仍是 12 | ① 集成终端非 login，只读 `~/.bashrc`，nvm 只写在 `bash_profile` 时加载不到；② `brew shellenv` 写在 nvm **之后**，把 `/usr/local/bin` 顶回前面 | `nvm alias default 22`；在 **`~/.bashrc`** 加载 nvm；`bash_profile` 在 brew 之后再 `source ~/.bashrc` |

## 四、博客侧：判定 → 压缩 → 标记

细则在仓库 skill：`.cursor/skills/blog-write/references/image-compress.md`。  
标记文件：`.cursor/skills/blog-write/state/image-compress-manifest.json`（相对路径 → 压后 `sha256` 等）。

| 情况 | 动作 |
|------|------|
| manifest 有记录且 sha256 一致 | 已压，跳过 |
| 无记录 | 需压 |
| 有记录但 sha256 变了 | 图已更新，重压并改标记 |
| `luckyOne-master` 等第三方树 | 默认跳过 |

落盘调用（原地覆盖，不改扩展名）：

```text
compress_local_image
  options.imagePath  = <绝对路径>
  options.outputPath = <同一绝对路径>
```

全库批量须先列出未压清单，确认后再执行；只问「哪些未压」时只判定、不调用压缩。

## 五、本库首批结果（文章配图）

范围：8 张文章配图；排除 `2015/12/luckyOne-master/photo/`。合计约 **580 KB → 213 KB**（约省 63%）。

| 文件 | 约省 |
|------|------|
| `2026/11/GitHub Get Tokens.png` | 77% |
| `2021/01/nrm-ls.png` / `nrm-test.png` | 79% / 72% |
| `2019/10/react-router.png` | 59% |
| `2018/03/React生命周期.jpg` | 50% |
| 其余较小截图 | 约 1%～7% |

之后新配图走 `blog-write` §3.1 即可自动判定与压缩。

## 六、思考：同样套路用到其他场景

这次真正可复用的不是「会调 TinyPNG」，而是一条固定流水线：

**外部能力（MCP / CLI）→ 写进 Skill 清单 → 用 manifest（内容哈希）做幂等 → 先盘点再确认批量**

换成别的重复劳动，骨架可以一样：

| 场景 | 「压一下」换成 | 标记可以记什么 |
|------|----------------|----------------|
| 外链巡检 | 检查 Markdown 死链 | URL → 上次状态 / 检查时间 |
| 文档格式 | prettier / markdownlint 只修脏文件 | 路径 → 格式化后 sha256 |
| 资源转码 | 大图转 WebP、音视频抽封面 | 源路径 → 产物路径 + 源哈希 |
| 依赖审计 | `npm audit` / 许可证扫描 | lockfile 哈希 → 报告摘要 |
| 发布前检查 | README 索引、相对路径、禁忌目录 | 与 `blog-readme` 同类规则固化进 skill |

要点仍是三句：

1. **判定与执行分离**——「列出未处理」默认不改仓库；批量要确认  
2. **用内容哈希而不是文件名后缀**——文件更新能自动重做，已处理的可跳过  
3. **Skill 里写死主路径与禁止项**——避免每次对话重新发明流程，也避免 Agent 顺手全库乱改

配图压缩只是第一个落地；博客仓库里凡是「可重复、可验结果、偶尔要批量」的步骤，都适合按同一套接 MCP 或本地命令。

## 注意事项

- TinyPNG 免费额度有限；批量失败应停，勿假装已压却不写 manifest
- 默认不改 `outputFormat`，避免正文相对路径失效
- 敏感未公开图优先本地工具；公开素材再走在线 API

<br>
<br>

---

浏览至此，谢谢你把这篇读完。 -- **手留余香，静候相逢**

若它曾帮你省下一点时间、理清一点思路，欢迎给 [shengmaolin/blogs](https://github.com/shengmaolin/blogs) 点个 Star，并 [Follow @shengmaolin](https://github.com/shengmaolin)。你留下的是一点回声，我收下的是继续写下去的陪伴。

Thank you for reading this far.

If these lines saved you a little time or made something clearer, a Star on [shengmaolin/blogs](https://github.com/shengmaolin/blogs) and a Follow for [@shengmaolin](https://github.com/shengmaolin) would be welcome. What you leave is a small echo; what I receive is company to keep writing.

