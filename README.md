# GLM-5.3-Flash recipes for Tessera

Recipes by Bertholomus AI for running GLM-5.3-Flash (320B-A18B) with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**The drafter these recipes use is for non-commercial use only.** See [License](#license).

## Tested recipes

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
| Hardware | Recipe | KV tokens | Sessions | Needs tesserax |
|---|---|---|---|---|
| 1x DGX Spark, 128 GB | [GLM-5.3-Flash bit201](dgx-spark-1x/) | 1,179,648 fp8 | 8 | 0.8.20 or newer |
| 2x DGX Spark, 256 GB | [GLM-5.3-Flash bit349](dgx-spark-2x/) | 2,883,584 fp8 | 16 | 0.8.20 or newer |
| 2x RTX PRO 6000, 192 GB | [GLM-5.3-Flash bit349](rtx-pro-6000-2x/) | 2,883,584 int4 | 16 | 0.8.20 or newer |

**1x DGX Spark, 128 GB: GLM-5.3-Flash bit201**

```bash
tesserax --recipe git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#aeca229d1e5b7a1de160d65e7fd1af52c3d0bb83 serve
```

Tested: 2026-12-22 with tesserax 0.8.19. 8 sessions ran for 50 minutes with a slightly larger KV pool (1,269,760): 288 requests finished with no errors, and at least 6.3 GiB of memory stayed free. Checked again on 0.8.20 with this KV size: no errors in a 5 minute load test.

**2x DGX Spark, 256 GB: GLM-5.3-Flash bit349**

Needs 2 tesserax processes, one per machine or GPU. See [dgx-spark-2x/README.md](dgx-spark-2x/README.md) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#a76c7b665dcd6f02b616ca141d999a3837003201`.

Tested: 2026-12-23 with tesserax 0.8.20. 16 sessions ran for 48 minutes: 449 requests finished with no errors, and at least 6.4 GiB of memory stayed free on each Spark.

**2x RTX PRO 6000, 192 GB: GLM-5.3-Flash bit349**

Needs 2 tesserax processes, one per machine or GPU. See [rtx-pro-6000-2x/README.md](rtx-pro-6000-2x/README.md) for the commands. The recipe is `git+https://github.com/bertholomus/glm-5.3-flash-exlr8-tessera#1d191af0481a33fa68598e9d4f1d2f6bf183b82f`.

Tested: 2026-12-23 on two Max-Q cards with tesserax 0.8.20. 16 sessions ran for 64.5 minutes: 1,680 requests finished with no errors, and at least 2.7 GiB stayed free on each card.
<!-- recipes:end -->

More setups are being tested and will be added here when they pass.

## More

- Weights: [kindlingai/glm-5.3-flash-exlr8-k2-k3-k4](https://huggingface.co/kindlingai/glm-5.3-flash-exlr8-k2-k3-k4)
- Drafter: [kindlingai/glm-5.3-flash-kfly](https://huggingface.co/kindlingai/glm-5.3-flash-kfly)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

- Recipe files: Apache-2.0
- Model weights: MIT
- KFly v0.2 drafter: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/), non-commercial use only. For commercial use, replace the drafter or turn off drafting.
