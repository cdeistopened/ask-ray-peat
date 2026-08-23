# The Ray Peat Wiki — open knowledge base

An open-source, LLM-readable encyclopedia of Ray Peat's bioenergetic framework:
**300+ interlinked articles** on substances, mechanisms, concepts, conditions, and
protocols, plus a **searchable archive of 250+ interview transcripts**.

Live at [raypeat.wiki](https://raypeat.wiki) · Ask Dr. Peat answers questions over
the full corpus with citations back to these sources.

## Why this repo exists

Everything here is plain Markdown with YAML frontmatter. That's deliberate:

- **Humans can read and edit it** in any editor, or in Obsidian.
- **LLMs can use it directly.** Clone it and point your agent (Claude Code,
  Cursor, OpenCode...) at the folder — the frontmatter (`title`, `tldr`,
  `category`, `tags`, `sources`) is designed for retrieval.
- **Git is the contribution mechanism.** Add an entry, fix a connection,
  improve a transcript — open a pull request.

## What's inside

| Folder | Contents |
|---|---|
| `knowledge-base/wiki/` | The encyclopedia: substances, concepts, conditions, mechanisms, people, protocols |
| `knowledge-base/transcripts/` | Polished, speaker-labeled interview transcripts (13 shows, ~200 hours) |

**Deliberately not included:** Raymond Peat's copyrighted newsletters, articles,
books, and email exchanges. The wiki synthesizes from them; the originals live
off-site ([raypeat.com](http://raypeat.com), [raypeatemails.com](https://raypeatemails.com)).
Email answers on raypeat.wiki cite and link the original sources directly.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Short version:

1. Fork / clone
2. Edit or add a Markdown page (frontmatter template below)
3. Open a pull request

```yaml
---
title: "Page Title"
tldr: "One to two sentence TLDR"
category: substance | mechanism | concept | condition | person | protocol
tags: [thyroid, pufa]
sources: ["[[source-slug]]"]
confidence: high | medium | low
---
```

Every claim should be traceable to something Peat actually said or wrote.
Counter-arguments and data gaps are welcome — this is a wiki, not a shrine.

## Using this with Claude Code or any agent

```bash
git clone https://github.com/cdeistopened/raypeat-wiki.git
cd raypeat-wiki
```

Then ask your agent questions about the folder. `CLAUDE.md` at the root gives
agents the lay of the land.
