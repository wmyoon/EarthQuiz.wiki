Every question is worth up to **5,000** points, so a five-question round is worth 25,000.

After each answer the score is shown with one of four marks. Colour is never the only sign: each has its own symbol.

| Mark | Score |
|---|---|
| ● **Great** | 4,000 to 5,000 |
| ◐ **Good** | 2,000 or more |
| ○ **Close** | 500 or more |
| ✕ **Miss** | under 500 |

## Points

### Location

A pin anywhere inside the border scores 5,000. Outside it, the score falls with the distance from the pin to the border:

`score = 5,000 × e^(−10 × d ÷ D)`

`d` is the distance to the border in km. `D` is the distance across the whole map, corner to corner: about 15,518 km for World and 6,508 km for China. So the same miss costs more in China, where places are closer together.

| Distance outside the border | World | China |
|---|---|---|
| 50 km | 4,841 | 4,630 |
| 100 km | 4,688 | 4,288 |
| 250 km | 4,256 | 3,405 |
| 500 km | 3,623 | 2,319 |
| 1,000 km | 2,625 | 1,076 |
| 2,000 km | 1,378 | 231 |

### Population and area

What counts is how many times too big or too small the estimate is, so half the true figure and double it score the same.

| Estimate is out by | Score |
|---|---|
| up to ×1.1 | 5,000 |
| ×1.25 | 3,750 |
| ×1.5 | 2,500 |
| ×2 | 1,500 |
| ×3 | 500 |
| ×4 or more | 0 |

Between these the score follows a smooth curve, so a better estimate never scores less. For example, for a country of 60 million people, 55 to 66 million scores full marks, and 30 million or 120 million scores 1,500.

### Outline, capital and Chinese name

These are picked from a list, so they are right (5,000) or wrong (0). For some countries more than one city is accepted as the capital.

### Hints and skips

- A **hint** costs 750 points (15%). The button says so before you use it.
- A **skip** scores 0 and shows the answer.

### The other games

| Game | Points |
|---|---|
| **Pinpoint** | As for Location, above. |
| **Name It** | 5,000 for the right name within the first second, falling evenly to 0 at ten seconds. A wrong name scores 0. |
| **Size Off** | 1,000 for each right answer in the chain. |
| **Silhouette** | 5,000 on the first guess, and 800 less for each guess after it: 4,200, 3,400, 2,600, 1,800, 1,000. Not solved in six: 0. |
| **Characters** | 5,000 on the first tap, 2,500 on the second, then 0. |

## XP

Points measure one answer. XP adds up over time and sets your level.

### The Daily

`XP = (600 + score ÷ 40) × streak multiplier`

The multiplier starts at ×1 and grows by 0.25 for every full week of streak, up to ×2 from day 28.

| Daily score | Streak | XP |
|---|---|---|
| 20,000 | 1 day | 1,100 |
| 20,000 | 14 days | 1,650 |
| 25,000 (perfect) | 28 days or more | 2,450 |

World's Daily and China's each earn XP.

### Practice (every other game)

Each answer earns XP by its mark: Great 4, Good 2, Close 1, Miss 0.

- **Size Off** earns 4 for each right answer. A new best chain earns a bonus that grows with its length: 5 × n² for each link n beyond your old best.
- **Name It** earns 4 for each right pick beyond what guessing would get.
- **Review** earns 18 for a round that scores, whatever the score, because it asks about the places you find hardest.

Practice XP counts in full up to 600 in a day (UTC). After that, a quarter.

## Levels

Level 2 costs 125 XP. Each level after that costs 850 more than the one before.

| Level | XP needed in all |
|---|---|
| 2 | 125 |
| 3 | 1,100 |
| 5 | 5,600 |
| 10 | 31,725 |
| 20 | 147,725 |
| 50 | 1,005,725 |

## Streaks

Your streak is the number of days in a row you've played, counted in UTC days. Finishing the day's Daily extends it, and a finished Review keeps it.

Every 7 days of streak earns a **freeze**, and you can hold two. If you miss a day, a freeze covers it automatically the next time you play.

## Where this is in the code

Every rule on this page is a small function with tests: points in [`src/engine/scoring.ts`](https://github.com/wmyoon/EarthQuiz/blob/master/src/engine/scoring.ts), XP, levels and streaks in [`src/engine/levels.ts`](https://github.com/wmyoon/EarthQuiz/blob/master/src/engine/levels.ts).
