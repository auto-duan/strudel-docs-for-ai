# strudel-docs-for-ai

An **AI-coder-optimized** reference for Strudel syntax. The goal is not a human tutorial but a **retrieval source** for AI agents: self-contained, structured, high-density, verifiable, and easy to index — so an AI can write Strudel code more accurately.

## Design principles

1. **One concept/function per file (atomic)** — each chunk is self-contained so any single retrieved file carries the key info for that topic, with no cross-jumping needed.
2. **Uniform template** — every function file shares the exact same structure (see `_meta/TEMPLATE.md`) for reliable machine parsing.
3. **Examples first, from official sources** — examples are taken from official docs where possible and cite their source; no invented APIs.
4. **Explicit gotchas** — Strudel has many counter-intuitive points (mini-notation escaping, function chaining, sample naming) collected in `gotchas.md`.
5. **Correctness > coverage** — uncertain signatures/behavior are marked `status: needs-verification`; never fabricated.

## Correctness policy (important)

- All content follows the official docs and source.
- Canonical sources: official site <https://strudel.cc/> and official repo (now on Codeberg) <https://codeberg.org/uzu/strudel> (GitHub `tidalcycles/strudel` is now a mirror/archive).
- Every doc file declares `source:` in its frontmatter, pointing to the official page it was extracted from.
- Version anchoring: see `_meta/SOURCES.md` for fetch dates and package versions.

## Layout

```
strudel-docs-for-ai/
  llms.txt              # AI entry manifest: the map of the whole doc set; agents read this first
  index.json            # machine-readable function list (name/category/signature/aliases/source)
  cheatsheet.md         # high-density quick reference, fits in a context window
  gotchas.md            # common mistakes & counter-intuitive points
  mini-notation/        # the string DSL: [] <> * / ! @ , ~ ? | (3,8) etc.
  functions/
    structure/          # construction/combination: stack cat seq + pattern creation
    transform/          # time/pattern transforms: fast slow rev jux every off ...
    sound/              # timbre/effects: gain lpf room delay adsr pan ...
    sample/             # sample ops: chop slice striate begin end speed ...
    tonal/              # tonal: scale chord arp transpose voicing ...
    signal/             # signals/random: sine saw rand perlin irand ...
  patterns/             # complete runnable examples (composition showcases)
  _meta/
    TEMPLATE.md         # uniform function-file template
    SOURCES.md          # source page list + fetch dates + versions
```

## Usage (for an AI agent)

1. Read `llms.txt` first for the overview and navigation.
2. Before writing code, use `index.json` to confirm a function exists, its correct name and signature — avoid inventing APIs.
3. For details, read `functions/<category>/<name>.md` by category.
4. After writing, check `gotchas.md` to avoid pitfalls.
