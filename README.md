# GLM-5.3-Flash recipes for Tessera

<!-- banner:start -->
![GLM-5.3-Flash recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running GLM-5.3-Flash with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**The drafter these recipes use is for non-commercial use only.** See [License](#license).

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | Many sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x&nbsp;DGX&nbsp;Spark, 128&nbsp;GB | [bit201](#1x-dgx-spark-128-gb-glm-53-flash-bit201) | **63.7** | **107.2**&nbsp;(8&nbsp;sessions) | **1,861** | 1M | 2,097,152&nbsp;fp8 |
| 2x&nbsp;DGX&nbsp;Spark, 256&nbsp;GB | [bit349](#2x-dgx-spark-256-gb-glm-53-flash-bit349) | **85.5** | **134.6**&nbsp;(8&nbsp;sessions) | **2,698** | 1M | 3,932,160&nbsp;fp8 |
| 2x&nbsp;DGX&nbsp;Spark, 256&nbsp;GB | [bit429](#2x-dgx-spark-256-gb-glm-53-flash-bit429) | **77.8** | **105.4**&nbsp;(6&nbsp;sessions) | **2,644** | 786,432 | 786,432&nbsp;fp8 |
| Mac&nbsp;Studio, 256&nbsp;GB | [k5](#mac-studio-256-gb-glm-53-flash-k5) | **91.4** | **140.8**&nbsp;(8&nbsp;sessions) | **1,485** | 1M | 4,194,304&nbsp;fp8 |
| 1x&nbsp;RTX&nbsp;PRO&nbsp;6000, 96&nbsp;GB | [bit201](#1x-rtx-pro-6000-96-gb-glm-53-flash-bit201) | **263.2** | **403.4**&nbsp;(8&nbsp;sessions) | **4,642** | 1,179,648 | 1,179,648&nbsp;int4 |
| 2x&nbsp;RTX&nbsp;PRO&nbsp;6000, 192&nbsp;GB | [k4](#2x-rtx-pro-6000-192-gb-glm-53-flash-k4) | **232.6** | **482.7**&nbsp;(16&nbsp;sessions) | **9,143** | 1M | 1,441,792&nbsp;fp8 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights.

<!-- recipes:start -->
### 1x DGX Spark, 128 GB: GLM-5.3-Flash bit201

[![GLM-5.3-Flash bit201 on 1x DGX Spark, 128 GB: 63.7 tok/s for one session, 107.2 tok/s in total for 8 sessions, 1,861 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#da57c48068b3ac04aa723426d5c810d78d022443 serve
```

Needs tesserax 0.8.26 or newer. Tested: 2026-12-27 with tesserax main 2bd7888fd. 5-minute soak passed (48/48, 0 errors, 0 loops), RealMark 1,345.0 B, 48/48 harness tasks, at least 5.3 GiB free and zero swap growth.

**[Recipe and full results](dgx-spark-1x/)**

### 2x DGX Spark, 256 GB: GLM-5.3-Flash bit349

[![GLM-5.3-Flash bit349 on 2x DGX Spark, 256 GB: 85.5 tok/s for one session, 134.6 tok/s in total for 8 sessions, 2,698 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-2x.svg)](dgx-spark-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#dfb9710c2dc3daa387838b4bb32dd51e50e68493`.

Needs tesserax 0.8.26 or newer. Tested: 2026-12-27 with tesserax main `0b0676299` (2,200 MHz clock cap): SparkModelBench Protocol 5 95.2 SparkIndex, 6/6 native capabilities, 24/24 needles, 1.04853 overall NLL, at least 4.48 GiB RAM available per Spark. Prior `2bd7888fd` soak (60/60, 0 errors, 0 loops) and RealMark 1,665.1 B- also passed.

**[Recipe and full results](dgx-spark-2x/)**

### 2x DGX Spark, 256 GB: GLM-5.3-Flash bit429

[![GLM-5.3-Flash bit429 on 2x DGX Spark, 256 GB: 77.8 tok/s for one session, 105.4 tok/s in total for 6 sessions, 2,644 tok/s prefill, 786,432 tokens of context](docs/cards/dgx-spark-2x-bit429.svg)](dgx-spark-2x-bit429/)

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x-bit429/README.md](dgx-spark-2x-bit429/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#eab4d287804ace7903a3334a7a19b4cda10b2f20`.

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 with tesserax 0.8.20. 6 sessions ran for 71.7 minutes: 505 requests finished with no errors, and at least 7.3 GiB of memory stayed free on each Spark. 36 of 37 picture tests passed.

**[Recipe and full results](dgx-spark-2x-bit429/)**

### Mac Studio, 256 GB: GLM-5.3-Flash k5

[![GLM-5.3-Flash k5 on Mac Studio, 256 GB: 91.4 tok/s for one session, 140.8 tok/s in total for 8 sessions, 1,485 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#90899f097fc2e03237d7aac9070c663c48b0cf55 serve
```

Needs tesserax 0.8.26 or newer. Tested: 2026-12-27 on an M5 Ultra with tesserax main 2bd7888fd. 5.5-minute soak passed (108 requests, 0 errors, 0 loops), RealMark 1,657.9 B+, BusinessMark Light 83.1%, 14% memory free at boot.

**[Recipe and full results](mac-studio-256gb/)**

### 1x RTX PRO 6000, 96 GB: GLM-5.3-Flash bit201

[![GLM-5.3-Flash bit201 on 1x RTX PRO 6000, 96 GB: 263.2 tok/s for one session, 403.4 tok/s in total for 8 sessions, 4,642 tok/s prefill, 1,179,648 tokens of context](docs/cards/rtx-pro-6000-1x.svg)](rtx-pro-6000-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#0c6eea14a024bdaebc9257be4678beb8c3a7598f serve
```

Needs tesserax 0.8.26 or newer. Tested: 2026-12-27 on one Max-Q card with tesserax main 035bb655b. 5-minute 4-lane soak passed (589/589, 0 errors), RealMark 2,736.4 B, BusinessMark Light 87.68%, and at least 2.39 GiB (2,449 MiB) of GPU memory stayed free.

**[Recipe and full results](rtx-pro-6000-1x/)**

### 2x RTX PRO 6000, 192 GB: GLM-5.3-Flash k4

[![GLM-5.3-Flash k4 on 2x RTX PRO 6000, 192 GB: 232.6 tok/s for one session, 482.7 tok/s in total for 16 sessions, 9,143 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-2x.svg)](rtx-pro-6000-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [rtx-pro-6000-2x/README.md](rtx-pro-6000-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#dfaff3df66e6932792697a86e28d3087b79a8e44`.

Needs tesserax 0.8.26 or newer. Tested: 2026-12-27 on two Max-Q cards with tesserax main 035bb655b. 5-minute 4-lane soak passed (432/432, 0 errors, 0 loops), RealMark 2,749.3 B, full BusinessMark 79.93% (72/72, 0 errors), and 0 OOMs.

**[Recipe and full results](rtx-pro-6000-2x/)**
<!-- recipes:end -->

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

| Weights | EXLR8 bit201 | EXLR8 bit349 | EXLR8 bit429 |
| --- | --- | --- | --- |
| Used on | 1x DGX Spark, 1x RTX PRO 6000 | 2x DGX Spark | 2x DGX Spark |
| Bits per weight | 2.09 | 3.54 | 4.36 |
| Loaded size | 78 GiB | 132 GiB | 163 GiB |
| **Fidelity** | **88.6%** | **96.3%** | **97.9%** |
| in code | 85.2% | 93.4% | 96.5% |
| in agent work | 76.2% | 91.1% | 94.7% |
| in long text | 88.4% | 97.2% | 98.5% |
| in reasoning | 96.1% | 98.7% | 99.2% |
| in prose | 89.0% | 97.0% | 98.5% |

[QuantMark](https://github.com/kindlingai/quantmark) compares each quantization with the original model, word by word. A fidelity of 100% means the same predictions. It scores the weight files in a reference engine, so it does not include the effect of a compressed KV cache.

**Which one to pick.** bit201 fits one Spark or one RTX PRO 6000. On two RTX PRO 6000 cards, k4 uses 4-bit experts with FP8 KV. On two Sparks, use bit349 or bit429, and k5 uses BF16 dense layers on a 256 GB Mac Studio.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. It stores the experts, which are most of the model, in a few bits each. bit201 means 2.01 bits per expert weight on average, bit349 means 3.49, k4 means 4 bits, and k5 stores experts at 5 bits with BF16 dense layers.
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
