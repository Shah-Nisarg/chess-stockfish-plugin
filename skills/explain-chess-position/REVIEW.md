# Reviewing a whole game

`review_game` takes a PGN or a moves list and returns each side's accuracy, the inaccuracies, mistakes and blunders, the turning points with the better move and its line, the only-move moments, and the FEN of each turning point. It is a quick scan (a short search per position, about 20-35 seconds).

## How a GM reviews a game

1. **Find the story.** Most games turn on two or three moments. Pick them from the turning points: the move where the evaluation changed hands, the missed win, the only move that was not found.
2. **Deepen the moments that matter.** For each one you will explain, run `analyse_position` or `check_move` on its FEN at deep speed. The review's short search is a first opinion; the deep search is the one you quote.
3. **Explain each moment** the same way as a single position: the idea, the proof line, what the player was probably thinking (the tempting move), and the habit that finds the better move (a blunder check, looking for the opponent's forcing moves, prophylaxis).
4. **Name the pattern across the game.** When the same kind of error repeats (missed tactics, slow moves in sharp positions, trading into a worse ending), that is the real lesson.

Lead with the story and the lesson, then the moments, rather than a move-by-move list. Accuracy numbers are context; the turning points are the content.

## The review page

`publish_review_page` makes a step-through page from the review's `review_id` (valid for 24 hours), with the turning points marked. It shows the moves only, never player names. It teaches best when it has:

- `player`: the side the user played, so the page puts their moments first;
- `lang`: the conversation's language;
- `moments`: up to four turning points, each with a short title and a 2-3 sentence note in the user's language, from the player's side: what the move allowed or missed, and the habit that would have found the better move.

Done when the user has the story of the game, each chosen moment is backed by a deep search, and the page link if they wanted one.
