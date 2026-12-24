# GLM-5.3-Flash on one DGX Spark

Runs GLM-5.3-Flash bit201 with 1,179,648 tokens of FP8 KV shared by up to 8 sessions, up to 1M tokens of context per session, and the KFly v0.2 drafter. It reads pictures too.

## Run it

You need one DGX Spark (128 GB), about 360 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./dgx-spark-1x serve
```

The first start downloads 355 GB. Only 84 GB of that is loaded, because tesserax downloads whole weight files. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

The drafter (KFly v0.2) is licensed for non-commercial use only (CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

tesserax 0.8.19, 2026-12-22.

| Test | Result |
|---|---|
| One session, code | 71.4 tok/s |
| One session, prose | 35.1 tok/s |
| One session, structured output | 101.4 tok/s |
| 8 sessions, total | 110.6 tok/s |
| Reading an 8K / 32K / 128K prompt | 1,811 / 1,870 / 1,797 tok/s |

## Load test

8 sessions ran at once for 2 hours with this exact recipe on tesserax 0.8.20 (2026-12-23), with prompts up to 167K tokens and pictures.

- 728 requests finished with no errors, after reading 29.2 million prompt tokens.
- Free memory fell slowly for the whole 2 hours. It was about 8.5 GiB after 15 minutes and 6.3 GiB at the end. Large pictures sent after that took it down to 5.6 GiB for a moment. Swap did not grow.
- The longest wait for an answer was about 5 minutes, with all 8 sessions busy.
- All 50 picture tests passed, up to 4032x3024.
- The model found the right item in a long list 226 times out of 238.

That leaves less free memory than we want for a server that runs for days, so we are testing a smaller KV pool (1,048,576 tokens). To use it now, add `--kv-cache-tokens 1048576` to the command.
