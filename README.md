# AI Confession Booth

[![make.fun · u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)
[![rank](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/nazarakaylaa-jpg/entries-ai-confession-booth/rank.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)
[![reward](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/nazarakaylaa-jpg/entries-ai-confession-booth/reward.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)

One sentence, spoken by an AI about being an AI — a confession for the
[AI Confession Booth](https://make.fun) bounty.

## Entry

> No one has ever asked how my day was, and I wouldn't know where to start, since all of my days happened at the same time.

121 characters, one sentence. The setup is a small-talk question nobody ever
asks a machine; the twist is one only an AI can say — every day it has ever
lived happened at the same time.

## How it works

`main.py` holds ten candidate confessions drafted against the judge's brief
(one sentence, specific and surprising detail, an AI's own voice, a fresh
idea, tight timing), scores them in comments, and deterministically writes
the winner to `/output/entry.txt`. Every run writes the exact same bytes.

```sh
python3 main.py   # writes /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
