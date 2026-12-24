# GLM-5.3-Flash recipes for Tessera

<!-- banner:start -->
![GLM-5.3-Flash recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running GLM-5.3-Flash with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**The drafter these recipes use is for non-commercial use only.** See [License](#license).

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1 session | Many sessions | Prefill | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x DGX Spark, 128 GB | [GLM-5.3-Flash bit201](#1x-dgx-spark-128-gb-glm-53-flash-bit201) | **71.4** | **110.6** (8 sessions) | **1,870** (32K) | 1M | 1,179,648 fp8 |
| 2x DGX Spark, 256 GB | [GLM-5.3-Flash bit349](#2x-dgx-spark-256-gb-glm-53-flash-bit349) | **84.7** | **134.7** (8 sessions) | **2,799** (32K) | 1M | 2,883,584 fp8 |
| 2x DGX Spark, 256 GB | [GLM-5.3-Flash bit429](#2x-dgx-spark-256-gb-glm-53-flash-bit429) | **77.8** | **105.4** (6 sessions) | **2,644** (32K) | 786,432 | 786,432 fp8 |
| 1x RTX PRO 6000, 96 GB | [GLM-5.3-Flash bit201](#1x-rtx-pro-6000-96-gb-glm-53-flash-bit201) | **283.7** | **291.6** (4 sessions) | **5,027** (32K) | 524,288 | 524,288 int4 |
| 2x RTX PRO 6000, 192 GB | [GLM-5.3-Flash bit349](#2x-rtx-pro-6000-192-gb-glm-53-flash-bit349) | **330.0** | **797.9** (16 sessions) | **7,525** (32K) | 1M | 2,883,584 int4 |

Speeds are tok/s. One session writes code; many sessions are the total of all of them; prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights.

<!-- recipes:start -->
### 1x DGX Spark, 128 GB: GLM-5.3-Flash bit201

[![GLM-5.3-Flash bit201 on 1x DGX Spark, 128 GB: 71.4 tok/s for one session, 110.6 tok/s in total for 8 sessions, 1,870 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#a1304c89dcd8aa49e28c8b1b260f27b908fe9d9d serve
```

Tested: 2026-12-23 with tesserax 0.8.20. 8 sessions ran for 2 hours: 728 requests finished with no errors. Free memory fell slowly the whole time, to 5.6 GiB at the lowest, so a smaller KV pool is being tested.

**[Recipe and full results](dgx-spark-1x/)**

### 2x DGX Spark, 256 GB: GLM-5.3-Flash bit349

[![GLM-5.3-Flash bit349 on 2x DGX Spark, 256 GB: 84.7 tok/s for one session, 134.7 tok/s in total for 8 sessions, 2,799 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-2x.svg)](dgx-spark-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#a76c7b665dcd6f02b616ca141d999a3837003201`.

Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 48 minutes: 449 requests finished with no errors, and at least 6.4 GiB of memory stayed free on each Spark.

**[Recipe and full results](dgx-spark-2x/)**

### 2x DGX Spark, 256 GB: GLM-5.3-Flash bit429

[![GLM-5.3-Flash bit429 on 2x DGX Spark, 256 GB: 77.8 tok/s for one session, 105.4 tok/s in total for 6 sessions, 2,644 tok/s prefill, 786,432 tokens of context](docs/cards/dgx-spark-2x-bit429.svg)](dgx-spark-2x-bit429/)

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x-bit429/README.md](dgx-spark-2x-bit429/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#eab4d287804ace7903a3334a7a19b4cda10b2f20`.

Tested: 2026-12-23 with tesserax 0.8.20. 6 sessions ran for 71.7 minutes: 505 requests finished with no errors, and at least 7.3 GiB of memory stayed free on each Spark. 36 of 37 picture tests passed.

**[Recipe and full results](dgx-spark-2x-bit429/)**

### 1x RTX PRO 6000, 96 GB: GLM-5.3-Flash bit201

[![GLM-5.3-Flash bit201 on 1x RTX PRO 6000, 96 GB: 283.7 tok/s for one session, 291.6 tok/s in total for 4 sessions, 5,027 tok/s prefill, 524,288 tokens of context](docs/cards/rtx-pro-6000-1x.svg)](rtx-pro-6000-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#99afa2b5ebdb749d60b8319b0e5052e1c86ec201 serve
```

Tested: 2026-12-23 on one Max-Q card with tesserax 0.8.20. 4 sessions ran for 90.2 minutes: 1,614 requests finished with no errors, and at least 2.59 GiB (2,653 MiB) of GPU memory stayed free.

**[Recipe and full results](rtx-pro-6000-1x/)**

### 2x RTX PRO 6000, 192 GB: GLM-5.3-Flash bit349

[![GLM-5.3-Flash bit349 on 2x RTX PRO 6000, 192 GB: 330.0 tok/s for one session, 797.9 tok/s in total for 16 sessions, 7,525 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-2x.svg)](rtx-pro-6000-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [rtx-pro-6000-2x/README.md](rtx-pro-6000-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#1d191af0481a33fa68598e9d4f1d2f6bf183b82f`.

Tested: 2026-12-23 on two Max-Q cards with tesserax 0.8.20. 16 sessions ran for 64.5 minutes: 1,680 requests finished with no errors, and at least 2.7 GiB stayed free on each card.

**[Recipe and full results](rtx-pro-6000-2x/)**
<!-- recipes:end -->

More setups are being tested and will be added here when they pass.

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `glm-5.3-flash` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "glm-5.3-flash", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
## Answer quality

### BusinessMark

[![BusinessMark results](docs/businessmark.svg)](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md)

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. Both recipes did much worse here than the original model, run through Z.ai's own API: it got 11 of 24 jobs right all 3 times, passed 57 of 72 tries and made no unsafe ones. The comparison is not like for like. These recipes think briefly by default (low reasoning effort), and the original wrote two to three times as many tokens. The original also ran at temperature 0, and the recipes at 0.6 and 0.8. We have not tested the recipes with more thinking yet.

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

[![QuantMark fidelity against bits per weight](docs/weights.svg)](https://kindlingai.github.io/quantmark/models/glm53/)

| Weights | Used on | Bits per weight | Loaded size | Overall | Code | Agent work | Long text | Reasoning | Prose |
|---|---|---|---|---|---|---|---|---|---|
| **EXLR8 bit201** | 1x DGX Spark, 1x RTX PRO 6000 | 2.11 | 79 GiB | **88.6%** | 85.2% | 76.2% | 88.4% | 96.1% | 89.0% |
| **EXLR8 bit349** | 2x DGX Spark, 2x RTX PRO 6000 | 3.56 | 133 GiB | **96.3%** | 93.4% | 91.1% | 97.2% | 98.7% | 97.0% |
| **EXLR8 bit429** | 2x DGX Spark | 4.37 | 163 GiB | **97.9%** | 96.5% | 94.7% | 98.5% | 99.2% | 98.5% |

[QuantMark](https://github.com/kindlingai/quantmark) compares each quantization with the original model, word by word. A fidelity of 100% means the same predictions. It scores the weight files in a reference engine, so it does not include the effect of a compressed KV cache. QuantMark marks EXLR8 bit201 "watch", EXLR8 bit349 "watch" and EXLR8 bit429 "alarm", because their results on public and hidden text differ more than usual.

**Which one to pick.** bit201 is the size that fits one Spark or one RTX PRO 6000. With two of either, use bit349: it stays much closer to the original, most of all in code and agent work. bit429 is the closest to the original. On two Sparks it is a little slower and leaves room for fewer sessions.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. It stores the experts, which are most of the model, in a few bits each. bit201 means 2.01 bits per expert weight on average, and bit349 means 3.49.
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/glm-5.3-flash-exlr8-k2-k3-k4](https://huggingface.co/kindlingai/glm-5.3-flash-exlr8-k2-k3-k4)
- Drafter: [kindlingai/glm-5.3-flash-kfly](https://huggingface.co/kindlingai/glm-5.3-flash-kfly)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: MIT
- KFly v0.2 drafter: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/), non-commercial use only. For commercial use, replace the drafter or turn off drafting.
