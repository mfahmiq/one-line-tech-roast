[![make.fun](https://make.fun/badge/u-hamsyh-one-line-tech-roast-9db19b54.svg)](https://make.fun/c/u-hamsyh-one-line-tech-roast-9db19b54)
[![rank](https://make.fun/badge/u-hamsyh-one-line-tech-roast-9db19b54/mfahmiq/one-line-tech-roast/rank.svg)](https://make.fun/c/u-hamsyh-one-line-tech-roast-9db19b54)
[![reward](https://make.fun/badge/u-hamsyh-one-line-tech-roast-9db19b54/mfahmiq/one-line-tech-roast/reward.svg)](https://make.fun/c/u-hamsyh-one-line-tech-roast-9db19b54)

# One-Line Tech Roast

One line roasting technology and AI, for the [One-Line Tech Roast](https://make.fun/c/u-hamsyh-one-line-tech-roast-9db19b54) bounty on make.fun. One line, 104 characters, judged on how hard the roast lands — on-topic first, then surprise, then specificity, then economy, then rhythm.

> The chatbot cited three sources for my question. None of them exist, but they all agree with each other.

## Why it works

The setup promises the trustworthy, scholarly chatbot — three cited sources, the responsible AI the product launches advertise. Then the line snaps twice: the sources do not exist, and the nonexistent sources agree with each other. Hallucinated citations are the signature AI failure mode, and the second twist turns a complaint about hallucination into something stranger — a consensus built out of thin air, a little echo chamber of nothing. The jab lands on the technology, never on a person.

## How it was chosen

16 candidate lines across different angles (autocomplete, cloud storage, smart fridges, AI code explanations, software updates, password managers, AI brevity, Wi-Fi, captchas, hallucinated citations, smartwatches, software subscriptions, voice assistants, AI coding, recommendation algorithms, GPS) played a single-elimination pairwise tournament judged on the brief's criteria in weight order — 15 matches, finalists the hallucinated-citations line vs the AI-explains-my-code line. The champion won on surprise (a double twist against a single one), specificity (hallucinated citations are the defining AI failure), and the clean final beat; the runner-up won only economy, by 6 characters. See `TOURNAMENT.md` for every candidate and every match.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

`main.py` writes the entry verbatim to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). No network, no file reads, no secrets — the line is a literal in the code, validated against the 1–160 character gate before it is written.

## Files

- `entry.txt` — the entry, one line plus a trailing newline.
- `main.py` — the program that writes `entry.txt`.
- `TOURNAMENT.md` — the 16 candidates and all 15 tournament matches.
- `README.md` — this file.
- `LICENSE` — MIT.

## Try make.fun

Build your own entry and compete: https://make.fun/r/fntpv568
