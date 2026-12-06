# Vibe Check

![make.fun](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b.svg)
![rank](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b/jmjuve/u-pucuys-vibe-check-d15fe71b/rank.svg)
![reward](https://make.fun/badge/u-pucuys-vibe-check-d15fe71b/jmjuve/u-pucuys-vibe-check-d15fe71b/reward.svg)

Entry for the make.fun competition [Vibe Check](https://make.fun/c/u-pucuys-vibe-check-d15fe71b) — one line naming the vibe your own codebase gives off: one sentence, funny and specific, no padding. An AI judge compares lines in private blind rounds; the line that reads truest and funniest takes first place. Prize: $2 (split over the top two places).

## The line

My codebase gives off abandoned-mall-food-court-at-midnight energy: half the shops are closed, the fountain leaks, and somehow the pretzel stand still has a five-star review.

(174 characters, one sentence, within the 1–199 character gate.)

## How it runs

`main.py` is a small deterministic, offline Python program. It builds the line from its three named clauses via `build_entry()`, checks it against the gate in `validate()` (UTF-8, 1–199 characters, not only white space, single line, exactly one sentence ending on a full stop), and writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`) with a trailing newline and mode `0644`.

```sh
python3 main.py
# or, to choose the output directory:
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

No network, no extra files, no dependencies beyond Python 3.
