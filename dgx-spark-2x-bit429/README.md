# GLM-5.3-Flash bit429 on two DGX Sparks

The most accurate GLM-5.3-Flash weights that fit two DGX Sparks. The model is split across both. Up to 6 sessions share 786,432 tokens of FP8 KV, and one session can use all of it. The KFly v0.2 drafter speeds up writing. It reads pictures too.

The [bit349 recipe](../dgx-spark-2x/) is a little faster and holds far more: 2,883,584 tokens for up to 16 sessions.

## Run it

You need two DGX Sparks (128 GB each) joined by their fast network ports (ConnectX), about 190 GB of free disk on each, and tesserax 0.8.20 or newer on both.

Each Spark runs its own tesserax process. From a clone of this repo on both Sparks, pre-fetch the 183 GB of weights before starting `serve`:

```bash
# On both Sparks
tesserax --recipe ./dgx-spark-2x-bit429 fetch
```

Replace `<spark1-ip>` and `<spark2-ip>` with the addresses of the fast network ports, then start both ranks:

```bash
# On the second Spark
tesserax --recipe ./dgx-spark-2x-bit429 serve \
  --rank 1 --peers <spark1-ip>:9000,<spark2-ip>:9000 \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5

# On the first Spark, which answers requests on port 8000
tesserax --recipe ./dgx-spark-2x-bit429 serve \
  --rank 0 --peers <spark1-ip>:9000,<spark2-ip>:9000 \
  --verbs rocep1s0f0:5,roceP2p1s0f0:5 --port 8000
```

Multi-rank `serve` pauses at `sync peers` right after fetching small weight headers until both Sparks join. Pre-fetching first keeps one Spark from timing out while the other downloads.

`--verbs` names the network devices to use, each with its GID index. These are the values from our test. Yours may differ: `ibv_devices` lists the names and `show_gids` lists the indexes.

To run it without a clone, replace `./dgx-spark-2x-bit429` with the `git+https://...` address in the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme). The first start downloads 183 GB on each Spark; about 175 GB of that is loaded in total. After the download, a new tesserax version also compiles its GPU kernels, which took about 38 minutes on 0.8.19. Later starts reuse them and took about 4 minutes. Add `--host 0.0.0.0` to the command on the first Spark to reach the server from other machines.

The drafter (KFly v0.2) is licensed for non-commercial use only (CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

Two DGX Sparks, tesserax 0.8.20, 2026-12-23, with this recipe. One-session numbers are the average of 6 runs.

| Test | Result |
|---|---|
| One session, code | 77.8 tok/s |
| One session, prose | 41.5 tok/s |
| One session, structured output | 117.7 tok/s |
| 2 / 4 / 6 sessions, total | 81.3 / 95.5 / 105.4 tok/s |
| Reading an 8K / 32K / 128K prompt | 2,528 / 2,644 / 2,504 tok/s |

## Load test

6 sessions ran at once for 71.7 minutes on tesserax 0.8.20 with short, 8K, 32K and 128K prompts (up to 167K tokens) and pictures.

- 505 requests finished with no errors, after reading 22.1 million prompt tokens (65% reused from the prefix cache).
- The lowest free memory was 7.3 GiB on the first Spark and 10.8 GiB on the second, with no swap growth. Free memory was almost level in the last 20 minutes.
- The longest wait for an answer was about 9 minutes.
- 36 of 37 picture tests passed. The miss was a code in a 4032x3024 picture: it read `XMXK-347` instead of `XMXK-3477`. An earlier test on 0.8.19 also dropped the last digit of a code that ended in 477. Check long codes that it reads from pictures.
- The model found the right item in a long list 154 times out of 167.
