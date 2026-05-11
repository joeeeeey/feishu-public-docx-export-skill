# Feishu Docx Public Export Flow

This reference documents the public/guest docx pull pattern observed from Feishu web.

## URL Shape

Typical document URL:

```text
https://<tenant>.feishu.cn/docx/<doc_token>
```

The tenant host and token are both needed. The scripts also accept Lark-style hosts when the path contains `/docx/<token>`.

## Initial HTML

The public page may redirect through Feishu login/guest/trap pages before returning the docx SPA/SSR HTML. A cookie jar is required so the anonymous session survives redirects.

Successful SSR HTML contains a JavaScript assignment like:

```js
window.DATA = Object.assign({}, window.DATA, { clientVars: Object({ ... }) })
```

The object inside `Object(...)` is JSON-compatible and contains:

```text
data.block_map
data.block_sequence
data.cursor
data.has_more
data.next_cursors
data.meta_map
```

## Pagination Endpoint

The follow-up endpoint is:

```text
https://<tenant>.feishu.cn/space/api/docx/pages/client_vars
```

Query params:

```text
id=<doc_token>
mode=7
limit=239
cursor=<data.cursor from previous page>
```

Useful request headers:

```text
Accept: application/json, text/plain, */*
Referer: https://<tenant>.feishu.cn/docx/<doc_token>
User-Agent: normal desktop browser UA
```

The same cookie jar from the initial HTML request should be reused.

## Response Shape

Successful JSON response:

```json
{
  "code": 0,
  "message": "success or null",
  "data": {
    "block_map": {},
    "block_sequence": [],
    "has_more": true,
    "cursor": "..."
  }
}
```

Stop when `data.has_more` is false or there is no cursor.

## Block Conversion Notes

Important block fields:

```text
block.id
block.data.type
block.data.parent_id
block.data.children
block.data.text.initialAttributedTexts.text
```

Common types:

```text
page
text
heading1..heading6
bullet
ordered
divider
callout
table
table_cell
image
file
sheet
view
quote_container
isv
```

For robust ordering, walk from the root page block through `data.children` recursively instead of trusting dictionary order. Use `block_sequence` as a fallback/debug signal.

## Security Notes

Do not publish:

```text
raw/cookies.txt
raw/doc_page.html
copied browser curl commands
passport/session/sl_session values
ccm-meta values
```

Do not provide browser scripts that dump credentials. It is acceptable to provide scripts that report whether cookies are visible, with redacted previews only.
