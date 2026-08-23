# Contributing to The Ray Peat Wiki

Christ is Lord. Thanks for helping build the best public resource on Ray Peat's work.

## The four ways to contribute

### 1. Write or improve an encyclopedia entry

The wiki lives in `knowledge-base/wiki/` — one Markdown file per entity
(`substances/aspirin.md`, `mechanisms/randle-cycle.md`, `conditions/hypothyroidism.md`...).

**Good contributions:**

- A missing substance, mechanism, or condition Peat discussed
- A missing counter-argument or data gap on an existing page (every concept
  page should have them — this is a wiki, not a shrine)
- Better citations: every claim traceable to a newsletter, book, interview,
  or email. Cite as `[[source-slug]]` in frontmatter and by name in prose.

**Standards:** plain English, mechanistic explanations over assertions, no
health advice presented as individualized medical guidance.

### 2. Add connections

The wiki is a graph, not a folder. `[[wikilinks]]` between pages ARE the
entity graph (raypeat.wiki renders it at /topics). If you notice aspirin
keeps showing up next to progesterone, add `[[aspirin]]` where it's relevant
and it appears in the graph.

### 3. Improve transcripts

`knowledge-base/transcripts/` holds speaker-labeled transcripts of ~250
interviews. Useful fixes: speaker mislabels, garbled technical terms
("pregnenolone" → not "pregnen alone"), section headers that make episodes
navigable. Fix in place, PR with the episode slug in the title.

### 4. Hunt sources

Find a Peat reference we're missing — an interview, a letter, an email
exchange? Open an issue with the link. Note: copyrighted originals
(newsletters, books) are indexed but never republished here; pointers are
still valuable.

## Mechanics

1. Fork, branch (`feat/aspirin-drug-interactions`), commit, PR.
2. One page or one fix per PR keeps review fast.
3. Frontmatter template is in the [README](README.md).
4. Maintainers review for accuracy against the source corpus. Confidence
   levels (`high | medium | low`) are honest, not decorative.

## What we don't accept

- Republished copyrighted Peat material (newsletters, books, articles)
- Health claims without a source
- AI-generated walls of text with fabricated citations — agent-assisted
  drafts are fine (this whole project is agent-assisted), but verify before
  you PR
