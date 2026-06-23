# Function File Template

Every `functions/<category>/<name>.md` MUST follow this exact structure. AI parsing relies on structural consistency — do not reorder or rename fields.

```markdown
---
name: <function name, e.g. jux>
category: <structure|transform|sound|sample|tonal|signal>
signature: "<e.g. jux(f: Pattern => Pattern): Pattern>"
aliases: [<alternate names, empty array if none>]
tags: [<retrieval tags, e.g. stereo, transform>]
related: [<related function names, forms a knowledge graph>]
source: <exact official page URL this was extracted from>
status: <verified | needs-verification>
---

<One-sentence description of what it does.>

## Parameters
- `<param>` (<type>) — <description>

## Returns
<Pattern or concrete type> — <meaning>

## Examples
```js
// from official docs / verified in REPL
s("bd hh sd hh").jux(rev)
// comment explaining the audible effect
```

## Gotchas
- <counter-intuitive points, common mistakes, differences from similar functions>

## See also
- `<fn>` — <one-line relation/difference>
```

## Field notes

- **signature**: TypeScript-style pseudo-signature showing param types and return. Most Strudel functions work both as top-level `fast(2, pat)` and as a method `pat.fast(2)`. Prefer the method/chained form in examples (AI uses it more often).
- **status**: `verified` = signature and example taken from official docs/source and cross-checked; `needs-verification` = not yet confirmed against an official page. ALWAYS prefer marking `needs-verification` over fabricating.
- **source**: required, pointing to the specific official page URL.
- **Examples**: prefer verbatim official examples; if rewritten, ensure they conform to the official API. Never invent functions or parameters not shown in the source.
```
