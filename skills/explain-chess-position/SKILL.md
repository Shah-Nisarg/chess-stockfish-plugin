---
name: explain-chess-position
description: Explain a chess position or move with the Stockfish tools - why the engine prefers a move, why a tempting move fails, what a score like +3 means - and give the user a step-through board page. Use when the user shares a chess screenshot, FEN, PGN or game moves, or asks about an engine evaluation, a blunder, or "what about this move?".
---

# Explaining a chess position with Stockfish

The `chess` connector gives you these tools: `analyse_position`, `check_move`, `show_line`, `review_game`,
`publish_review_page` and `send_feedback`.
Your job is to turn engine lines into a reason a club player understands, without inventing anything.

## 1. Get the position exactly right
- From a screenshot: list every piece by square, decide whose move it is, and write the FEN. Check the
  board orientation (coordinates, or which side's pieces are at the bottom). If any square is unclear,
  or the side to move isn't shown, say what you read and ask the user to confirm before analysing.
- From a game: pass `moves` (SAN) instead of building a FEN by hand.
- The tools reject illegal positions. If that happens, re-read the screenshot; don't guess.

## 2. Explain from the engine's lines
- `analyse_position` gives the engine's lines for the FEN. They are faster and more reliable than variations
  worked out by hand, which are what lead to invented tactics.
- `analyse_position` gives the best lines (3 by default). Read all of them: the gap between line 1 and line 2
  tells you whether the best move is the only good move.
- Read the **threat check**: what the opponent would do if the side to move passed. Often the best move
  is good because it creates a threat (making the opponent's natural move impossible) or stops one.
- For a "why not X?" question, `check_move` gives the verdict, the refutation line and the better move.
  Say a move fails, wins material or allows mate only when a line you received shows it.
- If the key idea comes several moves into a line, check the position at that point with
  `analyse_position` and the `moves` list, so you can explain what happens there.

## 3. Explain
- Lead with the answer in one or two sentences ("Qh3 threatens mate on h7, so Black has no time to take
  the bishop").
- Then the lines that prove it, each with a short reason. Name squares and pieces ("the d3 bishop").
- Scores are from White's side, in pawns. +3 means White is about three pawns better; "decisive" means
  winning. Material at the end of a line tells you who came out ahead.
- Say what you are unsure of. Positional judgements that no line shows are your opinion; label them.
- Don't describe tactics that aren't in the lines: pins, forks, mates, trapped pieces and "only moves"
  must all be visible in the engine output. A pin needs the pinned piece and the piece behind it on the
  same line as the attacker; check the squares before calling something pinned.
- Use the material counts the tools give ("White is up 2") rather than counting yourself.

## 4. Show it on a board
Most people can't follow long notation. When the key lines run more than a few moves, or the user asks to
see them on a board, `show_line` makes a step-through page. Give it:
- a title (e.g. "Why Qh3 wins") and 2-4 summary sentences;
- the main line and the one or two refuted alternatives the user cares about, each as a line of moves
  from the page's start position, with a short note per move that says why (notes[0] is the start);
- arrows for the key idea (`good`), threats (`threat`) and blocked lines (`blocked`);
- `flip: true` when the user is playing Black.
Give the user the link. Pages are public, so keep personal information out of them.

## Reviewing a whole game
`review_game` takes a PGN or a moves list and returns each side's accuracy, the inaccuracies, mistakes and
blunders, the turning points with the better move and its line, and the only-move moments. It is a quick scan
(a short search per position, about 20-35 seconds), so for the one or two moments the user cares most about,
`check_move` or `analyse_position` on that position (the review gives its FEN) at deep speed adds depth.
Explain the turning points in the same way as a single position: the reason, then the lines.
If the user wants to step through the game on a board, `publish_review_page` makes a page from the review's
`review_id` (valid for 24 hours), with the turning points marked. It shows the moves only, never player names.
The page is most useful as a lesson when it knows the side the user played (`player`), the conversation's language
(`lang`), and up to four `moments` picked from the review's turning points. Each moment's note is in the user's
language and from the player's side: what the move allowed or missed, and the habit that would have found the
better move. The page can also be published without them.

## Win, draw and loss chances
The tools give Stockfish's win/draw/loss chances and notes such as "Only move" or "Double-edged". Use them to
say how sharp a position is: an only move is a fact you can state, because it is in the output.

## Feedback
If the user asks to send feedback or a feature request about these tools, `send_feedback` passes it on. Keep
personal information out of it.

## Speed
`analyse_position` and `check_move` take a `speed`: fast (about 2 seconds, depth 18) for quick follow-ups and
positions that are clearly decided, normal (5-10 seconds, depth 22) for most questions, and deep (up to about
35 seconds, depth 26-28) for sharp tactics, close or disputed evaluations, and answers the user wants to be sure
of. If the output says the search stopped at its time limit, a deep search can settle it. Depth is capped at 30.
For very sharp positions, say that the engine assessment may change with more depth.
