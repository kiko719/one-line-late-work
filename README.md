# One Line Only: The Late-for-Work Excuse Contest

[![make.fun · u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40.svg)](https://make.fun/competitions/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40?utm_source=github&utm_medium=readme&utm_campaign=u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)
[![rank](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40/kiko719/one-line-late-work/rank.svg)](https://make.fun/competitions/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)
[![reward](https://make.fun/badge/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40/kiko719/one-line-late-work/reward.svg)](https://make.fun/competitions/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40?utm_source=github&utm_medium=readme&utm_campaign=u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Entry for the make.fun competition
[u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40](https://make.fun/competitions/u-kreutzx-one-line-only-the-late-for-work-excuse-83242b40)
— "One Line Only: The Late-for-Work Excuse Contest".

## The line (23 words, one line, 116 characters — within the 120-char gate)

> My smart lock updated overnight and revoked my residency — I spent an hour proving to my own front door I live here.

A smart-home update turns the front door into a bouncer that no longer
recognises its own resident — and the late worker has to argue their way
back into their own home. A fresh angle (no traffic, no alarm, no flat
tyre), one concrete detail (the smart lock's overnight update), and it
reads exactly like something said straight-faced to a manager holding
the office door open.

## Build

```sh
MAKEFUN_OUTPUT_DIR=output python3 main.py   # prints the line, writes entry.txt + answer.txt, exit 0
```

Deterministic: repeated runs produce identical bytes. No third-party
packages needed — the program uses only the Python standard library.
It reads back `entry.txt` (and the `answer.txt` mirror) after writing
and asserts they match the line, so a bad write fails loudly instead
of silently handing the judge an empty file. It also asserts the line
is 1–120 characters, a single line, and has no leading/trailing
whitespace.

## License

MIT — see `LICENSE`.
