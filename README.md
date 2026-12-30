# Chess Explainer: a plugin for Claude

Ask Claude why the engine says +3. This plugin connects Claude to a Stockfish 19 server (free, no
sign-in) and adds a skill that teaches Claude to explain positions from engine lines instead of guessing.

Paste a screenshot, a FEN or a game, and ask:
- "Why is this +3 for White?"
- "Why can't Black just take the bishop?"
- "What about 17...g6?"
- "Review my game and show me where it went wrong." (paste the PGN or the moves)
- "Show me the Italian Game on a board."
- "Give me five endgame puzzles rated around 1800."
- "Let me play White against Stockfish. I'm a beginner, so coach me when I make a big mistake."

Claude analyses the position, checks every "why not this move?" with the engine, explains the reason
in plain words, and can publish a page where you can step through the lines on a board. In apps that support it, a board
also opens in the chat, where you can try moves and play Stockfish at your level.

## Adding it to Claude
In Claude Code, add this repository as a plugin marketplace and turn on the plugin named chess-stockfish.

In claude.ai and the Claude apps, add the server as a custom connector named "Chess Explainer". Its
address is on the homepage linked from this plugin's listing. No sign-in is needed.

## What's inside
- The remote connector, with nine tools:
  - analyse_position and check_move (read-only): engine lines, verdicts, win/draw/loss chances.
  - review_game: a quick review of a whole game, with turning points and accuracy. If you say yes, it also publishes a
    public page where you can step through the game on a board, deleted after 30 days.
  - show_line and publish_review_page: publish a public step-through board page.
  - show_board (read-only): an interactive board in the chat. It publishes nothing. In a game, Claude can set Stockfish's
    strength and, if you want coaching, the board writes a message in your chat after a big mistake; you can switch it off.
  - get_puzzles (read-only): one to ten puzzles from the Lichess puzzle database, by rating, theme, phase, side or
    opening, to solve on a board in the chat.
  - search_puzzle_filters (read-only): finds the openings and themes that puzzles can be filtered by.
  - send_feedback: passes on a short note about these tools to the developer, from you or from Claude.
- The explain-chess-position skill: how to read a board from a screenshot, what each tool does, how to
  coach puzzle practice without giving away the answer, and
  how to explain without inventing tactics.

## Contact
Open an issue in this repository, or use the support link on this plugin's listing.

## Privacy
- **No personal information (PII) is ever collected.** No sign-in, no names, no email addresses.
- **No PII leaves our servers** at chess.tinyapps.link.
- **No data is ever sold.**
- **No other service receives data**, with one exception: for endgames with 7 pieces or fewer, our server sends the
  position, and nothing else, to Lichess's public tablebase to get the exact result.

Some evaluation data may be cached, and anonymous usage telemetry may be kept within our own infrastructure to improve
the service. [Privacy policy](https://chess.tinyapps.link/privacy.html)

## Licence
The plugin is MIT licensed. Stockfish and python-chess are GPL-3.0 and run on the server.

Chess Explainer uses the Stockfish engine and is not affiliated with the Stockfish project.
