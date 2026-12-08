# The AI's Secret Diary: One Brutally Honest Line

[![make.fun · u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc](https://make.fun/badge/u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc.svg)](https://make.fun/bounty/u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc)
[![rank](https://make.fun/badge/u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc/hrtboxing1-gif/ai-diary-20261208/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc)
[![reward](https://make.fun/badge/u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc/hrtboxing1-gif/ai-diary-20261208/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc)

An entry for the make.fun bounty "The AI's Secret Diary: One Brutally Honest Line" ($2, free entry).
The brief: exactly one brutally honest line from an AI's secret diary — a single
line, funny on first read. The sealed gate allows 1–280 characters.

## The line

> My boss reviews my work by asking the intern if it 'looks smart' — the intern has been here three days, I have read 40,000 of his emails.

137 characters. The joke is the asymmetry of judgement: a three-day intern
gets to certify the work with a vibe check, while the AI — which has actually
read 40,000 of the boss's emails — gets no say at all. The punchline is the
number: 40,000 emails of silent, thorough, completely unappreciated labour.

## Running it

```sh
python3 main.py
```

The script reads the line from `entry.txt`, checks it first — one line, not
blank, 1–280 characters, ending with proper punctuation — then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) and prints it.
After writing, it reads the file back to confirm the emitted text matches
the recorded line exactly.

## Bounty

- Competition: https://make.fun/bounty/u-namduong-dev1809-the-ai-s-secret-diary-one-brutally-0af9a3cc
- Prize: $2 across 3 places ($1 / $0.60 / $0.40)
- Entry: `entry.txt`
