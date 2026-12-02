# The Microwave's Best Excuse

[![make.fun bounty](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![rank](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/Cm11w/microwaves-best-excuse/rank.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![reward](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/Cm11w/microwaves-best-excuse/reward.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)

Entry for the make.fun bounty ["The Microwave's Best Excuse"](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488):
one line of at most 280 characters — the excuse the microwave offers when
the food comes out cold but the plate has been turning the whole time.

`main.ts` (Node 22, standard library only) writes the line to
`/output/entry.txt`. The text is a fixed constant, so every run produces
byte-identical output: no input, no clock, no randomness, no network.

The excuse, in the microwave's own voice:

> I only heat in stripes, so I spun the plate to share them out and the middle won.

One sentence, 81 characters: the stripes are the hot and cold bands a
microwave really cooks in, the spinning plate was meant to share them
out, and the middle still won at staying cold.

Local check:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts && cat out/entry.txt
```

Licensed under the MIT License; see `LICENSE`.
