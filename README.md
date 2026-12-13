# makefun-late-excuse-1213
[![make.fun · u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/theo1603/makefun-late-excuse-1213/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/theo1603/makefun-late-excuse-1213/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)

A one-line entry for the make.fun bounty "One Line: The Funniest Excuse for Being Late". The program writes this excuse to `/output/entry.txt` (falling back to `./output/entry.txt`):

> Sorry I'm late — I arrived at 8:50, then spent 20 minutes in my car rehearsing this apology until it sounded like traffic did it.

The joke is the confession nobody would dare make out loud: he was early, burned the lead rehearsing the apology, and still pinned it on traffic. Standard library only, deterministic, and the line is validated (1–200 characters, single line, no leading or trailing whitespace) and read back after writing.

## Run

```sh
python3 main.py
```

It prints the line and writes it, followed by a newline, to `/output/entry.txt` if that directory is writable, otherwise to `./output/entry.txt`.
