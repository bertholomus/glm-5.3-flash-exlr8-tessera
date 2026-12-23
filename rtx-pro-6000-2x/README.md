# GLM-5.3-Flash on two RTX PRO 6000 cards

Runs GLM-5.3-Flash bit349 with 3,145,728 tokens of INT4 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the KFly v0.2 drafter. It reads pictures too.

## Run it

You need two RTX PRO 6000 cards (96 GB each) in one machine, about 285 GB of free disk, the NVIDIA CUDA toolkit, and tesserax 0.8.19 or newer. tesserax compiles its GPU code with the toolkit and does not start without it.

Each card runs its own tesserax process. From a clone of this repo, start both:

```bash
# Terminal 1: second card
TESSERA_DEVICE=1 tesserax --recipe ./rtx-pro-6000-2x serve \
  --rank 1 --peers 127.0.0.1:29500,127.0.0.1:29501

# Terminal 2: first card, which answers requests on port 8000
TESSERA_DEVICE=0 tesserax --recipe ./rtx-pro-6000-2x serve \
  --rank 0 --peers 127.0.0.1:29500,127.0.0.1:29501 --port 8000
```

`TESSERA_DEVICE` picks the card. Don't leave it out: on tesserax 0.8.19 both processes then load onto the first card and run out of memory. To use two other cards, also put the same list before both commands, for example `CUDA_VISIBLE_DEVICES=2,3`.

To run it without a clone, replace `./rtx-pro-6000-2x` with the `git+https://...` address in the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme). The first start downloads 280 GB; 142 GB of that is loaded. Add `--host 0.0.0.0` to the second command to reach the server from other machines.

The drafter (KFly v0.2) is licensed for non-commercial use only (CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

Two Max-Q cards at a 325 W power limit, tesserax 0.8.19, 2026-12-22. One-session numbers are the average of 18 runs.

| Test | Result |
|---|---|
| One session, code | 330.0 tok/s |
| One session, prose | 166.6 tok/s |
| One session, structured output | 512.2 tok/s |
| 8 / 16 sessions, total | 596.2 / 797.9 tok/s |
| Reading an 8K / 32K / 128K prompt | 7,373 / 7,525 / 7,232 tok/s |

## Load test

16 sessions ran for 49 minutes with a mix of short, 8K, 32K and 128K prompts and pictures.

- 717 requests finished with no errors.
- The lowest free memory was 3.1 GiB, on the second card. Use rose slowly and levelled off in the last 10 minutes.
- 166 of 174 picture answers were right.
