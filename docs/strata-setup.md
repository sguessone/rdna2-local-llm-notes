# Running Qwen4-35B-A3B with Strata on an RX 6000 card

Tested with Strata **0.2.27** (terminal/Control 0.1.74.4, Qwen4 engine `strata-q4-lite` 0.1.74.1) on Linux, RX 6900 XT, using the Unsloth GGUF `UD-IQ3_XXS`, later also `UD-IQ4_XS` (same launch, `--model ud-iq4_xs`; shard 2, MTP sidecar and mmproj are shared, so a symlink to the other quant's folder is enough; it fit with the same 128K and vision-on-CPU settings). The release notes list AMD RX 6000/7000/9000 on Linux as supported for Qwen4 (0.2.26+); the crash in long chats on AMD is fixed by the 0.1.74.1 engine package.

## 1. Update

```bash
strata update --check          # see what changes
strata update --yes --stop-model   # a loaded model must be stopped first
strata --version               # expect 0.2.27
```

Back up `~/.local/share/strata/{components,terminal,install}` and `~/.local/state/strata/launch` first if you want an easy rollback (`strata components rollback` also returns to the previous engine).

## 2. Files

Download the two model shards (`Qwen4-35B-A3B-UD-IQ3_XXS-0000{1,2}-of-00002.gguf`) and the MTP sidecar (`MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf`) from `unsloth/Qwen4-35B-A3B-GGUF`. Verify sizes and SHA-256. Shard 2 holds the 11.5 GB PLE n-gram table and is byte-identical across quantisations, so a hard link from another quant works.

## 3. Launch

```bash
strata launch --family qwen4-35b-a3b --model ud-iq3_xxs \
  --model-path /path/to/Qwen4-35B-A3B-UD-IQ3_XXS-00001-of-00002.gguf \
  --context 128k --vision cpu --tune skip --access local --port 8080 --yes --no-tui
```

First launch converts the GGUF (trunk view + engine pack, a few minutes) and downloads the engine for your card. Use `strata launch --plan` to preview without changing anything. The server then speaks an OpenAI-compatible API on `127.0.0.1:8080/v1`.

## 4. Workarounds I needed (with `--model-path`, Unsloth files in your own folder)

1. **PLE shard name.** Setup looked for `Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf` next to my `UD-IQ3_XXS` files. A symlink with that name pointing at the real shard 2 fixed it (the content is identical).
2. **MTP draft layer.** Setup tried to build the drafter by fetching tensors from the BF16 checkpoint and failed on my machine. I built it from the Unsloth sidecar with the tool shipped inside Strata and put the result where setup looks:

   ```bash
   PY=~/.local/share/strata/components/control/<ver>/python/bin/python3.12
   $PY -I -B ~/.local/share/strata/components/control/<ver>/tools/mtp_qwen4_rt.py \
       --gguf MTP/mtp-Qwen4-35B-A3B-Q8_0.gguf --out /path/to/model-folder/mtp-rt
   ```

   Setup reuses `mtp-rt/dense.bin` if present. Check `/metrics`: `engine.spec` and `engine.mtp_max` should be non-zero.
3. **Picture reader.** With `--model-path`, setup does not fetch `mmproj-BF16.gguf` (902,822,144 bytes, `unsloth/Qwen4-35B-A3B-GGUF`) and then prints "Pictures could not be switched on". Put that file in the model folder, stop the running server (`strata launch --stop`; otherwise it answers "Already serving these choices; nothing was restarted") and launch again with `--vision cpu`. `/health` then reports `"images": true`. The reader runs on the CPU (~1 GB RAM, no VRAM); one 960x600 screenshot took 3.5 s.

## 5. What it looked like running

128K context, int8 KV, MTP on, resident expert cache of about 7.7K slots (10 GB VRAM), roughly 0.7 GB of VRAM left free, swap unused. Decode ~90 tok/s and prefill 1000-1500 tok/s (see `measurements.md`).

## 6. Optional: tune the expert cache

The engine accepts `--dump-routing FILE` on a one-shot run; ranking expert slots by how often a real workload routes to them (instead of a flat ranking) raised decode by about 25% on the pre-release branch (86 -> 107 tok/s at 4K), measured on the same prompt the trace came from, so it is optimistic. The upstream `make_profile.py` assumes a 48x512 model; Qwen4 is 40 layers x 256 experts, so I wrote a 15-line script that counts (layer, expert) hits and writes the same `STRP` profile format. Not needed on 0.2.27 unless you want to experiment.
