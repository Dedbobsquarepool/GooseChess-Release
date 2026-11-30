# GooseChess 1.1

GooseChess is a proprietary, standalone **UCI** chess engine for 64-bit Windows with an embedded NNUE evaluation network (`(16×768 → 768)×2 → 1×8` SCReLU). Each release executable is a single self-contained binary with the neural network and all runtime dependencies built in — no external DLLs or network files are required.

---

## Choosing a Build

Download the single executable that matches your processor. Using a build with instructions your CPU does not support may crash or produce incorrect results.

| Executable | Required CPU Features | Recommended For |
| --- | --- | --- |
| `Goose-avxvnni.exe` | AVX-VNNI, AVX2, BMI2, POPCNT | Intel 12th Gen+ and newer CPUs with AVX-VNNI (fastest) |
| `Goose-avx2-bmi2.exe` | AVX2, BMI2, POPCNT | Intel Haswell+ (4th Gen+) and AMD Zen 3+ (recommended default) |
| `Goose-avx2.exe` | AVX2, BMI1, POPCNT | AMD Zen 1 / Zen 2 (avoids slow hardware PEXT) and non-BMI2 AVX2 CPUs |
| `Goose-sse42-popcnt.exe` | SSE4.2, POPCNT | Older CPUs without AVX2 (e.g., Intel Nehalem–Ivy Bridge, AMD Bulldozer+) |
| `Goose-x86-64.exe` | Baseline x86-64 | Universal fallback for any 64-bit x86 CPU |

---

## Quick Start

### Using a Chess GUI
GooseChess implements the **UCI (Universal Chess Interface)** protocol and works with standard chess GUIs and tournament managers (e.g., Arena, BanksiaGUI, Cute Chess, En Croissant, Fritz, Nibbler):

1. Download the executable for your CPU.
2. Add it as a new **UCI** engine in your GUI.
3. Configure `Threads` and `Hash` as desired.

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
- `bench` — runs a built-in benchmark suite across 8 positions and prints total nodes and NPS.
- `perft <depth>` / `divide <depth>` — move-generation verification and per-move node counts.
- `eval` — prints the static NNUE evaluation (centipawns, side to move) for the current position.
- `d` — prints an ASCII diagram of the current board, side to move, castling rights, en passant square, halfmove clock, and Zobrist hash.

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
| `EvalFile` | string | `embedded` | path or `embedded` | Path to a compatible external NNUE file, or `embedded` to use the built-in network. |

---

## System Requirements

- **OS:** 64-bit Windows (uses built-in Windows `KERNEL32.dll` and Universal C Runtime only).
- **CPU:** x86-64 processor matching the selected build.

---

## License and Third-Party Notices

- **End User License Agreement:** GooseChess is proprietary and closed-source, governed by [`LICENSE.txt`](LICENSE.txt). You are permitted to use it for personal/internal chess analysis, engine testing and rating-list tournaments, behind a UCI GUI, and as a non-commercial bot account on public chess servers (with bot identification). Commercial hosting/API use, reverse-engineering, modification, or extracting/repurposing the embedded network file is prohibited.
- **Third-Party Notices:** Attributions and license texts for third-party components and training data (PAWN Stockfish 100M dataset under CC BY 4.0, Bullet under MIT, Goose runtime/stdlib under Apache 2.0, and GCC/MinGW-w64 runtime libraries) are provided in [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt), which must be kept with the software.
- **Contact:** `goosechess.unexposed134@simplelogin.com`
