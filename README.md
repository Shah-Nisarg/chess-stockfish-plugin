# Chess Explainer: a plugin for Claude

Ask Claude why the engine says +3. This plugin connects Claude to Stockfish 17.1 running at
`https://chess.tinyapps.link/mcp` (free, no sign-in) and adds a skill that teaches Claude to explain
positions from engine lines instead of guessing.

Paste a screenshot, a FEN or a game, and ask:
- "Why is this +3 for White?"
- "Why can't Black just take the bishop?"
- "What about 17...g6?"
- "Review my game and show me where it went wrong." (paste the PGN or the moves)

Claude analyses the position, checks every "why not this move?" with the engine, explains the reason
in plain words, and publishes a page where you can step through the lines on a board.

## Install

**Claude Code:**
```
/plugin marketplace add Shah-Nisarg/chess-stockfish-plugin
/plugin install chess-stockfish@chess-stockfish
```

**claude.ai and the Claude apps:** add the connector on its own. Open Connectors, add a custom connector,
name it "Chess Explainer", and use the URL `https://chess.tinyapps.link/mcp`. No sign-in is needed.

## What's inside
- The remote connector, with six tools:
  - `analyse_position` and `check_move` (read-only): engine lines, verdicts, win/draw/loss chances.
  - `review_game` (read-only): a quick review of a whole game, with turning points and accuracy.
  - `show_line` and `publish_review_page`: publish a public step-through board page.
  - `send_feedback`: passes on feedback you ask Claude to send to the developer.
- `skills/explain-chess-position`: how to read a board from a screenshot, when to call each tool, and
  how to explain without inventing tactics.

## Contact
chess@tinyapps.link, or open an issue in this repository.

## Privacy
The plugin runs nothing on your computer. It sends the server only what the tools need: positions (FEN), moves,
games (moves or PGN) for review_game, page titles and notes for published pages, and feedback you ask Claude to
pass on. The server never stores or shows PGN headers such as player names. It keeps game reviews for 24 hours,
usage records (tool, app, timing, settings, but no positions or moves) for 90 days, and feedback for a year;
published pages are public to anyone with the link. Details: https://chess.tinyapps.link/privacy.html.

## Licence
The plugin is MIT licensed. Stockfish and python-chess are GPL-3.0 and run on the server.

Chess Explainer uses the Stockfish engine and is not affiliated with the Stockfish project.
