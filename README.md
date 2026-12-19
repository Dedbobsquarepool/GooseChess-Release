# GooseChess v1.3.0

GooseChess is a proprietary, standalone **UCI** chess engine for 64-bit Windows and 64-bit Linux, with an embedded NNUE evaluation network (`(32×768 → 1536)×2 → 1×8` pairwise SCReLU) and optional Syzygy tablebase support. Each release executable is a single self-contained binary with the neural network and runtime dependencies built in — no external DLLs, shared libraries, or network files are required.

---

## Choosing a Build

Download the executable matching your operating system and processor architecture. (Release scripts output lowercase `goose-*` by default, or `Goose-*` when built with `-BaseName Goose`.)

**Windows (x86-64)**

| Executable | Required CPU Features | Recommended For |
| --- | --- | --- |
| `Goose-win-x64.exe` | x86-64 with **AVX2, BMI1, BMI2 (PEXT), POPCNT** | Modern Intel (Haswell+) and AMD (Excavator / Zen+) CPUs |

**Linux (x86-64, statically linked)**

| Executable | Required CPU Features | Recommended For |
| --- | --- | --- |
| `Goose-linux-x64` | x86-64 with **AVX2, BMI1, BMI2 (PEXT), POPCNT** | Modern Intel (Haswell+) and AMD (Excavator / Zen+) CPUs |

**Linux (ARM64, statically linked)**

| Executable | Required CPU Features | Recommended For |
| --- | --- | --- |
| `Goose-linux-arm64` | 64-bit ARM (`AArch64` / NEON) | 64-bit ARM Linux systems |

> **Important:** The x86-64 builds require AVX2, BMI1, BMI2, and POPCNT and do not include a runtime scalar fallback. Running them on older CPUs without those instructions will crash with an illegal instruction error.

---

## Quick Start

### Using a Chess GUI
GooseChess implements the **UCI (Universal Chess Interface)** protocol and works with standard chess GUIs and tournament managers (e.g., Arena, BanksiaGUI, Cute Chess, En Croissant, Fritz, Nibbler):

1. Download the executable for your operating system and CPU.
2. On Linux, mark it executable (`chmod +x Goose-linux-x64`).
3. Add it as a new **UCI** engine in your GUI.
4. Configure `Threads`, `Hash`, and (optionally) `SyzygyPath` as desired.

### Command Line
You can also run the executable directly from a terminal:

```text
uci
isready
position startpos moves e2e4 e7e5
go depth 12
quit
```

Useful CLI/UCI commands supported by GooseChess:
- `bench [depth]` — runs a built-in 8-position benchmark suite (default depth `20`) and prints total nodes, time, NPS, and signature.
- `perft <depth>` / `divide <depth>` — move-generation verification and per-move node counts.
- `eval` — prints the static NNUE evaluation (centipawns, side to move) for the current position.
- `nnue <path>` — loads a compatible external NNUE network file.
- `d` — prints an ASCII diagram of the current board, side to move, castling rights, en passant square, halfmove clock, and Zobrist hash.
- `help` — prints interactive commands (or run `Goose.exe help` for CLI and `datagen` options).
- `datagen [options]` — runs the self-play data generator, writing `FEN | cp | wdl` training records.

---

## UCI Options

| Option | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| `Hash` | spin | `64` | `1` – `512` | Transposition table size in MB. |
| `Clear Hash` | button | — | — | Clears the transposition table and search heuristics. |
| `Threads` | spin | `1` | `1` – `128` | Number of search threads (Lazy SMP). |
| `MultiPV` | spin | `1` | `1` – `64` | Number of principal variations to search and report. |
| `Ponder` | check | `false` | `true` / `false` | Enables pondering during the opponent's turn. |
| `Move Overhead` | spin | `10` | `0` – `5000` | Time buffer in milliseconds to avoid flagging due to GUI/system latency. |
| `Time Factor` | spin | `100` | `10` – `500` | Percentage multiplier for clock-based time allocation. |
| `Auto Time Factor` | check | `true` | `true` / `false` | Automatically tapers `Time Factor` when time gets low to reduce flagging risk. |
| `EvalFile` | string | `embedded` | path or `embedded` | Path to a compatible external NNUE file, or `embedded` to use the built-in network. |
| `SyzygyPath` | string | `<empty>` | path(s) or `<empty>` | Directory path(s) to Syzygy endgame tablebases (WDL/DTZ). |
| `SyzygyProbeDepth` | spin | `1` | `1` – `100` | Minimum remaining depth to probe Syzygy tables at full cardinality. |
| `Syzygy50MoveRule` | check | `true` | `true` / `false` | Respect the 50-move draw rule for Syzygy tablebase wins/losses. |
| `SyzygyProbeLimit` | spin | `7` | `0` – `7` | Maximum piece count for Syzygy tablebase probing. |

---

## System Requirements

- **OS:** 64-bit Windows (uses built-in Windows `KERNEL32.dll` and Universal C Runtime only), or 64-bit Linux (statically linked with no external shared-library dependencies).
- **CPU:** Processor matching the selected build's required instruction set (see table above).

---

## License and Third-Party Notices

- **End User License Agreement:** GooseChess is proprietary and closed-source, governed by [`LICENSE.txt`](LICENSE.txt). You are permitted to use it for personal/internal chess analysis, engine testing and rating-list tournaments, behind a UCI GUI, and as a non-commercial bot account on public chess servers (with bot identification). Commercial hosting/API use, reverse-engineering, modification, or extracting/repurposing the embedded network file is prohibited.
- **Third-Party Notices:** Attributions and license texts for third-party components and training data (PAWN Stockfish 100M dataset under CC BY 4.0, Stockfish acknowledgment, Bullet under MIT, Fathom Syzygy probe library under MIT, GCC `libgcc`/`libstdc++` and MinGW-w64 runtime libraries, `musl` libc on Linux builds, and Zig/LLVM fallback runtimes) are provided in [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt), which must be kept with the software.
- **Contact:** `goosechess.unexposed134@simplelogin.com`