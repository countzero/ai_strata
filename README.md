# ai_strata

My [Strata](https://github.com/Niko1221/Strata) setup, shared between machines: Strata pinned as a
submodule, plus one run config per hardware tier. Model files live outside the repository; each tier
file names their paths.

## Usage

Start the server in PowerShell 7:

```
.\start.ps1 -tier <tier>
```

It runs the server in this window on port 8083 (`-port` picks another) until Ctrl+C. It first
checks that every path the tier file names exists and that no other server, such as Basalt, holds
the port; it never stops that server. `.\start.ps1 -help` shows the options.

The script starts the server from `vendor\strata\terminal`, where the tier file's relative paths
resolve. By hand that is:

```
pwsh -NoExit -wd <repo>\vendor\strata\terminal -c ".\.venv\Scripts\python.exe serve\server.py --engine strata --config ..\..\..\presets\<tier>.json --port 8083"
```

`<repo>` is where you cloned this repository. A tier file sets `"host": "0.0.0.0"`, so
every device on the network can use the server. A tier file sets no API key: clients need none,
and the server warns about it once at start.

## Tiers

Medians of `.\benchmark.ps1` (Strata's `tools\strata_bench.py`, default suite) against a running
server: 3 runs each for the 24 GB row, 5 runs each through `.\experiment.ps1` (after one unmeasured
warm-up pass) for the v0.2.44 rows.

| Tier file                                                          | Hardware                                                                     | Strata    | Chat decode | 16K prompt | Agent decode | Agent cache hit |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------- | --------- | ----------- | ---------- | ------------ | --------------- |
| `qwen3.8-flash-next.unsloth-ud-iq4_xs.24GB_VRAM_192GB_RAM`         | RTX PRO 5000 Blackwell Laptop 24 GB, 192 GB RAM, 24 cores                    | v0.2.4.2  | 73.6 tok/s  | 2555 tok/s | 50.0 tok/s   | 69.5 %          |
| `qwen3.8-flash-next.unsloth-ud-iq4_xs-v31.16GB_8GB_VRAM_128GB_RAM` | RTX 4070 Ti SUPER 16 GB + RTX 2060 SUPER 8 GB (vision), 128 GB RAM, 16 cores | v0.2.44   | 57.3 tok/s  | 3105 tok/s | 68.3 tok/s   | 71.4 %          |
| `qwen4-35b-a3b.unsloth-ud-iq4_xs.16GB_8GB_VRAM_128GB_RAM`          | RTX 4070 Ti SUPER 16 GB + RTX 2060 SUPER 8 GB (vision), 128 GB RAM, 16 cores | v0.2.44   | 189.5 tok/s | 7105 tok/s | 207.1 tok/s  | 71.2 %          |
| `nemochonk-nano-95b-a7b.strata-ultra.16GB_8GB_VRAM_128GB_RAM`      | RTX 4070 Ti SUPER 16 GB + RTX 2060 SUPER 8 GB (unused), 128 GB RAM, 16 cores | v0.2.44   | 65.9 tok/s  | 4320 tok/s | 70.5 tok/s   | 70.4 %          |

The 24 GB row was measured with about 1 GB of VRAM taken by other programs at start. v0.2.2
gave 73.5 tok/s chat decode, 2701 tok/s 16K prompt and 57.0 tok/s agent decode on a free card,
in an earlier session; it was not rerun beside v0.2.4.2.

The 16 GB rows were measured on 2026-12-27. Qwen3.8 ran engine 0.1.94, Qwen4 its own engine
0.1.94 (`strata-q4-lite`), NemoChonk its own engine 0.1.96 (`strata-nemochonk`). The same tier
files on v0.2.36.1, measured on the same day before the update:

| Model     | Chat decode | 16K prompt | Agent decode | Agent cache hit |
| --------- | ----------- | ---------- | ------------ | --------------- |
| Qwen3.8   | 55.4 tok/s  | 3017 tok/s | 64.1 tok/s   | 71.9 %          |
| Qwen4     | 185.3 tok/s | 6299 tok/s | 204.0 tok/s  | 71.7 %          |
| NemoChonk | 54.0 tok/s  | 4199 tok/s | 53.8 tok/s   | 56.3 %          |

The agent session of v0.2.44's benchmark is about 200 to 400 tokens shorter, so its cache hits
are not exactly comparable. NemoChonk's 4K prompt got slower, 3556 against 4056 tok/s.

The tuning below was measured on v0.2.36.1 on 2026-12-21 and not repeated on v0.2.44:

- Qwen3.8 v3.1: it replaces the earlier Unsloth UD-IQ4_XS on this machine, which gave 51.9 tok/s
  chat decode, 3075 tok/s 16K prompt and 65.0 tok/s agent decode on the same day and settings.
  `STRATA_L3_PF=1` gave 57.9 to 58.8 tok/s chat decode and 67.5 to 68.4 tok/s
  agent decode in three runs, against 55.1 to 56.1 and 62.4 to 64.0 in four baselines, with the
  16K prompt unchanged. `--kv-resident 32768`, `--spec-min-p 0.5` and `--vram-reserve-mib 700`
  stayed within the noise. Auto drafting picks MTP, as the DFlash2 drafter is not downloaded.
- Qwen4: `--prefill auto` instead of 4096 read a 16K prompt at 6385 tok/s against 5691 and 5696
  in the baselines; decode stayed within the noise. `STRATA_SPEC_COST=1`, `STRATA_L3_PF=1`, a
  768 MiB reserve and a drafting depth of 4 gave nothing. The tier serves 1,048,576 tokens
  (`--max-context 1048576`, the model's native length, no RoPE scaling), and the row above was
  measured with that setting; prompts beyond 16K were not. At 1M the engine pins 10.31 GiB
  of RAM for the KV cache (2.58 GiB at 262K) and keeps 4553 expert slots in VRAM (7.23 GiB)
  instead of 5321 (8.44 GiB).
- NemoChonk: `--cpu-experts 12` gave 60.0 and 61.7 tok/s chat decode and 61.3 and 63.6 tok/s
  agent decode in two rounds, against 56.2 to 61.2 and 51.9 to 61.7 in four baselines: a small
  gain, partly within the drift. `--spec 1` helped chat decode in one round only, `NCX_TMAX`
  1024 or 4096 gave nothing, and `NCX_KV_TYPE=q8` read prompts 17 % slower. Engine 0.1.88
  reused earlier turns only in whole 4096-token blocks; 0.1.96 reuses them almost completely
  and keeps up to 8 GiB of conversations in RAM by itself.
- The 2060 SUPER as an expert peer (`--peer-device`) halved Qwen4's speed, cut NemoChonk's
  prompt speed by 65 % and did not load for Qwen3.8 (out of memory beside the vision reader).

## Try another context or parallel requests

`.\experiment.ps1 -tier <tier>` measures the tier in five arms (as it is, 512K, two requests at
once, both, and 1M with two at once). It stops the server on port 8083 after 10 seconds (Ctrl+C
cancels), runs each arm from a throwaway config under `.tmp\bench\experiment-<date>\` on the
tier's host and port, so other devices reach each arm once it has loaded (their requests count in
its numbers), and starts the tier again at the end. `-check` only builds and checks the configs;
`-arms baseline,512k` runs a part. `summary.md` in the run folder holds the table.

Speed arms run only when named: `draftvocab`, `cpuexact`, `workers15`, `pffused` and
`prefill16k` (`.\experiment.ps1 -help` lists their flags). Their gains are near the run-to-run
spread, so run them beside `baseline` with `-runs 5`.

## New machine

1. `git clone --recurse-submodules <url of this repository> <repo>`
2. In `vendor\strata` (it sets up in `terminal\`):
   `.\START-HERE.bat --yes --no-start --family unsloth --model <quant> --context <tokens> --gpu <n> --port 8083 --gguf-dir <GGUF folder> --data-dir <data folder>`.
   The data folder holds `packs\` and `mtp\` in the tier file's paths. Name the model: with `--no-start`
   setup takes its own recommended answers, which can be another model and a new download. Add
   `--move-data` to move the files of an earlier Strata install into the data folder; without it they stay.
3. Copy the nearest tier file to a new tier name and tune it.

## Take a release

1. Stop the server, then `git pull` and `git submodule update --init`.
2. Read the new versions' notices in `CHANGELOG.md` and do what they say, such as
   `.\update_strata.ps1 -version (git -C vendor\strata describe --tags)`, which installs the
   engine and the Python packages of the pinned version.
3. Start the server.

## Update Strata

Never run Strata's `UPDATE.bat`: it pulls `main` and leaves the pinned version.

1. Stop the server.
2. `.\update_strata.ps1`, or `.\update_strata.ps1 -version <tag|commit|HEAD>`. Without `-version`
   it takes the newest tag without a suffix such as `-beta`. It checks out the version in
   `vendor\strata`, installs the engine the matching release names into `terminal\engine\` (the
   old one goes to `terminal\engine\.previous\`) and runs setup's `--update` for the Python
   packages and setup's own `strata-*.json`. Read the release notes it links. `HEAD` gets the
   engine of the newest release before it, which can be older than `main` expects. Since v0.2.16
   Strata keeps setup, the `.venv` and the engine in `terminal\`; an install of an older version
   moves there on its first update.

   Qwen4 and NemoChonk run on engines of their own, which the script does not update. In
   `vendor\strata\terminal`, `.\.venv\Scripts\python.exe strata.py components update --no-control --yes`
   brings the installed ones to the newest release's, whatever version is pinned; `--check` in
   place of `--yes` only lists them.
3. Compare setup's config with the tier file:
   `git diff --no-index presets\<tier>.json vendor\strata\terminal\strata-unsloth-ud-iq4_xs.json`.
   Ignore the path differences (relative here, absolute there). Carry over new or changed flags,
   and `lib_dirs`: a renamed CUDA folder there fails silently, and the engine then stops
   without naming the missing DLL.
4. Start, check that the model loads, and run `.\benchmark.ps1`. It writes to
   `.tmp\bench\<tag>_engine-<version>\` and prints the numbers for *Tiers*;
   `-compare .tmp\bench\<older folder>` puts an earlier run beside it. VRAM taken by other
   programs lowers the numbers: when they differ from the old row, run the old version in the same
   session before calling it a regression. Put the numbers in *Tiers*.
5. `git add vendor/strata presets README.md` and commit as "Update Strata to <tag>".

Rollback: `git checkout <last commit> -- presets`, then `.\update_strata.ps1 -version <old tag>`.
The script refuses a tag before v0.2.16 once the install is in `terminal\`.
