<p align="center">
  <a href="../../releases"><img alt="Release" src="https://img.shields.io/github/v/release/sao-coding/sightline?include_prereleases"></a>
  <a href="../../actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/sao-coding/sightline/ci.yml?branch=main&label=CI"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4">
  <a href="LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-blue"></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>简体中文</b> · <a href="README.zh-TW.md">繁體中文</a></p>

# sightline

让 Windows 上的 AI 编程智能体有眼睛、也有秒表。单个小型可执行文件，命令是 `sight`。

sightline 能找出窗口、被挡住也照样截图、等画面先变化再稳定才出图，并告诉智能体图像像素要怎么换算成屏幕、窗口和客户区坐标；也能测量整棵进程树的 CPU 与内存。它**只看、只量**：从不点击、不输入、不移动鼠标。操作交给智能体自己的工具，sightline 负责确认结果。

[安装](#安装) • [快速开始](#快速开始) • [为什么](#为什么需要它) • [配合智能体](#配合-ai-智能体使用) • [参考文档](docs/REFERENCE.zh-CN.md) • [常见问题](#常见问题)

```
sight list --exe notepad                  # 哪个窗口？
sight shot --hwnd 15603054 --settle 300   # 等画面稳定后长什么样？
sight wait --hwnd 15603054 --change --settle 300   # 我点完之后，UI 变了并稳定了吗？
sight stat --pid 19668 --duration 2000    # 用了多少 CPU 和内存？
```

## 安装

**PowerShell 一行安装：**

```powershell
irm https://raw.githubusercontent.com/sao-coding/sightline/main/install.ps1 | iex
```

打开**新的终端**，然后运行 `sight doctor`。

<details>
<summary>指定版本、修改安装目录、卸载</summary>

默认目录是 `%LOCALAPPDATA%\Programs\sight`，脚本会把它加入用户 `PATH`。

```powershell
# 指定版本
$env:SIGHT_VERSION = "0.3.0"; irm https://raw.githubusercontent.com/sao-coding/sightline/main/install.ps1 | iex
# 安装到别的目录
$env:SIGHT_INSTALL_DIR = 'D:\tools\sight'; irm https://raw.githubusercontent.com/sao-coding/sightline/main/install.ps1 | iex
# 卸载
$env:SIGHT_UNINSTALL = 1; irm https://raw.githubusercontent.com/sao-coding/sightline/main/install.ps1 | iex
```

脚本会用每个版本附带的 `sight.exe.sha256` 校验下载内容。

</details>

<details>
<summary>手动安装</summary>

1. 从 [Releases](../../releases) 下载 `sight.exe`（`sight-windows-x64.zip` 另含文档和 skill），放进某个文件夹，例如 `C:\tools\sight`。
2. 把该文件夹加入 `PATH`：设置 → 系统 → 关于 → 高级系统设置 → 环境变量 → `Path` → 新建。
3. 重新打开终端（以及智能体）。智能体必须能在它的 `PATH` 中找到 `sight`。

</details>

<details>
<summary>从源码构建</summary>

需要 Windows 10/11 和 Rust 工具链。

```powershell
cargo build --release     # 可执行文件在 target\release\sight.exe
cargo test
# 或直接从 GitHub 安装到 ~/.cargo/bin
cargo install --git https://github.com/sao-coding/sightline --locked
```

</details>

<details>
<summary>其他安装方式</summary>

Scoop（本仓库就是 bucket）：

```powershell
scoop bucket add sightline https://github.com/sao-coding/sightline
scoop install sightline/sight
```

winget：首次提交通过后提供。

Cargo，直接从 GitHub 安装：

```powershell
cargo install --git https://github.com/sao-coding/sightline --locked
```

Claude Code 插件。它只安装 skill，`sight.exe` 请用其他方式安装：

```
claude plugin marketplace add sao-coding/sightline
claude plugin install sightline@sightline
```

或在 Claude Code 2.1.275 及以上版本内一步完成：

```
/plugin install sightline --marketplace sao-coding/sightline
```

</details>

## 快速开始

```
sight doctor                              # 显示器与 DPI
sight list --exe notepad                  # 找出目标窗口
sight shot --hwnd 15603054 --settle 300   # 等画面稳定后截图
```

智能体循环中的一轮：

1. **找到目标。**

   ```
   > sight list --exe notepad
   {"v":1,"ok":true,"data":{"count":1,"windows":[{"hwnd":15603054,"pid":19668,"exe":"Notepad.exe","title":"未命名 - 記事本","rect":{"x":3010,"y":362,"w":1178,"h":637},"monitor":1,"dpi_scale":1.0,"monitor_dpi_scale":1.0,"minimized":false}]},"warnings":[]}
   ```

2. **看。** 用智能体的看图工具打开 `data.path`。

   ```
   > sight shot --hwnd 15603054 --settle 300 --max-edge 0
   {"v":1,"ok":true,"data":{"path":"C:\\Users\\me\\AppData\\Local\\Temp\\sightline\\shot-20261123-214402-405.jpg","image":{"w":1178,"h":637},"est_tokens":1001,"maps_to":{"space":"screen_physical","x":3010,"y":362,"w":1178,"h":637},"scale":1.0,"dpi_scale":1.0,"monitor_dpi_scale":1.0,"formula":"screen_x = 3010 + px / 1.0; screen_y = 362 + py / 1.0","settled":true,"elapsed_ms":945,"popups":[]},"warnings":[]}
   ```

3. **操作。** 用智能体自己的输入工具，按下面的公式算出坐标后点击或输入。
4. **等 UI 就绪**，再去看。外部点击刚发生时，UI 可能还没开始变，单用 `--settle` 会返回旧画面。`--expect-change`（或 `wait --change`）先等像素与基准画面出现差异，再等稳定，两个阶段共用 `--timeout`：

   ```
   > sight wait --hwnd 15603054 --change --settle 300
   {"v":1,"ok":true,"data":{"changed":true,"change_ms":326,"settled":true,"elapsed_ms":492},"warnings":[]}
   > sight shot --hwnd 15603054 --expect-change --settle 300     # 同样的等待，之后保存图片
   ```

   若超时前没有任何变化，`shot` 仍会保存最新一帧，两个命令都以 `TIMEOUT`（退出码 5）失败，并带 `data.changed:false`。闪烁光标之类的微小噪声不算变化：需要至少 `--min-change-px` 个像素不同（默认 16）。基准是捕获到的第一帧，它在 `sight` 启动后约 0.3 秒才到达，所以在那之前已完成的变化不会被看到（`TIMEOUT` 且 `changed:false`：用普通 `shot` 看一眼）。

   **瞬时反应：`--baseline`。** 在操作*之前*先截一张图，再拿它当基准来等，这样即使变化在 `sight` 启动之前就已完成，也能检测到：

   ```
   > sight shot --hwnd 15603054 --out before.png
   # 用你自己的工具操作；UI 瞬间就变了
   > sight wait --hwnd 15603054 --baseline before.png --settle 300
   {"v":1,"ok":true,"data":{"changed":true,"change_ms":318,"settled":true,"elapsed_ms":502},"warnings":[]}
   ```

   同样的顺序，用 `wait --change` 而不带 `--baseline`，会得到假的 `TIMEOUT`。每张截图都会写一个旁置文件 `before.sight.json`；来自别的目标类型（窗口 vs 区域）、`--crop` 不同的基准会返回 `INVALID_ARGS`，绝不会悄悄做错误的比较。窗口自基准图之后被调整或展开了大小，则算作变化（`changed:true`，并带警告 `baseline_size_changed`）。

5. **再验证。** 再跑一次同样的 `shot` 做对比。要看性能，就在程序干活时跑 `stat`：

   ```
   > sight stat --pid 17400 --duration 2000
   {"v":1,"ok":true,"data":{"pid":17400,"exe":"powershell.exe","duration_ms":2038,"samples":4,"logical_cores":16,"cpu_core_pct":{"avg":100.42,"p95":104.98,"max":104.98},"cpu_total_pct":{"avg":6.28,"p95":6.56,"max":6.56},"mem_mb":{"avg":52.87,"p95":52.87,"max":52.87},"mem_measure":"private_bytes: ...","processes":[...]},"warnings":[]}
   ```

   这是一个 PowerShell 死循环：吃满一个核（`cpu_core_pct` ≈ 100），占 16 核的约 6.3%（`cpu_total_pct`）。

### 录制 GIF

`sight rec` 把窗口或屏幕区域录下来，用于 README 演示和测试证据。它会一直阻塞到录完，所以请在你操作的同时让它在后台运行：

```powershell
$job = Start-Job { sight rec --hwnd 123456 --duration 10000 --until-settled 500 --keyframes 3 --out C:\tmp\demo.gif }
Start-Sleep -Milliseconds 700                       # capture needs ~0.3 s to start
# ... act with your own tool (click, type) ...
$rec = Receive-Job $job -Wait -AutoRemoveJob | ConvertFrom-Json   # data.path, data.keyframes[].path
```

`--keyframes 3` 还会保存 PNG 静帧，智能体不用解码 GIF 就能检查录像。捕获来源、弹出窗口与遮挡见[参考文档的 `rec`](docs/REFERENCE.zh-CN.md#rec)。

### 坐标：选与你的输入工具一致的原点

对窗口截图，`shot` 会为每种原点各给一条公式，其中 `px, py` 是保存图片里的像素：

| 字段 | 原点 | 适用于 |
|---|---|---|
| `formula` | 屏幕（虚拟桌面），物理像素 | 按绝对屏幕坐标点击的工具 |
| `formula_window` | 窗口 DWM 边框的左上角 | 相对窗口取坐标的工具；与 `--crop` 同一原点 |
| `formula_client` | 客户区左上角（标题栏之下） | 相对客户区取坐标的工具 |

`--crop x,y,w,h` 相对窗口，所以无论窗口在哪里，选中的都是窗口的同一部分。算例见[坐标与 DPI](docs/REFERENCE.zh-CN.md#坐标与-dpi)。

## 命令

| 命令 | 回答的问题 | 关键好处 |
|---|---|---|
| `list` | 有哪些窗口？该对准哪个 PID / HWND？ | 不用写死 PID 或标题；给出位置、所在显示器、DPI、是否最小化 |
| `shot` | 这个窗口现在长什么样？ | 被遮挡也能截，带上弹出菜单，等变化再等稳定，相对窗口的 `--crop`，多种坐标公式 |
| `wait` | 我操作之后，UI 变了并稳定了吗？ | 与 `shot` 相同的等待逻辑，但不出图；返回 `changed`、`change_ms`、`settled` |
| `rec` | 把发生的事录成动图给我看 | 窗口、裁剪区或屏幕区域录成 GIF；合并相同的帧；支持 `--until-settled`、`--keyframes` 静帧 |
| `stat` | 这个程序一段时间内占多少 CPU 和内存？ | 统计整棵进程树（Electron、浏览器、游戏），avg/p95/max，按私有字节计，共享页不会重复计算 |
| `doctor` | 这台机器有几台显示器、各自缩放多少？ | 结果不对劲时先跑它 |

## 为什么需要它

让 Windows 上的智能体“看一下对话框显示得对不对”，它多半会临时写一段 PowerShell：`Start-Sleep 3`、`CopyFromScreen`、写死的 PID。sightline 就是用来取代这些。

| 现在的脚本 | 问题 | sightline 的做法 |
|---|---|---|
| `Start-Sleep 3` | 等短了不稳定，等长了浪费时间 | `--settle 300` 等到像素不再变化；有超时，没稳定就如实返回 `settled:false` |
| 点击后 `Start-Sleep 0.5` | UI 可能还没开始变，单用 settle 会返回旧画面 | `--expect-change` 先等像素与基准画面出现差异，再等稳定 |
| `CopyFromScreen` | 叠在上面的其他窗口也被截进去 | `shot --hwnd` 直接截目标窗口，被遮挡也没关系 |
| 窗口截图 API | 右键菜单是独立的顶层窗口，会被漏掉 | 自动识别并带上该程序自己的弹出菜单 |
| 模型自动缩放图片 | 图上的位置对不上屏幕 | 每张图都附带从图片像素到屏幕像素的 `formula` |
| 手工 `Crop`、先把窗口移到固定位置 | 窗口在别处就失效 | `--crop x,y,w,h` 相对窗口、与窗口位置无关；`formula_window`、`formula_client` 把像素换算到窗口和客户区坐标 |
| DPI 缩放 | 150% 缩放下手算坐标全错 | 以 Per-Monitor DPI 感知运行，并给出 `dpi_scale` 和 `monitor_dpi_scale` |
| `Get-Process` | 只看一个进程，PID 还是写死的 | `list` 找 PID；`stat` 统计整棵进程树，给出 avg/p95/max |
| 自由格式的文本输出 | 智能体只能读字猜哪里出错 | 一行 JSON、固定的错误码，`hint` 直接说下一步该做什么 |

图像写成文件，只返回**路径**，不返回 base64，所以一张截图只花一次读文件，而不是几千个 token。

**节省 token。** 图片 token 约等于 宽 × 高 / 750，与文件格式和文件大小无关；`shot` 会返回 `est_tokens`，`rec` 的每个 keyframe 也有。`--max-edge` 默认 1024。用 `--crop` 只截你关心的区域；只有需要看清小字时才用 `--max-edge 0` 或更大的值；用 `wait`（不产生图片，0 图片 token）确认界面已就绪。JPEG 还是 PNG 不影响 token 成本。

## 配合 AI 智能体使用

智能体需要两样东西：`PATH` 上的 `sight.exe`（见[安装](#安装)）和 Agent Skill。下面的 skill 渠道（`skills` CLI、Claude Code 插件、手动复制文件夹）都只安装 skill，不会安装 `sight.exe`。如果找不到 `sight`，skill 会要求智能体先征得你同意，再帮你安装。

用 [`skills`](https://github.com/vercel-labs/skills) CLI 安装 Agent Skill（需要 Node.js 22.20+）：

```
npx skills add sao-coding/sightline -g
```

它会安装到 `~/.claude/skills`（Claude Code）以及其他受支持的智能体。去掉 `-g` 则安装到当前项目。智能体只在需要时才加载这个 skill。

<details>
<summary>手动复制文件夹</summary>

`skills\sightline` 文件夹在本仓库和 `sight-windows-x64.zip` 里都有。Claude Code：

```
xcopy /E /I skills\sightline %USERPROFILE%\.claude\skills\sightline
```

其他智能体请把同一个文件夹放进它的 skills 目录，或在它的说明中指向 `skills/sightline/SKILL.md`。

</details>

记得让 `sight` 在智能体的 `PATH` 里（见[安装](#安装)）。

## 参考文档

每个命令的完整参数与输出字段、坐标与 DPI 规则、弹出菜单处理、输出约定与错误码，请见 **[docs/REFERENCE.zh-CN.md](docs/REFERENCE.zh-CN.md)**。

## 常见问题

**支持哪些 Windows 版本？** Windows 10 和 11。

**数据会离开我的电脑吗？** 不会。没有任何网络代码，图像只存在本地文件里。

**为什么 `stat` 的数字和任务管理器不一样？** 内存统计的是*私有字节*（提交内存），不是任务管理器里的“专用工作集”。

## 限制 / 尚未验证

- `--expect-change` / `wait --change` 以捕获到的第一帧（`sight` 启动后约 0.3 秒）为基准，在那之前已完成的变化检测不到；这种情况请用 `--baseline`。
- 窗口公式与 `--crop` 只在 100% DPI 的显示器上验证过；它们只是物理像素的加减运算，但没有在 125%、150% 下测试过。
- `WINDOW_PROTECTED` 尚未在真正禁止截图的窗口上测试过。
- 经典 Win32 `#32768` 菜单尚未测试，对它们的弹出窗口回退尚未验证。
- PID 复用检测依赖精度为 1 秒的进程启动时间（`start_unix_s`），同一秒内被复用的 PID 检测不到。

## 许可证

[AGPL-3.0](LICENSE)。
