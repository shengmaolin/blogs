<!-- Header -->
<p align="right">
  <b>English</b> · <a href="./README.zh-CN.md">中文</a>
</p>

<h1 align="center"><strong>blog-readme</strong></h1>

**Root README index** skill for this personal blog: keep the repo-root `README.md` article list in reverse chronological order, with a uniform `YYYY-MM · title` line, synced on add / move / delete.

Step-by-step Agent instructions live in [SKILL.md](SKILL.md). This file only documents scope boundaries and directory conventions.

## When to use

- Polish or audit the root README article list
- Post body is done; you only need to publish or reorder the index
- After move / rename / delete: fix `href` and `YYYY-MM` prefixes, clear dead links
- Tidy the blog tree: fill gaps, drop duplicate copies, verify reverse order
- User mentions “blog index”, “article list”, or “update the README catalog”

> For writing body text, templates, or image compression, use **[blog-write](../blog-write/SKILL.md)** (it updates the index using this skill’s rules when done).

## Demo

Target file: [repo-root README.md](../../../README.md). Fixed page shape: title → intro (do not rewrite) → a single `<ol>`.

| You say | What happens in the index |
|---------|---------------------------|
| Add npm-npx to the README | Insert `2026-12 · npm 与 npx：…` in reverse-chronological order |
| Move a post from `2024/09/` to `2026/12/` | Update that `href` and `YYYY-MM`, then re-place it for reverse order |
| Delete a post / drop a duplicate entry | Remove the matching `<li>`; leave the rest ordered |

An entry looks like:

```html
<li><a href="./2026/12/npm-npx.md">2026-12 · npm 与 npx：差别与常用场景</a></li>
```

## Split with blog-write

| Concern | This skill | blog-write |
|---------|------------|------------|
| Root `README.md` `<ol>` format & updates | ✅ Sole owner | Updates **using these rules** after write |
| Intro text (do not rewrite) | ✅ | — |
| Genre, templates, body, image compression | — | ✅ |

Index format, reverse chronology, and “do not rewrite the intro” live only here; blog-write must not redefine them.

## Layout

```
blog-readme/
├── README.md                 # This doc (EN)
├── README.zh-CN.md           # Chinese
├── SKILL.md                  # Agent checklist & hard rules
└── references/
    └── readme-intro.md       # Root README intro (canonical, do not rewrite)
```

## Flow overview

1. **Read** the existing root `README.md` first; never rewrite the intro
2. **Scan** the repo for added / moved / deleted posts
3. **Infer `YYYY-MM`**: path `YYYY/MM` → birth time → first git commit → user-specified
4. **Update entries**: `YYYY-MM · title` + relative `href`; insert at the correct reverse-order slot
5. **Self-check**: reverse order, no dead links, intro matches [readme-intro.md](references/readme-intro.md)

## Entry rules (summary)

| Item | Rule |
|------|------|
| Order | Reverse chronological (newest → oldest) |
| Label | Must be `YYYY-MM · title` (never year-only `YYYY · title`) |
| Link | Relative from repo root, e.g. `./2026/11/foo.md` |
| Indent | Tab `\t` |
| List shape | Keep HTML `<ol>` / `<li>`; do not convert to plain Markdown lists |

## Inclusion (summary)

- **Include**: standalone notes / posts (`.md` / `.txt`), themed resource roundups
- **Skip by default**: HTML demos, exam papers, word lists, image-only folders, duplicate copies of the same body (unless the user asks)

## Maintenance

- Index format / ordering / bans → edit `SKILL.md`
- Root README intro copy → edit `references/readme-intro.md`, then sync root `README.md` (only when the user explicitly asks to change the intro)
- Full writing flow / images → see [blog-write](../blog-write/README.md)
