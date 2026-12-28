---
default: patch
---

#### sight.exe runs on a clean Windows

- `sight.exe` now links the C runtime statically, so it no longer needs the Visual C++ Redistributable (`vcruntime140.dll`). Before, it failed to start on a clean Windows with exit code `0xC0000135`.
