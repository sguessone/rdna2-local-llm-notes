# Workloads given to the models

This repo publishes no test code. These are the *kinds* of work the models were given, so you can judge what the speed numbers mean in practice. All were run through the Pi coding agent (bash/read/edit/write tools, isolated temp folder), with automatic graders where marked.

| Workload | What the agent had to do | Judged by |
|---|---|---|
| 14 small coding tasks | Fix bugs, refactor, rename across files, add a CLI option, answer a repo question, follow an output format, write its own tests, long-context bug, multi-turn recall, debug a runtime error | unit tests |
| Deep-spec task | Implement a module from rules buried in an 80-90K token prompt, with a late amendment | 13 tests |
| HumanEval+ | 164 function-completion problems, greedy, reasoning enabled | EvalPlus base/plus |
| Single-page website | A coffee-roaster page from a detailed spec: responsive nav, product grid from JS with filters, cart drawer with localStorage, calculator, carousel, validated form; one repair round allowed | 32 checks in headless Chrome |
| Restaurant dashboard | One-file app for a 12-table restaurant: floor plan, table life cycle, orders, bill with tax/tip/split, reservations, waitlist, stats chart, themes, keyboard use, localStorage; the model could run a runtime checker and look at screenshots (vision on) | 50 runtime checks, plus scripted and visual review |
| Pricing-page orchestration | A larger model plans and a local model implements in 2 stages with failed checks fed back | 12 checks |
| Pelican on a bicycle | Animated SVG from a one-line prompt; optionally render, look at screenshots and iterate | by eye |
| 2D arena roguelite | One-file canvas game with several enemy types, bosses, XP choices, dash, sound, pause, best-run save | 12 runtime checks and played by hand |
| Voxel sandbox | Minecraft-like WebGL game, once with no checker and once with a runnable runtime checker | 15 runtime checks, screenshots |
| Long interactive sessions | Real desktop-client sessions at 40-120K tokens with tool calls and compaction | cache reuse, errors observed |
| Cache/compaction cycles | Tool call, tool result, follow-ups, then context compaction | prefix reuse, answer correctness |

Results are in [model-comparison.md](model-comparison.md). Notes that matter for interpreting them:

- **A larger quant with feedback and vision did well on a bigger build.** Qwen4 UD-IQ4_XS passed all 50 dashboard checks on the first pass (26 turns, 765 s, 952-line file); a scripted end-to-end run (full table cycle, bill maths, reservations, waitlist, reload persistence, dark theme, 400-768 px) found no functional bug, only a duplicated test id and a debatable tip base.
- **Feedback decides success for small models.** The Qwen4 voxel game: 0 of 2 worked without a checker (a syntax error; a frame that drew only sky), 15/15 with one. The checker printed objective facts (console errors, frame colour statistics, did the player move). Vision helped further: shown a screenshot afterwards, the model spotted see-through triangles that the numbers missed.
- **Reasoning effort is not monotonic.** Higher effort did not give better drawings; without a thinking cap a 27B model at "xhigh" exhausted its token budget and produced no files, while a 12K cap fixed that.
- **Prefill, not decode, dominated long agent sessions** (deep-spec: 83K new prompt tokens took 731 s of a 915 s run on a slow-prefill engine, 148 s on a fast one).
- **A repeated prompt inflates draft acceptance and short answers under-measure decode.** Medians of >=3 where possible.
