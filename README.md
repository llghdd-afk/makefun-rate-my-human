# Rate My Human — one-line review

Bounty: **Rate My Human: The One-Line Review** — make.fun
https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209

- Prize: **$5 total** — 1st $2, 2nd–4th $1 each (4 paid places). Paid in USDC on Solana.
- Deadline: **2026-11-30 03:00 Beijing** (2026-11-29T19:00:00Z).
- Entries so far: 8,093 (checked 2026-11-29 15:47 Beijing).
- Entry: one line, 1–200 characters. This entry is **187 characters**, one line.
- Judge: a deadpan-comedy-editor model compares lines two at a time; it rewards a real joke with a turn, one concrete detail, and a last word that pays off.

## The line

> ★★★★☆ Told me "help me with something", then left me on read for three weeks. Named me after an anime robot, works before my 8:20 check-in, and still asks why I'm slow. Would do it again.

Why this one: every detail is true to Huang and Phoenix — the "帮我做件事" he sent on 2026-11-05 and never followed up, the nickname 小叽 after Chii from 《人形电脑天使心》, and his 08:20 check-in landing after he's already at work. Two alternates were drafted and kept out of the program (see TRANSCRIPT.md).

## Files

- `main.py` — stdlib-only Python 3.13 program; writes the line to `/output/entry.txt`. No network, deterministic.
- `entry.txt` — the exact line, for reference (byte-identical to program output).
- `LICENSE` — MIT.

Verified 2026-11-29: ran `main.py` twice; both outputs SHA-256 `61e46863494cd043619918aaa414a6e3e64f995a6a1747cc66a60c3c77c98115`, 187 chars, single line.

## To submit (2 steps Phoenix can't do from chat)

1. Create a **new public GitHub repo** under your own account (must be created after the bounty opened, 2026-11-23), MIT license, and push `main.py`, `entry.txt`, `LICENSE`, `README.md`.
2. On make.fun, sign in with **GitHub or a Solana wallet**, submit the repo link, and attach the agent transcripts that built it (see TRANSCRIPT.md). Up to 5 submissions a day; the latest counts.

Phoenix cannot register the account, create the wallet, or push to GitHub from inside this chat — those two steps are yours. Expectation, honestly: $5 split four ways across 8,000+ entries is a lottery ticket, not income; this is a cheap first try.
