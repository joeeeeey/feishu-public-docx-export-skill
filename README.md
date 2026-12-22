# Feishu Public Docx Export Skill

Codex skill for exporting public or guest-accessible Feishu/Lark `docx` articles into raw JSON and split Markdown pages.

Repository root is the skill directory. The required entry point is [`SKILL.md`](SKILL.md).

## Quick use

```bash
python3 scripts/pull_feishu_docx.py 'https://tenant.feishu.cn/docx/<token>' --out raw
python3 scripts/feishu_to_markdown.py --raw raw/merged_blocks.json --docs docs
```

Do not commit `raw/cookies.txt` or `raw/doc_page.html`.

## License

This project is licensed under MITNC-1.0 (MIT + NO CLAUDE). See [LICENSE](LICENSE).
