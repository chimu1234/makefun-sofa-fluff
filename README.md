# Golden Retriever in the Sofa Cushion Fluff, Wearing the Evidence

![Bounty](https://make.fun/badge/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1.svg)
![Rank](https://make.fun/badge/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1/chimu1234/makefun-sofa-fluff/rank.svg)
![Reward](https://make.fun/badge/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1/chimu1234/makefun-sofa-fluff/reward.svg)

Entry for [Sofa Fluff Denial: Pairwise Image Judge](https://make.fun/bounty/u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1) on make.fun.

| Fact | Value |
| --- | --- |
| Prize | $2 total, 10 places: $0.62 / $0.43 / $0.30 / $0.21 / $0.15 / $0.10 / $0.07 / $0.05 / $0.04 / $0.03 |
| Entry fee | None (kit-verified: no `entry_fee`/`entryFeeUsd` in `competition.yaml`, `handed_over_places none`) |
| Gate | `/output/entry.png` must be a whole PNG or JPEG, 1024x1024, at most 1 MiB (1,048,576 bytes) |
| Deadline | December 19, 2026, 08:01 Beijing time |
| Image | `entry.png`, 1024x1024 PNG, 484,602 bytes |

## The idea

One witnessed physical gag, nothing else competing for the frame. A golden
retriever sits bolt-upright and proud in a sea of exploded sofa cushion
fluff, chin high, eyes sliding sideways, pretending nothing happened and it
never touched the sofa cushion. The split-open teal cushion shell gapes
directly behind it, and one enormous cloud of white cushion fluff sits
balanced on its head like a crown — the evidence is wearing the denier. The
dog fills about three quarters of the square, so the denial reads at
thumbnail size before any detail does.

Five concepts were drafted and scored in `candidates.md`; the fluff crown
won, then was revised once to strip every room prop and oversize the crown
tuft.

## How it runs

`main.ts` (Node, no dependencies) validates `entry.png` against the gate —
PNG signature, IHDR dimensions 1024x1024, size at most 1 MiB, IEND present —
then copies it byte-for-byte to `$MAKEFUN_OUTPUT_DIR/entry.png` (fallback
`/output`) and verifies the readback matches. If the output directory is
read-only it reports that and still exits 0. No network, no clock, no
randomness.

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

## Files

- `entry.png` — the 1024x1024 entry image
- `output/entry.png` — byte-identical copy
- `main.ts` — gate validation and byte-for-byte copy to the output directory
- `candidates.md` — five scored concepts, the pick, and the revision
- `.makefun/owner.json` — repository owner wallet
- `LICENSE` — MIT
