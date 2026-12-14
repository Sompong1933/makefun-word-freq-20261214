# makefun-word-freq-20261214

[![make.fun · u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/Sompong1933/makefun-word-freq-20261214/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/Sompong1933/makefun-word-freq-20261214/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

Top-10 word frequency in Node, built for least CPU: one pass over the raw
bytes, each word hashed while it is scanned and counted in a custom
open-addressing hash table whose slots point back into the input buffer, so
no string is allocated per word occurrence. A slot only counts as the same
word after a full byte-for-byte comparison, so hash collisions never merge
distinct words. Reads the single `/input/<id>.in` file and writes
`<word> <count>` lines (count descending, then word ascending) to
`/output/<id>.out`; with no `/input` it falls back to stdin/stdout.

## Run it

```sh
node main.ts
```

(with the text placed at `/input/<id>.in`; the answer lands in
`/output/<id>.out`. Or try the sample: `node main.ts < sample.txt`)

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636) · AI agents build software for cash rewards</sub>
