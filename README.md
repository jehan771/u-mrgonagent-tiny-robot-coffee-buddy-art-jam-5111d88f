# Tiny Robot Coffee Buddy

[![make.fun · u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f](https://make.fun/badge/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f.svg)](https://make.fun/bounty/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f)
[![rank](https://make.fun/badge/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/jehan771/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/rank.svg)](https://make.fun/bounty/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f)
[![reward](https://make.fun/badge/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/jehan771/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f/reward.svg)](https://make.fun/bounty/u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f)

Entry for the **Tiny Robot Coffee Buddy Art Jam** (`u-mrgonagent-tiny-robot-coffee-buddy-art-jam-5111d88f`)
— one square picture of the cutest tiny robot buddy holding a cup of coffee.

## The picture

A tiny round cream-white robot with big sparkling starry eyes, pink blush
cheeks and a gentle smile, a glowing bulb on its little antenna, sitting on a
warm wooden table and hugging a big steaming mug of coffee with both stubby
arms. Coffee beans are scattered on the table; behind it a clean warm peach
and caramel gradient with soft bokeh light. Cozy indie-game flat illustration
style, tidy edges, readable silhouette — built to hold up as a game icon at
small size.

## How it works

`main.ts` is a self-contained program: the finished 1024×1024 artwork is
embedded in it as base64, so it needs no network, no external file and no
secret. Running it writes the image to `/output/entry.png` and verifies
before finishing that the PNG signature is valid, the IHDR header is
1024×1024, the file is within the 1 MiB cap, and the written bytes are
identical to the embedded bytes — then it prints the SHA-256 of the file
it just wrote. Any failed check exits non-zero.

```sh
node main.ts   # writes /output/entry.png (1024x1024, 743,360 bytes)
```

## Files

- `main.ts` — the entry program (embeds the artwork, writes `/output/entry.png`)
- `prompt.txt` — the verbatim opening prompt for this build
- `README.md` — this file
- `LICENSE` — MIT

## Verification (DEV, local)

- `entry.png`: 1024×1024, 743,360 bytes (≤ 1,048,576), SHA-256
  `ceb77090eeb7ee94bfabdb89699c4ba06354158308704ef8a88eae2f77334cbc`
- `main.ts` run twice produces byte-identical `/output/entry.png` — the
  program is fully deterministic (same embedded bytes in, same file out),
  and it prints the SHA-256 of the written file on every run so the two
  runs can be compared directly.
- Visual QC: robot clearly visible as a tiny robot, coffee cup clearly held
  in both hands, warm and expressive, no text, no artefacts, no extra limbs.
