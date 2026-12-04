# Baselines: catch changes that finish before `sight` starts

Read this when `shot`/`wait` with `--expect-change` / `--change` returns `TIMEOUT` with `changed:false` although the UI updated, or for any `--baseline` error or warning.

**Limit of `--expect-change` / `--change`.** The baseline is the first captured frame, which arrives about 0.3 s after `sight` starts. A change that finished before then is not seen, so `TIMEOUT` with `changed:false` can mean "already updated": take a plain `shot` and look, or use `--baseline`.

Take a shot *before* acting, act, then wait against that shot:

```
sight shot --hwnd H --out before.png
# act with your own tool
sight wait --hwnd H --baseline before.png --settle 300
```

The first frame is compared with the image, so an instant UI reaction still gives `changed:true` (`change_ms` is then about the first frame time, 300 ms or so). Without `--baseline` the same order gives a false `TIMEOUT` with `changed:false`.

- Must be the same target (the same window, or the same `--region`) and the same `--crop`. The window may have moved. If the window (or the `--crop` result) now has a different pixel size, that counts as a change: `changed:true` and warning `baseline_size_changed` (the sizes are in `data.baseline_size {w,h}` and `data.size {w,h}`), then `--settle` applies as usual, because a click often resizes or expands the window. If the new size puts the `--crop` outside the window, you get `INVALID_ARGS` (the hint gives the window size). Every shot writes a sidecar `<name>.sight.json` (target, crop, pixel size before scaling, saved size, format) that is checked; a different target kind (window vs region), a different `--crop`, a missing file or a foreign image without a sidecar is `INVALID_ARGS` with a hint, never a silent wrong comparison. A foreign image without a sidecar is assumed to be unscaled.
- Default JPEG shots and downscaled shots work: the live frame goes through the same resize and JPEG encode as `shot`, so equal pixels compare equal and no tolerance is needed. Exception: a scaled or JPEG baseline cannot be used for a `--region` (or popup screen capture) that spans several monitors; take that baseline as `.png` with `--max-edge 0`.
- Warnings: `baseline_size_changed`, `baseline_without_metadata`, `baseline_metadata_unreadable`, `baseline_metadata_not_written` (the shot could not write its sidecar).
