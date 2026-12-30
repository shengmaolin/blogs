<!-- Header -->
<p align="right">
  <b>English</b> · <a href="./README.zh-CN.md">中文</a>
</p>

<h1 align="center"><strong>blog-write</strong></h1>

End-to-end **personal blog writing** skill: pick genre → draft from template → append page footer → save under `YYYY/MM/` → compress images → sync the root README index.

Step-by-step Agent instructions live in [SKILL.md](SKILL.md). This file only documents scope boundaries and directory conventions.

## When to use

- New posts, rewrites, or turning rough drafts into publishable notes
- Tech cheatsheets: steps, config, commands, troubleshooting (e.g. npm / MCP / Git)
- Essays / reflections: short takes, comparison tables, opinion sketches
- Resource roundups: themed link lists / inventories
- “Practical tools” short posts (filename must use the `tools_` prefix)
- “Cursor” series short posts (filename must use the `cursor_` prefix)
- Add or replace article images; compress on save, or list uncompressed assets
- After move / rename, update paths and sync the root README index

> For index-only edits (no body changes), use **[blog-readme](../blog-readme/SKILL.md)**.

## Demo

![](./WX20261217-175045@2x.png)

Ask the Agent in one line; after a run the repo looks roughly like this:

| You say | Saved as | Index line |
|---------|----------|------------|
| Write about npm vs npx | [`2026/12/npm-npx.md`](../../../2026/12/npm-npx.md) | `2026-12 · npm 与 npx：差别与常用场景` |
| Note Cursor image-compress MCP | [`2026/12/cursor_mcp-image-compress.md`](../../../2026/12/cursor_mcp-image-compress.md) | `2026-12 · Cursor MCP 实战：图片压缩——…` |
| Practical tools: caniuse | [`2026/12/tools_caniuse.md`](../../../2026/12/tools_caniuse.md) | `2026-12 · 实用工具 · caniuse` |

![](./WX20261230-161515@2x.png)

You can also attach the skill, paste a draft, and name the month. The Agent picks the genre, drafts from the template, saves the file, and syncs the index:

| You say | Saved as | Index line |
|---------|----------|------------|
| `/blog-write` share post, time: 2026/03; version-bump commands (with an `npm version` table plus alpha / beta) | [`2026/03/npm-version.md`](../../../2026/03/npm-version.md) | `2026-03 · 版本号升级命令` |

With images it also: compresses into `assets/` → updates `state/image-compress-manifest.json` → inserts into the root README `<ol>` (via blog-readme rules).

## Split with blog-readme

| Concern | This skill | blog-readme |
|---------|------------|-------------|
| Genre, templates, body | ✅ | — |
| Paths / filenames / images | ✅ | — |
| Root `README.md` `<ol>` index | Updates **using its rules** after write | ✅ Sole owner |

Index format, reverse chronology, and “do not rewrite the intro” live only in blog-readme — do not redefine them here.

## Layout

```
blog-write/
├── README.md                 # This doc (EN)
├── README.zh-CN.md           # Chinese
├── SKILL.md                  # Agent checklist & hard rules
├── references/
│   ├── templates.md          # Genre → template map
│   ├── template-tech-cheatsheet.md
│   ├── template-essay.md
│   ├── template-resources.md
│   ├── footer.md             # Canonical page footer (zh + en)
│   └── image-compress.md     # Image compression rules
└── state/
    └── image-compress-manifest.json   # Compressed-image markers (committed)
```

## Flow overview

1. **Confirm genre & month**: tech cheatsheet / essay / resource roundup; ask if `YYYY-MM` is unclear
2. **Draft from template**: see `references/templates.md`; append the page footer from `references/footer.md` at the very end
3. **Save**: `YYYY/MM/<english-filename>.md`; images under sibling `assets/`
4. **Compress images** (when present): per `references/image-compress.md` → MCP `image-tools` → write manifest
5. **Publish index**: update root `README.md` via blog-readme; check reverse order / dead links / intro untouched

## Naming & paths (summary)

- Path: `YYYY/MM/filename.md` (`MM` zero-padded)
- Filename: **English** lowercase + hyphens (e.g. `npm-npx.md`); body title may be Chinese
- “Practical tools” series: must start with `tools_` (e.g. `tools_caniuse.md`)
- “Cursor” series: must start with `cursor_` (e.g. `cursor_mcp-image-compress.md`)
- Image links: `./assets/xxx.jpg`
- References: when citing external write-ups, put them in `## 参考文献` immediately before the page footer; keep official/install links under “站点”
- Page footer: every new post ends with the bilingual block in `references/footer.md` (Star + Follow)

## Image compression

- Rules: [references/image-compress.md](references/image-compress.md)
- Depends on MCP **image-tools** → `compress_local_image` (in-place overwrite, keep extension)
- Marker: `state/image-compress-manifest.json` (skip when sha256 matches)
- Repo-wide batch compress: list first and **wait for user confirm**; “list uncompressed only” → detect, do not compress

## Dependencies

| Dependency | Role |
|------------|------|
| [blog-readme](../blog-readme/SKILL.md) | README index format & update rules |
| MCP `user-image-tools` | Local image compression |

## Maintenance

- Writing flow / naming / bans → edit `SKILL.md`
- Page footer copy or Star/Follow URLs → edit `references/footer.md`
- Compression algorithm or skip scope → edit `references/image-compress.md`
- Index list style → edit blog-readme; do not duplicate here
