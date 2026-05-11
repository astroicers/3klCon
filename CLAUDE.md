# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

3klCon is an automated reconnaissance pipeline for bug bounty / pentest targets. It is a thin bash orchestrator that shells out to a fixed set of external CLI tools (subfinder, findomain, amass, httpx, naabu, nuclei, hakrawler, gauplus, subjs, anew, chaos, github-subdomains) and stitches their outputs together per target. There is no build system, package manifest, or test suite — the repo is just shell scripts plus a logo and a README.

## Commands

Verify the host has the required external tools before doing anything else:

```bash
./check_tools.sh
```

Run the full pipeline against a list of targets (one domain per line):

```bash
./3klcon.sh targets.txt
```

`3klcon.sh` iterates the input file and calls `main "$i"` per target. There is no flag parsing — the only argument is the targets file path. Each target gets its own working directory (`./<target>/`) created in CWD, so always run the script from a directory where you want output to land.

There are no lint/test/build commands. If you change `3klcon.sh`, sanity-check with `bash -n 3klcon.sh` (syntax) and `shellcheck 3klcon.sh` (style/bugs) before committing.

## Architecture

`3klcon.sh` is structured as four pipeline stages, each implemented as a bash function called from `main()` in this order:

1. `collect_subdomains` — runs ten subdomain sources (findomain, subfinder, assetfinder, amass, RapidDNS, Riddler, Archive.org, JLDC, github-subdomains, chaos) in `<target>/subdomains/`, then `cat`s their `*.txt` outputs through `anew` into `<target>/all_collected_subdomains.txt`. `anew` is used everywhere as the dedup primitive.
2. `collect_subdomains_from_third_level` — `dependecies/get_third.py` (note the misspelling — this path is referenced verbatim from `3klcon.sh:127` and the directory is **not currently in the repo**; the pipeline will silently produce an empty `third_level.txt` if it's missing because stderr is discarded) extracts third-level apex domains, which are re-fed into findomain/subfinder/assetfinder/Archive.org. Results are merged back into `all_collected_subdomains.txt`.
3. Resolution & port scan — `httpx` runs twice (default ports, then ports 81/3000/3001/8000/8080/8443/9000/9443/10000) appending to `resolved_subdomains.txt`; `naabu` produces `port_scan_results.txt`. The first column of `resolved_subdomains.txt` is extracted into `clear_httpx_output.txt`, which is the canonical "live hosts" list consumed by later stages.
4. `wayback_machines` → `js_enumeration` → `nuclei` — all read `clear_httpx_output.txt`. Wayback output is post-filtered with regex into `interesting_files_from_wayback.txt` (sensitive extensions) and `admin_and_login_panel_from_wayback_record.txt`. Nuclei runs with `-es info,low -etags network -rl 100`.

Almost every external command ends with `>/dev/null 2>&1`, so failures (missing tool, missing API key, malformed input) are invisible at runtime — when debugging, the first step is to remove the redirect on the suspect command and re-run.

## Conventions and gotchas

- **`ggrep` is required.** Lines 26, 29, and 35 of `3klcon.sh` use `ggrep` (GNU grep, the Homebrew name on macOS). On Linux these calls will fail silently because of the `2>&1` redirect. If targeting Linux, either alias `ggrep=grep` in the environment or change the script.
- **Credential handling is in-tree.** `github_tokens.txt` lives at the repo root and is `git`-tracked (currently a 1-byte placeholder). `CHAOS_KEY` is set via `export CHAOS_KEY=""` inside `main()` at `3klcon.sh:121`, which **overrides whatever the user exports in their shell**. Edits to add a key go directly into the script. Never commit a real token to either location.
- **Known bug: `cd main_dir` at `3klcon.sh:149`** — missing `$`, so it tries to enter a literal directory named `main_dir` and silently fails. Each target's `main()` therefore leaks into the next target's CWD; the for-loop at line 169 runs each target from wherever the previous one left off.
- **Filename collision across third-level pass.** `collect_subdomains_from_third_level` writes to `new_subdomains_from_third_level.txt` in CWD without a per-target prefix; combined with the `cd` bug above, multi-target runs can append into the wrong directory.
- **Output is filesystem-only.** There is no structured logging or exit-code propagation. Scripts that wrap `3klcon.sh` should look at the produced files (`all_collected_subdomains.txt`, `resolved_subdomains.txt`, `clear_httpx_output.txt`, `nuclei_output.txt`, etc.), not the script's exit status.
