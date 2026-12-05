# Hardware playbook: what we did to use a 16 GB card + 32 GB RAM

The target machine: Core i5-14600K (6 P-cores with SMT + 8 E-cores), 32 GB DDR5, Radeon RX 6900 XT 16 GB (gfx1030, PCIe 4.0 x16, 16 GiB BAR visible), NVMe SSD. All models here are Mixture-of-Experts (MoE): only a few experts run per token, so *which experts live where* decides speed.

## 1. Give VRAM to experts, not to the context

On a 16 GB card the model trunk (attention, dense layers, head) is small compared with the expert weights. Speed is almost entirely "what fraction of the experts a token needs are already in VRAM".

- Engine placement plans put experts in three tiers: VRAM, pinned/pageable host RAM, SSD. Raising the VRAM expert budget was the single most effective setting.
- Inkling-2-Mini on Strata 0.2.21: moving the budget from 5.98 to 8 GiB lifted cold decode 18.0 -> 23.7 tok/s (UD-Q3_K_XL); SQ-10 with an 8.5 GiB budget removed the SSD tier and went from 39.2 to 50.5 tok/s; SQ-15 from 8.5 to 9.5 GiB went 28.3 -> 34.3.
- The smallest quantisation that fits fully in VRAM won (SQ-10: 3072/3072 experts resident at 128K) even though the larger SQ-15/SQ-20 files are "better" on paper.

![vram budget](../charts/vram-budget.png)

## 2. Keep the KV cache small enough to leave that room

- FP8 / int8 KV: about 16 KiB per token on Inkling (2.0 GiB at 128K, 3.0 GiB at 192K), so context costs far less than experts. Peak VRAM at 98K was 13.0 GiB of 15.98, at 180K 14.0 GiB.
- On PolyStrata the engine did not take VRAM away from experts when the maximum context grew from 128K to 160K (same 2937/3072 resident experts, same 14.86 GiB). A single 157K-token prompt ran at ~1033 tok/s prefill and 48 tok/s decode.
- llama.cpp on gfx1030: flash attention asserted on this card (`-fa off`), and with it off the V cache cannot be quantised. The compute buffer then grows with `ctx x ubatch`; shrinking the micro-batch (`-ub 64`, draft `-ub 16`) is what made 82K fit entirely on the GPU for a 27B model. Past ~98K it spilled to CPU and fell from 46 to 5-24 tok/s.

## 3. Use system RAM as a second expert tier, carefully

- Strata's hybrid HIP path keeps overflow experts in RAM and computes them on the CPU in parallel. It works, but the worker count barely mattered (10 -> 14 workers: ~2%), so the bottleneck is not the CPU.
- Qwen Coder IQ1_M kept 18.7 GiB of experts in RAM and 7.8 GiB in VRAM (4111 experts) and still decoded at 46-50 tok/s. RAM-resident experts are cheap when the expert cache hit rate is high (0.71 here).
- Watch swap: anything beyond ~1 GiB of swap meant stop. A sidecar draft file added +600 MiB of anonymous RAM even with drafting off (measured by process PSS).
- Qwen4's 20B-parameter PLE n-gram table (11.5 GB) is the same in every quantisation and is read like an embedding lookup; it lives in RAM and costs little per token.

## 4. Speculative decoding where the card has idle time

- Decode on this card is launch/latency bound, not bandwidth bound: expert kernels reached ~352 GB/s (69% of 512 GB/s nominal), dense Q8_0 ~425 GB/s, the output head ~494 GB/s, while about a third of GPU time was gaps between ~960 small kernels per token. HIP graphs did not help (upstream measured it too).
- A draft model verifies several tokens per pass, which amortises that overhead. DFlash2 on SQ-10 cut the 14-task agent suite from 438 s to 304 s (-31%); decode at 32K was 72.9 vs 35.3 tok/s (single samples). On Qwen Coder, DFlash2 raised draft acceptance from 57% (MTP) to 78% for only +5% decode (one sample).
- The gain depends on the workload: on sampled chat the drafter was slower than no drafter (55.2 -> 49.6 tok/s), on greedy code 55.3 -> 74.1. Engines with an automatic probe decided per model.

## 5. Choose the engine that matches the card

- Same model (Qwen4-35B-A3B IQ3_XXS), same 128K context: Strata ~1000-1465 tok/s prefill and ~90 tok/s decode (IQ4_XS, a larger quant: 85 / ~78 at 94K, prefill ~1260) vs llama.cpp 219-288 and 27-51, because llama.cpp had to move 22 layers of experts to the CPU while Strata runs a resident expert cache.
- PolyStrata with the fork README's tuned environment ran Inkling IQ4_XS at 1470 prefill / 63.6 decode, versus 511 / 39.9 with default settings (same file).
- Two small engine flags (scratch-buffer aliasing and smaller staging) gave +8-10% prefill and +220 resident experts at the same VRAM (2717 -> 2937 of 3072).
- A missing GPU kernel can silently push experts off the GPU: a mixed-quant model with IQ1_S tensors in three layers had 392 experts stuck on the CPU path and ran prefill 3x slower (~500 tok/s); after the engine gained that kernel it ran 1057-1343 tok/s with 3051/3072 experts resident.

## 6. Tune the expert cache to the workload

On a pre-release Qwen4 branch, ranking resident experts by routing counts from a real trace instead of a flat ranking raised decode 86 -> 107 tok/s at 4K (measured on the trace's own prompt, so optimistic). It was not needed on the official release.

## 7. Put the small things on the CPU

Vision (picture reader, 0.6-0.9 GB) ran on the CPU for both Inkling and Qwen4: ~1.9 s per image, ~0.4 GB RSS, +0.2 GiB VRAM. That is enough for an agent to look at its own screenshots without competing for VRAM with experts.

## 8. When it does not fit

A 73 GB GLM model with IQ1_S weights ran at 2.3-3.3 tok/s with ~90-110 disk reads per token and 133-219 tok/s prefill. Disk-bound, no setting fixed that on 32 GB RAM.

## Things that did not help

- Worker thread count, `chunk` 512 vs 1024 (the engine caps it for VRAM anyway), tile/occupancy changes of the MMQ prefill kernel (already optimal at occupancy 2), HIP graphs, async promotion defaults.
- Reasoning effort "xhigh" on a drawing task (worse than "high", slower).
