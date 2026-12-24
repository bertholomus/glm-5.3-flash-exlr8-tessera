# GLM-5.3-Flash on one DGX Spark

Runs GLM-5.3-Flash bit201 with 1,048,576 tokens of FP8 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the KFly v0.2 drafter. It reads pictures too.

## Run it

You need one DGX Spark (128 GB), about 360 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x serve
```

The first start downloads 355 GB. Only 84 GB of that is loaded, because tesserax downloads whole weight files. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

The drafter (KFly v0.2) is licensed for non-commercial use only (CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

tesserax 0.8.19, 2026-12-22, with a slightly larger KV pool.

| Test | Result |
|---|---|
| One session, code | 71.4 tok/s |
| One session, prose | 35.1 tok/s |
| One session, structured output | 101.4 tok/s |
| 8 sessions, total | 110.6 tok/s |
| Reading an 8K / 32K / 128K prompt | 1,811 / 1,870 / 1,797 tok/s |

## Load test

8 sessions ran at once for 2 hours with this exact recipe on tesserax 0.8.20 (2026-12-23), with prompts up to 167K tokens and pictures.

- 711 requests finished with no errors, after reading 28.8 million prompt tokens.
- At least 7.0 GiB of memory stayed free during the test. Large pictures sent right after it took that down to 6.7 GiB for a moment. Swap did not grow.
- Free memory fell slowly: about 9 GiB after 15 minutes, 7.6 GiB after 2 hours. The last hour took about 0.5 GiB. We have not tested longer runs, so watch free memory if the server stays up for days.
- The longest wait for an answer was about 6.5 minutes, with all 8 sessions busy.
- All 50 picture tests passed, up to 4032x3024.
- The model found the right item in a long list 222 times out of 230.

A larger pool of 1,179,648 tokens also ran for 2 hours with no errors, but free memory went down to 5.6 GiB. We keep 6 GiB free on a Spark, so this recipe uses the smaller pool.

## Answers that repeat

In agent work the model can get stuck and repeat the same words until it reaches the answer limit. It happened in 2 of about 200 answers when we ran [RealMark](https://github.com/kindlingai/realmark) on this recipe on 2026-12-24, both times with 4 sessions. The second one stopped the test, so this setup has no RealMark score. Set `max_tokens` in your app, so that a stuck answer ends early.
