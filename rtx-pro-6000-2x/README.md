# GLM-5.3-Flash on two RTX PRO 6000 cards

Runs GLM-5.3-Flash v0.4 k4 with 1,441,792 tokens of FP8 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the KFly v0.2.1 drafter. It reads pictures too.

## Run it

You need two RTX PRO 6000 cards (96 GB each) in one machine, about 285 GB of free disk, the NVIDIA CUDA toolkit, and tesserax 0.8.26 or newer. tesserax compiles its GPU code with the toolkit and does not start without it.

Each card runs its own tesserax process. From a clone of this repo, download the weights once before starting both cards:

```bash
tesserax --recipe ./rtx-pro-6000-2x fetch
```

Then start both ranks:

```bash
# Terminal 1: second card
TESSERA_DEVICE=1 tesserax --recipe ./rtx-pro-6000-2x serve \
  --rank 1 --peers 127.0.0.1:29500,127.0.0.1:29501

# Terminal 2: first card, which answers requests on port 8000
TESSERA_DEVICE=0 tesserax --recipe ./rtx-pro-6000-2x serve \
  --rank 0 --peers 127.0.0.1:29500,127.0.0.1:29501 --port 8000
```

`TESSERA_DEVICE` picks the card for each process. Keep it in both commands. Multi-rank `serve` pauses at `sync peers` after reading weight headers until both terminals connect. To use two other cards, also put the same list before both commands, for example `CUDA_VISIBLE_DEVICES=2,3`.

To run it without a clone, replace `./rtx-pro-6000-2x` with the `git+https://...` address in the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme). Add `--host 0.0.0.0` to the second command to reach the server from other machines.

The drafter (KFly v0.2.1) is licensed for non-commercial use only (CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

Two Max-Q cards on tesserax main 035bb655b, 2026-12-27, with 1,441,792 tokens of FP8 KV. One-session numbers are the average of 6 runs.

| Test | Result |
|---|---|
| One session, code | 232.6 tok/s |
| One session, prose | 103.2 tok/s |
| One session, structured output | 368.7 tok/s |
| 8 / 16 sessions, total | 380.9 / 482.7 tok/s |
| Reading an 8K / 32K / 128K prompt | 8,098 / 9,143 / 8,847 tok/s |

This run passed count to 200 (3 of 3) and found the hidden fact in a 128K prompt.

## Load test

Tested on two Max-Q cards with tesserax main 035bb655b and 1,441,792 tokens of FP8 KV across 16 slots.

- A 5-minute 4-lane soak finished 432 of 432 turns with no errors and no loops, using 6.4 million prompt tokens.
- Full BusinessMark (24 tasks x 3 runs, 72 episodes) scored 79.93% (+/- 0.90%) with speed 121.5 and zero API errors.
- RealMark scored 2,749.3 (Grade B) with 16 of 16 tasks done across 1, 2 and 4 concurrent lanes.
- Lowest free GPU memory during the ceiling test was 715 MiB on the first card and 1,791 MiB on the second, with zero out-of-memory errors.
