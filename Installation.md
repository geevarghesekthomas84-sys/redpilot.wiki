# Installation

```bash
pip install -U redpilot
```

Python **3.11+** is required.

---

## External tools

RedPilot drives a set of external security tools. See what's installed, grouped by category:

```bash
redpilot tools            # catalog + per-tool install status
redpilot tools --install  # install missing tools, by method
```

`--install` picks the right method per tool:

| Method | Tools | How |
|---|---|---|
| **go** | recon tools (subfinder, httpx, katana, nuclei, …) | `go install` (skipped if no Go toolchain) |
| **pip** | `garak`, `skillspector` | `pip install -U` |
| **git** | `xsstrike` | shallow clone + `pip install -r requirements.txt` |

### AI-security tools <sup>new in 2.1</sup>

| Tool | Category | Install | Used by |
|---|---|---|---|
| **garak** | llm | `pip install garak` | `redpilot llmscan` |
| **SkillSpector** | ai-skill | `pip install skillspector` | `redpilot skillscan` |

```bash
pip install garak skillspector     # or: redpilot tools --install
```

### XSStrike (for `toolkit --xss`)

XSStrike is a git-installed tool. `redpilot tools --install` clones it to
`REDPILOT_TOOLS_DIR` (default `~/.local/share/redpilot/tools`) and installs its
requirements. RedPilot locates the binary in this order:

1. `xsstrike` on your `PATH`
2. the `XSSTRIKE_PATH` environment variable (pointing at `xsstrike.py`)
3. the default clone at `REDPILOT_TOOLS_DIR/XSStrike/xsstrike.py`

```bash
redpilot tools --install           # clones XSStrike for you
# or point RedPilot at an existing checkout:
export XSSTRIKE_PATH=/opt/XSStrike/xsstrike.py
```

---

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `REDPILOT_TOOLS_DIR` | `~/.local/share/redpilot/tools` | Where git-installed tools (XSStrike) are cloned |
| `XSSTRIKE_PATH` | — | Explicit path to `xsstrike.py` (overrides the default clone location) |

---

## Verify

```bash
redpilot tools                      # all tools should show their status by category
redpilot llmscan test --target-type test.Blank   # safe garak dry run
```

> ⚠️ RedPilot is for **authorized** security testing only.

