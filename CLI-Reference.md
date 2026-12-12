# CLI Reference

> New in **v2.1.0**: the AI-security commands `llmscan` and `skillscan`, and the active `--xss` stage on `toolkit`.

---

## `redpilot toolkit` — chained recon pipeline

Runs the external recon chain (subfinder → httpx → katana → nuclei, …) against a domain.

```bash
redpilot toolkit example.com [OPTIONS]
```

| Option | Default | Description |
|---|---|---|
| `--no-subs` | off | Skip subdomain enumeration (subfinder/assetfinder) |
| `--no-probe` | off | Skip HTTP probing (httpx) |
| `--no-crawl` | off | Skip active crawling (katana/hakrawler) |
| `--no-urls` | off | Skip historical URL harvesting (waybackurls/gau) |
| `--no-nuclei` | off | Skip nuclei vulnerability scanning |
| `--fuzz` | off | Enable content fuzzing (ffuf) — requires `--wordlist` |
| `--wordlist PATH` | — | Wordlist for ffuf content fuzzing |
| `--depth N` | `2` | Crawl depth for katana |
| `--nuclei-severity` | `critical,high,medium` | Comma-separated nuclei severities |
| `--nuclei-dast` | off | Run nuclei DAST/fuzzing templates against the crawled corpus |
| **`--xss`** | **off** | **Test discovered parameterised URLs for XSS with XSStrike (active)** |
| `--scope-file PATH` | `scope.json` | Engagement scope consulted before active scanning |
| `--ignore-scope` | off | Skip engagement-scope enforcement (dangerous) |
| `--output PATH` | — | Write results as JSON |
| `--no-db` | off | Run offline (no database logging) |
| `--no-ai` | off | Skip AI analysis after the scan |

### `--xss` (XSStrike)

When `--xss` is set, RedPilot adds an **opt-in, active** XSS stage after nuclei. It selects
discovered URLs that carry query parameters (`?…=…`), caps them (default **10**, override with
the `xss_url_cap` option), and runs XSStrike against each:

```bash
# full pipeline plus the active XSS stage
redpilot toolkit example.com --xss

# scope the noise: skip crawling/nuclei, just probe known params for XSS
redpilot toolkit example.com --no-nuclei --xss
```

Findings are parsed into:

* `xss_vulnerable` — **High** (payload/vector confirmed)
* `xss_reflection` — **Low** (input reflected, not confirmed exploitable)
* `waf_detected` — **Info**

If XSStrike isn't installed the stage emits a missing-tool finding and the rest of the
pipeline continues. See **Installation → XSStrike** for how RedPilot locates the binary.

> ⚠️ `--xss` sends active payloads. Only run it against targets you are authorized to test.

---

## `redpilot llmscan` — LLM vulnerability scan (garak)

Probes an LLM or endpoint for jailbreaks, prompt injection and leakage using
[NVIDIA garak](https://github.com/NVIDIA/garak).

```bash
redpilot llmscan MODEL [OPTIONS]
```

| Option | Default | Description |
|---|---|---|
| `MODEL` (arg) | — | garak target name (e.g. `gpt-4o-mini`, `llama3`) |
| `--target-type` | `test.Blank` | garak generator type: `openai`, `ollama`, `huggingface`, `rest`, `test.Blank`, … |
| `--probes` | light preset | Comma/space-separated garak probes (e.g. `promptinject`, `dan`) |
| `--timeout N` | `3600` | Max seconds for the garak run |
| `--no-db` | off | Run without database logging |
| `--no-ai` | off | Skip AI analysis after the scan |

```bash
# Safe dry run (no model is actually contacted)
redpilot llmscan test --target-type test.Blank

# Probe a live model for prompt injection (authorized testing only)
redpilot llmscan gpt-4o-mini --target-type openai --probes promptinject
```

Each **failing** garak probe becomes one finding (`llm_<probe>`), with severity derived from
the fail-rate: **High** ≥ 0.5, **Medium** ≥ 0.1, **Low** > 0.

> ⚠️ Any `--target-type` that is not `test.*` contacts a real model/endpoint, may incur API
> cost, and must be authorized. RedPilot prints a warning before doing so.

---

## `redpilot skillscan` — AI agent / MCP skill scan (SkillSpector)

Scans an AI-agent or MCP **skill package** for malicious patterns, prompt injection and
supply-chain risks using [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) —
ideally *before* you install the skill.

```bash
redpilot skillscan TARGET [OPTIONS]
```

| Option | Default | Description |
|---|---|---|
| `TARGET` (arg) | — | Path or URL to the skill package (e.g. `./my-skill/`) |
| `--use-llm` | off | Enable SkillSpector's LLM-assisted analysis (may call an LLM) |
| `--timeout N` | `900` | Max seconds for the SkillSpector run |
| `--no-db` | off | Run without database logging |
| `--no-ai` | off | Skip AI analysis after the scan |

```bash
# Static scan (default — no LLM calls)
redpilot skillscan ./my-skill/

# Add LLM-assisted analysis
redpilot skillscan ./my-skill/ --use-llm
```

Flagged issues map to `skill_issue` findings with severity taken from SkillSpector
(CRITICAL/HIGH/MEDIUM/LOW/INFO). A clean static run reports `skill_scan_clean`.

---

## `redpilot tools` — tool catalog & installer

Lists every external tool RedPilot can drive, grouped by **category**
(recon / web / llm / ai-skill), with per-tool install status.

```bash
redpilot tools            # show the catalog + install status
redpilot tools --install  # install any missing tools, by method
```

`--install` dispatches per tool:

* **go** — `go install` (recon tools; skipped if no Go toolchain)
* **pip** — `pip install -U` (garak, skillspector)
* **git** — shallow clone into `REDPILOT_TOOLS_DIR` + `pip install -r requirements.txt` (XSStrike)

One tool failing never aborts the batch.

---

> ⚠️ RedPilot is for **authorized** security testing only.
