# llama.cpp for Qwen4-35B-A3B on gfx1030 (16 GB)

Build (ROCm 7.1, Ubuntu 26.04), llama.cpp commit `a4e5552`. Older builds fail with `unknown pre-tokenizer type: 'qwen4'`.

```bash
cmake -S . -B build -DGGML_HIP=ON -DAMDGPU_TARGETS=gfx1030 \
      -DGGML_HIP_GRAPHS=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
export LD_LIBRARY_PATH=$PWD/build/bin
```

Server that fit 128K on 16 GB with the MTP draft layer:

```bash
llama-server -m Qwen4-35B-A3B-UD-IQ3_XXS-00001-of-00002.gguf \
  -c 131072 -ngl 99 --n-cpu-moe 22 -ub 128 -b 512 -fa off -ctk q8_0 -np 1 \
  --jinja --no-warmup \
  --spec-type draft-mtp -md mtp-Qwen4-35B-A3B-Q8_0.gguf \
  --spec-draft-n-max 2 --spec-draft-n-ubatch 16 \
  --host 127.0.0.1 --port 8080
```

Notes:

- `-fa off` was required in my tests with this build.
- `--n-cpu-moe N` keeps the MoE weights of the first N layers on the CPU. For IQ3_XXS at 128K, N=22 fit; lower N ran out of VRAM at `-ub 512` or with a bigger cache. IQ2_XXS fit with N=10 (decode ~68-77 tok/s).
- `-ctk q8_0` halves the K cache; `-ub 128` keeps the compute buffer small.
- A 98K context allowed `--n-cpu-moe 20` and changed little (at 34K: prefill 288 vs 270 tok/s, decode 36.5 vs 37), so I kept 128K.
- The chat template accepts `reasoning_effort` of `xhigh`, `high`, `low`, `off` (not `medium`).
- Bind to loopback only; reach it through an SSH tunnel.
