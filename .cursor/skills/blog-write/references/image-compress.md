# 配图压缩（TinyPNG / MCP image-tools）

落盘或改写文章时，凡涉及图片（新建、替换、移动进仓库），必须走本流程。  
**默认只处理「文章配图」；第三方资源树默认跳过，除非用户明确要求。**

## 范围

| 范围 | 路径约定 | 默认 |
|------|----------|------|
| 文章配图 | `YYYY/MM/` 下、或同文 `YYYY/MM/assets/`；以及正文引用的仓库内图片 | **处理** |
| 第三方 / demo | 如 `**/luckyOne-master/**`、`node_modules`、未引用的大资源包 | **跳过** |

支持扩展名：`.jpg` `.jpeg` `.png` `.webp` `.gif` `.avif`（SVG 不走 TinyPNG 压缩）。

## 标记文件（是否已压缩）

路径（相对仓库根）：

`.cursor/skills/blog-write/references/image-compress-manifest.json`

结构：

```json
{
  "version": 1,
  "images": {
    "2024/12/example.jpg": {
      "sha256": "<压缩后文件内容的 sha256>",
      "bytes_before": 102400,
      "bytes_after": 40960,
      "compressed_at": "2026-12-17T08:00:00+08:00",
      "tool": "image-tools/compress_local_image"
    }
  }
}
```

约定：

- **有记录且当前文件 sha256 与记录一致** → 已压缩，**跳过**
- **无记录** → 未压缩，需压（执行阶段）
- **有记录但 sha256 不一致** → 图片已更新，需重新压缩并覆盖该条记录
- 压缩成功后**必须**写回 manifest（相对路径为 key，POSIX 斜杠）
- manifest 随仓库提交，作为跨会话标记；勿改用文件名后缀或旁路 `.tinified` 文件

## 判定算法（单张）

```
输入: abs_path, repo_root, manifest
rel = 相对 repo_root 的 POSIX 路径
若 rel 命中跳过范围 → SKIP_SCOPE
hash = sha256(文件字节)
若 images[rel].sha256 == hash → SKIP_MARKED
否则 → NEED_COMPRESS（新图或已更新）
```

批量盘点（用户要求「先看哪些未压」时）：遍历范围内图片，只输出 `NEED_COMPRESS` 列表与体积，**不调用压缩**。

## 压缩执行（须用户确认后，或 blog-write 落盘配图时）

1. 确认 MCP **image-tools** 可用（优先 `compress_local_image`）
2. 按下方「MCP image-tools 工具说明」调用；博客配图默认**原地覆盖**
3. 默认**不**改 `outputFormat`（保持原格式，避免改链接）
4. 成功后：`bytes_after`、新 `sha256`、`compressed_at`、`tool` 写入 manifest
5. 失败：保留原文件，不写「已压缩」标记；向用户报告路径与错误
6. TinyPNG 额度不足时停止后续批量，勿静默跳过

## MCP image-tools 工具说明

服务名：`image-tools`（Cursor 侧常见标识 `user-image-tools`）。  
依赖环境变量 `TINIFY_API_KEY`（TinyPNG）。未配置 Key 时，压缩类工具可能不可用；尺寸类工具通常仍可用。  
所有工具参数都包在顶层字段 `options` 内；路径类参数须为**绝对路径**；每次只处理**单个文件**（不支持目录）。

### 一览

| 工具 | 用途 | 是否耗 TinyPNG 额度 | 博客默认 |
|------|------|---------------------|----------|
| `compress_local_image` | 压缩本地图片 | 是 | **主路径** |
| `get_local_image_size` | 读本地图宽高/类型等 | 否 | 可选，压前/压后核对 |
| `compress_image_from_url` | 压缩远程 URL 图并落到本地 | 是 | 仅拉取外链配图时 |
| `get_image_size` | 读远程 URL 图尺寸 | 否 | 很少用 |

### `compress_local_image`（主用）

压缩本地单张图片（TinyPNG）。

| 字段 | 必填 | 说明 |
|------|------|------|
| `options.imagePath` | 是 | 源文件绝对路径（必须是文件，不能是目录） |
| `options.outputPath` | 否 | 输出绝对路径；博客配图应与 `imagePath` **相同**（原地覆盖，正文链接不变） |
| `options.outputFormat` | 否 | `image/webp` \| `image/jpeg` \| `image/jpg` \| `image/png`；**默认省略**，保持原格式 |

示例（原地压缩）：

```json
{
  "options": {
    "imagePath": "/Users/zero/GitHub/blogs/2024/12/example.jpg",
    "outputPath": "/Users/zero/GitHub/blogs/2024/12/example.jpg"
  }
}
```

注意：

- 一次一张；批量时循环调用，中途额度失败则停
- 改 `outputFormat` 会改扩展名/MIME 时，必须同步改正文引用；本仓库默认不改
- 成功后再算 sha256 并写 manifest；勿在调用失败时写「已压缩」

### `get_local_image_size`（可选）

读取本地图片尺寸与类型，不上传 TinyPNG。

| 字段 | 必填 | 说明 |
|------|------|------|
| `options.imagePath` | 是 | 本地图片绝对路径 |

典型返回字段：`width`、`height`、`type`、`mime`、`path`（以实际返回为准）。  
用途：压前确认可读、压后抽查；**不能**代替 manifest 判定是否已压缩。

```json
{
  "options": {
    "imagePath": "/Users/zero/GitHub/blogs/2024/12/example.jpg"
  }
}
```

### `compress_image_from_url`（外链入库时）

从 URL 拉图并用 TinyPNG 压缩后写入本地。

| 字段 | 必填 | 说明 |
|------|------|------|
| `options.imageUrl` | 是 | 直链图片 URL（非相册页） |
| `options.outputPath` | 否 | 本地输出绝对路径；入库时应显式指定到 `YYYY/MM/assets/`（英文文件名） |
| `options.outputFormat` | 否 | 同本地压缩；默认省略除非需要统一格式 |

落盘后仍须：把路径写进正文 → 对**本地结果文件**算 sha256 → 写入 manifest（`tool` 可记 `image-tools/compress_image_from_url`）。

### `get_image_size`（少用）

读取远程图片尺寸，不下载整文件压缩。

| 字段 | 必填 | 说明 |
|------|------|------|
| `options.imageUrl` | 是 | 图片 URL |

博客流程一般不依赖此工具；需要先探尺寸再决定是否拉取时可用。

### 调用约定（Agent）

1. 优先 `compress_local_image`；仓库内已有文件不要绕道 URL 工具
2. 参数一律放在 `options`；路径用绝对路径
3. 压缩前后可用 `get_local_image_size` 核对，但 **是否跳过只看 manifest + sha256**
4. 勿把本 MCP 当成「文件夹批量 API」；目录遍历由 Agent 在仓库侧完成

## 与 blog-write 主流程衔接

- 新建/改写落盘：配图拷入 `assets/`（或约定目录）后，对**本批路径**跑判定；`NEED_COMPRESS` → 调 MCP → 更新 manifest
- 仅改 Markdown、未动图片：不必全库扫描
- 用户明确「全库压缩 / 列出未压缩」：先盘点再等确认（全库批量默认需确认）

## 禁止

- 未确认就全库批量压缩
- 无 manifest 更新却声称「已压缩」
- 压缩后改扩展名却不改正文引用
- 把第三方资源树默认纳入批量压缩
