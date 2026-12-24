# The Link — Unified Context Engine

> Zero-shot context injection for AI coding assistants.  
> Fuses **EGC session memory** (what you decided) with **GrapeRoot's semantic graph** (where the code lives) into a single, token-optimised payload — ready for any AI coding assistant.

---

## Install in one command

No manual setup. No separate EGC or GrapeRoot installs. Everything is fetched automatically.

### macOS / Linux

```bash
curl -fsSL https://raw.githubusercontent.com/UnforGBeast/thelink/main/install.sh | bash
```

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/UnforGBeast/thelink/main/install.ps1 | iex
```

> **Note:** the Windows command uses `install.ps1` — a native PowerShell script. Do **not** pipe the `.sh` file into `iex`; PowerShell cannot execute bash syntax.

That's it. A global `link` command is now available in every terminal.

---

## Usage

```bash
link "<your query>"
```

```bash
# Minimal — runs against your current directory
link "Update the authentication middleware"

# Target a specific project
link "Refactor the payment module" --project /path/to/project

# Increase context size (default: 10 files)
link "Fix the login bug" --top-n 20 --verbose

# Pipe directly into Bob's rules file for the current session
link "Update the auth middleware" > .bob/rules/00-context.md

# Pipe into clipboard (macOS)
link "Fix the login bug" | pbcopy

# Pipe into clipboard (Windows)
link "Fix the login bug" | Set-Clipboard
```

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--project`, `-p` | current directory | Path to the target repository |
| `--top-n`, `-n` | `10` | Number of relevant files to include |
| `--graph-out` | `<project>/.dual-graph/info_graph.json` | Where to write the semantic graph |
| `--no-egc` | off | Skip the memory document of the local EGC install |
| `--verbose`, `-v` | off | Show pipeline steps on stderr |
| `--version` | — | Print version and exit |

---

## Output format

The Link writes a structured payload to **stdout**:

```
[PROJECT HISTORY]
<EGC memory document: context, active decisions, do not repeat, preferences, next session>

[RECENT SESSION EVENTS]
<compressed session events, when JSONL session files exist>

[RELEVANT CODEBASE CONTEXT]
--- src/auth/middleware.py ---
<content of the most relevant file>

--- src/auth/token.py ---
<content of the second most relevant file>

[USER REQUEST]
<your query>
```

This can be piped directly into any AI coding assistant as the opening context.

---

## Integration with IBM Bob

### One-shot context injection (recommended)

Run The Link before opening Bob, writing its output into a Bob rules file:

```bash
link "your task description" --project . > .bob/rules/00-context.md
```

Bob automatically reads every file in `.bob/rules/` at the start of every conversation. The spatial + temporal context is pre-loaded before you type anything.

### Pipe to clipboard, paste into Bob

```powershell
link "Update the auth middleware" | Set-Clipboard
```

Then paste as your opening message in Bob's chat.

---

## How it works

```
link "your query"
       │
       ├─ Recall   ─── asks the local EGC install for the project's memory
       │               document (decisions, do-not-repeat, preferences, next steps)
       │               + ~/.gemini/session-data/*.jsonl session events, if any
       │               Token Crusher compresses the events → compressed_history
       │
       ├─ Map      ─── graperoot.graph_builder.scan(project)
       │               Scores file nodes by keyword overlap with query + history
       │               Reads top-N files from disk
       │
       └─ Compile  ─── [PROJECT HISTORY] + [RELEVANT CODEBASE CONTEXT] + [USER REQUEST]
                        → stdout
```

**Temporal memory** comes from EGC. When the `egc` CLI is installed (`npm install -g @egchq/egc`), The Link asks it for the project's memory document: what the project is, the decisions in force, what not to repeat, preferences, and what to pick up next, plus the user-wide lessons EGC keeps across projects. That is the same memory EGC restores for Claude Code, Gemini CLI, Cursor and the other tools it supports, read through EGC's own libraries, decrypted on the fly, never copied anywhere. JSONL session events (`~/.gemini/session-data/`), when present, are compressed by the Token Crusher and appended under `[RECENT SESSION EVENTS]`. If neither exists, the section is clearly marked as empty. `--no-egc` (or `THE_LINK_NO_EGC=1`) skips the EGC memory; `THE_LINK_EGC_PACKAGE=<dir>` pins the EGC package when it is not on `PATH`.

**Spatial memory** comes from GrapeRoot's semantic graph — a dependency graph of your entire codebase with file nodes, symbol exports, and import edges. The graph is built once per project and refreshed when source files change.

---

## Manual install (alternative)

If you prefer not to use the install scripts:

### pipx (isolated — recommended)

```bash
pipx install the-link
```

### pip (system Python)

```bash
pip install the-link
```

### From source

```bash
git clone https://github.com/UnforGBeast/thelink
cd thelink
pipx install .
```

### A specific branch or commit, without cloning

Both install scripts accept two variables: `LINK_REPO_URL` (default `https://github.com/UnforGBeast/thelink`) and `LINK_INSTALL_REF`, the git ref of the source archive to fetch (`refs/heads/<branch>` or a full commit SHA). No git client is needed.

```bash
LINK_INSTALL_REF=refs/heads/my-branch bash install.sh
```

```powershell
$env:LINK_INSTALL_REF = "refs/heads/my-branch"; irm https://raw.githubusercontent.com/UnforGBeast/thelink/main/install.ps1 | iex
```

---

## Uninstall

### macOS / Linux

```bash
curl -fsSL https://raw.githubusercontent.com/UnforGBeast/thelink/main/uninstall.sh | bash
```

### Windows

```powershell
irm https://raw.githubusercontent.com/UnforGBeast/thelink/main/uninstall.ps1 | iex
```

Or manually:

```bash
pipx uninstall the-link
```

---

## Requirements

- Python 3.10 or later
- Internet access for first install (fetches `graperoot` from PyPI)
- Works on Windows, macOS, and Linux

---

## License

Apache License 2.0. See the source files for individual headers and `NOTICE` for third-party attribution.

Parts of `thelink/crusher.py` and `thelink/memory/paths.py` are derived from [EGC - Extended Global Context](https://github.com/Fmarzochi/EGC), Copyright 2026 Felipe Marzochi, Apache License 2.0.

`graperoot` is a separate package installed from PyPI at install time, distributed by its author under a proprietary license. It is a runtime dependency, not part of this repository, and this license does not cover it.
