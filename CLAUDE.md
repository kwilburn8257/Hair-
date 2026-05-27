# CLAUDE.md — CLI-Anything Repository Guide

## Project Overview

**CLI-Anything** is a community monorepo of agent-native CLI harnesses for GUI software. Each harness wraps a GUI application (Blender, GIMP, LibreOffice, etc.) in a stateful, machine-readable CLI so AI agents can operate software designed for humans.

The core value proposition: the CLI manipulates native project files and delegates rendering to the real software binary. It is a command-line interface *to* the software, not a replacement.

---

## Repository Layout

```
CLI-Anything/
├── cli-anything-plugin/          # Plugin framework + shared tooling
│   ├── HARNESS.md                # Master SOP for building harnesses
│   ├── QUICKSTART.md             # 5-minute builder guide
│   ├── repl_skin.py              # Canonical unified REPL skin (copy into harnesses)
│   ├── skill_generator.py        # Generates SKILL.md from CLI metadata
│   ├── preview_bundle.py         # preview-bundle/v1 protocol helpers
│   ├── guides/                   # Deep-dive guides (preview, timecode, security, etc.)
│   └── commands/                 # Slash-command definitions (/cli-anything, /cli-anything:refine, etc.)
├── cli-hub/                      # `pip install cli-anything-hub` — package manager
│   └── setup.py
├── skills/                       # Canonical SKILL.md files for all in-repo harnesses
│   └── cli-anything-<software>/SKILL.md
├── <software>/                   # One top-level directory per supported application
│   └── agent-harness/            # ALL harness code lives here
│       ├── <SOFTWARE>.md         # Software-specific architecture analysis
│       ├── setup.py              # pip-installable package
│       └── cli_anything/         # Namespace package root (NO __init__.py)
│           └── <software>/
│               ├── __init__.py
│               ├── __main__.py
│               ├── README.md     # Required: install + usage docs
│               ├── <software>_cli.py  # Main Click entry point
│               ├── core/         # Domain modules (project, export, session, …)
│               ├── utils/
│               │   ├── <software>_backend.py  # Wraps real software binary
│               │   └── repl_skin.py           # Unmodified copy from plugin
│               └── tests/
│                   ├── TEST.md           # Required: test plan + results
│                   ├── test_core.py      # Unit tests (no backend required)
│                   └── test_full_e2e.py  # E2E tests (invokes real software)
├── registry.json                 # Master registry consumed by CLI-Hub
├── public_registry.json          # Public/external CLIs registry
├── docs/                         # Protocol docs (PREVIEW_PROTOCOL.md, etc.)
└── opencode-commands/            # OpenCode slash command definitions
```

> **`.gitignore` note:** Only `cli-anything-plugin/`, `*/agent-harness/`, `skills/`, `cli-hub/`, `registry.json`, `public_registry.json`, and a few top-level docs are tracked. Everything else (virtualenvs, build artifacts, personal files) is ignored.

---

## Core Design Rules (Non-Negotiable)

### 1. The Real Software Is a Hard Dependency

Every harness MUST call the actual software binary (e.g., `libreoffice --headless`, `blender --background --python`, `melt`, `inkscape --actions`) for rendering and export. Never reimplement rendering in Python. If the software is not installed, fail loudly with clear install instructions.

```python
# Correct pattern
subprocess.run(["libreoffice", "--headless", "--convert-to", "pdf", odf_path])

# Wrong — reimplementing LibreOffice in Python
from reportlab.pdfgen import canvas  # No!
```

### 2. CLI Design Contract

- Every command MUST support `--json` for machine-readable output.
- Commands must fail loudly with unambiguous error messages (agents need this to self-correct).
- REPL must be the default (`invoke_without_command=True` on Click group).
- Use the unified `ReplSkin` from `cli-anything-plugin/repl_skin.py` — copy it unmodified into `utils/repl_skin.py`.
- Provide `info`/`list`/`status` introspection commands so agents can inspect before mutating.

### 3. Namespace Package Convention

`cli_anything/` must have **no `__init__.py`**. This is a PEP 420 namespace package allowing multiple separately-installed PyPI packages to coexist under the same namespace.

```
cli_anything/gimp/       ← added by pip install cli-anything-gimp
cli_anything/blender/    ← added by pip install cli-anything-blender
# Both coexist in the same Python environment
```

---

## Development Workflows

### Setting Up a Harness for Development

```bash
cd <software>/agent-harness
pip install -e .

# Run unit tests (no backend needed)
python3 -m pytest cli_anything/<software>/tests/test_core.py -v

# Run E2E tests (requires real software installed)
python3 -m pytest cli_anything/<software>/tests/test_full_e2e.py -v

# Force tests to use installed CLI command (not source fallback)
CLI_ANYTHING_FORCE_INSTALLED=1 python3 -m pytest cli_anything/<software>/tests/ -v -s
```

### Building a New Harness (7-Phase SOP)

See `cli-anything-plugin/HARNESS.md` for the full methodology. Summary:

| Phase | What to do |
|-------|-----------|
| 1 | Codebase analysis — find backend CLI, native format, command/undo system |
| 2 | CLI architecture design — command groups, state model, output format |
| 3 | Implementation — data layer → probe commands → mutation commands → backend integration → REPL |
| 4 | Write `TEST.md` plan before any test code |
| 5 | Implement unit tests (`test_core.py`) and E2E tests (`test_full_e2e.py`) |
| 6 | Append results to `TEST.md`; generate `SKILL.md` via `skill_generator.py` |
| 7 | Configure `setup.py` for PyPI; add entry to `registry.json` |

### Running the CLI Interactively

```bash
cli-anything-<software>              # enters REPL (default)
cli-anything-<software> --help       # list commands
cli-anything-<software> --json ...   # machine-readable output
```

---

## Registry & CLI-Hub

`registry.json` is the source of truth for CLI-Hub. All changes to harnesses must include a `registry.json` update in the same PR.

Required registry fields per entry:

| Field | Notes |
|-------|-------|
| `name` | Lowercase, unique identifier |
| `display_name` | Human-readable |
| `version` | Bump on every change |
| `description` | One line |
| `requires` | Runtime deps or `null` |
| `homepage` | Target software homepage |
| `source_url` | `null` for in-repo; GitHub URL for standalone |
| `install_cmd` | Full `pip install` command |
| `entry_point` | CLI command name |
| `skill_md` | Relative path (in-repo) or full URL (standalone) |
| `category` | Match existing categories in `registry.json` |
| `contributors` | Array of `{name, url}` |

---

## SKILL.md Files

SKILL.md files make each CLI discoverable to AI agents. Every in-repo harness needs two copies:

1. **Canonical:** `skills/cli-anything-<software>/SKILL.md` (tracked, installable via `npx skills`)
2. **Packaged:** `cli_anything/<software>/skills/SKILL.md` (ships with pip package)

Generate with:
```bash
python3 cli-anything-plugin/skill_generator.py <harness_path>
```

SKILL.md must include YAML frontmatter (`name`, `description`), command groups, `--json` usage, and realistic workflow examples.

---

## Testing Standards

### Test Layers (all four required)

1. **Unit tests** (`test_core.py`) — synthetic data, no external deps, fast, good for CI.
2. **E2E — intermediate files** (`test_full_e2e.py`) — validates generated project files (XML structure, ZIP format, etc.).
3. **E2E — true backend** (`test_full_e2e.py`) — invokes real software, verifies output with magic bytes and format checks.
4. **CLI subprocess tests** (`test_full_e2e.py`) — invokes the installed `cli-anything-<software>` command via `subprocess.run`.

### Key Testing Rules

- **No graceful degradation.** If the software is not installed, tests must fail, not skip.
- **Verify output programmatically** — check magic bytes, ZIP structure, file size > 0. "Exited without error" is not sufficient.
- **Print artifact paths** so reviewers can inspect: `print(f"\n  PDF: {path} ({size:,} bytes)")`.
- Use `_resolve_cli("cli-anything-<software>")` — never hardcode `sys.executable` in subprocess tests.
- Do NOT set `cwd` in subprocess tests — installed commands must work from any directory.

### Running Tests

```bash
# Unit tests
python3 -m pytest cli_anything/<software>/tests/test_core.py -v

# All tests for a harness
python3 -m pytest cli_anything/<software>/tests/ -v

# With force-installed mode (CI/release validation)
CLI_ANYTHING_FORCE_INSTALLED=1 python3 -m pytest cli_anything/<software>/tests/ -v -s
```

---

## Code Style

- Python 3.10+, Click 8.0+, pytest 7.0+.
- Follow PEP 8.
- Use type hints where practical.
- All CLI commands must support `--json`.
- Never use `shell=True` in `subprocess.run()` — always pass args as a list.
- Validate subprocess arguments against allowlists before passing user-controlled strings to backends.
- Escape user content before embedding in scripts (Script-Fu, XML, SVG).

---

## Commit Messages

Follow conventional commits:

```
feat: add Krita CLI harness
fix: resolve Blender backend path on macOS
docs: update README with new software entry
test: add unit tests for Inkscape layer commands
```

---

## Pull Request Checklist

For a **new in-repo harness**, all of these must be true before merge:

- [ ] `<software>/agent-harness/<SOFTWARE>.md` architecture SOP exists
- [ ] `skills/cli-anything-<software>/SKILL.md` canonical skill exists
- [ ] `cli_anything/<software>/skills/SKILL.md` packaged compatibility copy exists
- [ ] `cli_anything/<software>/tests/test_core.py` passes without backend
- [ ] `cli_anything/<software>/tests/test_full_e2e.py` present and passes
- [ ] `cli_anything/<software>/README.md` exists with install/usage docs
- [ ] `cli_anything/<software>/tests/TEST.md` exists with plan + results
- [ ] `registry.json` entry added with `source_url: null`
- [ ] `repl_skin.py` in `utils/` is an unmodified copy from the plugin

For any **existing harness modification**: bump `registry.json` version, ensure all tests still pass, include no regressions.

---

## Security Guidelines

- Never use `shell=True` in subprocess calls.
- Validate all subprocess arguments against allowlists.
- Escape user-controlled strings before embedding in Script-Fu, Python scripts, XML, SVG, or HTML.
- Use `os.path.abspath()` on all file paths.
- Set credential file permissions to `0o600`.
- Do not log or echo API keys.

See `SECURITY.md` for the full threat model.

---

## Preview System (Optional but Standardized)

Harnesses that expose meaningful intermediate visual state should implement the `preview` command group following `docs/PREVIEW_PROTOCOL.md`.

Key rules:
- **Producer** role: `cli-anything-<software> preview ...` (talks to real backend, creates bundles).
- **Consumer** role: `cli-hub previews ...` (read-only inspect/watch, never renders).
- Three-layer persistence: `bundle_dir` (immutable snapshot) + `session.json` (mutable head) + `trajectory.json` (append-only history).
- `preview live status --json` must return compact `trajectory_summary` so agents avoid re-reading the full trajectory file.
- Never screen-scrape GUI windows for previews — use real backend export paths.

---

## Key Files for AI Agents

| File | Purpose |
|------|---------|
| `cli-anything-plugin/HARNESS.md` | Master SOP — read this before building any harness |
| `cli-anything-plugin/QUICKSTART.md` | 5-minute orientation |
| `cli-anything-plugin/repl_skin.py` | Shared REPL skin — copy unmodified into harnesses |
| `cli-anything-plugin/skill_generator.py` | Generates SKILL.md from CLI metadata |
| `CONTRIBUTING.md` | Full contributor guide including registry fields |
| `registry.json` | Master CLI registry |
| `docs/PREVIEW_PROTOCOL.md` | preview-bundle/v1 contract |
| `skills/README.md` | How to install skills via `npx skills` |
