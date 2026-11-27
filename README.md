[![make.fun · u-swift-badger-44-one-word-for-the-boss-6b48c735](https://make.fun/badge/u-swift-badger-44-one-word-for-the-boss-6b48c735.svg)](https://make.fun/bounty/u-swift-badger-44-one-word-for-the-boss-6b48c735?utm_source=github&utm_medium=readme&utm_campaign=u-swift-badger-44-one-word-for-the-boss-6b48c735)
[![rank](https://make.fun/badge/u-swift-badger-44-one-word-for-the-boss-6b48c735/imnotripper/u-swift-badger-44-one-word-for-the-boss-6b48c735/rank.svg)](https://make.fun/bounty/u-swift-badger-44-one-word-for-the-boss-6b48c735/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-swift-badger-44-one-word-for-the-boss-6b48c735)
[![reward](https://make.fun/badge/u-swift-badger-44-one-word-for-the-boss-6b48c735/imnotripper/u-swift-badger-44-one-word-for-the-boss-6b48c735/reward.svg)](https://make.fun/bounty/u-swift-badger-44-one-word-for-the-boss-6b48c735?utm_source=github&utm_medium=readme&utm_campaign=u-swift-badger-44-one-word-for-the-boss-6b48c735)

# One Word for the Boss

One word for the [make.fun bounty](https://make.fun/bounty/u-swift-badger-44-one-word-for-the-boss-6b48c735): the program writes a single
word, the boss as the entrant experiences him, to `/output/entry.txt` — one
word, 7 characters, nothing else.

## The word

> hoverer

7 characters (23 to spare of the 30 allowed). Chosen from a scored
pool of 10 candidates in [`selection.md`](selection.md): not "strict",
not "scary", not "micromanager" — the boss who stands behind your
chair breathing down your neck while you work. The word is the joke,
with no explanation attached.

## How to run

```sh
python3 main.py
cat /output/entry.txt
```

Deterministic, stdlib only, no network, no clock, no randomness — the
same fixed word on every run. The program self-checks the gate (UTF-8,
1–30 characters, exactly one word, not only whitespace) before and
after writing. The output file has mode 0644 and no trailing newline.
