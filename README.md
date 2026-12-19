# Chess Explainer: a plugin for Claude

Ask Claude why the engine says +3. This plugin connects Claude to a Stockfish 17.1 server (free, no
sign-in) and adds a skill that makes Claude work like a chess coach with an engine on the desk: every line it gives
is checked, and every line comes with the idea behind it.

Paste a screenshot, a FEN or a game, and ask:
- "Why is this +3 for White?"
- "Why can't Black just take the bishop?"
- "What about 17...g6?"
- "Review my game and show me where it went wrong." (paste the PGN or the moves)

Claude analyses the position, checks every "why not this move?" with the engine, explains the reason
in plain words, and can publish a page where you can step through the lines on a board.

## Adding it to Claude
In Claude Code, add this repository as a plugin marketplace and turn on the plugin named chess-stockfish.

In claude.ai and the Claude apps, add the server as a custom connector named "Chess Explainer". Its
address is on the homepage linked from this plugin's listing. No sign-in is needed.

## What's inside
- The remote connector, with six tools:
  - analyse_position and check_move (read-only): engine lines, verdicts, win/draw/loss chances.
  - review_game (read-only): a quick review of a whole game, with turning points and accuracy.
  - show_line and publish_review_page: publish a public step-through board page.
  - send_feedback: passes on feedback you ask Claude to send to the developer.
- The explain-chess-position skill: how to read a board from a screenshot, test the moves a club player
  would consider, find the critical moment in a line, judge practical chances, and explain the idea, the
  plan and the lesson, with notes on board pages and game reviews.

## Contact
Open an issue in this repository, or use the support link on this plugin's listing.

## Privacy
The plugin runs nothing on your computer. It sends the server only what the tools need: positions (FEN), moves,
games (moves or PGN) for review_game, page titles and notes for published pages, and feedback you ask Claude to
pass on. The server never stores or shows PGN headers such as player names. It keeps game reviews for 24 hours,
usage records (tool, app, timing, settings, but no positions or moves) for 90 days, and feedback for a year;
published pages are public to anyone with the link. The full privacy policy is linked from this plugin's listing.

## Licence
The plugin is MIT licensed. Stockfish and python-chess are GPL-3.0 and run on the server.

Chess Explainer uses the Stockfish engine and is not affiliated with the Stockfish project.
