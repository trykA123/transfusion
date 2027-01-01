# Transfusion

Port CLI tools from other languages into Pure Blood with contract-verified output parity, and upgrade Blood repositories across toolchain versions with automatic rollback.

Written in Pure Blood (`0.0.30+`). Zero FFI. Zero `.Net` capability.

> **Status:** `v0.0.1` (early public release). Built for Blood `0.0.30+`.

## Install

Requires [Blood `0.0.30+`](https://github.com/anomalyco/blood) on your `PATH`.

```sh
git clone https://github.com/trykA123/transfusion.git
cd transfusion
blood build -o transfusion
./transfusion --version
```

Optional: copy `./transfusion` somewhere on your `PATH` (for example `~/.local/bin/transfusion`).

## What it does

### 1. Upgrade Blood repos safely (`plan`, `up`, `verify`, `undo`)

Wraps upstream `blood rewrite` with manifest AST patching, pre-rewrite legacy codemods (`0.0.19+`), capability checks, isolated verification (`check` + `lint` + `test` in a scratch `--db`), and a rollback journal.

```sh
# Preview what will change (read-only, never touches your repo)
transfusion plan ./my-blood-repo

# Apply the upgrade with automatic rollback if check/lint/test fails
transfusion up ./my-blood-repo

# Upgrade an older unpinned repo (0.0.19+)
transfusion up ./legacy-repo --from 0.0.19 --allow-cap-widening

# Roll back the last committed upgrade (verifies write-set digests first)
transfusion undo ./my-blood-repo

# Run isolated check + lint + test without modifying files
transfusion verify ./my-blood-repo
```

### 2. Port a CLI from another language to Pure Blood (`port`)

Snapshots your source program into an isolated scratch directory, captures golden baseline outputs (`stdout`, `stderr`, exit code), scaffolds a Pure Blood package, and optionally drives your coding agent in a closed loop until `blood check`, `blood lint`, `blood test`, `blood build`, and binary parity all pass.

Supported donor languages out of the box: C, C++, Rust, Go, Zig, Swift, Java, C#, Python, Node, Bun, `sh`, `bash`, Lua, Perl, Ruby, PHP, plus any custom language via `--from`, `--build-cmd`, and `--donor-cmd`.

```sh
# Dry run: capture golden baselines + generate Blood scaffold and PORT_PROMPT.md
transfusion port ./my-cli.py --out ./my-cli-blood \
  --stdin-text $'hello world\n' \
  --dry-run

# Closed-loop port with your own agent CLI (reads $TRANSFUSION_PROMPT_FILE and $TRANSFUSION_FEEDBACK_FILE)
transfusion port ./my-cli --out ./my-cli-blood \
  --case-file ./cases.json \
  --agent-cmd 'your-agent-cli "Read $TRANSFUSION_PROMPT_FILE and $TRANSFUSION_FEEDBACK_FILE, then edit $TRANSFUSION_OUT_DIR"' \
  --compare-json --public --card port-card.svg --report port-report.json

# Custom build command for any language or build system
transfusion port ./my-haskell-app --out ./my-blood-app \
  --from haskell \
  --build-cmd 'ghc -O2 Main.hs -o "$TRANSFUSION_OUT_BIN"' \
  --case-file ./cases.json --dry-run
```

Note: `--agent-cmd` and `--build-cmd` run with your normal OS user permissions (not OS-sandboxed).

### 3. Verify parity and performance between two binaries (`ratchet`)

Runs ABBA interleaved timing (`CLOCK_MONOTONIC`), peak RSS comparison, binary size delta, and exact byte or canonical RFC 8259 JSON parity checks.

```sh
transfusion ratchet \
  --old-bin ./app-rust \
  --new-bin ./app-blood \
  --args --input --args ./fixtures/bench.jsonl \
  --runs 5 --compare-json
```

## Example Porting Run (`logpulse`, 5 implementations -> Pure Blood `0.0.30`)

Five independent implementations of a 50,000-line NDJSON log aggregator (`9.3 MB` input) ported to Pure Blood `0.0.30` (`caps: [.Fs, .Stdio, .Env]`) and checked for identical JSON output with `transfusion ratchet --compare-json`:

| Source -> Pure Blood `0.0.30` | Port Time | Runtime (Source -> Blood) | Binary Size (Source -> Blood) | Peak RSS | Ratchet |
|---|---:|---:|---:|---:|---:|
| C17 (`gcc -O3`) | 127 s | 22.7 ms -> 15.1 ms (**1.5x** faster) | 38 KB -> 195 KB | 12.2 -> 12.7 MB | 4/4 PASS |
| C++20 (`g++ -O3`) | 105 s | 18.7 ms -> 17.4 ms (**1.1x** faster) | 94 KB -> 216 KB | 14.5 -> 12.8 MB | 4/4 PASS |
| Rust 2024 (`rustc -O`) | 105 s | 20.9 ms -> 16.9 ms (**1.2x** faster) | 544 KB -> 213 KB (**2.6x** smaller) | 12.9 -> 12.7 MB | 4/4 PASS |
| Go 1.27 | 135 s | 111.3 ms -> 16.2 ms (**6.9x** faster) | 4.08 MB -> 229 KB (**17.8x** smaller) | 24.8 -> 12.7 MB | 4/4 PASS |
| Bun/TS (`--compile`) | 119 s | 62.4 ms -> 16.4 ms (**3.8x** faster) | 161.2 MB -> 212 KB (**760x** smaller) | 56.1 -> 12.7 MB | 4/4 PASS |

*Note: ABBA 10 interleaved runs per binary. This measures behavioral parity and runtime of the specific ported implementations (not a language-vs-language shootout): the Go (`encoding/json`) and Bun (`JSON.parse`) donors used standard-library JSON parsers while the Blood ports used direct zero-copy byte scanning.*

## Safety Design

- **Minimal capabilities:** `package.blood` requests only `[.Env, .Fs, .Stdio, .Process, .Clock]`. Zero FFI, zero `.Net`.
- **Lossless manifest patching:** parses `package.blood` and `workspace.blood` without stripping comments or formatting, and migrates legacy `Grant` entries.
- **Transactional rollback:** snapshots modified files with BLAKE3 digests outside your repo before writing; `undo` refuses to clobber post-upgrade edits.
- **Capability ceiling:** fails closed if an upgrade silently widens `caps`, `test_caps`, `grants`, `allow_ffi`, or `allow_callbacks` unless `--allow-cap-widening` is passed.
- **Shareable reports (`--public`):** redacts local paths, usernames, and emails before emitting JSON, Markdown, or static SVG cards.

## Commands

Run `transfusion <command> --help` for full flags.

| Command | Purpose |
|---|---|
| `port` | Port a CLI from another language to Pure Blood with parity verification |
| `plan` | Read-only Blood toolchain upgrade preview |
| `up` | Transactional Blood toolchain upgrade (`0.0.19+` -> active `blood --version`) |
| `verify` | Isolated `blood check` + `blood lint` + `blood test` in a scratch `--db` |
| `undo` | Roll back the last committed `up` transaction |
| `card` | Render an upgrade or port report JSON to terminal, Markdown, or SVG |
| `ratchet` | ABBA binary parity, latency, and size comparison |
| `codemod` | Preview or apply lossless toolchain pin and `< 0.0.24` syntax cleanups |
| `canary` | Run built-in compiler sanity probes against a candidate `blood` binary |
| `fleet-scan` | Scan multiple Blood repos in read-only scratch DBs |
| `surface-diff` | Diff two Blood stdlib signature snapshots |
| `skill-doctest` | Type-check fenced `blood` code blocks in Markdown docs |

### Exit Codes

- `0`: clean / passed / upgraded / undone
- `1`: findings, gate failure, parity failure, or cleanly rolled back upgrade
- `2`: usage or configuration error
- `3`: incomplete rollback or undo conflict

## License

MIT. See [LICENSE](LICENSE).
