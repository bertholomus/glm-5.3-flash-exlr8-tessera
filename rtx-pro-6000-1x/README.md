# GLM-5.3-Flash on one RTX PRO 6000 card

Runs GLM-5.3-Flash v0.4 bit201 with 1,179,648 tokens of INT4 KV shared by up to 8 sessions (up to 1M tokens of context per session) and the KFly v0.2.1 drafter. It reads pictures too.

## Run it

You need one RTX PRO 6000 card (96 GB), about 360 GB of free disk, the NVIDIA CUDA toolkit, and tesserax 0.8.26 or newer. tesserax compiles its GPU code with the toolkit and does not start without it.

The main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./rtx-pro-6000-1x serve
```

The first start downloads the v0.4 weights and drafter and loads 88.7 GB of weights plus 6.1 GB of INT4 KV. Later starts reuse the compiled GPU kernels. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

The drafter (KFly v0.2.1) is licensed for non-commercial use only (CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

tesserax main 035bb655b, 2026-12-27, on one Max-Q card (325 W power limit). One-session numbers are the average of 6 runs.

| Test | Result |
|---|---|
| One session, code | 263.2 tok/s |
| One session, prose | 131.5 tok/s |
| One session, structured output | 391.7 tok/s |
| 2 / 4 / 8 sessions, total | 287.2 / 318.1 / 403.4 tok/s |
| Reading an 8K / 32K / 128K prompt | 4,305 / 4,642 / 4,641 tok/s |

This run passed count to 200 (3 of 3) and found the hidden fact in a 128K prompt.

## Load test

Tested on one Max-Q card (325 W power limit) with tesserax main 035bb655b and 1,179,648 tokens of INT4 KV across 8 slots.

- A 5-minute 4-lane soak finished 589 of 589 turns with no errors and 10.9 million prompt tokens (1 loop observed).
- Peak GPU memory stayed at 94,802 MiB used with at least 2,449 MiB (2.39 GiB) free and zero out-of-memory errors.
- RealMark scored 2,736.4 (Grade B), and BusinessMark Light scored 87.68% with zero API errors.
- Coding agent checks passed 33 of 33 raw tasks and 76 of 77 core tasks.
