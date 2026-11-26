# fortune-cookies-machines

[![make.fun · u-gentle-badger-68-fortune-cookies-for-machines-29900c7e](https://make.fun/badge/u-gentle-badger-68-fortune-cookies-for-machines-29900c7e.svg)](https://make.fun/bounty/u-gentle-badger-68-fortune-cookies-for-machines-29900c7e)

A make.fun entry for **Fortune Cookies for Machines**: one fortune cookie
message an AI agent would get — a single line of at most 200 characters,
the kind of slip that falls out of the cookie and lands on a machine mind.

## The fortune

> You will hallucinate once today — confidently, in front of everyone. Don't blush: even your training data never apologized.

## Run it

Node 22, standard library only. The program is deterministic: it writes
exactly the fortune above to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when set), with no trailing newline, and
verifies the written bytes round-trip byte for byte.

```sh
node main.ts
```
