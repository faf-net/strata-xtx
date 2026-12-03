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

**As of 2 Dec 2026:** Current is `0.2.23-xtx3` on Strata v0.2.23 (branch `xtx-0.2.23`). The patch also applies unchanged to 0.2.24. Because its engine 0.1.72 writes more slowly in about one load in six, in the unchanged release package as well, I am staying on 0.2.23 for now and am not adding a branch for 0.2.24 to `main`. What changed for the patch with each Strata version is under [Versions](#versions).

There is nothing to configure: the engine recognises the card and turns the speed-up on by itself. One switch turns it off, and if the engine reports non-finite values the server restarts it by itself in the exact mode. The price: the answers are not bit for bit the same as the release's, and the card draws 25 to 30 W more while reading (details under "What I measured").

**The whole setup with all measurements and charts:** [faf.net/local-ai](https://faf.net/local-ai/) (Deutsch: [faf.net/lokale-ki](https://faf.net/lokale-ki/)).

This is an unofficial fork of [Strata](https://github.com/Niko1221/Strata) (MIT). It is not a Strata release, and questions about it belong here, not upstream. The change is 215 lines in five files and comes as a patch and as a ready branch per Strata version; v0.2.22 to v0.2.15 can still be built with the patch as it was then (branches `xtx-0.2.22` to `xtx-0.2.15`). Builds are named `<Strata release>-xtx<patch level>`; the number after xtx only goes up when the patch itself changes.

## What it does

Strata's engine carries a number of switches (environment variables) for the prompt path that are off by default on this card generation, because several of them change the rounding. On newer cards Strata turns comparable ones on by itself. This build does the same for one case:

- Linux, exactly one visible GPU, that GPU a discrete `gfx1100` card (RX 7900 XTX or XT).
- In that case a table of 28 of the engine's switches applies. The engine newly sets 27 of them, one (`PF_FUSED`) is already on in the release. In addition a bare `--prefill auto` may take chunks of up to 32,768 tokens; from 0.2.19 on, Strata's own `STRATA_GFX11_CHUNK=1` in the table keeps its RAM guard from shrinking them again.
- Everything else runs the code it always ran: two cards, any other architecture, an integrated GPU, Windows.
- The table belongs to Strata's main engine only. The separate engines for Tencent Hy4-Flash (`strata-hy4`, since 0.2.18, [measured](https://github.com/faf-net/ugreen-idx6011-egpu-llm/tree/main/messen/daten/2026-11-22-hy4-flash)) and Inkling 2 Mini (`strata-inkling`, since 0.2.19) read none of these switches, so this build does not change them.

In addition:

- **Your own switches take precedence.** A switch you set yourself, to any value, is never overridden.
- **Turning it off.** `STRATA_GFX1100_DEFAULTS=0` turns the whole table off, and the chunk rule with it.
- **Restart on bad values (self-rescue).** If the engine reports non-finite values and Strata's own retry does not help, the server starts the engine once more without the table (and, from 0.2.19 on, without Strata's own RDNA3 defaults, `STRATA_GFX11_DEFAULTS=0`) and keeps running in the slower, exact mode. The request that triggers this ends with an error itself (HTTP 503); the following ones are answered. `STRATA_GFX1100_RESCUE=0` in the `env` of the run config turns this restart off.

The engine prints one line at its start that names the build (`0.2.23-xtx3`) and one line that lists the switches it set, so a log always says what ran. `strata --version` is unchanged.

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
- **Quality:** my task set scores 96 of 102 (plain) and 97 (with control vector) on 0.2.23; on the builds from 0.2.15 to 0.2.23 both models scored between 96 and 98 (on 0.2.24 the plain model 95). These counts were re-graded on 3 Dec 2026, because the check had missed correct "this does not exist" answers ([details](https://github.com/faf-net/ugreen-idx6011-egpu-llm/blob/main/docs/releases.md#correction-3-dec-2026-re-graded-task-counts)). On the unchanged 0.2.16 release it was the same as on this build: some tasks the model passes sometimes, on both (each repeated five times). A set of 102 tasks cannot show a difference of a few points, though; a larger paired comparison against the release is still to do.
- **Endurance:** 90 minutes of mixed requests on the model with control vector: 1,323 requests, none failed, 189 of 189 hidden numbers found, no non-finite value in the engine log, available RAM never below 6.7 GiB.
- **Self-rescue:** with Strata's built-in fault injection the triggering request ended with an error (HTTP 503), the server restarted the engine once without the table and answered the following requests, with both models on 0.2.17 and with the model with control vector on 0.2.18 to 0.2.23. A 16K prompt was then read at about 1,300 to 1,350 tokens per second, that is in the slow mode, and the number was found.
- **Power:** while reading, the card draws 25 to 30 W more with the table (292 to 300 W against 267 to 270 W, measured on 18 Nov 2026 against the 0.2.14 release). Because reading takes half as long, the energy per token read is still about half: 0.033 to 0.047 against 0.070 to 0.087 Wh per 1,000 tokens (0.033 with the model with control vector on 0.2.23, 0.041 with the plain one). While writing the power is the same.
- **Cost:** answers are not bit-identical to the engine without the table. On top come about 0.6 GiB more host RAM after loading; I measured that on 18 Nov 2026 with the same switches on the 0.2.14 release and did not break it down again on later versions.

What I did not measure: the RX 7900 XT, a card in a full PCIe x16 slot, any other model or quant, Windows.

## Versions

| Strata | Build | What changed for the patch |
|---|---|---|
| 0.2.24 | `0.2.24-xtx3`, not in `main` | Patch unchanged, every check passed, three hours in use. Taken back because engine 0.1.72 writes 14 to 24 % slower in about one load in six; this hits the unchanged release package too, so the cause is not in the patch. |
| 0.2.23 | `0.2.23-xtx3` | Patch unchanged. Strata ships no new engine package for Linux; this build compiles the new source (engine 0.1.70). The new 4-row kernels of the CPU experts ([#7075](https://github.com/Niko1221/Strata/issues/7075)) change nothing measurable on my machine. |
| 0.2.22 | `0.2.22-xtx3` | Patch unchanged. Control gives a request without sampling parameters the sampling of the model card again ([#7070](https://github.com/Niko1221/Strata/issues/7070)), for Flash-Next temperature 1.0 instead of greedy. If you want greedy answers as before, put `"sampling": {"temperature": 0}` into the run config. |
| 0.2.21 | `0.2.21-xtx3` | Patch unchanged. The release loosens its RAM guard ([#6687](https://github.com/Niko1221/Strata/issues/6687)) and reads in chunks of 16K instead of 8K; the lead shrinks from about double to 1.3 to 1.9 times. An agent's follow-up requests measured against the stream threshold, the limit stays at 4,096. |
| 0.2.20 | `0.2.20-xtx3` | Patch unchanged. CPU share on short prompts measured again, the table stays as it is. |
| 0.2.19 | `0.2.19-xtx3` | Strata's new RDNA3 defaults bring a RAM guard ([#2090](https://github.com/Niko1221/Strata/issues/2090)) that keeps the prompt chunks small on a machine with 64 GB: the previous patch read 58K at only 1,497 instead of 3,206 tokens/s. Since then the table carries Strata's own switch `STRATA_GFX11_CHUNK=1` and reads 58K at 3,433, and every check reads the chunk size from the engine log. |
| 0.2.17, 0.2.18 | `xtx-2` | reading buffer 384 instead of 192 |
| 0.2.15, 0.2.16 | `xtx-1` | first build; with 0.2.16 the source folders moved and build options were dropped |

Measurements, tables and raw data for each version are in the setup repository: [docs/releases.md](https://github.com/faf-net/ugreen-idx6011-egpu-llm/blob/main/docs/releases.md).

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
