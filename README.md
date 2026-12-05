# Squeezing MoE language models onto one RX 6900 XT (16 GB) + 32 GB RAM

Field notes from a month of making local coding-agent models usable on a single **Radeon RX 6900 XT (gfx1030, RDNA2)** with 32 GB of system RAM: Inkling-2-Mini (several quantisations and fine-tunes), Qwen3.8-Flash-Next Coder, Qwen3.8-27B, Qwen4-35B-A3B and a 73 GB GLM that did not fit. Information only: what we changed to use the hardware better, what it bought, and what did not help. No test code is published; [`docs/workloads.md`](docs/workloads.md) only describes the kind of work the models were given.

> **Read this first.** One machine, mostly one run per test, subjective quality judgements. Speeds are for the listed configurations. Treat everything as a data point, not a benchmark suite.

## Hardware and software

| | |
|---|---|
| CPU / RAM | Core i5-14600K, 32 GB |
| GPU | Radeon RX 6900 XT, 16 GB (gfx1030), PCIe 4.0 x16 |
| OS | Ubuntu 26.04, kernel 7.0, ROCm 7.1 |
| Engines | Strata 0.2.21-0.2.27, PolyStrata/RedStrata (HIP builds for gfx1030), llama.cpp (HIP), Maya |
| Agent | Pi coding agent (bash / read / edit / write) |

## The short version: how the hardware was exploited

1. **VRAM goes to experts.** Raising the expert budget in VRAM was the biggest single lever (Inkling UD-Q3_K_XL 18.0 -> 23.7 tok/s; SQ-10 39.2 -> 50.5 by removing the SSD tier entirely).
2. **Keep the KV cache small** (FP8/int8, ~16 KiB/token) so context is nearly free: 160K-180K context cost <1 GiB more than 128K.
3. **RAM is a second expert tier**, not swap: 18.7 GiB of Qwen Coder experts lived in RAM at 46-50 tok/s, while swap stayed under a few MiB.
4. **Speculative drafting fills the idle GPU gaps** (decode here is launch-bound, not bandwidth-bound): DFlash2 cut an agent suite by 31%, but on sampled chat a drafter can be slower, so use a per-workload probe.
5. **Pick the engine that matches the card:** a resident expert cache beat layer offload by ~2x on decode and 4-7x on prefill (Qwen4: 91 vs 47 tok/s decode).
6. **Details matter:** two engine flags freed 220 more experts into VRAM (+8-10% prefill); a missing GPU kernel for one quant type quietly kept 392 experts on the CPU (3x slower prefill) until fixed.
7. **Small stuff on the CPU:** the vision encoder ran on CPU so agents could read their own screenshots.

Full details with numbers and what did *not* help: [`docs/hardware-playbook.md`](docs/hardware-playbook.md).

![vram budget](charts/vram-budget.png)

## All models compared

![decode all models](charts/decode-all-models.png)

Qwen4 UD-IQ4_XS (Strata 0.2.27) is included: ~85 tok/s decode short, ~78 at 94K, prefill ~1260, with vision on the CPU. Per-model speed, VRAM placement, context and agent quality: [`docs/model-comparison.md`](docs/model-comparison.md). Rows use different methods, so it shows what each configuration achieved rather than a controlled ranking.

## Case study: Qwen4-35B-A3B, llama.cpp vs Strata

**Strata's own engine is much faster than llama.cpp for this model** (both with the MTP draft layer, 128K context, int8/q8 KV cache):

![prefill](charts/prefill.png)
![decode](charts/decode.png)

| Prompt | Prefill llama.cpp | Prefill Strata | Decode llama.cpp | Decode Strata |
|---|---:|---:|---:|---:|
| ~4K | 288 tok/s | ~1000 | 42-51 | ~92 |
| ~30K | 270 | ~1090 | 37 | ~90 |
| ~90K | 219 | ~1465 | 27 | ~89 |

llama.cpp had to keep the MoE weights of 22 layers on the CPU (`--n-cpu-moe 22`) to fit 128K of context; Strata keeps a resident expert cache in VRAM (7.7K expert slots, 10 GB) and streams the rest. Strata decode barely falls with context length. Prompt lengths in the two columns differ slightly (see `docs/measurements.md`).

**Quality as a coding agent: good, and the surprise was how much depends on feedback.**

| Test (Pi agent, effort high) | llama.cpp | Strata |
|---|---|---|
| 14 small coding tasks with unit tests | 13/14 | **14/14** |
| Deep-spec task (80-90K token prompt, 13 tests) | pass, 411 s | pass, **103 s** |
| Single-page website (32 automatic checks) | 32/32, 1403 s | 32/32, **792 s** |
| Browser game, 2D arena roguelite (12 runtime checks) | - | 12/12 in both runs; played by hand: works, fun |
| Voxel (Minecraft-like) game, **no** runtime checker | - | 0 of 2 worked (one had a JS syntax error, the other drew only sky) |
| Voxel game **with** a runtime checker (15 checks) | - | 15/15 in both runs |

![agent times](charts/agent-times.png)
![feedback loop](charts/feedback-loop.png)

The same model that delivered two dead voxel games with no feedback delivered two working ones once it could run a checker that reports console errors, whether the frame is empty, whether the player moves, and so on. It never noticed the problems on its own because nothing it could run showed it. Give a small agent model an objective check it can run.

**Vision works on Strata, but needs one file you may have to fetch yourself** (see `docs/strata-setup.md`). With the picture reader on the CPU the agent could open its own screenshots: in a probe with a random number and random quadrant colours it read both correctly 2 times out of 2, and in an agentic pelican run it looked at its renders and fixed the drawing.

<p>
<img src="images/pelican-single-shot-high.png" width="48%"> <img src="images/pelican-agentic.png" width="48%"><br>
<em>"A pelican riding a bicycle" as SVG: single shot (left, 82 s) vs. the model rendering and looking at its own result (right, 145 s, about 4 renders).</em>
</p>

<p>
<img src="images/arena-roguelite.png" width="48%"> <img src="images/voxel-run2.png" width="48%"><br>
<em>Left: arena roguelite, one file, written in one go. Right: the voxel sandbox that passed the runtime checker.</em>
</p>

## What is in here

- [`docs/strata-setup.md`](docs/strata-setup.md): get Qwen4 running on an RX 6000 card with Strata 0.2.27 (and the three workarounds I needed: PLE shard name, MTP, picture reader).
- [`docs/llamacpp-setup.md`](docs/llamacpp-setup.md): the llama.cpp build and the server command that fit 128K on 16 GB.
- [`docs/hardware-playbook.md`](docs/hardware-playbook.md): every hardware lever, with numbers.
- [`docs/model-comparison.md`](docs/model-comparison.md): all models side by side.
- [`docs/workloads.md`](docs/workloads.md): the kind of work the models were given (no test code).
- [`docs/measurements.md`](docs/measurements.md): every number above with how it was measured and its caveats, plus the IQ2_XXS vs IQ3_XXS comparison.
- [`docs/pitfalls.md`](docs/pitfalls.md): things that cost me time.

## Not covered

No multi-user or batching tests, no perplexity or standard benchmark scores, no Windows. A different prompt mix may favour a different engine.

## License

MIT, see [LICENSE](LICENSE). The model weights and the engines named here have their own licenses.
