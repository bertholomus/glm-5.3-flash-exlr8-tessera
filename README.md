# GLM-5.3-Flash recipes for Tessera

Recipes by Bertholomus AI for running GLM-5.3-Flash (320B-A18B) with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**The drafter these recipes use is for non-commercial use only.** See [License](#license).

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1 session | Many sessions | Prefill | Context | KV tokens |
|---|---|---|---|---|---|---|
| 1x DGX Spark, 128 GB | [GLM-5.3-Flash bit201](#1x-dgx-spark-128-gb-glm-53-flash-bit201) | **71.4** | **110.6** (8 sessions) | **1,870** (32K) | 1M | 1,179,648 fp8 |
| 2x DGX Spark, 256 GB | [GLM-5.3-Flash bit349](#2x-dgx-spark-256-gb-glm-53-flash-bit349) | **84.7** | **134.7** (8 sessions) | **2,799** (32K) | 1M | 2,883,584 fp8 |
| 2x RTX PRO 6000, 192 GB | [GLM-5.3-Flash bit349](#2x-rtx-pro-6000-192-gb-glm-53-flash-bit349) | **330.0** | **797.9** (16 sessions) | **7,525** (32K) | 1M | 2,883,584 int4 |
| 1x RTX PRO 6000, 96 GB | [GLM-5.3-Flash bit201](#1x-rtx-pro-6000-96-gb-glm-53-flash-bit201) | – | – | – | 524,288 | 524,288 int4 |

Speeds are tok/s. One session writes code; many sessions are the total of all of them; prefill is reading a new prompt. How each one was measured is on its card. A dash means not measured yet.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware below. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
### 1x DGX Spark, 128 GB: GLM-5.3-Flash bit201

[![GLM-5.3-Flash bit201 on 1x DGX Spark, 128 GB: 71.4 tok/s for one session, 110.6 tok/s in total for 8 sessions, 1,870 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-1x.svg)](dgx-spark-1x/)

```bash
tesserax --recipe git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#aeca229d1e5b7a1de160d65e7fd1af52c3d0bb83 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-22 with tesserax 0.8.19. 8 sessions ran for 50 minutes with a slightly larger KV pool (1,269,760): 288 requests finished with no errors, and at least 6.3 GiB of memory stayed free. Checked again on 0.8.20 with this KV size: no errors in a 5 minute load test.

**[Recipe and full results](dgx-spark-1x/)**

### 2x DGX Spark, 256 GB: GLM-5.3-Flash bit349

[![GLM-5.3-Flash bit349 on 2x DGX Spark, 256 GB: 84.7 tok/s for one session, 134.7 tok/s in total for 8 sessions, 2,799 tok/s prefill, 1M tokens of context](docs/cards/dgx-spark-2x.svg)](dgx-spark-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#a76c7b665dcd6f02b616ca141d999a3837003201`.

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 48 minutes: 449 requests finished with no errors, and at least 6.4 GiB of memory stayed free on each Spark.

**[Recipe and full results](dgx-spark-2x/)**

### 2x RTX PRO 6000, 192 GB: GLM-5.3-Flash bit349

[![GLM-5.3-Flash bit349 on 2x RTX PRO 6000, 192 GB: 330.0 tok/s for one session, 797.9 tok/s in total for 16 sessions, 7,525 tok/s prefill, 1M tokens of context](docs/cards/rtx-pro-6000-2x.svg)](rtx-pro-6000-2x/)

Needs 2 tesserax processes, one per machine or GPU. See [rtx-pro-6000-2x/README.md](rtx-pro-6000-2x/README.md#run-it) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#1d191af0481a33fa68598e9d4f1d2f6bf183b82f`.

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 on two Max-Q cards with tesserax 0.8.20. 16 sessions ran for 64.5 minutes: 1,680 requests finished with no errors, and at least 2.7 GiB stayed free on each card.

**[Recipe and full results](rtx-pro-6000-2x/)**

### 1x RTX PRO 6000, 96 GB: GLM-5.3-Flash bit201

Speed is not measured on this setup yet.

```bash
tesserax --recipe git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#970bf54a66636427b4a87fa6412d05c9cfba6b62 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 on one Max-Q card with tesserax 0.8.20. 4 sessions ran for 90.2 minutes: 1,614 requests finished with no errors, and at least 2.59 GiB (2,653 MiB) of GPU memory stayed free.

**[Recipe and full results](rtx-pro-6000-1x/)**
<!-- recipes:end -->

More setups are being tested and will be added here when they pass.

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- The engine: [kindlingai/tessera](https://github.com/kindlingai/tessera)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/glm-5.3-flash-exlr8-k2-k3-k4](https://huggingface.co/kindlingai/glm-5.3-flash-exlr8-k2-k3-k4)
- Drafter: [kindlingai/glm-5.3-flash-kfly](https://huggingface.co/kindlingai/glm-5.3-flash-kfly)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: MIT
- KFly v0.2 drafter: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/), non-commercial use only. For commercial use, replace the drafter or turn off drafting.
