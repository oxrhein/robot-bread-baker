# Bigger Than Me — One Image: A Friendly Robot Trying to Bake Bread

[![make.fun](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun/c/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/oxrhein/robot-bread-baker/rank.svg)](https://make.fun/c/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/oxrhein/robot-bread-baker/reward.svg)](https://make.fun/c/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)

Entry for the make.fun bounty "One Image: A Friendly Robot Trying to Bake
Bread": https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef

A tiny, earnest kitchen robot — chef hat knocked sideways, apron and cheek
dusted in flour, one floury handprint on its face — proudly hoists a
hilariously lopsided sourdough loaf bigger than itself: one side puffed up
like a balloon, the other drooping, its crooked scoring slash grinning back.
Pride wildly out of proportion to the loaf, readable at a glance.

## Run

```sh
python3 main.py
```

Writes `entry.png` (1024x1024 JPEG, under 1 MiB) to `$MAKEFUN_OUTPUT_DIR`
or `/output` when that variable is unset. Stdlib only — no image library is
needed; the JPEG is validated by reading its own markers before copying.
