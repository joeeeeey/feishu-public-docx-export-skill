---
name: feishu-public-docx-export
description: Export publicly accessible Feishu/Lark docx articles into raw JSON and split Markdown pages. Use this skill whenever the user shares a Feishu docx URL, asks to pull a public Feishu article, convert Feishu docs to Markdown, create a Markdown folder from Feishu, or publish a public Feishu article as a static site. This skill is only for documents that are public or guest-accessible; do not use it to bypass authentication or extract reusable login cookies/tokens.
---

# Feishu Public Docx Export

Use this skill to export a public or guest-accessible Feishu/Lark `docx` document into:

- raw Feishu `client_vars` JSON pages
- merged block JSON
- split Markdown pages suitable for GitHub Pages or another static host

The bundled scripts know the observed Feishu docx flow:

1. Open the `docx/<token>` page with a cookie jar.
2. Let Feishu issue an anonymous/guest session if the share permits it.
3. Extract the SSR-injected `window.DATA.clientVars` object from the HTML.
4. Follow `data.cursor` through `/space/api/docx/pages/client_vars`.
5. Merge `block_map` and `block_sequence`.
6. Convert the block tree into Markdown pages.

## Safety Boundary

Only work with documents the user is authorized to access and that can be opened through public/guest access. Do not ask the user to paste full cookies, `passport_app_access_token`, `sl_session`, `ccm-meta`, `Authorization`, or copied browser cURL commands containing credentials.

If authentication is required, stop and ask the user to export from Feishu directly, make the document shareable, or provide a sanitized raw JSON artifact. Do not provide scripts that dump login cookies/tokens from the browser.

## Quick Workflow

From a workspace where output should be created:

```bash
python3 /path/to/skill/scripts/pull_feishu_docx.py \
  'https://example.feishu.cn/docx/<doc_token>' \
  --out raw

python3 /path/to/skill/scripts/feishu_to_markdown.py \
  --raw raw/merged_blocks.json \
  --docs docs
```

Expected output:

```text
raw/
  page_000.json
  page_001.json
  ...
  merged_blocks.json
  cookies.txt       # ignored/private, do not publish
  doc_page.html     # ignored/private, do not publish
docs/
  index.md
  README.md
  pages/*.md
```

If creating a public repo or static site, add at least:

```gitignore
raw/cookies.txt
raw/doc_page.html
.DS_Store
```

## Script Selection

- Use `scripts/pull_feishu_docx.py` for network pull and raw JSON generation.
- Use `scripts/feishu_to_markdown.py` for Markdown conversion and page splitting.
- Read `references/feishu-docx-flow.md` only if you need to debug Feishu response structure or explain how the endpoint works.

## Troubleshooting

- `Login Required` or no SSR `clientVars`: the document is not guest-accessible from the current environment. Ask for a public share setting or a direct export.
- `marker not found`: Feishu changed the SSR template or returned a login/trap page. Inspect `raw/doc_page.html` locally without publishing it.
- Page count too low: check `data.has_more`, `data.cursor`, and whether the pull stopped with a non-zero response code.
- Large pages: rerun the Markdown converter with a smaller split threshold:

```bash
python3 scripts/feishu_to_markdown.py --raw raw/merged_blocks.json --docs docs --max-lines 180
```

## Publishing Notes

For GitHub Pages:

1. Commit `docs/`, `raw/page_*.json`, `raw/merged_blocks.json`, scripts, and skill files as appropriate.
2. Do not commit `raw/cookies.txt` or `raw/doc_page.html`.
3. Enable Pages from the default branch `/docs` folder.

Remember that GitHub Pages for a public repo is public. Confirm with the user before making a repository public.
