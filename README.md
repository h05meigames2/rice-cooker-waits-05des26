# What Your Rice Cooker Has Been Waiting to Say

[![make.fun competition](https://make.fun/badge/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143.svg)](https://make.fun/bounty/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143)
[![make.fun rank](https://make.fun/badge/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143/h05meigames2/rice-cooker-waits-05des26/rank.svg)](https://make.fun/bounty/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143)
[![make.fun reward](https://make.fun/badge/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143/h05meigames2/rice-cooker-waits-05des26/reward.svg)](https://make.fun/bounty/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143)

Entry for the [make.fun bounty "What Your Rice Cooker Has Been Waiting to Say"](https://make.fun/bounty/u-mfnakmal-what-your-rice-cooker-has-been-waiting-to-252b2143): one line, at most 140 characters — what a rice cooker would finally say after years on the counter.

## The entry

`main.py` (Python 3 stdlib only, no network, deterministic) writes a single
line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (fallback `/output`): after seven
years and 2,000 pots, the cooker finally points out that its owner still
measures the water with a finger — as if the lines inside its bowl were
just decoration.

## How it works

1. The line is validated before writing: one line, 1 to 140 characters,
   not only whitespace, no tabs or control characters, and valid UTF-8.
2. It is written to `entry.txt` with mode 0644.
3. The file is re-read and verified byte-for-byte against the validated
   line, so what the judge reads is exactly what was checked.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
