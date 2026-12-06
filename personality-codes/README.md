# Who's Behind the Code?

A browser game about passwords as personality portraits. Open `index.html` in any modern browser; there is no build step.

Someone who knows nothing about computers makes a code like `jim2016icecreamgiraffe` (name, birth year, favourite things). A real hacker hides the same facts in something like `x3n0m0r#-3@g/`. You meet a person (name, age, how good they are with computers, what they like) and pick the password they really made from four choices.

## Modes

- **Play built-in codes:** meet five random people from a cast of 16 characters, from Newbies to Elite hackers.
- **Play a friend's code:** paste a share key (`WHO1-...`), or several on separate lines, and guess the password of the person your friend made.
- **Make your code:** enter a name, age, computer level and up to three likes. The game builds the code live (use **Remix** for another version) or you can write your own. Then play it, save it, or copy the share key for a friend.

## How a round works

Each person comes with four passwords. One is real. The others are near-misses, and each one gets one thing wrong: the wrong birth year, the wrong name, something they don't like, or a style that is too fancy or too simple for how good they are with computers. Harder people are worth more (60 to 140 points). The hint removes two wrong passwords but halves the points. After you choose, the real password is coloured piece by piece and every wrong one says what was wrong with it.

## Computer levels

| Level | Style | Example (Jim, 10, ice cream, giraffe) |
| --- | --- | --- |
| 1 Newbie | plain words squashed together | `jim2016icecreamgiraffe` |
| 2 Learner | capitals, short year, `!` | `Jim16IceCreamGiraffe!!` |
| 3 Gamer | vowels as numbers, underscores | `j1m_2016_1c3cr34m_g1r4ff3` |
| 4 Hacker | backwards, no vowels, symbols, shuffled | `iccrm-61~9rff~mij` |
| 5 Elite | chopped, disguised, random capitals, decoys, shuffled | `&&!cECRea^9ir@f#61%j!M` |

Best score and saved codes stay in the browser's local storage.
