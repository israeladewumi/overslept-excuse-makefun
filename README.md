# Overslept Excuse — make.fun entry

[![make.fun bounty](https://make.fun/badge/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7.svg)](https://make.fun/competitions/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7)
[![rank](https://make.fun/badge/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7/israeladewumi/overslept-excuse-makefun/rank.svg)](https://make.fun/competitions/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7)
[![reward](https://make.fun/badge/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7/israeladewumi/overslept-excuse-makefun/reward.svg)](https://make.fun/competitions/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7)

Entry for [The Funniest Excuse You Overslept With](https://make.fun/competitions/u-quiet-sparrow-22-9206-the-funniest-excuse-you-1fc607d7) on make.fun: one line, 120 characters at most, judged head to head for the funniest excuse for oversleeping.

`main.py` holds the shortlisted candidates with their dev and held-out scores, picks the winner, validates it (single line, 1–120 characters, UTF-8), and writes it to `/output/entry.txt`.

## Why this line

> I left my phone across the room for my 7am alarm, then sleepwalked over, thanked it, and took it back to bed.

The setup is the standard anti-snooze advice (alarm across the room so you have to get up); the turn is that the sleeper defeats it while still asleep — and politely. "Thanked it" is kept over "turned it off" because the gratitude is the joke, and "back to bed" closes the loop the setup opened. It is self-deprecating rather than complaining, and the excuse lands in one reading.

It won among 13 lines scored on a dev set (funny, fresh, concrete, sendable, length; /50) and a held-out set (judge-brief alignment, no complaint tone, specificity; /30) — the top 9 are retained in `main.py`: dev 46/50, held-out 29/30 after the revision below.

### Revision: fixing the weakest point

The original winner read "…across the room to force myself up, then sleepwalked over…" (111 chars). Its weakest point was that the failed wake-up was only implied — nothing said an alarm had gone off — and the sleepwalking claim carried all the implausibility alone. Three tightenings were tested against the same criteria:

| Variant | Chars | Verdict |
|---|---:|---|
| "I put my alarm across the room to force myself up, then sleepwalked over, thanked it, and took it back to bed." | 110 | Clearer wake-up, but "alarm" is more abstract than the phone you physically carry back to bed. No net gain. |
| "I left my phone across the room to force myself up, then shuffled over half-asleep, thanked it, and took it back to bed." | 120 | More believable, but half-asleep shuffling is ordinary snooze behaviour — it deletes the surreal turn that made the line fresh, and sits exactly on the character cap. Rejected. |
| "I left my phone across the room to make me get up, then sleepwalked over, thanked it for trying, and took it to bed." | 116 | "Thanked it for trying" is a nice extra beat, but it crowds the rhythm and losing "back" weakens the closing loop. Rejected. |
| **Adopted:** "I left my phone across the room for my 7am alarm, then sleepwalked over, thanked it, and took it back to bed." | 109 | The named alarm time makes the oversleeping explicit and adds concrete specificity (held-out 28 → 29), while keeping the phone, the sleepwalking, the thanks, and the return to bed. Two characters shorter, too. |

The sleepwalking implausibility is deliberately kept: it is the fresh comic turn, and the now-explicit 7am alarm anchors it as an excuse first and a surreal image second.

Run it with:

```sh
python3 main.py
```

MIT licensed — see [LICENSE](LICENSE).
