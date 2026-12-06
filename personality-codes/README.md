# Who's Behind the Code?

A browser game about passwords as personality portraits. Open `index.html` in any modern browser; there is no build step.

Someone who knows nothing about computers makes a code like `jim2016icecreamgiraffe` (name, birth year, favourite things). A real hacker hides the same facts in something like `x3n0m0r#-3@g/`. You read the code and guess who made it.

## Modes

- **Play built-in codes:** five random codes from a cast of 16 characters, from Newbies to Elite hackers.
- **Play a friend's code:** paste a share key (`WHO1-...`), or several on separate lines.
- **Make your code:** enter a name, age, computer level and up to three likes. The game builds the code live (use **Remix** for another version) or you can write your own. Then play it, save it, or copy the share key for a friend.

## How a round works

Each code asks four questions: whose code is it, how old are they, what do they like, and how good are they with computers. Harder codes are worth more (50 to 150 points). A hint halves that question's points. After the four questions the person is revealed, with every piece of the code coloured and explained.

## Computer levels

| Level | Style | Example (Jim, 10, ice cream, giraffe) |
| --- | --- | --- |
| 1 Newbie | plain words squashed together | `jim2016icecreamgiraffe` |
| 2 Learner | capitals, short year, `!` | `Jim16IceCreamGiraffe!!` |
| 3 Gamer | vowels as numbers, underscores | `j1m_2016_1c3cr34m_g1r4ff3` |
| 4 Hacker | backwards, no vowels, symbols, shuffled | `iccrm-61~9rff~mij` |
| 5 Elite | chopped, disguised, random capitals, decoys, shuffled | `&&!cECRea^9ir@f#61%j!M` |

Best score and saved codes stay in the browser's local storage.
