# Sources

All content follows official sources. This table records the official pages each category was extracted from, plus fetch dates.

- **Official site**: https://strudel.cc/
- **Official repo (canonical source, migrated)**: https://codeberg.org/uzu/strudel
- **GitHub mirror/archive**: https://github.com/tidalcycles/strudel (MOVED TO CODEBERG)
- **Initial fetch date**: 2026-06-23

## Package structure (npm, opt-in modules)

Minimal setup to make sound: `@strudel/core` + `@strudel/webaudio`; add `@strudel/mini` (concise mini-notation) + `@strudel/transpiler` (shorthand user code); add `@strudel/tonal` (scale/chord).

Full package list: `@strudel/codemirror`, `@strudel/core`, `@strudel/csound`, `@strudel/draw`, `@strudel/gamepad`, `@strudel/hydra`, `@strudel/midi`, `@strudel/mini`, `@strudel/motion`, `@strudel/mqtt`, `@strudel/osc`, `@strudel/reference`, `@strudel/repl`, `@strudel/sampler`, `@strudel/serial`, `@strudel/soundfonts`, `superdough` (audio engine), `@strudel/tonal`, `@strudel/transpiler`, `@strudel/web`, `@strudel/webaudio`, `@strudel/xen`.

## Official page mapping

| Category | Official page(s) |
|---|---|
| mini-notation | https://strudel.cc/learn/mini-notation/ |
| structure (pattern creation/combination) | https://strudel.cc/learn/factories/ , https://strudel.cc/functions/intro/ , https://strudel.cc/learn/stepwise/ |
| transform (time modifiers) | https://strudel.cc/learn/time-modifiers/ |
| transform (conditional modifiers) | https://strudel.cc/learn/conditional-modifiers/ |
| transform (accumulation) | https://strudel.cc/learn/accumulation/ |
| signal (signals / LFO / random) | https://strudel.cc/learn/signals/ , https://strudel.cc/learn/lfo/ , https://strudel.cc/learn/random-modifiers/ |
| sound (effects / control params) | https://strudel.cc/learn/effects/ , https://strudel.cc/functions/value-modifiers/ |
| sound (synths) | https://strudel.cc/learn/synths/ |
| sample (samples) | https://strudel.cc/learn/samples/ |
| tonal (tonal / voicings) | https://strudel.cc/learn/tonal/ , https://strudel.cc/understand/voicings/ |

## To verify
- Exact signatures should be cross-checked against the `@strudel/reference` package or the official API reference.
- Entries marked `status: needs-verification` need confirmation in the REPL or source before being changed to `verified`.
