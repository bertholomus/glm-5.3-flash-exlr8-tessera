# GLM-5.3-Flash on two DGX Sparks

Runs GLM-5.3-Flash bit349 split across two DGX Sparks with 2,883,584 tokens of FP8 KV shared by up to 16 sessions, up to 1M tokens of context per session, and the KFly v0.2 drafter. It reads pictures too.

## Run it

You need two DGX Sparks (128 GB each) joined by their fast network ports (ConnectX), about 285 GB of free disk on each, and tesserax 0.8.20 or newer on both.

Each Spark runs its own tesserax process. Replace `<spark1-ip>` and `<spark2-ip>` with the addresses of the fast network ports. From a clone of this repo on both, start:

```bash
# On the second Spark
tesserax --recipe ./dgx-spark-2x serve \
  --rank 1 --peers <spark1-ip>:9000,<spark2-ip>:9000 \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5

# On the first Spark, which answers requests on port 8000
tesserax --recipe ./dgx-spark-2x serve \
  --rank 0 --peers <spark1-ip>:9000,<spark2-ip>:9000 \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --port 8000
```

`--verbs` names the network devices to use, each with its GID index. These are the values from our test. Yours may differ: `ibv_devices` lists the names and `show_gids` lists the indexes.

To run it without a clone, replace `./dgx-spark-2x` with the `git+https://...` address in the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme). The first start downloads 280 GB on each Spark (142 GB of that is loaded in total) and compiles the GPU kernels on a fresh tesserax version (about 39 minutes in our cold-cache test, not counting the download; later starts reuse the cache). Add `--host 0.0.0.0` to the command on the first Spark to reach the server from other machines.

The drafter (KFly v0.2) is licensed for non-commercial use only (CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

Measured on tesserax 0.8.19, 2026-12-22, with a larger 4,661,760-token FP8 KV pool (not re-measured on 0.8.20). One-session numbers are the average of 6 runs.

| Test | Result |
|---|---|
| One session, code | 84.7 tok/s |
| One session, prose | 44.6 tok/s |
| One session, structured output | 128.2 tok/s |
| 8 sessions, total | 134.7 tok/s |
| Reading an 8K / 32K / 128K prompt | 2,677 / 2,799 / 2,605 tok/s |

## Load test

16 sessions ran at once for 40 minutes, plus 8 minutes to finish the last requests, on tesserax 0.8.20 with short, 8K, 32K and 128K prompts (up to 167K tokens) and pictures.

- 449 requests finished with no errors, with 14.0 million prompt tokens (more than half reused from the prefix cache).
- The lowest free memory was 6.4 GiB on the first Spark and 10.3 GiB on the second, both during the picture tests after the load test, with no swap growth. Free memory held steady for most of the run, then fell by about 0.6 GiB on the first Spark and 0.7 GiB on the second in the last 8 minutes.
- The longest wait for an answer was about 47 minutes. Four of the longest prompts waited more than 30 minutes while all 16 sessions were busy.
- All 36 picture tests passed: 6 before the load test and 6 after (up to 4032x3024), plus 24 during it (up to 1920x1080).
- The model found the right item in a long list 149 times out of 153.
