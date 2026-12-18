## Review

Places you found hard come back, just before you'd forget them. This is called spaced repetition: what you get right comes back less often, and what you miss comes back soon.

### How it works

EarthQuiz keeps one card for each place and kind of question you've been asked: "France: capital" is one card, "France: area" another. Every scored answer, in any game, updates its card:

| Your answer | The card comes back |
|---|---|
| 5,000 without a hint | after the longest wait |
| 4,000 or more | later |
| 2,000 to 3,999 | sooner |
| under 2,000 | soon |

Two things keep this honest:

- A high score that wasn't really knowledge counts as "sooner": a pin that lands just over the border in the next country, for example. For a location, knowing it means the pin is inside the border, or within 1% of the distance across the map (about 155 km for World, 65 km for China).
- A right pick from four choices shows you recognised the name, not that you could recall it, so it never earns the longest wait.

Waits are counted in days. The scheduling is [FSRS](https://github.com/open-spaced-repetition/ts-fsrs), an open-source method also used by flashcard apps.

### A Review round

Up to ten questions, the most overdue first, each about a different place. Review appears on Play when something is due. The other games also lean towards places with a card due, and rest the ones you know well.

## Passport

### Stamps

A place is stamped once you've shown you know it: a strong answer, without a hint, in **two different kinds of question** on **two different days**. Days are UTC days.

A stamp is kept for good, even after later misses. It records what you showed, not a grade.

A right pick from four choices (Name It) doesn't count towards a stamp, so a lucky guess can't stamp a place.

### Medals

Each region has a medal, from the average of your last ten scored answers on places in it:

| Medal | Average |
|---|---|
| Gold | 4,500 or more |
| Silver | 3,750 or more |
| Bronze | 3,000 or more |

With fewer than ten answers there is no medal yet.

## Where this is in the code

[`src/engine/srs.ts`](https://github.com/wmyoon/EarthQuiz/blob/master/src/engine/srs.ts) (Review) and [`src/engine/passport.ts`](https://github.com/wmyoon/EarthQuiz/blob/master/src/engine/passport.ts).
