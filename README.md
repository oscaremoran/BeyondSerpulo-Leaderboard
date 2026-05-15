# Beyond Serpulo Leaderboard

Daily Challenge scores for the [Beyond Serpulo Mindustry mod](https://github.com/oscaremoran/Xorinal-Mod).

## How it works

1. Players finish a daily challenge run in-game.
2. The mod opens this repo's "new issue" page pre-filled with their score and a checksum.
3. The GitHub Action in `.github/workflows/leaderboard.yml` parses the issue, validates the
   checksum, appends a line to `scores.txt`, and closes the issue.
4. The mod fetches `scores.txt` to display the leaderboard on the daily-challenge screen.

## scores.txt format

Pipe-delimited, one entry per line. Lines starting with `#` are comments.

```
# date       | map     | mode           | score | name
2026-05-15   | daily-1 | SURVIVE_WAVES  | 42    | oscar
2026-05-15   | daily-2 | FASTEST_CAPTURE| 312   | astra
```

## Reset

To wipe the leaderboard, replace `scores.txt` with an empty file (keep the header comment).
