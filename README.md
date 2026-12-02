# strata-xtx

Strata for one Radeon RX 7900 XTX under Linux: reads prompts 1.3 to 2.0 times as fast as the official release, without a single switch in the run configuration.

[Deutsche Fassung](README.de.md)

| Against the 0.2.23 release, measured on the same card | Release | strata-xtx `0.2.23-xtx3` |
|---|---:|---:|
| Reading a prompt of 4,000 tokens | 846 tokens/s | **1,693 tokens/s** |
| Reading a prompt of 32,000 tokens | 2,428 tokens/s | **3,243 tokens/s** |
| Reading a prompt of 250,000 tokens | 104 s¹ | **76 s** |
| Decode in chat | 71.3 tokens/s | 81.8 tokens/s |
| Decode in the agent run | 80.9 tokens/s | 83.6 tokens/s |
| Quality (my own task set, 102 tasks) | same | same |

¹ Measured on 0.2.22: 0.2.23 brings no new engine package for Linux, the release runs here with the same engine 0.1.69.

**New with 0.2.23:** Strata ships no new engine package for Linux (the engine stays 0.1.69, control becomes 0.1.70). The shared engine source does change, though, and this build compiles it anew (engine 0.1.70); the patch applied unchanged. For one card only [#7075](https://github.com/Niko1221/Strata/issues/7075) matters: the 4-row kernels of the CPU experts now run as soon as two tokens share an expert. On my machine that changes nothing measurable ([details](#strata-0223-new-cpu-kernels-without-effect-on-this-machine)). **0.2.22:** nothing changes in the engine for one card, and the patch applied unchanged. Control now gives a request that names no sampling the model card's sampling again on models started with `--mtp` ([#7070](https://github.com/Niko1221/Strata/issues/7070)): for Flash-Next that is temperature 1.0 instead of greedy. If your client sends no sampling and you want greedy answers as before, put `"sampling": {"temperature": 0}` into the run config ([details](#strata-0222-sampling-for-requests-without-one)). **0.2.21:** the release has caught up. It relaxes its RAM guard ([#6687](https://github.com/Niko1221/Strata/issues/6687)) and on my machine now reads in 16K instead of 8K chunks: 32K at 2,217 instead of 1,475 tokens/s, 250,000 tokens in 103 instead of 175 s. The patch applied unchanged and reads as on 0.2.20, so the lead over the release has shrunk from about twice to 1.3 to 1.9 times ([details](#strata-0221-the-release-catches-up)). **0.2.20:** the patch applied unchanged; 0.2.20 changed nothing for this card. I also re-measured the CPU share for short prompts: the table stays as it is ([details](#what-i-tried-on-0220)). **Since 0.2.19:** Strata brings its own defaults for RDNA3 cards, and with them a RAM guard that keeps prompt chunks small unless 6 GiB of RAM stay free. With a 125B model on a 64 GB machine that never happens, so 0.2.19 and 0.2.20 read long prompts in 8K chunks. The previous build, applied unchanged to 0.2.19, read a 58K prompt at 1,497 instead of 3,206 tokens/s. `0.2.19-xtx3` adds Strata's own switch `STRATA_GFX11_CHUNK=1` to the table and reads it at 3,433, 7 % faster than before. Details under [Strata 0.2.19 and its RAM guard](#strata-0219-and-its-ram-guard).

- **Nothing to configure:** the engine recognises the card and turns the speed-up on by itself.
- **With a safety net:** one switch to turn it off, and an automatic restart in the exact mode if the engine reports non-finite values.
- **Small and easy to follow:** 215 lines in five files, as a patch and as a ready branch per Strata version.
- **The price:** the answers are not bit for bit the same as the release's, and the card draws 25 to 30 W more while reading. Details under "What I measured".

**The whole setup with all measurements and charts:** [faf.net/local-ai](https://faf.net/local-ai/) (Deutsch: [faf.net/lokale-ki](https://faf.net/lokale-ki/)).

This is an unofficial fork of [Strata](https://github.com/Niko1221/Strata) (MIT). It is not a Strata release, and questions about it belong here, not upstream. The change is small: 215 lines in five files. The current state is `0.2.23-xtx3` on Strata v0.2.23 (branch `xtx-0.2.23`); v0.2.22 to v0.2.15 can still be built with the patch as it was then (branches `xtx-0.2.22` to `xtx-0.2.15`). Builds are named `<Strata release>-xtx<patch revision>`; the number after xtx only goes up when the patch itself changes.

## What it does

Strata's engine carries a number of switches (environment variables) for the prompt path that are off by default on this card generation, because several of them change the rounding. On newer cards Strata turns comparable ones on by itself. This build does the same for one case:

- Linux, exactly one visible GPU, that GPU a discrete `gfx1100` card (RX 7900 XTX or XT).
- In that case a table of 28 of the engine's switches applies. The engine newly sets 27 of them, one (`PF_FUSED`) is already on in the release. In addition a bare `--prefill auto` may take chunks of up to 32,768 tokens; from 0.2.19 on, Strata's own `STRATA_GFX11_CHUNK=1` in the table keeps its RAM guard from shrinking them again.
- Everything else runs the code it always ran: two cards, any other architecture, an integrated GPU, Windows.
- The table belongs to Strata's main engine only. The separate engines for Tencent Hy4-Flash (`strata-hy4`, since 0.2.18, [measured](https://github.com/faf-net/ugreen-idx6011-egpu-llm/tree/main/messen/daten/2026-11-22-hy4-flash)) and Inkling 2 Mini (`strata-inkling`, since 0.2.19) read none of these switches, so this build does not change them.

Three more things:

- **Your setting wins.** A switch you set yourself, to any value, is never overridden.
- **One way out.** `STRATA_GFX1100_DEFAULTS=0` turns the whole table off, and the chunk rule with it.
- **Self-rescue.** If the engine reports non-finite values and Strata's own retry does not help, the server starts the engine once more without the table (and, from 0.2.19 on, without Strata's own RDNA3 defaults, `STRATA_GFX11_DEFAULTS=0`) and keeps running in the slower, exact mode. The request that triggers this ends with an error itself (HTTP 503); the following ones are answered. `STRATA_GFX1100_RESCUE=0` in the `env` of the run config turns this restart off.

The engine prints one line at its start that names the build (`0.2.23-xtx3`, before that `0.2.22-xtx3`, `0.2.21-xtx3`, `0.2.20-xtx3` and `0.2.19-xtx3`; earlier `xtx-2` on 0.2.17 and 0.2.18, `xtx-1` on 0.2.15 and 0.2.16 with a reading buffer of 192 instead of 384) and one line that lists the switches it set, so a log always says what ran. `strata --version` is unchanged.

## What I measured

Hardware: RX 7900 XTX in an OCuLink x4 dock on a UGREEN iDX6011 Pro (62 GiB RAM), card in my quiet power setting. Model: Qwen3.8-Flash-Next IQ3_XXS, once plain and once as the variant with a control vector and image input. All figures were measured on 28 and 29 Nov 2026 on Strata 0.2.23 (`0.2.23-xtx3`) unless stated otherwise; the setup is described in [ugreen-idx6011-egpu-llm](https://github.com/faf-net/ugreen-idx6011-egpu-llm).

Reading a fresh prompt, tokens per second (median of two to three runs):

| Prompt tokens | Plain model | With control vector | Duration, plain model |
|---|---:|---:|---:|
| 4,077 | 1,554 | 1,518 | 2.6 s |
| 16,254 | 2,539 | 2,394 | 6.4 s |
| 65,025 | 3,545 | 3,509 | 18.3 s |
| 130,026 | 3,536 | 3,458 | 36.8 s |
| 248,054 | 3,294 | 3,373 | 75.3 s |

At 128K the model with control vector once read only 2,860 tokens per second. I repeat slow outliers: three more runs read 3,558, 3,532 and 3,457; the table shows the median of all five.

Against the unchanged 0.2.23 release, measured alternating (Strata's `tools/strata_bench.py --long`, three rounds, each engine loaded fresh, plain model):

| Median | Release 0.2.23 | This build |
|---|---:|---:|
| 4K prompt, tokens/s | 846 | 1,693 |
| 16K prompt, tokens/s | 2,008 | 2,544 |
| 32K prompt, tokens/s | 2,428 | 3,243 |
| chat decode, tokens/s | 71.3 | 81.8 |
| agent decode, tokens/s | 80.9 | 83.6 |

- **The table is the whole difference.** The same build with `STRATA_GFX1100_DEFAULTS=0` reads 16K at 2,001 to 2,015 tokens per second, like the release in 16K chunks; 58K at 2,031 to 2,081 in three of six loads and at about 2,540 in the other three (the release's RAM guard sits right on the edge of 32K chunks here); with the table the model with control vector reads 16K at 2,415 and 58K at 3,437. On 0.2.20 it was 1,454 and 1,427 without the table, in 8K chunks.
- **A prompt of 250,000 tokens:** 76 s with this build, 104 s on the unchanged release (measured on 0.2.22, same engine; 0.2.21: 103 s, 0.2.20: 175 s); at 128,000 tokens 33 against 54 s. The task set's prompt of 247,954 tokens took 70.9 to 72.1 s (both models; on 0.2.22 73.6 to 74.8 s). The number hidden in the prompt was found every time.
- **Writing: equal to faster.** In the alternating comparison this build came out 15 % above the release in the chat part and 3 % in the agent part; at full card power (one round) the chat part ran at 80.7 against 73.0 tokens per second. After long prompts it writes at 61 to 68 and in long answers at 69 to 72 tokens per second; I have no release figures for these cases on 0.2.23.
- **Quality:** my task set scores 95 of 102 (plain) and 96 (with control vector) on 0.2.23; on 0.2.22 it was 97 and 95, on 0.2.21 96 and 97, on 0.2.20 and 0.2.19 98 and 97, on 0.2.18 it was 96 and 97, on 0.2.17 95 and 97, on 0.2.16 97 and 96, on 0.2.15 97 and 98. On the unchanged 0.2.16 release it was the same as on this build: some tasks the model passes sometimes, on both (each repeated five times). A set of 102 tasks cannot show a difference of a few points, though; a larger paired comparison against the release is still to do.
- **Endurance:** 90 minutes of mixed requests on the model with control vector: 1,323 requests, none failed, 189 of 189 hidden numbers found, no non-finite value in the engine log, available RAM never below 6.7 GiB.
- **Self-rescue:** with Strata's built-in fault injection the triggering request ended with an error (HTTP 503), the server restarted the engine once without the table and answered the following requests, with both models on 0.2.17 and with the model with control vector on 0.2.18 to 0.2.23. A 16K prompt was then read at about 1,300 to 1,350 tokens per second, that is in the slow mode, and the number was found.
- **Power:** while reading, the card draws 25 to 30 W more with the table (292 to 300 W against 267 to 270 W, measured on 18 Nov 2026 against the 0.2.14 release). Because reading takes half as long, the energy per token read is still about half: 0.033 to 0.047 against 0.070 to 0.087 Wh per 1,000 tokens (0.033 with the model with control vector on 0.2.23, 0.041 with the plain one). While writing the power is the same.
- **Cost:** answers are not bit-identical to the engine without the table. On top come about 0.6 GiB more host RAM after loading; I measured that on 18 Nov 2026 with the same switches on the 0.2.14 release and did not break it down again on later versions.
- **Earlier bases:** as `xtx-1` (buffer 192) the patch read 2,404 and 2,290 at 16K and 2,907 and 2,890 at 248K on Strata 0.2.16 (19 Nov 2026), and 2,345 and 2,248 / 2,906 and 2,847 on 0.2.15 (18 Nov). As `xtx-2` on 0.2.17 (21 Nov) it read 2,478 and 2,366 / 3,093 and 3,128, and on 0.2.18 (22 Nov) 2,486 and 2,366 / 3,075 and 3,172. From 65K on `xtx-2` reads 5 to 11 % more than `xtx-1`; I attribute that to the larger buffer, but it is one series per build, not an alternating comparison. `0.2.19-xtx3` reads 7 to 10 % more than `xtx-2` on 0.2.18 from 64K on; `0.2.20-xtx3` reads within 1 % of `0.2.19-xtx3`, `0.2.21-xtx3` within 1.5 % of `0.2.20-xtx3`, `0.2.22-xtx3` within 0.5 % of `0.2.21-xtx3` from 64K on, and `0.2.23-xtx3` within 4 % of `0.2.22-xtx3` from 64K on.

What I did not measure: the RX 7900 XT, a card in a full PCIe x16 slot, any other model or quant, Windows.

## Strata 0.2.24: built, tested, briefly in use and taken back (2 Dec 2026)

- The patch applies unchanged to the 0.2.24 source as well (`0.2.24-xtx3`, engine 0.1.72). The build passed every check, is as fast as `0.2.23-xtx3` and ran on 2 Dec from 15:08 to 18:19.
- With engine 0.1.72, however, about one load in six writes 14 to 24 % slower in most of its answers, until it is unloaded: 2 of 13 loads with the release package, 4 of 26 with this build, 0 of 27 with engines 0.1.69 and 0.1.70 in the same sessions. Reading a 32K prompt was not affected in the slow loads. As the unchanged release package shows it too, the cause is not the patch. I stay on `0.2.23-xtx3` for now and do not merge a branch for 0.2.24 into `main`.

Raw data: [`messen/daten/2026-12-02-strata-xtx-0.2.24/`](https://github.com/faf-net/ugreen-idx6011-egpu-llm/tree/main/messen/daten/2026-12-02-strata-xtx-0.2.24) in the setup repository (README inside).

## Strata 0.2.23: new CPU kernels without effect on this machine

- **No new engine package for Linux.** The 0.2.23 release brings control 0.1.70 and new Inkling engines; the Linux engine for Qwen stays 0.1.69. The shared engine source changes all the same, and this build compiles it anew (it reports 0.1.70). The patch applied unchanged and is, apart from the build name, the same as on 0.2.22. Unlike the release, the engine here is compiled from the new source, with #7075 and the other changes of 0.2.23.
- **[#7075](https://github.com/Niko1221/Strata/issues/7075):** the 4-row kernels of the CPU experts were off up to 0.2.22 and now run as soon as two or more tokens use the same expert in one call; with MTP that is almost every decode step. Measured with the model with control vector, each load fresh, 16 requests per variant in four quiet rounds (plus one round at full power, not in the median): new build 68.4 and 69.5 tokens/s (twice, as a measure of the noise), the same build with `STRATA_DOT_X4=0` 69.4, `0.2.22-xtx3` 69.7; reading about 12K at around 1,900 tokens/s in all of them. All four lie within 2 %, the second measurement of the same build alone already 1.7 % apart, and single requests overlap (64.6 to 70.9 against 66.8 to 73.7): no measurable effect. I do not set the switch.
- **Outliers repeated.** In the comparison test a single request wrote at 51 instead of about 63 tokens/s; in 32 more requests on the same build none was below 64.6. At 128K the model with control vector once read 2,860 tokens/s; three repeats read 3,457 to 3,558.

Raw data: [`messen/daten/2026-11-29-strata-xtx-0.2.23/`](https://github.com/faf-net/ugreen-idx6011-egpu-llm/tree/main/messen/daten/2026-11-29-strata-xtx-0.2.23) in the setup repository (`checks/build-test.json`, `checks/dotx4.json`, `checks/task-set-and-250k.json`).

## Strata 0.2.22: sampling for requests without one

- **Nothing new in the engine.** Strata 0.2.22 (engine and control 0.1.69) changes, for one card, only a memory rule for two cards, symbol files and the version. The release reads as 0.2.21 did (842 / 1,999 / 2,289 tokens/s at 4K / 16K / 32K), decode in pairs 66.1 against 64.6 tokens/s. The patch applied unchanged; the source diff against the release is the same as on 0.2.21 apart from the build name.
- **Sampling ([#7070](https://github.com/Niko1221/Strata/issues/7070)).** Since 0.2.20 a request that named no sampling ran greedy on every model started with `--mtp`. From 0.2.22 Flash-Next takes the model card's sampling again: with thinking temperature 1.0, top_p 0.95, top_k 20, without thinking also presence penalty 1.5. My agent sends no sampling, so its requests would have run at temperature 1.0 from this release on. A block `"sampling": {"temperature": 0}` in the run config keeps them greedy; a request that names its own sampling still gets it. Measured with requests shaped like my agent's: with the block they answer as on 0.2.21.
- **A false alarm.** In the first comparison against `0.2.21-xtx3` the model with control vector decoded at 50 instead of 65 tokens/s in one load of the new build. Swapping engine and control crosswise, with the old pair twice as an A/A control, showed no difference between the builds (all within 98 to 105 %); the slow loads came from memory pressure on the machine and hit the old build too.

Raw data: [`messen/daten/2026-11-26-strata-xtx-0.2.22/`](https://github.com/faf-net/ugreen-idx6011-egpu-llm/tree/main/messen/daten/2026-11-26-strata-xtx-0.2.22) in the setup repository (`checks/build-test*.json`, `checks/cause-2x2-run*.json`, `checks/sampling-7070.json`).

## Strata 0.2.21: the release catches up

- **The fix in the release.** Strata 0.2.21 (engine 0.1.67) changes the RAM guard from 0.2.19 ([#6687](https://github.com/Niko1221/Strata/issues/6687)): with no experts pinned in RAM it counts only half of the cache loan and keeps a reserve of 3 instead of 6 GiB. On my machine the unchanged release now reads in 16K instead of 8K chunks: 16K 32 % and 32K 50 % faster than 0.2.20 (1,980 and 2,217 instead of 1,503 and 1,475 tokens/s).
- **It narrowly misses 32K chunks here.** By the engine log it needs 4,675 MiB of loan plus 3,072 MiB of reserve, and 7,688 MiB were available (7,736 in the second run): 59 (11) MiB short. This build still sets `STRATA_GFX11_CHUNK=1` and reads in 32K chunks; in the endurance run available RAM never fell below 5.5 GiB with that.
- **What is left of the lead.** This build reads 1.9 times as fast as the 0.2.21 release at 4K, 1.3 times at 16K and 1.4 times at 32K. Chunk size now explains only part of that; the other 26 switches of the table carry the rest.
- **An agent's follow-up requests.** In #6687 another user (RX 7800 XT) reported that a lower stream floor (1,024 instead of 3,072) halves the wait for a follow-up of about 1,600 new tokens. This build streams from 4,095 tokens on (the ceiling of the CPU share, `PREFILL_CPU_SHARE_MAX=4096`). I compared 4,096, 2,048 and 1,024: a 4K or 32K prefix from the conversation cache, then 500, 1,600 or 3,000 new tokens, both models, two quiet rounds and one at full power. With 4,096 the model with control vector waits 1.5 to 3.4 s; with 2,048 it is 5.3 instead of 3.4 s at 3,000 new tokens, and with 1,024 already 5.2 instead of 2.6 s at 1,600 new tokens. On this card, with a 125B model whose experts sit in RAM, the streamed path costs a flat 5 s or so. The table stays at 4,096.

Raw data: [`messen/daten/2026-11-24-strata-xtx-0.2.21/`](https://github.com/faf-net/ugreen-idx6011-egpu-llm/tree/main/messen/daten/2026-11-24-strata-xtx-0.2.21) in the setup repository (`checks/build-test.json`, `checks/stream-floor-follow-ups.json`).

## What I tried on 0.2.20

- **CPU share for short prompts.** The table lets the idle CPU take part of the experts for prompt chunks of up to 4,096 tokens (`PREFILL_CPU_SHARE=0.6`, `PREFILL_CPU_SHARE_MAX=4096`). On `0.2.19-xtx3` the share made 1K prompts 2.7 times and 4K prompts 26 % faster than without it; Strata's own ceiling of 3,072 cost a third at 4K, a share of 0.4 or 0.8 read like 0.6. On 0.2.20 I compared the ceilings 3,072, 3,584, 4,096, 4,608 and 6,144 with prompts of 2K to 16K (three alternating rounds quiet and one at full power, both models): 4,096 keeps 4K at 1,131 instead of 714 tokens/s with 3,072; at 16K every ceiling reads the same (2,517 to 2,545); 6,144 reads 6K 30 % faster but 8K 12 % slower. The table stays at 4,096.
- **hipBLASLt tuning table.** Switching it off changed nothing beyond the spread, so I did not tune it again.
- **The chunk size is checked now.** After 0.2.19 every check of a new build reads the chunk size from the engine log and fails if it is not 32,768 tokens.
- **The build name follows the release.** `patch/anwenden.py` sets it from the release tag the source is checked out at and from `PATCHSTAND`, so `v0.2.20` gives `0.2.20-xtx3`; the number after xtx goes up only when the patch changes.

Raw data: [`messen/daten/2026-11-23-strata-xtx-0.2.20/`](https://github.com/faf-net/ugreen-idx6011-egpu-llm/tree/main/messen/daten/2026-11-23-strata-xtx-0.2.20) in the setup repository (`checks/cpu-share-ceiling.json`, `checks/cpu-share-and-hipblaslt-0.2.19.json`).

## Strata 0.2.19 and its RAM guard

Strata 0.2.19 added its own defaults for discrete RDNA3 cards (`engine/include/strata/core/gfx11_extra.hpp`), among them a rule that allows prompt chunks of up to 32K tokens. Taking that rule also turns on a RAM guard that came as the fix for [#2090](https://github.com/Niko1221/Strata/issues/2090): bigger chunks are used only if the extra cache loan plus 6 GiB fits into the RAM that is available. With the plain model loaded, my machine had 7.7 GiB available, 32K chunks need 9.2 GiB more, so the guard stepped down to 8K chunks (16K with the variant with control vector). The engine log says which chunk size it took.

| Prompt reading, tokens/s | 16K, plain | 58K, plain | 128K, with control vector |
|---|---:|---:|---:|
| previous build `0.2.18-xtx2` | 2,510 | 3,206 | 3,292 |
| release 0.2.19 as shipped | 1,511 | 1,430 | – |
| previous patch unchanged on 0.2.19 | 1,586 (−37 %) | 1,497 (−53 %) | 2,657 (−19 %) |
| release 0.2.19 with `STRATA_GFX11_CHUNK=1` (one run) | 1,851 | 2,550 | 2,718 |
| **`0.2.19-xtx3`** | **2,537 (+1 %)** | **3,433 (+7 %)** | **3,516 (+7 %)** |

Median of two rounds of two runs, 22 Nov 2026. `STRATA_GFX11_CHUNK=1` is Strata's own way to keep the 32K ceiling; `0.2.19-xtx3` carries it in the table, so the build reads as before and a little faster. The guard is meant to prevent swapping: with `0.2.19-xtx3` the lowest available RAM while reading stayed where it was on 0.2.18 (3.5 against 3.6 GiB plain, 5.2 against 5.5 GiB with control vector), swap did not move, and the 90-minute endurance run had no error. On a machine with less headroom the guard may be right; `STRATA_GFX11_CHUNK` set to anything else in your config wins over the table. The release alone with the switch still reads slower than this build, because its reading ring has 96 instead of 384 slots.

Raw data: [`messen/daten/2026-11-22-strata-xtx-0.2.19/`](https://github.com/faf-net/ugreen-idx6011-egpu-llm/tree/main/messen/daten/2026-11-22-strata-xtx-0.2.19) in the setup repository.

## The switches

`patch/gfx1100_defaults.cpp` is the table. Without the `STRATA_` prefix:

- Attention and block selection of the prompt on the matrix cores: `HIP_WMMA`, `SELECT_WMMA`, `PA_FAST`
- Experts and projections of the prompt: `PF_FUSED`, `PF_GEMM`, `PF_PAD`, `PF_F16=2`, `PF_HCDOWN`, `HC_UPMIX`, `QFUSE`, `FUSE_CONVAB`, `CVEC_FUSE`
- The recurrence of the prompt: `GDN_CHUNKED`, `GDN_HEAD`, `GDN_PP`, `GDN_CONVL2`, `GDN_NOY`
- Division of work and buffers: `PREFILL_CPU_SHARE=0.6`, `PREFILL_CPU_SHARE_MAX=4096`, `PREFILL_RING=384`, `STAGER_RING=64`, `KV_HOST_DMA`, `ADAPT_OVERLAP`, `SH_STREAM=0`
- The decode window: `QSA_ROWS`, `VERIFY_QDEDUP`, `HEAD_MIX_MULTI`
- Strata's own chunk ceiling for RDNA3 (from 0.2.19): `GFX11_CHUNK=1`

Every one of them exists in the unchanged engine. Strata's documentation describes a part of them; none is a promise. A release may rename or drop one, and the engine ignores an unknown name silently. That is why I test every new version before I use it.

## Build

You need Docker, a clone of Strata and the two release packages of the same version (engine `…-linux-x86_64-hip-rx7900` and control), unpacked into `<package>/engine` and `<package>/control`. The built engine is placed next to the ROCm libraries of the release package.

```sh
git clone https://github.com/Niko1221/Strata.git
docker build -t strata-bau:rocm-7.10 -f bau/Dockerfile Strata/terminal
python3 xtx_bauen.py v0.2.23 --quelle Strata --paket <package> --ziel <output>
```

The result is `<output>/engine` and `<output>/control`, used like the release packages. `xtx_bauen.py` creates the branch `xtx-<version>` in the clone and writes the patch into it as a commit; Git needs a name and an e-mail address in the clone for that (`git config user.name`, `user.email`). For v0.2.23 there is no `hip-rx7900` package: use as `<package>` a folder with `engine/` from the v0.2.22 package (the engine 0.1.69 is the same) and `control/` from `strata-control-0.1.70-linux-x86_64.tar.gz` of v0.2.23; `xtx_bauen.py` builds the engine itself anyway. The branches `xtx-0.2.23` to `xtx-0.2.15` of this repository are the patched source, if you would rather read or build that.

Since v0.2.16 Strata has a new folder layout: the engine lives under `engine/`, the server under `terminal/`. `patch/anwenden.py`, `bau/bauen.sh` and `xtx_bauen.py` recognise both layouts by themselves. Only the build image needs the right folder, because it reads Strata's `requirements.txt`: `Strata/terminal` from v0.2.16, `Strata` up to v0.2.15. The image holds tools only and can be used for both versions.

## A new Strata version

```sh
python3 xtx_bauen.py v<new> --quelle Strata --paket <package-new> --ziel <output>
```

`patch/anwenden.py` inserts the change at anchor lines of the original. If an anchor is gone in the new source, it stops and names it instead of patching halfway, and nothing is built.

A release can change more than anchor lines. With v0.2.16 the folders moved and build options were dropped; I had to follow both in the build script. So after every change I measure again before I use the build: speed with and without the table, the task set and the self-rescue with both models, plus an endurance run. v0.2.19 shows why: the patch applied cleanly and the build passed its quick checks, but it read long prompts at half speed. Only the comparison against the build in use showed it.

## Layout

| Path | Content |
|---|---|
| `patch/` | the two new source files and `anwenden.py`, which inserts them into a Strata source tree |
| `bau/` | build image and build script (ROCm 7.10 wheels for gfx110X) |
| `xtx_bauen.py` | fetch, patch, build, assemble |
| branch `xtx-<version>` | Strata at that tag with the patch applied |

## Licence

MIT, as Strata. Strata is the work of Niko1221 and the Strata contributors; see `LICENSE`.
