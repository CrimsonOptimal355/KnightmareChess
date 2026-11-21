<h1 align="center">♟️ KnightmareChess — C++ & SFML</h1>

<p align="center">
  A chess game built with C++17 and SFML 3, featuring two-player and AI opponent modes, full move validation, castling, en passant, promotion, check/checkmate/stalemate and draw detection, sound effects, move history, and a clean graphical interface. The AI uses Minimax with alpha-beta pruning, quiescence search and piece-square-table evaluation, and runs on a worker thread so the UI never freezes.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-17-blue?style=flat-square&logo=cplusplus" />
  <img src="https://img.shields.io/badge/SFML-3.1.0-green?style=flat-square" />
  <img src="https://img.shields.io/badge/CMake-3.15+-red?style=flat-square&logo=cmake" />
  <img src="https://img.shields.io/badge/Platform-Windows-lightgrey?style=flat-square&logo=windows" />
  <img src="https://img.shields.io/badge/AI-Minimax%20%2B%20Alpha--Beta-orange?style=flat-square" />
</p>

---

## Features

### Gameplay
- **Complete Chess Rules** — Legal move validation for all pieces: Pawn, Rook, Knight, Bishop, Queen, King
- **Castling** — Both kingside and queenside castling with full legality checks
- **En Passant** — Supported for both sides
- **Pawn Promotion** — Human players choose Queen, Rook, Bishop or Knight from an on-screen picker
- **Check & Checkmate Detection** — Visual highlight on the king in check; game ends on checkmate
- **Draw Detection** — Stalemate, insufficient material, and threefold repetition (board-position based)
- **Legal Move Highlighting** — Click a piece to see all valid destination squares shown as dots
- **Last Move Highlighting** — The previous move's start and end squares are highlighted in yellow
- **Move History Notation** — Scrollable algebraic-style move log (with `+` / `#` suffixes) displayed alongside the board
- **Sound Effects** — Distinct sounds for move, capture, castle, check, and checkmate
- **New Game / Main Menu** — In-game buttons to restart or return to the mode menu at any time; Rematch / Exit on the game-over panel

### Game Modes
- **Player vs Player (PvP)** — Two players take turns on the same machine
- **Player vs AI (PvAI)** — Single-player mode against a computer opponent powered by Minimax with alpha-beta pruning. When selecting this mode, you choose a **difficulty (search depth 1–5)**, the number of plies the AI looks ahead:

| Depth | Label | Strength | Search time (benchmark machine, see [Benchmarks](#benchmarks)) |
|---|---|---|---|
| 1 – 2 | Baby / Easy | Easy | Near-instant (≤ ~0.1 s) |
| 3 | Medium | Medium | ≤ ~0.15 s |
| 4 | Hard | Hard | Noticeably slower; depends on your CPU |
| 5 | Expert | Hardest | Up to ~9 s on the benchmark positions |

> ⚠️ **Depths 4 and 5 grow quickly.** On slower machines the AI can take noticeably longer per move. In endgames (8 or fewer pieces) the engine automatically searches **2 plies deeper** since there are far fewer moves to consider, so late-game moves at Expert are searched at depth 7.

The side panel in PvAI mode shows live engine stats: search depth, nodes searched, nodes per second, and the node count of the last search.

### AI Engine (`ai.cpp` / `ai.hpp`)
- `getAllLegalMoves(forWhite)` — Enumerates all legal moves for a given side (including castling)
- `evaluateBoard()` — Static evaluation: material, **piece-square tables** for every piece type, pawn-advancement bonus, and endgame king-pressure heuristics (push the losing king to the edge, bring the winning king closer)
- `minimax(depth, whiteTurnNow, alpha, beta)` — Minimax with **alpha-beta pruning**, **capture-first move ordering** (most valuable victim first), checkmate/stalemate and insufficient-material detection
- `quiescence(alpha, beta, ...)` — **Quiescence search** at the leaves (captures only, with delta-style pruning) to avoid the horizon effect
- `getMinimaxMove(forWhite, depth)` — Root search. Uses a **narrowed alpha-beta window** seeded from the best score found so far (searched with `bestScore ± 1` so exact ties still resolve correctly), prefers checking moves on equal scores, and exits early on a forced mate
- Runs on a **separate worker thread** with its own copy of the board state, so the render loop stays responsive while the AI thinks

---

## Benchmarks

All numbers below were measured on AMD Ryzen 5 8645HS / 16GB, Windows 11, MinGW-w64, **Release build** (`-DCMAKE_BUILD_TYPE=Release`). They use 5 fixed positions (opening, Italian game, middlegame, late middlegame, endgame) with castling disabled so results are deterministic. Node counts are exactly reproducible; timings vary a few percent between runs. Raw CSVs are in [`benchmarks/`](benchmarks/).

### Reproduce

```bash
cmake -S . -B build-release -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
cd build-release
.\Chess.exe --bench        # alpha-beta vs. no pruning (depth 2 and 3)
.\Chess.exe --bench5       # depth-5 search time per position
.\Chess.exe --benchroot    # root-window optimization, before vs. after (depth 5)
```

### 1. Alpha-beta pruning vs. the same search without pruning (depth 3)

"No pruning" disables every alpha-beta cutoff in `minimax` and passes a full window into quiescence. Node counts include quiescence nodes.

| Position | Nodes (pruned) | Nodes (no pruning) | Reduction | Time (pruned / no pruning) |
|---|---|---|---|---|
| opening | 4,952 | 20,737 | 76.1% | 21 ms / 306 ms |
| italian | 9,318 | 325,944 | 97.1% | 151 ms / 7,059 ms |
| middlegame | 6,930 | 725,671 | 99.0% | 71 ms / 15,050 ms |
| late_mid | 768 | 40,857 | 98.1% | 4 ms / 458 ms |
| endgame | 2,898 | 17,684 | 83.6% | 11 ms / 127 ms |

**Average reduction: 91% (range 76–99%).** Across all five positions combined: 1,130,893 nodes → 24,866 with pruning (≈98% fewer).

(Depth 2 is omitted: at two plies there is almost nothing to prune.)

### 2. Root-window optimization (depth 5)

The original root search used a full `(-inf, +inf)` window for every root move. Seeding each root move's window from the best score so far cuts the work substantially, and the engine chose **the same move in all 10 test searches**.

| Position | Side | Old time | New time | Old nodes | New nodes | Node reduction |
|---|---|---|---|---|---|---|
| opening | white | 3.4 s | 1.2 s | 399,879 | 195,804 | 51.0% |
| opening | black | 3.7 s | 1.2 s | 351,530 | 161,210 | 54.1% |
| italian | white | 28.1 s | 8.7 s | 1,818,992 | 505,490 | 72.2% |
| italian | black | 41.3 s | 8.3 s | 2,200,926 | 620,663 | 71.8% |
| middlegame | white | 17.2 s | 3.0 s | 966,336 | 273,382 | 71.7% |
| middlegame | black | 21.6 s | 3.0 s | 1,158,699 | 235,299 | 79.7% |
| late_mid | white | 1.0 s | 0.03 s | 142,453 | 10,631 | 92.5% |
| late_mid | black | 1.4 s | 0.11 s | 100,449 | 16,419 | 83.7% |
| endgame | white | 1.4 s | 0.4 s | 265,028 | 111,799 | 57.8% |
| endgame | black | 2.3 s | 0.8 s | 466,720 | 192,742 | 58.7% |

**Overall: 7.87M → 2.32M nodes (−70%), worst-case depth-5 search 41 s → 8.7 s, identical move selection in 10/10 searches.**

---

## Screenshots

| Main Menu | Difficulty Selection |
|---|---|
| ![Main Menu](assets/screenshots/main_menu.png) | ![Difficulty](assets/screenshots/difficulty.png) |
| *Choose between Player vs Player or Player vs AI* | *Pick a difficulty from Baby (1) to Expert (5) before the game starts* |

| In-Game with Move History | Checkmate |
|---|---|
| ![Gameplay](assets/screenshots/gameplay.png) | ![Checkmate](assets/screenshots/checkmate.png) |
| *Live board with algebraic move log, last-move highlight, and king-in-check indicator* | *"Black Wins" displayed on checkmate with the full move history on the right* |

---

## Project Structure

```
KnightmareChess/
├── src/
│   ├── main.cpp          # Entry point, menus, game loop, rendering, benchmark modes
│   ├── Board.cpp         # Board state and display
│   ├── Move.cpp          # Move validation, castling, notation
│   └── ai.cpp            # AI engine (Minimax, alpha-beta, quiescence, evaluation)
├── include/
│   ├── Board.hpp
│   ├── Move.hpp
│   ├── MoveStruct.hpp
│   └── ai.hpp
├── assets/
│   ├── textures/         # PNG piece sprites (wp, wk, wq, ... bp, bk, bq ...)
│   ├── sounds/           # Sound effects (move, capture, castle, check, checkmate)
│   ├── fonts/            # UbuntuMono-Regular.ttf
│   └── screenshots/      # Game screenshots
├── benchmarks/           # Raw CSV results for the tables above
├── external/
│   └── SFML-3.1.0/       # Bundled SFML (bin/, include/, lib/)
├── tools/                # Linting and formatting configs
└── CMakeLists.txt
```

---

## Requirements

- **C++17** compatible compiler (GCC/MinGW-w64, Clang, or MSVC)
- **CMake** 3.15 or higher
- **SFML 3.1.0** — Already bundled in `external/` — no separate download needed ✅

### Tested On

| OS | Compiler | SFML |
|---|---|---|
| Windows 11 | MinGW-w64 | 3.1.0 (bundled) |

---

## Build Instructions

### Clone the Repository

```bash
git clone https://github.com/CrimsonOptimal355/KnightmareChess.git
cd KnightmareChess
```

### Configure and Build

For normal play a standard build is fine:

```bash
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
```

For accurate AI speed (and to reproduce the benchmarks above), build in **Release** mode instead. A default build has no optimizations and can be many times slower:

```bash
cmake -S . -B build-release -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build-release
```

> SFML is already bundled in `external/` — no additional setup needed.

### Run the Game

After building, run the executable from the build folder — assets and DLLs are automatically copied there by CMake:

```bash
cd build-release
.\Chess.exe
```

---

## How to Play

| Action | Input |
|---|---|
| Select a piece | Left click on it |
| Move a piece | Left click on a highlighted destination dot |
| Deselect | Click an invalid square |
| Promote a pawn | Click the piece you want in the promotion picker |
| Scroll move history | Mouse wheel |
| Start a fresh game | Click **New Game** (left of the board) |
| Return to the mode menu | Click **Main Menu** (left of the board) |

- **White** pieces always move first.
- Valid moves are shown as **grey dots** after selecting a piece.
- The **king's square turns red** when in check.
- The game ends automatically on **checkmate**, **stalemate**, **insufficient material**, or **threefold repetition**.
- On the main menu, choose between **PvP** (two players) or **PvAI** (play against the computer, you play White).
- In **PvAI mode**, you will be asked to select a **search depth** before the game starts. Lower depth = faster AI; higher depth = stronger but slower AI.

---

## Acknowledgements

- Piece textures inspired by classic chess sets
- Sound effects sourced for chess move/capture/check events
- Font: [Ubuntu Mono](https://fonts.google.com/specimen/Ubuntu+Mono) (SIL Open Font License)
