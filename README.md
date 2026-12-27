# GLM-5.3-Flash on a 256 GB Mac Studio

Runs GLM-5.3-Flash EXLR8 v0.4 k5 (with BF16 dense layers) with 4,194,304 tokens of FP8 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the KFly v0.2.2 drafter. It reads pictures too.

## Run it

You need a 256 GB Mac Studio and about 230 GB of free disk for the k5 shards and drafter. Build tesserax from commit `2bd7888fd8c79e3ddd9d468337ece1d11e3d5373` (or install tesserax 0.8.26 once released).

Build the exact tested binary from public [kindlingai/tessera](https://github.com/kindlingai/tessera/commit/2bd7888fd8c79e3ddd9d468337ece1d11e3d5373):

```bash
git clone https://github.com/kindlingai/tessera.git
cd tessera
git checkout 2bd7888fd8c79e3ddd9d468337ece1d11e3d5373
cargo build --release -p tesserax
```

Then start this recipe from a clone of this repo (or use the pinned `git+` command on the [main README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme)):

```bash
ulimit -n 10240
./target/release/tesserax --recipe ./mac-studio-256gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and loading the weights needs more. If tesserax stops with "Too many open files", this is why.

Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

Pinned weights:
- Target model: `kindlingai/glm-5.3-flash-exlr8-k2-k3-k4@b8475710725350d987eb7818d9490fab96114490` (MIT, manifest `k5`, BF16 dense and vision tower).
- Drafter: `kindlingai/glm-5.3-flash-kfly@69b8caef4d9a03ed19dc07eecbfe9e8d50fcaad7` (KFly v0.2.2, non-commercial use only under CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

M5 Ultra, tesserax `2bd7888fd`, 2026-12-27, low reasoning effort, 4,194,304 FP8 KV tokens, 16 slots.

| Test | Result |
|---|---|
| One session, code | 91.4 tok/s |
| One session, prose | 50.1 tok/s |
| One session, structured output | 133.7 tok/s |
| 2 / 4 / 8 sessions, total | 99.5 / 116.4 / 140.8 tok/s |
| Reading an 8K / 32K / 128K prompt | 1,474 / 1,485 / 1,383 tok/s |

The run passed count to 200 (3 of 3), found the hidden fact in a 128K prompt (131,131 tokens), and returned 0 suspect characters.

## Verification and memory

Tested on 2026-12-27 on an Apple M5 Ultra with tesserax `2bd7888fd` across benchmarks, RealMark, BusinessMark Light, and a 5.5-minute soak.

- `tesserax size` measured 194.5 GiB weights, 26.9 GiB KV (4,194,304 FP8 tokens), and 7.1 GiB scratch (228.6 GiB total, 9.4 GiB Metal headroom). macOS reported 14% system-wide memory free at boot.
- 5.5-minute soak (330.3 s): 108 requests finished (25,970 output tokens) with 0 errors and 0 repetition loops.
- [RealMark](https://github.com/kindlingai/realmark) (`C=1, 2, 4`): scored 1,657.9 (grade B+) with 0 errors.
- [BusinessMark](https://github.com/kindlingai/businessmark) Light (6 tasks): 83.12% headline score (2 of 6 solved pass^1, 0% hard-fail).
