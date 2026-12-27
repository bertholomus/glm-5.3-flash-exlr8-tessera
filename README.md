# GLM-5.3-Flash on one DGX Spark

Runs GLM-5.3-Flash EXLR8 v0.4 bit201 with 2,097,152 tokens of FP8 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the KFly v0.2.2 drafter. It reads pictures too.

## Run it

You need one DGX Spark (128 GB), about 120 GB of free disk for the manifest shards and drafter, and tesserax built from commit `2bd7888fd8c79e3ddd9d468337ece1d11e3d5373` (or tesserax 0.8.26 once released).

Build the exact tested binary from public [kindlingai/tessera](https://github.com/kindlingai/tessera/commit/2bd7888fd8c79e3ddd9d468337ece1d11e3d5373):

```bash
git clone https://github.com/kindlingai/tessera.git
cd tessera
git checkout 2bd7888fd8c79e3ddd9d468337ece1d11e3d5373
cargo build --release -p tesserax --features cuda
```

Then start this recipe from a clone of this repo (or use the pinned `git+` command on the [main README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme)):

```bash
./target/release/tesserax --recipe ./dgx-spark-1x serve --host 127.0.0.1 --port 8000
```

Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

Pinned weights:
- Target model: `kindlingai/glm-5.3-flash-exlr8-k2-k3-k4@b8475710725350d987eb7818d9490fab96114490` (MIT, manifest `bit201`, includes `dense/vision-bf16.safetensors`).
- Drafter: `kindlingai/glm-5.3-flash-kfly@69b8caef4d9a03ed19dc07eecbfe9e8d50fcaad7` (KFly v0.2.2, non-commercial use only under CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

tesserax `2bd7888fd`, 2026-12-27, low reasoning effort, `act_dtype = "int8"`, `head_dtype = "int4_g32"`, 2,097,152 FP8 KV tokens, 8 slots.

| Test | Result |
|---|---|
| One session, code | 63.7 tok/s |
| One session, prose | 30.2 tok/s |
| One session, structured output | 95.1 tok/s |
| 2 / 4 / 8 sessions, total | 78.7 / 84.3 / 107.2 tok/s |
| Reading an 8K / 32K / 128K prompt | 1,782 / 1,861 / 1,825 tok/s |

The run passed count to 200 (3 of 3), found the hidden fact in a 128K prompt (130,816 tokens), and returned 0 suspect characters.

## Verification and memory

Tested on 2026-12-27 with tesserax `2bd7888fd` across benchmarks, RealMark, a 5-minute mixed soak, and the 48-task coding-agent test matrix.

- `tesserax size --boot` measured 100.4 GiB total need (13.5 GiB for the 2,097,152-token FP8 KV pool) and 104.4 GiB peak host memory used.
- Across all tests (1,540 memory samples), at least 5.3 GiB (5,462.9 MiB) of memory stayed available with zero swap growth.
- 5-minute soak: 48 of 48 requests finished (17,075 output tokens) with 0 errors, 0 repetition loops, and 0 garbled replies.
- [RealMark](https://github.com/kindlingai/realmark) (`C=1, 2, 4`): scored 1,345.0 (grade B) with 0 errors. Setting `min_p = 0.1` resolved the repeating-answer issue seen in earlier `min_p = 0` runs.
- Coding-agent test matrix: 48 of 48 tasks passed (100%) with 0 hard errors.
- Prompt fidelity (SparkModelBench corpus): short mean NLL 1.5266 (reference 1.5280, delta -0.0014), 32K mean NLL 0.7009 (reference 0.6973, delta +0.0036), 0 non-finite tokens. Vision probe passed.
