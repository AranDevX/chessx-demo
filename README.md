# ChessX Web — Live Demo

Live demo: **https://arandevx.github.io/chessx-demo/**

Browser-based chess game review powered by **Stockfish 19** (WebAssembly),
built from the private `AranDevX/ChessX-Web` repository:

- Import a PGN, load Morphy's Opera Game sample, or fetch recent games from
  Chess.com / Lichess.
- Full-game engine review with Fast / Balanced / Deep presets, accuracy score,
  Opening / Middlegame / Endgame split, move classifications (Brilliant, Great,
  Tricky, Best, Excellent, Good, Book, Inaccuracy, Mistake, Miss, Blunder), and
  plain-language explanations.
- Opening recognition from the CC0 Lichess `chess-openings` dataset
  (`openings.tsv`), plus an optional Opening Explorer and 7-piece Syzygy
  tablebase.
- Mistake retry and a scored 5-puzzle drill.

The engine, PGN parsing and review run locally in your browser tab. A pasted or
locally opened PGN is not uploaded. When you use online features, the app
fetches static assets from this site, sends Chess.com profile/archive lookups
through the read-only `chessx-chesscom-relay.pages.dev` relay, calls Lichess
APIs directly for Lichess import / Opening Explorer / tablebase. Country flags
are self-hosted under `flags/` (MIT-licensed `flag-icons` v7.2.3). See the
private source README for the full request list.

## Licences

- **Stockfish 19 Lite (WASM)**: GPLv3 — see [stockfish/COPYING.txt](./stockfish/COPYING.txt)
  and [stockfish/SOURCE.txt](./stockfish/SOURCE.txt).
- **Opening book (`openings.tsv`)**: derived from
  [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings)
  (CC0 1.0).
- **Sample game**: Morphy–Duke Karl/Count Isouard, Paris 1858 (public domain).
