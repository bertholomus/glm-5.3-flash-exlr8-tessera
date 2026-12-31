# GLM-5.3-Flash on two DGX Sparks

Runs GLM-5.3-Flash EXLR8 v0.4 bit349 across two DGX Sparks with 3,932,160 tokens of FP8 KV (`head_dtype = "bf16"`, `act_dtype = "int8"`, `kv:initial_rows = 3932160`, `batch:rows = 4096`) and the KFly v0.2.2 drafter. Up to 16 sessions share the pool, with up to 1M tokens of context each. It reads pictures too.

## Run it

You need two DGX Sparks (128 GB each) joined by their fast network ports (ConnectX) and about 200 GB of free disk on each. Use tesserax built from commit `0b06762992a81965ee6c19e91dd4e5aebeee1986` (or tesserax 0.8.26 once released).

Build the exact tested binary on each Spark from public [kindlingai/tessera](https://github.com/kindlingai/tessera/commit/0b06762992a81965ee6c19e91dd4e5aebeee1986):

```bash
git clone https://github.com/kindlingai/tessera.git
cd tessera
git checkout 0b06762992a81965ee6c19e91dd4e5aebeee1986
cargo build --release -p tessera-cli --features cuda --bin tesserax
```

Each Spark runs its own tesserax process. Pre-fetch the weights and drafter on both Sparks before starting `serve` so rank 0 does not time out waiting for rank 1 to join:

```bash
# On both Sparks (from a clone of this repo)
./target/release/tesserax --recipe ./dgx-spark-2x fetch
```

Replace `<spark1-ip>` and `<spark2-ip>` with the addresses of the fast network ports, then start both ranks:

```bash
# On the second Spark
./target/release/tesserax --recipe ./dgx-spark-2x serve \
  --rank 1 --peers <spark1-ip>:9000,<spark2-ip>:9000 \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5

# On the first Spark, which answers requests on port 8000
./target/release/tesserax --recipe ./dgx-spark-2x serve \
  --rank 0 --peers <spark1-ip>:9000,<spark2-ip>:9000 \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --host 127.0.0.1 --port 8000
```

Multi-rank `serve` pauses at `sync peers` right after reading weight headers until both Sparks join.

`--verbs` names the network devices to use, each with its GID index. Yours may differ depending on cabling (`ibv_devices` lists the names and `show_gids` lists the indexes).

To run it without a clone, replace `./dgx-spark-2x` with the `git+https://...` address in the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme). Add `--host 0.0.0.0` on the first Spark to reach the server from other machines.

Pinned weights:
- Target model: `kindlingai/glm-5.3-flash-exlr8-k2-k3-k4@b8475710725350d987eb7818d9490fab96114490` (MIT, manifest `bit349`, includes `dense/vision-bf16.safetensors`).
- Drafter: `kindlingai/glm-5.3-flash-kfly@69b8caef4d9a03ed19dc07eecbfe9e8d50fcaad7` (KFly v0.2.2, non-commercial use only under CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

tesserax main `0b0676299`, 2026-12-27, SparkModelBench Protocol 5 (95.2 SparkIndex, 2,200 MHz GPU clock cap), low reasoning effort, `act_dtype = "int8"`, `head_dtype = "bf16"`, 3,932,160 FP8 KV tokens, 16 slots.

| Test | Result |
|---|---|
| One session, code | 68.37 tok/s |
| One session, prose | 37.70 tok/s |
| One session, structured output | 135.59 tok/s |
| 2 / 4 / 8 sessions, total | 71.90 / 108.65 / 151.33 tok/s |
| Reading an 8K / 32K / 64K / 128K / 256K prompt | 2,935 / 3,123 / 3,145 / 3,115 / 3,038 tok/s |

- SparkModelBench Protocol 5 passed 15/15 decode gates (0.12–0.16 s warm prefill replay) with staggered C4 median wall 42.55 s (max visible gap 1.78 s).
- 2-hop needles passed 24/24 (16K–128K), and prompt NLL was 1.50872 short / 0.69178 32K / 1.04853 overall (0 non-finite). RigMark Quality passed 11/12, and native capability probes passed 6/6 (text, chat, tools, reasoning, 1M context, vision).
- Across the full Protocol 5 and capability run (1,237 samples per node), at least 4.91 GiB stayed available on Spark 1 and 4.48 GiB on Spark 2 (192 KiB / 0 KiB swap growth).

## Prior baseline measurements (`2bd7888fd`, `head_dtype = "mxfp8"`)

Earlier verification on 2026-12-27 with tesserax `2bd7888fd`, low reasoning effort, `act_dtype = "int8"`, `head_dtype = "mxfp8"`, 3,932,160 FP8 KV tokens, 16 slots:

| Test | Result |
|---|---|
| One session, code | 85.5 tok/s |
| One session, prose | 42.3 tok/s |
| One session, structured output | 129.9 tok/s |
| 2 / 4 / 8 sessions, total | 85.4 / 103.6 / 134.6 tok/s |
| Reading an 8K / 32K / 128K prompt | 2,683 / 2,698 / 2,806 tok/s |

- `tesserax size --boot` measured 99.5 GiB total need per Spark (23.7 GiB for the 3,932,160-token FP8 KV pool) and 104.2 GiB peak host memory used.
- Across all tests (1,643 samples on Spark 1 and 1,644 on Spark 2), at least 5.73 GiB stayed available on Spark 1 and 6.03 GiB on Spark 2. Swap did not grow on either Spark.
- 5-minute soak (`C=4`): 60 of 60 requests finished (21,864 output tokens) with 0 errors, 0 repetition loops, and 0 garbled replies.
- [RealMark](https://github.com/kindlingai/realmark) (`C=1, 2, 4`): scored 1,665.1 (grade B-) with 16/16 done on every lane and 0 errors.
- `tesserax check-kernels` (`sm_121a`): 0 spills.
