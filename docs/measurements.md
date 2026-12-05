# Measurements and caveats

All numbers: RX 6900 XT 16 GB, 128K context, Qwen4-35B-A3B `UD-IQ3_XXS` unless noted (IQ4_XS has its own section), temperature 0 for speed probes. Speed runs are single runs; where a range is given it is the spread over prompts.

## llama.cpp (IQ3_XXS, n-cpu-moe 22, MTP draft 2, ctk q8_0, ub 128)

| Prompt | Prefill | Decode |
|---|---:|---:|
| ~4K | 288 tok/s | 42-51 |
| ~34K | 270 | 37 |
| ~99K | 219 | 27 |

## llama.cpp, IQ2_XXS vs IQ3_XXS (131K, same settings except n-cpu-moe 10 vs 22)

IQ2_XXS (21.8 GB): decode 68-77 tok/s, prefill 473 (34K: 445 / 45; 99K: 319 / 32.5). IQ3_XXS (26.8 GB) costs about 35% decode and 30% prefill. Both passed the same functional tests; the visible quality difference was the look of the generated web page (IQ3 more polished, 1 run).

## Strata 0.2.26 (official, `strata-q4-lite`, MTP on, int8 KV)

| Prompt (tokens) | Time to first token | Prefill | Decode |
|---|---:|---:|---:|
| 3.7K | 3.7 s | ~1000 tok/s | 88-98 (92 on the summary prompt) |
| 26K | 23.8 s | 1093 | 90.5 |
| 80K | 54 s | 1465 | 89.3 |

A second turn with the same prefix hit the conversation cache (first token in 0.06 s). The ~90K column in the chart uses the 80K prompt. Different prompts, so compare engines by trend, not to the digit.

## Strata 0.2.27, Qwen4 UD-IQ4_XS (20.5 GB shard + shared PLE shard), MTP on, int8 KV, vision on CPU, 128K

Single runs, temperature 0, 300 generated tokens, fresh prefix, swap 2 MiB, VRAM ~16.6 GB used, 22 GB RAM.

| Prompt (tokens) | Prefill | Decode | MTP accepted/offered |
|---|---:|---:|---:|
| short (45) | - | 85.3 | 128/174 |
| 4.9K | 1109 | 52.2* | - |
| 20.8K | 1295 | 44.8* | - |
| 31.7K | 1225 | 78.4 | 120/182 |
| 37.4K | 1333 | 81.1 | 130/193 |
| 43K | 1299 | 49.8* | - |
| 94K | 1264 | 78.6 | 124/174 |
| 110K | 1269 | 77.7 | 126/183 |

*Probe rows with an 8-token answer: decode there is dominated by start-up and not comparable; use the 300-token rows. Reference IQ3_XXS (0.2.26): decode ~91 short, prefill ~1000 / 1093 / 1465 (4K / 26K / 80K). Not measured for IQ3: decode at 32K/94K.

## Strata pre-release branch (before 0.2.26), no MTP

Prefill 420-450 tok/s (3.3K, 34K and 99K prompts), decode 60 -> 50 tok/s from 4K to 34K with 64-token answers (longer answers measure higher: 86 and 62 tok/s over 600 tokens). A 99K run with a duplicated corpus gave 145 tok/s decode, which is inflated by repeated text (draft acceptance) and is not used in any chart.

## Expert cache profile (pre-release branch, 600 tokens)

4K prompt: 86 -> 107 tok/s; 32K prompt: 62 -> 114 tok/s with a profile ranked from routing traces. Measured on the prompt used to build the trace, so optimistic.

## Agent tasks (Pi, effort high)

See `workloads.md`. Times are wall-clock for the whole task, including tool calls.

## Honest limits

One machine, mostly one run per test, no confidence intervals. The Strata-vs-llama.cpp gap includes a configuration difference (llama.cpp offloads MoE layers to the CPU to fit the context; Strata keeps an expert cache in VRAM). Vision was off for all speed numbers.
