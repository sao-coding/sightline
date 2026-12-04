---
default: major
---

#### `shot --max-edge` now defaults to 1024; `est_tokens` added

- The default long edge of `shot` images dropped from 1568 to 1024 px, so default screenshots are smaller (fewer image tokens, but small text may need `--max-edge 0` or a larger value, or `--crop`). The `rec` default (800) is unchanged.
- `shot` has a new `data.est_tokens` = ceil(w*h/750) of the saved image, and each `rec` `keyframes` entry has it too (the GIF does not).
- Docs gain a short "Saving tokens" note.
