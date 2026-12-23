# GLM-5.3-Flash on one RTX PRO 6000 card

Runs GLM-5.3-Flash bit201 with 524,288 tokens of INT4 KV shared by up to 4 sessions (up to 512K tokens of context per session) and the KFly v0.2 drafter. It reads pictures too.

## Run it

You need one RTX PRO 6000 card (96 GB), about 360 GB of free disk, the NVIDIA CUDA toolkit, and tesserax 0.8.20 or newer. tesserax compiles its GPU code with the toolkit and does not start without it.

The main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./rtx-pro-6000-1x serve
```

The first start downloads 355 GB (only 84 GB of that is loaded, because tesserax downloads whole weight files) and compiles the GPU kernels on a fresh tesserax version (about 18 minutes in our cold-cache test, which used 8 sessions, not counting the download; about 10 minutes once the kernels were cached). Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

Keep it at 4 sessions. With 8 sessions, tesserax 0.8.20 ran out of GPU memory and stopped within about 6 minutes in our load test.

The drafter (KFly v0.2) is licensed for non-commercial use only (CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Speed with an earlier, larger setup

We have not measured the speed of this exact recipe yet. These numbers are from one Max-Q card at 300 W on tesserax 0.8.19 (2026-12-22), set up for 8 sessions with 1,048,576 tokens of INT4 KV. One-session numbers are the average of 18 runs.

| Test | Result |
|---|---|
| One session, code | 236.4 tok/s |
| One session, prose | 128.0 tok/s |
| One session, structured output | 354.3 tok/s |
| Reading an 8K / 32K / 128K prompt | 4,873 / 4,999 / 4,920 tok/s |

## Load test

4 sessions ran at once for 90.2 minutes, plus 11 seconds for the post-load picture check, on one Max-Q card (325 W power limit) with tesserax 0.8.20, using short, 8K, 32K and 128K prompts (up to 167K tokens) and pictures.

- 1,614 requests finished with no errors and no loops, with 58.7 million prompt tokens (65% reused from the prefix cache).
- The lowest free GPU memory was 2.6 GiB, at the end of the test. Free memory kept falling, but more and more slowly: by 386 MiB from minute 5 to 35, by 230 MiB from minute 35 to 65, and by 84 MiB in the last 25 minutes. We have not tested longer than 90 minutes.
- The longest wait for an answer was about 2.2 minutes (134 seconds).
- All 69 picture tests passed: 7 text-reading pictures before the load test and 7 after (up to 4032x3024), plus 55 solid-color pictures during it (up to 1920x1080 and 1568x1568).
- The model found the right item in a long list 490 times out of 516.
