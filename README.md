# ChessX Web — Live Demo

Live demo: **https://arandevx.github.io/chessx-demo/**

Browser-based chess game review powered by **Stockfish 19** (WebAssembly):
- Import a PGN, load Morphy's Opera Game sample, or fetch recent games from Chess.com / Lichess.
- Full-game engine review (Fast / Balanced / Deep), accuracy score, Opening / Middlegame / Endgame split, move badges, and plain-language explanations.
- Opening recognition from the CC0 Lichess opening dataset (\openings.tsv\).
- Mistake retry and scored 5-puzzle drill.

Everything runs locally in your browser tab — no game data leaves your device.

## Licences

- **Stockfish 19 Lite (WASM)**: GPLv3 — see [\stockfish/COPYING.txt\](./stockfish/COPYING.txt) and [\stockfish/SOURCE.txt\](./stockfish/SOURCE.txt).
- **Opening book (\openings.tsv\)**: derived from [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings) (CC0 1.0).