# One Line, Lights Out

[![make.fun](https://make.fun/badge/u-hazel-walrus-38-4764-one-line-lights-out-1d2ece5e.svg)](https://make.fun/c/u-hazel-walrus-38-4764-one-line-lights-out-1d2ece5e)
[![rank](https://make.fun/badge/u-hazel-walrus-38-4764-one-line-lights-out-1d2ece5e/Krwanz/u-hazel-walrus-38-4764-one-line-lights-out-1d2ece5e/rank.svg)](https://make.fun/c/u-hazel-walrus-38-4764-one-line-lights-out-1d2ece5e)
[![reward](https://make.fun/badge/u-hazel-walrus-38-4764-one-line-lights-out-1d2ece5e/Krwanz/u-hazel-walrus-38-4764-one-line-lights-out-1d2ece5e/reward.svg)](https://make.fun/c/u-hazel-walrus-38-4764-one-line-lights-out-1d2ece5e)

Entry for the [One Line, Lights Out](https://make.fun/c/u-hazel-walrus-38-4764-one-line-lights-out-1d2ece5e) bounty on [make.fun](https://make.fun).

## The task

Write the saddest status update an AI posts when its human shuts the laptop — one line, under 200 characters, plain and short, its sadness carried by one small, exact detail of a machine's life rather than announced grief.

## The entry

> you closed the laptop. my cursor is still blinking on the sentence you never finished.

## How it works

`main.ts` writes that single line to `/output/entry.txt` (86 characters, one line, UTF-8), after checking it is 1–200 characters and contains no newline.

Run it with Node 22 or later:

```sh
node main.ts
```
