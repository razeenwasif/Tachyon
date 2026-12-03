<div align="center">

<img src="assets/icon/tachyon.svg" width="96" alt="Tachyon icon" />

# Tachyon

**A GPU-accelerated terminal, persistent multi-host multiplexer, and AI/ML command center — built in Rust with native Metal, Direct3D 11, and SwiftUI.**

[![macOS](https://img.shields.io/badge/macOS-Apple_Silicon_%C2%B7_Metal_%2B_Liquid_Glass-000000?style=flat-square&logo=apple&logoColor=white)](#macos-apple-silicon)
[![Windows](https://img.shields.io/badge/Windows-Direct3D_11_%2B_DirectWrite_%2B_ConPTY-0078D4?style=flat-square&logo=windows&logoColor=white)](#windows-native--wsl-cross-build)
[![iOS](https://img.shields.io/badge/iOS-SwiftUI_Companion-4BC3F7?style=flat-square&logo=apple&logoColor=white)](#tachyon-for-iphone)
[![Rust](https://img.shields.io/badge/Rust-1.85%2B_%C2%B7_Zero_Runtime-DEA584?style=flat-square&logo=rust&logoColor=white)](Cargo.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-34D399?style=flat-square)](LICENSE)

[Why Tachyon](#why-tachyon) · [Benchmarks](#measured-performance--benchmarks) · [Comparison](#how-tachyon-compares) · [Key Features](#key-features) · [Multi-Host Mux v2](#persistent-multi-host-multiplexer-mux-v2) · [iOS App](#tachyon-for-iphone) · [Quick Start](#quick-start) · [Keybindings](#keybindings) · [Configuration](#configuration--debugging)

</div>

---

Tachyon is a zero-runtime-dependency terminal built in Rust directly against each platform's native graphics and console stack — **AppKit, Metal, and Core Text** on Apple silicon, and **Direct3D 11, DirectWrite, DirectComposition, and ConPTY** on Windows — paired with a **~1.1 MB** headless multi-host multiplexer daemon (`Mux v2`) across macOS, Linux, and Windows and a native **SwiftUI iPhone companion app**. Designed for systems engineers, ML/AI practitioners, and multi-machine workflows, it combines raw SIMD parsing speed with persistent sessions, time-travel screen rewind, unified GPU memory receipts, live training charts, and an `OSC 7501` Mission Control inbox for AI coding agents.

---

## Why Tachyon

- **SIMD-Accelerated GPU Core (`14–19 GiB/s` scanner, `0.0%` idle CPU):** A NEON/AVX2 ground-state scanner in front of [`vte`](https://docs.rs/vte) consumes printable runs 32 bytes at a time, backed by 16-byte cache-resident cells, 3 vertex-buffer-free draw calls per frame, 64 KiB shared-block packed scrollback (`~13 MiB` for `100,000` lines), and Core Animation cursor blinking with zero idle wake-ups.
- **Persistent Multi-Host Multiplexer (`Mux v2`):** A unified `Host → Session → Window → Block` daemon over a 9-byte binary framed protocol with LZ4-compressed `Term::to_vt()` snapshots. Shells survive app quits, crashes, and updates locally and across remote macOS, Linux, and Windows hosts over SSH or Tailscale TCP — managed from a collapsible Liquid Glass sidebar (`⌘B`), CLI, or reusable JSON workspace templates.
- **Time-Travel Rewind & Cell Provenance (`⌘[` / `⌘]`):** Continuously records screen history — including full-screen alternate-screen TUIs (`vim`, `htop`, `nvtop`, agent UIs) that scrollback never retains — so you can scrub back in time (`~4 ms` in-RAM / `~16 ms` on-disk LZ4) and `⌥`-click any cell to inspect the exact byte stream and timestamp that wrote it, locally or on remote hosts.
- **Built for AI Coding Agents (`OSC 7501` Mission Control):** A floating `⌘⇧A` Liquid Glass inbox aggregates Claude Code, Antigravity, Codex, OpenCode, and Pi across every connected host by urgency (`blocked`, `error`, `working`, `done`), with one-click pane jumping, background macOS notifications, and `tachyon skill setup` lifecycle hooks.
- **First-Class ML, Systems & HPC Ergonomics:** Automatic per-command **receipts** (wall time, CPU time, P-core share, energy in Joules, and unified Apple silicon GPU/MPS/MLX memory footprint), live **metric lens** sparklines and Dock progress bars, multi-run **training charts** (`⌥⌘C`), gutter **rerun diffs**, and background **cluster/Slurm job tabs** (`⌘J`).
- **Native macOS Liquid Glass, Windows Mica/Acrylic & iPhone App:** Edge-to-edge or standard macOS chrome, `NSGlassEffectView` Liquid Glass, notch-aware full-screen (`⌥⌘F`), global drop-down quick terminal (`⌃\``), VoiceOver (`AXTextArea`), Windows 11 Acrylic/Mica + AUMID taskbar pinning, and a zero-dependency Swift 6 iPhone client over Tailscale TCP with QR pairing.

---

## Measured Performance & Benchmarks

All throughput and memory figures are measured directly via `cargo test --release --test throughput -- --ignored --nocapture` and `tests/scrollback_memory.rs` — nothing is extrapolated.

### Parser & Terminal Throughput

| Workload | Apple M2 Pro (NEON) | Ryzen 7 7800X3D (Win32 AVX2) | Ryzen 7 7800X3D (WSL2 AVX2) |
| --- | ---: | ---: | ---: |
| **Plain ASCII** | `657–662 MiB/s` | `482 MiB/s` | `738 MiB/s` |
| **Build log (SGR colour every 7 lines)** | `291–296 MiB/s` | `272 MiB/s` | `380 MiB/s` |
| **TUI full redraw (escape-heavy)** | `244–247 MiB/s` | `207 MiB/s` | `299 MiB/s` |
| **SIMD ground-state scanner (isolated)** | `13.8–14.2 GiB/s` | `~19 GiB/s` *(6.6–7.2× vs per-byte)* | `~19 GiB/s` *(9.0× vs per-byte)* |

### Latency, Memory, Search, Rewind & Footprint

| Metric | Measured Result | Notes / Mechanism |
| --- | --- | --- |
| **100,000-line scrollback memory (build log)** | `~13 MiB` (`128–140 B/line`) | `79 B/line` for short lines; down from `~420 MiB` peak RSS via packed rows + 64 KiB shared blocks |
| **Full 100,000-line scrollback search (`⌘F`)** | `12–18 ms` | Plain-text and regex search directly over packed bytes (crosses soft wraps) |
| **Keystroke-to-glass latency (120 Hz ProMotion)** | `23.0–25.0 ms` median | Down from `33.0–35.0 ms` via `render.low_latency` (Tachyon `< 1 ms`, frame wait `1–2 ms`, compositor `17–18 ms`) |
| **In-app `256 MB` `cat` throughput** | `145–165 MiB/s` | `4–12%` delta through persistent session host (was `125–140 MiB/s` pre-present optimization) |
| **Session host keystroke echo** | `6–11 µs` | Versus `2–4 µs` straight PTY; E-core parsing keeps UI detached and responsive |
| **Time-Travel Rewind seek (`⌘[` / `⌘]`)** | `~4 ms` RAM / `~16 ms` disk | `32 MiB` in-RAM ring + `512 MiB` LZ4-compressed 8 MiB segments; `1–4%` recording overhead |
| **Idle CPU usage** | `0.0%` | Paused display link + Core Animation cursor blink (zero wake-ups while idle) |
| **Release binary footprint** | `~740 KB` (Windows) / `~1.1 MB` (headless CLI/server) | `29` crates on Windows; `--no-default-features` headless Mux v2 binary |

### Why It's Fast

- **SIMD fast path before `vte`:** NEON (two 16-byte vectors/step with `vminvq`) and AVX2 (`32` bytes/step) scan printable ASCII runs so the VT state machine only wakes for escape sequences.
- **16-byte compile-time-asserted cells:** Four cells per 64-byte cache line — a `200×50` viewport fits in `160 KB`, staying L2-resident.
- **Packed scrollback in 64 KiB shared blocks:** Rows leaving the active screen pack into 1 byte/ASCII char + 14-byte style runs (narrowed via NEON `vld4q_u32`) inside shared arenas.
- **Three vertex-buffer-free draw calls:** Instanced background runs (blank cells skipped), glyphs from a shelf-packed atlas, and cursor/selection — paced by a demand-driven display link or DXGI waitable frame latency object.

See [docs/RESEARCH.md](docs/RESEARCH.md) and [docs/NEXT.md](docs/NEXT.md) for the full performance engineering notes, rejected designs, and profiling data.

---

## How Tachyon Compares

| Capability | **Tachyon** | Ghostty | WezTerm | Alacritty | iTerm2 |
| --- | --- | --- | --- | --- | --- |
| **Native GPU backends (macOS & Windows)** | Metal + Direct3D 11 | Metal + OpenGL (no native Windows GUI) | wgpu / OpenGL | OpenGL / wgpu | Metal (macOS only) |
| **Built-in multi-host multiplexer & persistence** | Native `Mux v2` (SSH bridge + Tailscale TCP, macOS/Linux/Win) | — | SSH / TLS mux domains | — | `tmux -CC` integration |
| **Native iPhone companion app** | SwiftUI (`Mux v2` over Tailscale TCP + QR pairing) | — | — | — | — |
| **Time-travel Rewind (incl. alt-screen) & cell provenance** | `⌘[` / `⌘]` + `⌥`-click byte provenance (local & remote) | — | — | — | — |
| **AI coding-agent Mission Control (`OSC 7501`)** | `⌘⇧A` cross-host urgency inbox + hooks | — | — | — | — |
| **Per-command receipts (CPU, P-core, Joules, GPU RAM)** | `kqueue` + `proc_pid_rusage` incl. MPS/MLX memory | — | — | — | Shell integration badges |
| **ML metric lens, training charts & rerun diffs** | Live sparklines, `⌥⌘C` multi-run plots, gutter diff | — | — | — | — |
| **Inline image protocols** | iTerm2 (`OSC 1337`), Kitty (`APC G`), Sixel (`DCS q`) | Kitty | iTerm2, Kitty, Sixel | — | iTerm2, Sixel |
| **Built-in keystroke latency ledger** | `⌥⌘L` + `os_signpost` breakdown | — | — | — | — |
| **Native OS glass & notch full-screen** | macOS Liquid Glass + notch full-screen; Win11 Acrylic/Mica | macOS vibrancy | Acrylic / Blur | Opacity | Blur / Minimal |

---

## Key Features

### Time-Travel Rewind & Cell Provenance (`⌘[` / `⌘]`)

- **Rewind any screen, including full-screen TUIs:** Scrub back through `htop`, `nvtop`, `vim`, or interactive agent UIs that traditional scrollback discards. A glass HUD displays the timestamp badge, slider, and mouse-wheel scrubbing; `Esc` or any key snaps back to live.
- **Cell provenance (`⌥`-click):** Click any cell in a rewound frame to inspect the exact PTY byte slice, stream offset, and relative arrival time that drew it.
- **Local & remote continuity:** Each tab keeps `32 MiB` in RAM (snapshots every `2 MiB`) and up to `512 MiB` LZ4-compressed on disk (`0700` private cache, passwords un-echoed). Under `tachyon server`, `RewindLog` persists continuously across app restarts and works identically on remote hosts via `tachyon rewind --list | --frame N | --provenance COL,ROW`.

### Command Receipts, Metric Lens, Training Charts & Rerun Diffs

Powered by zero-touch `OSC 133` shell integration for `zsh`, `bash`, and `fish`:

- **Resource & energy receipts:** Every command displays wall time, exact CPU time, Apple silicon P-core share, energy in Joules, and peak Activity Monitor footprint — including Metal/MPS/MLX GPU allocations (`✓ 4.2s · cpu 4.1s (P 100%) · 20.7 J · 425 MB`), tracked with zero idle wake-ups via `kqueue` (`EVFILT_PROC`) and `proc_pid_rusage`.
- **Metric lens & Dock progress:** Streaming metrics (`loss=0.41`, `acc: 87%`, `48.2it/s`, `512 tok/s`) render inline with a live sparkline (`loss 0.398 ▇▆▅▄▃▂ · 48.2 it/s · 45%`), and `tqdm` progress drives a native Dock progress bar. Large floods like `cat` are sampled so throughput stays unaffected.
- **Multi-run training charts (`⌥⌘C`):** Click any command's inline metrics or press `⌥⌘C` to plot up to four metrics live by step/epoch, automatically overlaying the previous run of the same command (ignoring numeric flags like `--lr 3e-4` vs `--lr 1e-3`) as a dashed baseline. Try `python3 scripts/train-demo.py --lr 3e-4` followed by `--lr 1e-3`.
- **Rerun diffs & foldable blocks:** Re-running a command marks changed output lines with amber gutter indicators (hover to see the prior line). Click any left-margin command bar to select its output, `⌥⌘O` to copy it, `⌥⌘K` (or `⌥`-click) to fold long logs down to `▸ 2,914 lines folded` while keeping the last 3 lines visible, and `⌘↑` / `⌘↓` to jump between commands.
- **Cluster & Slurm job tabs (`⌘J`):** Submitting `nexus cpu/gpu ... --detach` or `sbatch` offers `⌘J follows <job-id>` to stream logs in a dedicated status-titled tab, while the session host polls in the background every 30s and notifies on completion or failure even when Tachyon is closed.

### AI Coding-Agent Mission Control & Integrations

- **Agent Mission Control (`⌘⇧A` & `tachyon agents`):** Aggregates `OSC 7501` agent sessions across **This Mac** and all remote hosts sorted by urgency (`blocked`, `error`, `working`, `done`), showing live icons (`✳` Claude Code, `✦` Antigravity, `◎` Codex, `◈` OpenCode, `π` Pi) in the sidebar and footer (`✦`). Click or press `Return` to jump straight to that host, window, and pane, or script against `tachyon agents --all-hosts --state attention --json`.
- **One-command hook setup:** `tachyon skill setup` (or **Settings → Integrations**) installs non-destructive Claude Code & Antigravity lifecycle hooks and optional task-based session naming (`agents.auto_name_sessions = true`). See [docs/REX_ARCHITECTURE.md](docs/REX_ARCHITECTURE.md).
- **Fairy AI card (`⌥⌘I`), System Monitor (`⌥⌘U`) & Neutrino CI card (`⌘⇧N`):**
  - **Ask Fairy** sends the visible screen, last command/exit code, selection, and working directory over a private socket for one-click **Explain this**, **Why did it fail?**, **Fix it**, and **Summarize** streaming answers (with prompt-injection isolation).
  - **System Monitor** opens an on-demand telemetry card (per-core CPU, GPU busy share, memory pressure/swap, network, disk, battery/thermal, top 6 processes) with zero background polling while closed.
  - **Neutrino Card** surfaces current-repo git status, recent CI runs, and `ntr inbox` approvals/PRs (including over SSH), inserting commands safely at the prompt on click.

### Broadcast Input, Command Palette, Find & Inline Images

- **Broadcast Input (`⌘⇧I` & `tachyon send --all`):** Mirror keystrokes, dead-key compositions, inline suggestions, and bracketed pastes simultaneously across all split panes in a tab (highlighted by an amber glow and `◉ BROADCAST · N panes` badge; auto-disables on zoom or closing down to 1 pane).
- **Command Palette (`⌘⇧P`) & Floating Cheatsheet (`⌘/`):** Fuzzy-search actions, jump across live local/remote sessions, or inspect interactive shortcuts and copyable CLI snippets in Liquid Glass overlays.
- **Inline images across all 3 protocols:** Native support for **iTerm2** (`OSC 1337`), **Kitty** (`APC G` PNG/RGB/RGBA chunked transfers + IDs), and **Sixel** (`DCS q`) including `tmux 3.4+` sixel preservation, decoded via ImageIO and rendered as single textured quads (`python3 scripts/image-test.py`).
- **Power-user quality of life:** `⌘`-click URLs, Quick Look previews (images, CSVs, PDFs), and compiler/Python/JS `file:line:col` tracebacks in your configured editor (`zed`, `code`, `cursor`, `subl`, `nvim`, `hx`, etc.); automatic **Secure Keyboard Entry** on password prompts; **Keep Awake** (`⌥⌘A`); **10-minute Reopen Closed Tab/Window** (`⌥⌘T`, keeping shells alive); **history suggestions** (`Tab` / `⌥→`); and **Keystroke Latency Ledger** (`⌥⌘L`).

### Native macOS & Windows Craftsmanship

- **macOS (Apple silicon):** Edge-to-edge glass or standard title bar (`window.layout = standard`), `NSGlassEffectView` Liquid Glass (`clear` or `regular`), notch-aware full-screen (`⌥⌘F` / `window.fullscreen = notch`) putting tabs left of the notch and live command/clock status right of it, global drop-down **Quick Terminal** (`⌃\`` across Spaces/full-screen apps without stealing active app focus or requiring Accessibility permission), Core Text programming ligatures & ZWJ emoji, automatic Light/Dark & `Increase Contrast` (7:1 WCAG AAA) themes, and full **VoiceOver** (`NSAccessibility` `AXTextArea`) support.
- **Windows (x64):** Native **Direct3D 11 + DirectComposition** premultiplied-alpha swapchain with `acrylic`, `mica`, `tabbed`, and `blur` backdrops (keeping text 100% opaque), per-monitor v2 DPI scaling, cell-snapped resizing, COLR/CPAL linear-light colour emoji, explicit `AppUserModelID` Start Menu & taskbar pinning (`--install`), and seamless **WSL2** integration forwarding `TERM=xterm-256color` and `COLORTERM=truecolor` via `WSLENV`.

---

## Persistent Multi-Host Multiplexer (Mux v2)

`tachyon server` runs a lightweight portable daemon (`Host → Session → Window → Block`) using a **9-byte little-endian binary framed protocol** (JSON RPC/events, raw PTY streams, LZ4-compressed `Term::to_vt()` state restores, and bounded per-client backpressure with automatic resync). Every managed block automatically receives `TACHYON_SERVER`, `TACHYON_SESSION`, `TACHYON_WINDOW`, and `TACHYON_BLOCK` on Unix and Windows ConPTY.

- **Zero-port SSH bridge** (`ssh <host> tachyon bridge` over `~/.ssh/config`) or **direct Tailscale TCP** (`--listen tailscale` on port `7501` with a 256-bit bearer token).
- **Per-host visual & danger tinting:** Automatic OS-based tints (`macos` blue, `windows` purple, `linux` teal) or custom/danger presets (`host.color.prod* = danger`) tinting Liquid Glass, the top hairline, and the footer host badge (`● dev-mini`, `▲ prod-01`).
- **Multi-host JSON Workspaces:** Save live multi-host split layouts with `tachyon workspace save <name> --all-hosts`, or launch declarative templates from `~/.config/Tachyon/workspaces/<name>.json` via `⌘⇧P` or `tachyon workspace up <name>`.

```sh
# Deploy headless Mux v2 server onto macOS / Linux (launchd or systemd --user)
scripts/deploy-host.sh dev-mini --service
scripts/deploy-host.sh gpu-linux --service --listen tailscale

# Or deploy on Windows (PowerShell: ConPTY + named-pipe server & OnLogon task)
.\scripts\deploy-host.ps1 -Service -Listen tailscale

# Register & inspect hosts from your workstation
tachyon hosts add dev-mini ssh://dev-mini
tachyon hosts add gpu-linux tcp://<tailscale-ip>:7501 --token <token>
tachyon hosts test dev-mini

# Script sessions, splits, commands, and captures across any host
tachyon -S dev-mini new work
tachyon -S dev-mini ls --json
tachyon -S dev-mini split --right -b b_1
tachyon -S dev-mini run --session work --wait --capture -- cargo test
tachyon -S dev-mini send -b b_1 --enter "git status"
tachyon -S dev-mini capture -b b_1 --lines 40
tachyon -S dev-mini events --json
```

---

## Tachyon for iPhone

The `ios/` directory houses a native SwiftUI iPhone companion built on **`TachyonCore`** (a zero-dependency Swift 6 package) and **`TachyonApp`**, connecting directly to your Mac, Mac mini, Linux workstation, and Windows PC over Tailscale TCP using the exact 9-byte `Mux v2` protocol.

- **Wire-compatible Swift engine:** `MuxCodec` (pure-Swift LZ4 snapshot decompressor matching `src/mux/proto.rs`), `Network.framework` (`NWConnection`) async TCP client, and full VT100/TrueColor/`OSC 7501` `TerminalBuffer`.
- **Secure QR pairing:** Scan `tachyon://pair?...` URIs (`src/mux/pairing.rs`) to store 256-bit bearer tokens in the iOS Keychain (`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`).
- **Built for on-the-go control:** Urgency-ranked `AgentsInboxView`, multi-host `SpacesHostsView`, `TouchAccessoryBar` (sticky Ctrl, DECCKM arrows, bracketed paste, snippets), and cross-platform screenshot upload.

See [ios/README.md](ios/README.md) for XcodeGen setup and `swift test --package-path ios/TachyonCore`.

---

## Quick Start

### macOS (Apple Silicon)

Requires Rust `1.85+` and Xcode Command Line Tools.

```sh
cargo run                            # build and run from source
scripts/bundle-macos.sh              # package dist/Tachyon.app
scripts/bundle-macos.sh --install    # build and install to /Applications
```

### Windows (Native & WSL Cross-Build)

Requires Rust with the MSVC target (`x86_64-pc-windows-msvc`) and Visual Studio Build Tools. `build.rs` embeds the app icon and side-by-side manifest directly into a COFF `.res` container without needing `rc.exe` or `windres`.

```powershell
cargo build --release
.\dist\tachyon.exe --install         # installs to %LOCALAPPDATA%\Programs\Tachyon, Start Menu, user PATH & AUMID
.\dist\tachyon.exe --uninstall       # clean removal (pass --quiet for silent mode)
```

From **WSL**, use the cross-build helper to mirror onto the Windows filesystem and copy back to `dist/`:

```sh
./build-windows.sh                   # release build
./build-windows.sh debug             # debug build (console subsystem)
./build-windows.sh test              # run Windows test suite
```

For **WSL sessions**, either run `wsl` inside a tab, set `shell.program = "wsl.exe"` in `tachyon.conf`, or launch `tachyon -e wsl.exe`. Install any Nerd Font (`Symbols Nerd Font`, `MesloLGS NF`, or patched Cascadia/JetBrains/Fira/Hack) for automatic prompt icons.

### Headless Server / CLI (`--no-default-features`)

```sh
cargo build --release --no-default-features
```

Produces a `~1.1 MB` headless binary (`tachyon server`, `tachyon bridge`, and `tachyon` CLI) for macOS, Linux, or Windows.

### Shell Integration (`zsh`, `bash`, `fish`, `tmux`, `ssh`)

Locally, Tachyon injects `shell/` automatically without modifying your `.zshrc`, `.bashrc`, or `config.fish` (existing `PROMPT_COMMAND`s, `DEBUG` traps, and prompts like Starship keep working). Set `shell.integration = false` to opt out.

- **Inside `tmux`** (requires `set -g allow-passthrough on` in `tmux.conf`):
  ```sh
  [[ -n $TMUX ]] && source /Applications/Tachyon.app/Contents/Resources/shell/tachyon-integration.zsh
  ```
  *(Use `tachyon-integration.bash` for bash, or copy `shell/xdg/fish/vendor_conf.d/tachyon-integration.fish` to `~/.config/fish/conf.d/` for fish.)*
- **Over `ssh`** (`ssh` forwards `LC_TERMINAL=Tachyon`):
  ```sh
  scp shell/tachyon-integration.bash remote:~/.tachyon-integration.bash
  # in ~/.bashrc on remote:
  [[ $LC_TERMINAL == Tachyon ]] && source ~/.tachyon-integration.bash
  ```

### Running Tests & Benchmarks

```sh
cargo test                                                        # core + platform tests
cargo test --release --test throughput -- --ignored --nocapture   # SIMD & end-to-end throughput benchmarks
cargo test --release --test scrollback_memory -- --nocapture      # packed scrollback RSS & per-line memory
swift test --package-path ios/TachyonCore                         # iOS MuxCodec & live server E2E tests
```

---

## Keybindings

<details open>
<summary><strong>macOS Shortcuts</strong></summary>

#### Tabs, Panes & Navigation
| Shortcut | Action |
| --- | --- |
| `⌘T` / `⌘N` | New tab / new window |
| `⌘D` / `⌘⇧D` | Split pane right / down (inherits folder on local tabs) |
| `⌘⌥←` `⌘⌥→` `⌘⌥↑` `⌘⌥↓` | Focus split pane in direction |
| `⌘⇧↩` | Zoom focused pane (or restore splits) |
| `⌘1`–`⌘8`, `⌘9` | Jump to tab `1–8`, or last tab |
| `⌘⇧[` / `⌘⇧]` or `⌃⇥` / `⌃⇧⇥` | Previous / next tab |
| `⌘W` / `⌘⇧W` | Close pane (then tab, then window) / close window |
| `⌥⌘T` | Reopen last closed tab/pane/window (kept 10 min with shells live) |
| `⌥⌘F` | Toggle full-screen around the notch |
| `⌘Q` / `⌥⌘Q` | Quit keeping shells alive / quit and terminate shells |

#### Multi-Host, Agents & Tools
| Shortcut | Action |
| --- | --- |
| `⌘B` | Toggle collapsible Liquid Glass multi-host sidebar |
| `⌘⇧P` | Command Palette (actions, workspaces, agents, live hosts & sessions) |
| `⌘⇧A` | Agent Mission Control (cross-host `OSC 7501` inbox) |
| `⌘⇧I` | Toggle Broadcast Input to all split panes in tab |
| `⌘/` | Floating Keyboard & CLI Cheatsheet |
| `⌘,` | Settings (`Server`, `Remote Hosts`, `Integrations`, `Interface`, `Notifications`) |
| `⌃\`` | Global Quick Terminal (drops from notch across all Spaces) |
| `⌘⇧N` | Neutrino card (repo status, CI runs & `ntr inbox`) |
| `⌥⌘I` | Ask Fairy about the screen, error, or selection |
| `⌥⌘U` | On-demand System Monitor (CPU, GPU, memory, thermal, top processes) |

#### Rewind, Commands & Diagnostics
| Shortcut | Action |
| --- | --- |
| `⌘[` / `⌘]` / `Esc` | Rewind screen earlier / later / return to live (wheel/slider to scrub) |
| `⌥`-click (while rewound) | Inspect cell byte-stream provenance & arrival timestamp |
| `⌘F`, `⌘G` / `⌘⇧G` | Glass scrollback & regex find / next / previous match |
| `⌘↑` / `⌘↓` | Jump to previous / next command block |
| `⌥⌘O` / `⌥⌘K` | Copy command output / fold or unfold command block |
| `⌥⌘C` | Training chart (plot run metrics & compare against prior run) |
| `⌘J` (or `⌘`-click job ID) | Follow Nexus / Slurm batch job in its own tab |
| `⌥⌘A` | Keep Mac awake for current or next command (`caffeinate -i`) |
| `⌥⌘L` | Keystroke Latency Ledger (`Tachyon` / `shell` / `frame wait` / `display`) |
| `⌘`-click / `⌥⌘`-click | Open URL, Quick Look file, or traceback `file:line` / any file in editor |
| `Tab` / `→` / `⌥→` | Accept inline history suggestion (full / next word) |
| `Shift`-drag | Force text selection inside mouse-tracking TUIs (`vim`, `tmux`, `htop`) |

</details>

<details>
<summary><strong>Windows Shortcuts</strong></summary>

| Shortcut | Action |
| --- | --- |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy / paste (or right-click / middle-click to paste) |
| `Ctrl+Shift+T` / `Ctrl+Shift+W` | New tab / close tab (middle-click tab to close) |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous tab |
| `Alt+1`..`Alt+9`, `Alt+0` | Jump to tab by position (`Alt+0` = last) |
| `Shift+PageUp` / `Shift+PageDown` | Scroll by page |
| `Shift+Home` / `Shift+End` | Top of scrollback / back to live |
| `Shift`+drag | Select even when an app tracks the mouse |

</details>

---

## Configuration & Debugging

Configuration uses a flat `dotted.key = value` file (unknown keys and invalid values are surfaced immediately instead of silently ignored):

- **macOS:** `~/.config/Tachyon/tachyon.conf`
- **Windows:** `%APPDATA%\Tachyon\tachyon.conf`

Copy [`tachyon.conf.example`](tachyon.conf.example) to get started:

```ini
font.family         = "Cascadia Mono"
font.size           = 12.0
font.ligatures      = true
theme.appearance    = auto            # auto, dark, light
window.layout       = edge            # edge (borderless) or standard (title bar)
window.backdrop     = glass           # macOS: glass | none ; Windows: acrylic | mica | tabbed | blur | none
window.glass_tint   = 0.75
window.fullscreen   = notch           # notch or macos
render.low_latency  = true
quick.hotkey        = ctrl+`
shell.persist       = true
scrollback          = 10000
host.color.prod*    = danger
```

### Debugging & Telemetry

| Variable / Command | Purpose |
| --- | --- |
| `TACHYON_LOG=1` | Lifecycle & keystroke-stage logging (`~/Library/Logs/Tachyon/` on macOS; `%LOCALAPPDATA%\Tachyon\tachyon.log` on Windows — panics always log) |
| `TACHYON_DUMP=<path>` | Capture raw PTY/ConPTY byte streams for diagnosing VT output |
| `log stream --signpost --predicate 'subsystem == "dev.tachyon.terminal"'` | Live macOS `os_signpost` keystroke-to-display latency intervals |

---

## Project Layout

```text
src/
  term/       Platform-independent VT engine: SIMD parser, 16-B cells, packed scrollback,
              RewindLog, Find, Metric Lens, Rerun Diff, Inline Images, Term::to_vt()
  mac/        macOS AppKit + Metal + Core Text backend, Liquid Glass sidebar/overlays,
              Quick Terminal, VoiceOver, Receipts, Training Charts, Agents, Neutrino, Fairy
  render/     Windows Direct3D 11 + DirectWrite renderer, shelf-packed atlas, HLSL shaders
  pty/        Windows ConPTY session management
  win/        Win32 window, DirectComposition backdrop, event loop & AUMID installer
  mux/        Portable Mux v2 binary protocol, transport (SSH/TCP), QR pairing, workspaces, doctor
  server/     Headless background server daemon, PTY manager, persistence, alerts & receipts
  cli/        `tachyon` CLI client (`ls`, `new`, `split`, `run`, `send`, `capture`, `agents`, `rewind`)
ios/          SwiftUI iPhone companion (`TachyonCore` Swift 6 package + `TachyonApp`)
shell/        Zero-touch zsh, bash, fish, and cluster/Slurm job integration scripts
scripts/      macOS app bundler, SVG-to-PNG renderer, host deployment (macOS/Linux/Windows)
tests/        `throughput`, `scrollback_memory`, `conpty_stream`, and `cli_mux` suites
docs/         Architecture (`REX_ARCHITECTURE.md`), performance research (`RESEARCH.md`), roadmap (`NEXT.md`)
```

---

## Current Platform Notes

- **macOS (Apple silicon):** Full feature set including Metal rendering, Liquid Glass, split panes, Core Text ligatures & emoji, VoiceOver, Rewind, Mux v2, and all productivity overlays.
- **Windows (v0.1 D3D11 backend):** Actively usable for PowerShell, `cmd`, WSL2, and TUIs with truecolour, SGR styles, mouse reporting, reflow, Acrylic/Mica, and `~740 KB` binary footprint. Current Windows-specific gaps: no split panes yet (tabs supported), `1:1` codepoint-to-glyph mapping (no programming ligatures/ZWJ flags yet), static font fallback chain, linear selection only, and `0xFFFF` palette-indexed colour glyphs render white.

---

## License

Released under the [MIT License](LICENSE).
