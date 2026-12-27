# Changelog

This changelog follows [Common Changelog](https://common-changelog.org) and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.10.0] - 2026-12-27

_After pulling: run `git submodule update` and `.\update_strata.ps1 -version v0.2.44`. It installs engine 0.1.94 and Strata's Python packages. For Qwen4 and NemoChonk, also run `.\.venv\Scripts\python.exe strata.py components update --no-control --yes` in `vendor\strata\terminal`: it installs their engines 0.1.94 and 0.1.96._

### Changed
- Move Strata to v0.2.44: on the 16 GB + 8 GB tiers, NemoChonk writes 22 % faster in chat and 31 % faster in agent sessions, and Qwen4 reads a 16K prompt 13 % faster ([`7d19fe0`](https://github.com/countzero/ai_strata/commit/7d19fe0))

### Added
- Add the update step for the Qwen4 and NemoChonk engines to the README ([`7d19fe0`](https://github.com/countzero/ai_strata/commit/7d19fe0))

## [1.9.1] - 2026-12-21

### Fixed
- Correct the README on Qwen4's 1M context: it also takes 1.21 GiB of VRAM from the expert cache, not only pinned RAM ([`01092cc`](https://github.com/countzero/ai_strata/commit/01092cc))

## [1.9.0] - 2026-12-21

_After pulling: run `git submodule update` and `.\update_strata.ps1 -version v0.2.36.1`. It installs engine 0.1.84 and Strata's Python packages. The new tiers need their models first: `terminal\setup.py --family qwen4-35b-a3b --model UD-IQ4_XS`, `--family nemochonk --model Ultra --mtp on` or `--family unsloth --model UD-IQ4_XS-v31`, each with `--yes --no-start`; setup also installs the Qwen4 and NemoChonk engines._

### Changed
- Move Strata to v0.2.36.1 ([`823415e`](https://github.com/countzero/ai_strata/commit/823415e))
- Run `experiment.ps1` arms on the tier's host, so other devices reach the server during a run ([`fe0669f`](https://github.com/countzero/ai_strata/commit/fe0669f))

### Added
- Add the 16 GB + 8 GB VRAM / 128 GB RAM tier for Qwen4-35B-A3B UD-IQ4_XS, with a 1M context ([`9b879d9`](https://github.com/countzero/ai_strata/commit/9b879d9))
- Add the 16 GB + 8 GB VRAM / 128 GB RAM tier for NemoChonk-Nano-95B-A7B Ultra ([`9b879d9`](https://github.com/countzero/ai_strata/commit/9b879d9))
- Add the 16 GB + 8 GB VRAM / 128 GB RAM tier for Qwen3.8-Flash-Next UD-IQ4_XS v3.1, with `STRATA_L3_PF=1` ([`9b879d9`](https://github.com/countzero/ai_strata/commit/9b879d9))
- Add `-armFile`, a warm-up run per arm and an Engine column to `experiment.ps1` ([`fe0669f`](https://github.com/countzero/ai_strata/commit/fe0669f))
- Support component engines (`component:<name>`) in `start.ps1`, `benchmark.ps1` and `experiment.ps1` ([`fe0669f`](https://github.com/countzero/ai_strata/commit/fe0669f))

### Removed
- Remove the 16 GB + 8 GB VRAM tier for the earlier Qwen3.8-Flash-Next UD-IQ4_XS: the v3.1 tier replaces it ([`9b879d9`](https://github.com/countzero/ai_strata/commit/9b879d9))

## [1.8.0] - 2026-11-21

_After pulling: run `git submodule update` and `.\update_strata.ps1 -version v0.2.17`. It moves Strata's `.venv` and engine into `vendor\strata\terminal`, installs engine 0.1.63 and Strata's Python packages._

### Changed
- Move Strata to v0.2.17, which keeps setup, the `.venv` and the engine in `vendor\strata\terminal` ([`c832cb9`](https://github.com/countzero/ai_strata/commit/c832cb9))
- Run `start.ps1`, `benchmark.ps1` and `experiment.ps1` from `vendor\strata\terminal` ([`c832cb9`](https://github.com/countzero/ai_strata/commit/c832cb9))

### Fixed
- Fix `update_strata.ps1` for Strata v0.2.16 and later: it moves an install into `terminal\` once and runs `terminal\setup.py` without its `git pull` ([`c832cb9`](https://github.com/countzero/ai_strata/commit/c832cb9))

## [1.7.0] - 2026-11-18

_After pulling: run `git submodule update` and `.\update_strata.ps1 -version v0.2.15`. It installs engine 0.1.60 and Strata's Python packages._

### Changed
- Move Strata to v0.2.15 ([`869e9b2`](https://github.com/countzero/ai_strata/commit/869e9b2))
- Read the engine from a release's `strata-feed.json` in `update_strata.ps1`, which Strata v0.2.14 and later need because their engines can sit on an earlier release's page ([`2443a83`](https://github.com/countzero/ai_strata/commit/2443a83))

### Added
- Add speed arms (`draftvocab`, `cpuexact`, `workers15`, `pffused`, `prefill16k`) and `-runs` to `experiment.ps1` ([`085980b`](https://github.com/countzero/ai_strata/commit/085980b))

## [1.6.0] - 2026-10-28

_After pulling: run `git submodule update` and `.\update_strata.ps1 -version v0.2.7`. It installs engine 0.1.52 and Strata's Python packages._

### Changed
- Move Strata to v0.2.7 ([`c630e76`](https://github.com/countzero/ai_strata/commit/c630e76))

### Fixed
- Cancel the tier menu in `start.ps1` at once on Ctrl+C, keep it in place when the window is full, and show the numbered list whenever the typed prompt asks for a number ([`94d71b5`](https://github.com/countzero/ai_strata/commit/94d71b5))

## [1.5.1] - 2026-10-26

### Changed
- Choose the tier with a cursor menu in `start.ps1`: arrows move, Enter picks, a digit jumps, the chosen row stays green; typed input still works when piped or when the terminal refuses the cursor API ([`09a87c7`](https://github.com/countzero/ai_strata/commit/09a87c7))

## [1.5.0] - 2026-10-26

_After pulling: run `git submodule update` and `.\update_strata.ps1 -version v0.2.6`. It installs engine 0.1.50 and Strata's Python packages._

### Changed
- Move Strata to v0.2.6 ([`0cf1f61`](https://github.com/countzero/ai_strata/commit/0cf1f61))

### Added
- Choose the tier from a numbered list when `start.ps1` is run without `-tier` or with a name that does not exist ([`f40abe4`](https://github.com/countzero/ai_strata/commit/f40abe4))

## [1.4.0] - 2026-10-25

### Added
- Add `start.ps1`, which checks the tier file's paths and the port, then starts the server from `vendor\strata` ([`376233e`](https://github.com/countzero/ai_strata/commit/376233e))
- Add `experiment.ps1`, which measures a tier at 512K and 1M context and with two requests at once ([`b3ec8c5`](https://github.com/countzero/ai_strata/commit/b3ec8c5), [`d27a2bc`](https://github.com/countzero/ai_strata/commit/d27a2bc))

## [1.3.0] - 2026-10-24

_After pulling: stop the server and run `.\update_strata.ps1 -version v0.2.4.2` in PowerShell 7. It installs engine 0.1.48 and Strata's Python packages._

### Changed
- Move Strata to v0.2.4.2 ([`2b026ea`](https://github.com/countzero/ai_strata/commit/2b026ea))
- Set `--ple-io ram` in the 16 GB + 8 GB VRAM tier ([`9f99f14`](https://github.com/countzero/ai_strata/commit/9f99f14))

### Added
- Add `update_strata.ps1`, which moves Strata to a tag, a commit or HEAD and installs the engine of the matching release ([`4e6e8e6`](https://github.com/countzero/ai_strata/commit/4e6e8e6))
- Add `benchmark.ps1`, which measures the running server and prints the numbers for README -> Tiers ([`4e6e8e6`](https://github.com/countzero/ai_strata/commit/4e6e8e6))

## [1.2.0] - 2026-10-21

_After pulling: run `git submodule update`, then `.\START-HERE.bat --update --yes --no-start` in `vendor\strata`, and install engine 0.1.47 by hand as in README -> Update Strata, step 5. Clients on other devices no longer need an API key._

### Changed
- Move Strata to v0.2.2 ([`1a19ef5`](https://github.com/countzero/ai_strata/commit/1a19ef5))
- Serve both tiers without an API key ([`1d79902`](https://github.com/countzero/ai_strata/commit/1d79902))
- Point the 24 GB VRAM tier at the model data on `E:` ([`1e7e54a`](https://github.com/countzero/ai_strata/commit/1e7e54a))

## [1.1.0] - 2026-10-20

_After pulling: run `git submodule update`, then `.\START-HERE.bat --update --yes --no-start` in `vendor\strata`, and install engine 0.1.46 by hand as in README -> Update Strata, step 5. Clients on other devices now send `Authorization: Bearer insecure`._

### Changed
- Move Strata to v0.2.1.3 ([`b535f5e`](https://github.com/countzero/ai_strata/commit/b535f5e), [`64de764`](https://github.com/countzero/ai_strata/commit/64de764), [`d9bba38`](https://github.com/countzero/ai_strata/commit/d9bba38))
- Require the API key `insecure` from clients on the network ([`64de764`](https://github.com/countzero/ai_strata/commit/64de764))

### Added
- Add the 16 GB + 8 GB VRAM / 128 GB RAM tier for Qwen3.8-Flash-Next UD-IQ4_XS ([`4dd8fc3`](https://github.com/countzero/ai_strata/commit/4dd8fc3), [`afd221d`](https://github.com/countzero/ai_strata/commit/afd221d))

### Fixed
- Fetch Strata's tags with `--force` in the update steps ([`10e97bd`](https://github.com/countzero/ai_strata/commit/10e97bd))

## [1.0.0] - 2026-10-19

_Initial release._

### Added
- Add the 24 GB VRAM / 192 GB RAM tier for Qwen3.8-Flash-Next UD-IQ4_XS ([`532eb97`](https://github.com/countzero/ai_strata/commit/532eb97))
- Pin Strata v0.1.44.1 as the submodule `vendor/strata` ([`83cf904`](https://github.com/countzero/ai_strata/commit/83cf904))
- Add the agent rules and the plan-review and release skills ([`3b12a27`](https://github.com/countzero/ai_strata/commit/3b12a27), [`ed51fa6`](https://github.com/countzero/ai_strata/commit/ed51fa6))

[1.10.0]: https://github.com/countzero/ai_strata/releases/tag/v1.10.0
[1.9.1]: https://github.com/countzero/ai_strata/releases/tag/v1.9.1
[1.9.0]: https://github.com/countzero/ai_strata/releases/tag/v1.9.0
[1.8.0]: https://github.com/countzero/ai_strata/releases/tag/v1.8.0
[1.7.0]: https://github.com/countzero/ai_strata/releases/tag/v1.7.0
[1.6.0]: https://github.com/countzero/ai_strata/releases/tag/v1.6.0
[1.5.1]: https://github.com/countzero/ai_strata/releases/tag/v1.5.1
[1.5.0]: https://github.com/countzero/ai_strata/releases/tag/v1.5.0
[1.4.0]: https://github.com/countzero/ai_strata/releases/tag/v1.4.0
[1.3.0]: https://github.com/countzero/ai_strata/releases/tag/v1.3.0
[1.2.0]: https://github.com/countzero/ai_strata/releases/tag/v1.2.0
[1.1.0]: https://github.com/countzero/ai_strata/releases/tag/v1.1.0
[1.0.0]: https://github.com/countzero/ai_strata/releases/tag/v1.0.0
