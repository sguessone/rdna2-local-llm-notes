# Pitfalls

- **Old llama.cpp:** `unknown pre-tokenizer type: 'qwen4'`. Use a build from after Qwen4 support landed.
- **All-GPU OOM on 16 GB:** IQ2_XXS with all layers on GPU ran out of memory above ~64K context; IQ3_XXS at 128K needed 22 layers of MoE weights on the CPU in llama.cpp.
- **Strata stops "serving" silently on config changes:** `strata launch` with different vision settings says "Already serving these choices; nothing was restarted" if it thinks nothing changed. `strata launch --stop` first.
- **Update needs the model stopped:** `strata update` refuses while a model is loaded; use `--stop-model`.
- **Vision with `--model-path`:** the picture reader file is not fetched for you (see `strata-setup.md`). The misleading message is "this engine does not carry the picture reader".
- **Downloads stall:** `hf download` sat at 0 MB/s several times; `curl -C -` with `--speed-limit/--speed-time` and a retry loop, then verify size and SHA-256 before using a file.
- **Headless browsers and WebGL/pointer lock:** an embedded browser pane may not support pointer lock; headless Chrome with software WebGL (SwiftShader) is slow but renders. For 2D canvas games, replace `requestAnimationFrame` with a timer shim if frames do not advance under virtual time.
- **Check what the agent can really see:** the agent only verifies what it can observe. A syntax-check passes on a game that draws nothing.
- **Do not trust one speed number:** short answers under-measure decode (warm-up); a repeated prompt inflates draft-model acceptance.
- **Restarts kill running requests:** check `/metrics` shows `live.state == "idle"` before restarting an engine.
