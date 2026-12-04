# stat and doctor

Read this to measure CPU and memory of a process tree, or to check the monitor/DPI layout.

## `stat`: CPU and memory

`sight stat --pid N --duration ms [--interval ms] [--no-tree]`

- Samples the process and, unless `--no-tree`, all its child processes. `--interval` defaults to 500 ms; duration and interval must be > 0.
- `data`: `pid`, `exe`, `duration_ms`, `samples`, `logical_cores`, `cpu_core_pct` and `cpu_total_pct` (each `avg`, `p95`, `max`), `mem_mb` (`avg`, `p95`, `max`), `mem_measure`, `processes[]`.
- `cpu_core_pct`: 100 = one full core. `mem_mb` is **private bytes**, not the Task Manager number.
- Warning `target_exited` means the process ended during sampling; treat it as meaningful.
- For a leak check, run a long `--duration` while exercising the app and compare `mem_mb` over runs.

## `doctor`: environment

`sight doctor` lists `monitors[]` (`index`, `rect`, `dpi_scale`, `primary`). Run it on `INTERNAL`, or to understand a multi-monitor/DPI layout.

All commands accept `--pretty`.
