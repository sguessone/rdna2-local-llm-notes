# Model comparison (everything tested on this one machine)

Every number below was measured here; blanks mean "not measured". Methods differ between rows (engine versions, prompt lengths, temperature, single vs median of 3), so read rows as **what each configuration achieved**, not as a controlled ranking.

![decode all models](../charts/decode-all-models.png)

## Speed

| Model / quant | Engine | Context | Experts in VRAM | Decode tok/s (short -> deep) | Prefill tok/s |
|---|---|---:|---|---|---|
| Inkling-2-Mini UD-Q3_K_XL | Strata 0.2.21 | 96K | 5.98 GiB budget | 18.0 | 201 |
| same, 8 GiB / 14 workers | Strata 0.2.21 | 96K | 8 GiB | 24.1 | 212 |
| Inkling SQ-10 | Strata 0.2.21 | 96-128K | 8.5 GiB, 3072/3072 | 50.5 | 219 (falls to 67 at 98K) |
| Inkling SQ-10, auto cap | Strata 0.2.21 | 96K | 97 experts on SSD | 39.2 | 133 |
| Inkling SQ-15 | Strata 0.2.21 | 96K | 9.5 GiB | 34.3 (17.9 at 92K) | 188 |
| Inkling SQ-20 | Strata 0.2.21 | 96K | 7.5 GiB | 16.9 | 225 |
| Inkling SQ-10 | Strata 0.2.21 | 192K | 8.5 GiB | 34.4 (32K) -> 21.1 (98K) -> 14.2 (180K) | ~174 (16K) -> 46 (150K) |
| Inkling SQ-10 + DFlash2 | Strata 0.2.23 | 128K | 8.06 GiB | 72.9 at 32K (off: 35.3) | - |
| Inkling IQ4_XS, default config | PolyStrata | 128K | - | 39.9 / 29.2 / 20.0 (4.7K/39K/96K) | 511 / 203 / 81 |
| Inkling IQ4_XS, tuned env | PolyStrata | 128K | - | 63.6 / 58.7 / 49.6 | 1470 / 1444 / 1135 |
| Inkling pi-adapted IQ4_XS + 2 flags | PolyStrata | 160K | 2937/3072 | 72.5 (4K), 70.2 (18K), 48 at 157K | 1229 / 1674, 1033 at 157K |
| Inkling uncensored IQ4_NL + 2 flags | PolyStrata | 160K | 3071/3072 | 76.8 (4K), 73.9 (18K) | 1312 / 1879 |
| Inkling pi-adapted GSQ-RCO IQ3_S | PolyStrata (newer build) | 160K | 3051/3072 (8.8 GiB) | 63.7 / 72.7 / 70.3 / 66.8 | 1057 / 1343 / 1271 |
| Inkling pi-adapted UD-IQ3_XXS | Strata 0.2.23 | 128K | 11.2 GiB | 50.0 (46.4 at 36K, 38.3 at 74K) | 234 / 160 / 117 |
| Inkling uncensored pi SQ-15 | Strata 0.2.23 | 96K | - | ~54 (46 at 41K) | 234 / 188 / 151 |
| Qwen3.8-Flash-Next Coder IQ1_M | Strata, MTP | 112K | 4111 experts (7.8 GiB) + 18.7 GiB in RAM | 46.5 | 1138 / 1244 / 1232 |
| same + DFlash2 | Strata | 112K | same | 48.7 | 1147 / 1243 / 1231 |
| Qwen3.8-27B pi IQ3_XXS (dense) | llama.cpp HIP, MTP | 82K | all layers on GPU | 46 prose / 65 code | ~350 |
| Qwen3.8-27B pi Q3_K_XL (dense) | llama.cpp HIP | 32K | - | 18.5 (MTP at 16K: 44 / 62) | 408-480 |
| Qwen4-35B-A3B UD-IQ3_XXS | llama.cpp HIP, MTP, 22 layers of experts on CPU | 128K | - | 46.5 (42-51) / 37 / 27 (4K/30K/90K) | 288 / 270 / 219 |
| Qwen4-35B-A3B UD-IQ3_XXS | Strata 0.2.26 | 128K | ~7.7K slots (10 GB) | 91.5 / 90.5 / 89.3 | ~1000 / ~1093 / ~1465 |
| Qwen4-35B-A3B UD-IQ4_XS (+ vision on CPU) | Strata 0.2.27 | 128K | VRAM full (~16.6 GB used), RAM 22 GB | 85.3 short / 78.4 (32K) / 78.6 (94K) | 1109 / 1225 / 1264 (4.9K / 32K / 94K) |
| GLM Maya-XS IQ1_S (73 GB) | Maya | 64K | 39-47% hit rate | 2.3-3.3 | 133 (4K), 219 (10K) |

PolyStrata and Strata are different engines for the same family; the Inkling speeds on PolyStrata are a different model-file/format from the Strata `.strata` packs.

## Coding-agent quality (same Pi agent harness, tools bash/read/edit/write)

| Model | 14 small tasks | HumanEval+ base / plus | Single-page site (32 checks) |
|---|---|---|---|
| Inkling SQ-10 (Strata) | 42/42 over 3 attempts (earlier engine); 13/14 with DFlash2 on a later engine | 97.0 / 90.2 | - |
| Inkling SQ-15 (Strata) | 40/42 | - | - |
| Inkling IQ4_XS (PolyStrata) | 13/14 | 98.8 / 93.9 | - |
| Inkling pi-adapted UD-IQ3_XXS (Strata) | 13/14 | 96.3 / 92.1 (effort high) | - |
| Inkling pi-adapted IQ4_XS (PolyStrata) | - | - | 32/32 in 2 runs (one needed a repair round) |
| Inkling uncensored IQ4_NL (PolyStrata) | 13/14 | 98.8 / 97.6 (82 problems only) | - |
| Qwen Coder IQ1_M (Strata) | 9/9 on the hard subset | - | 32/32 in 3 runs |
| Qwen3.8-27B pi IQ3_XXS (llama.cpp) | - | - | 32/32 (medium effort; "xhigh" without a thinking cap produced no files) |
| Qwen4 IQ3_XXS (llama.cpp / Strata) | 13/14 / 14/14 | - | 32/32 / 32/32 |
| Qwen4 UD-IQ4_XS (Strata 0.2.27, vision on) | 13/14 (deep-spec 13/13) | - | 32/32; restaurant dashboard 50/50 checks, first pass |

The one task nearly every model failed asks the model to write its own tests; failing attempts used a test library that was not installed. A deep-spec task (80-90K token prompt) had a defect in its own grader (one required rule was never shown in the prompt), so earlier "10/13" results on it are really the ceiling. It was fixed later and only Qwen Coder (13/13) was rerun on the fixed version.

Qwen4 IQ3_XXS vs IQ4_XS on Strata: the larger quant costs ~7% decode at short context (85 vs ~91 tok/s) and ~8% more at 32K+ (flat out to 94K), prefill is similar (1.1-1.3K tok/s; IQ3 reached 1465 at 90K vs 1264). On the quality tests above the two were indistinguishable (the tests are saturated); we kept IQ4_XS as the daily Qwen4 and deleted IQ3. Single runs; IQ3 decode at 32K/90K was never measured.

## Takeaways

- For these MoE models, **where the experts live matters more than the quantisation file size**: a smaller quant that fits fully in VRAM (SQ-10, 3072/3072) beat larger ones, and an engine with a resident expert cache beat a layer-offload engine by 2x on decode and 4-7x on prefill for the same Qwen4 model.
- Quality on short agent tasks is similar across Inkling variants and Qwen Coder; differences show up in time and token counts, and sample sizes (1-3) are too small to rank them.
- Dense 27B on llama.cpp is fast on code with MTP but hits a hard VRAM cliff around 98K context; MoE models on a cached-expert engine do not.
