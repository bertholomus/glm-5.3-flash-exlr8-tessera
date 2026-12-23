# GLM-5.3-Flash on one RTX PRO 6000 card

Runs GLM-5.3-Flash bit201 with 524,288 tokens of INT4 KV shared by up to 4 sessions (up to 512K tokens of context per session) and the KFly v0.2 drafter. It reads pictures too.

## Run it

You need one RTX PRO 6000 card (96 GB), about 360 GB of free disk, the NVIDIA CUDA toolkit, and tesserax 0.8.20 or newer. tesserax compiles its GPU code with the toolkit and does not start without it.

The main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
tesserax --recipe ./rtx-pro-6000-1x serve
```

The first start downloads 355 GB. Only 84 GB of that is loaded, because tesserax downloads whole weight files. After the download, a new tesserax version also compiles its GPU kernels: that start took about 18 minutes in our test with 8 sessions. Later starts took about 10 minutes. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

Keep it at 4 sessions. With 8 sessions, tesserax 0.8.20 ran out of GPU memory and stopped within about 6 minutes in our load test.

The drafter (KFly v0.2) is licensed for non-commercial use only (CC BY-NC-ND 4.0). See the main [README](https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#license).

## Measured speed

tesserax 0.8.20, 2026-12-23, on one Max-Q card (325 W power limit). One-session numbers are the average of 6 runs.

| Test | Result |
|---|---|
| One session, code | 283.7 tok/s |
| One session, prose | 137.3 tok/s |
| One session, structured output | 379.5 tok/s |
| 2 / 4 sessions, total | 293.2 / 291.6 tok/s |
| Reading an 8K / 32K / 128K prompt | 4,752 / 5,027 / 5,050 tok/s |

This run passed count to 200 (3 of 3) and found the hidden fact in a 128K prompt.

## Load test

4 sessions ran at once for 90 minutes on one Max-Q card (325 W power limit) with tesserax 0.8.20. They sent pictures and short, 8K, 32K and 128K prompts (up to 167K tokens).

- 1,614 requests finished with no errors and no loops, with 58.7 million prompt tokens (65% reused from the prefix cache).
- The lowest free GPU memory was 2.6 GiB, at the end of the test. Free memory kept falling, but more and more slowly: by 386 MiB from minute 5 to 35, by 230 MiB from minute 35 to 65, and by 84 MiB in the last 25 minutes. We have not tested longer than 90 minutes.
- The longest wait for an answer was about 2.2 minutes (134 seconds).
- All 69 picture tests passed: 7 text-reading pictures before the load test and 7 after (up to 4032x3024), plus 55 solid-color pictures during it (up to 1920x1080 and 1568x1568).
- The model found the right item in a long list 490 times out of 516.
