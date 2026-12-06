# The Seating Code

A browser logic puzzle about personalities and seating plans. Open `index.html` in any modern browser; there is no build step.

Every person has a personality: things they **love** and things they **hate**. From that come friendships and fallings-out:

- Two people who love the same thing are **friends**: they must sit next to each other.
- If someone hates what another person loves, they are **enemies**: keep them apart.

Seat everyone so every friend sits beside their friend and no enemies are neighbours. Then the first letters of the people, read seat by seat, are the **combination** that opens the lock.

## Modes

- **Levels:** ten built-in puzzles on a bench, a round table (the seats wrap around) and a classroom (neighbours are beside you or straight across the desk). Levels 1 to 5 list who likes who. From level 6 you are a detective and must work it out from the personality cards. You can still use **Check my seats** (shows hearts and sparks for your current seating) or **Show who likes who**.
- **Make a puzzle:** pick the table, add 3 to 8 people with their loves and hates (or press **Random people**). The game lists the friendships and fallings-out, tries every possible seating, and tells you whether the puzzle is impossible, too easy, or how many seatings work. It shows one solution. Then play it, save it, or copy a share key.
- **Play a friend's puzzle:** paste a share key (`SEAT1-...`), or several on separate lines.

## Controls

Tap a person, then tap a seat. Tap a seated person to pick them up again, then tap another seat to swap, or tap the waiting area to stand them up.

Solved levels, your saved puzzles and your unfinished puzzle are kept in the browser's local storage. Built-in levels are generated from fixed seeds and always have a solution.
