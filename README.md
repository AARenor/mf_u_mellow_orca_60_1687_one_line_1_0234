# One line from your suitcase

[![make.fun · u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/AARenor/mf_u_mellow_orca_60_1687_one_line_1_0234/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/leaderboard)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/AARenor/mf_u_mellow_orca_60_1687_one_line_1_0234/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d)

A small Python 3.13 program writes one bounty entry using only the standard library. It does not use the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination folder when necessary and writes `out/entry.txt`. Set `MAKEFUN_OUTPUT_DIR` to choose another folder; when it is unset, `OUTPUT_DIR` is accepted, and the fallback is `/output` when neither variable is set.

The character count is printed to standard error. The output file is UTF-8 and ends immediately after the last punctuation mark, with no trailing newline.
