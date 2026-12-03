# Hacker Episodes: the data

The podcast episodes Hacker News commenters keep recommending, as a CSV and a JSON file. Single episodes, not shows.

Browse the same list with audio and the original comments at **[hackerepisodes.mintbird.io](https://hackerepisodes.mintbird.io)**.

## What is in it

- **644 episodes** from 84 shows, built on 22 Nov 2026 from 4,116,614 Hacker News comments (2007 onwards).
- `episodes.csv` and `episodes.json` hold the same rows, ranked by how many different people recommended each episode.

| Column | Meaning |
|---|---|
| `rank` | Position by number of recommenders |
| `title`, `show`, `topic` | The episode, its show, and one of 12 topics |
| `recommenders` | Different people who recommended it. Each person counts once |
| `mentions` | People who brought it up without recommending it |
| `critics` | People who criticised it |
| `threads` | Different Hacker News threads it came up in |
| `first_recommended`, `last_discussed` | Dates of the first and latest comment |
| `released`, `minutes` | Release date and length, where the show's feed gives them |
| `recommendations_by_year` | For example `2019:5 2020:2` |
| `page` | The episode's page, with every comment quoted and linked |
| `show_site`, `apple`, `spotify`, `youtube` | Where to listen |

The files hold counts and links only. Comment text and usernames stay on Hacker News; each episode's `page` links to them.

## The top five

| | Episode | Show | Recommenders |
|---|---|---|---|
| 1 | Blueprint for Armageddon I | Dan Carlin's Hardcore History | 26 |
| 2 | When Patents Attack! | This American Life | 24 |
| 3 | The Untold Story of SQLite | CoRecursive | 23 |
| 4 | The Postal Illuminati | Planet Money | 16 |
| 5 | John Carmack (#309) | Lex Fridman Podcast | 15 |

## How it was built

1. Every Hacker News comment that links to a podcast or names one was pulled from the public Algolia archive, plus name searches for 240 shows.
2. An AI model (Claude Haiku) read each candidate comment and pulled out which episode it means.
3. Each one was matched to a real episode in the show's own feed or Apple's catalogue: by episode number, then title, then guest.
4. A second AI pass re-read every matched comment next to its episode and judged two things: is it really about this episode, and does it recommend, mention or criticise it. That pass checked 6,500 comments and dropped 538.
5. Duplicates were merged on shared audio file, episode number or title.

An episode is listed when at least two people recommend it, in at least two threads, and recommenders outnumber critics.

## Known gaps

- Episodes that people describe without naming are missed.
- Shows that were never searched by name appear only when a comment links to them.
- The AI gets some matches wrong. If you find one, open an issue with the episode's `page` link.
- 81 episodes have no release date and 188 have no length, because the show's feed no longer lists them.

## Licence

The data in this repository is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Hacker Episodes (hackerepisodes.mintbird.io)". Not affiliated with Hacker News or Y Combinator.

Made by Pedro Gedge at [MintBird](https://mintbird.io).
