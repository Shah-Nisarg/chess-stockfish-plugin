# Board pages with show_line

A page is a short lesson the user steps through, so it carries the reasoning as well as the moves.

- **Title:** the idea, not the opening ("Why Qh3 wins", "The f7 square cannot hold").
- **Summary:** 2-4 sentences with the verdict and the idea.
- **Lines:** the main line, plus the one or two tempting alternatives the user cares about and their refutations. Each line runs from the page's start position.
- **Notes:** one short note per move saying why it is played (notes[0] is the start position). Put the most care into the critical moment of each line.
- **Arrows:** `good` for the key idea, `threat` for what the opponent wants, `blocked` for a line or square that is shut.
- **Orientation:** `flip: true` when the user plays Black.

Every move and claim on the page comes from lines the tools returned. Pages are public, so leave out personal information.

Done when the user has the link and each line on the page has its reason in the notes.
