# util-series

A collection of general-purpose data transformation and processing CLI utilities maintained under the [nlink-jp](https://github.com/nlink-jp) organisation.

Each tool is a standalone project with its own repository, release cycle, and documentation.
This umbrella repository tracks them together as git submodules and hosts shared conventions.

## Tools

| Tool | Language | Description |
|------|----------|-------------|
| [active-lens](https://github.com/nlink-jp/active-lens) | Go | Content-free Mac activity tracker — classifies operating/present/away and derives a per-day work log. darwin/arm64 |
| [active-lens-gui](https://github.com/nlink-jp/active-lens-gui) | Swift | macOS menu-bar front-end over active-lens — current session state and a calendar-style work timeline |
| [agent-report](https://github.com/nlink-jp/agent-report) | Go | Usage summary of gem-agent, lagent and nagent sessions to attach to a report — numbers only from the local transcripts, nothing sent. darwin/arm64 |
| [ask-gemini-mcp](https://github.com/nlink-jp/ask-gemini-mcp) | Go | MCP server exposing `ask_gemini(prompt)` — second-opinion consultations via Vertex AI Gemini |
| [ask-llm-mcp](https://github.com/nlink-jp/ask-llm-mcp) | Go | MCP server exposing `ask_llm(prompt)` — second opinions via an OpenAI-compatible endpoint (e.g. LM Studio) |
| [bigquery-mcp](https://github.com/nlink-jp/bigquery-mcp) | Go | Protection-first BigQuery MCP server — every query is dry-run first and refused unless BigQuery classifies it as a single SELECT inside the dataset allowlist and the byte budget; named jobs under `maximumBytesBilled`, column-keyed rows with explicit caps, `{code, message, retryable, details}` errors; ADC, no SDK, one instance per billing project |
| [brave-search](https://github.com/nlink-jp/brave-search) | Go | Brave Search API as a CLI and MCP server — ranked web results, LLM-ready page context, and Brave-grounded answers with citations; every result reports its cost, nothing is cached |
| [bucket-mcp](https://github.com/nlink-jp/bucket-mcp) | Go | Read-only MCP server for Amazon S3 and Google Cloud Storage — lists, reads and downloads objects and their versions while an agent’s sandbox keeps the cloud credential files closed; no writes, no deletes, no presigned URLs, and IAM decides what can be read |
| [cclaude](https://github.com/nlink-jp/cclaude) | Bash | Containerized Claude Code — run Claude Code in an isolated container with project isolation |
| [chrome-pilot-mcp](https://github.com/nlink-jp/chrome-pilot-mcp) | Go | Browser-automation MCP with no third-party dependencies — 27 tools speaking the Chrome DevTools Protocol directly |
| [claude-usage-lens](https://github.com/nlink-jp/claude-usage-lens) | Go | Token usage & cost analysis for Claude Code — parses local session logs into a durable SQLite store |
| [claude-usage-lens-gui](https://github.com/nlink-jp/claude-usage-lens-gui) | Swift | macOS menu-bar app showing today's Claude usage cost, with Swift Charts analysis |
| [csv-to-json](https://github.com/nlink-jp/csv-to-json) | Go | Convert CSV data to a JSON array |
| [data-analyzer](https://github.com/nlink-jp/data-analyzer) | Go | Large-scale JSON/JSONL analysis using local LLMs — sliding window + progressive summarization |
| [data-toolbox-mcp](https://github.com/nlink-jp/data-toolbox-mcp) | Go | MCP server exposing DuckDB analysis and containerized Python execution — workspace-scoped |
| [eml-to-jsonl](https://github.com/nlink-jp/eml-to-jsonl) | Go | Parse .eml files and output structured JSONL — headers, body, attachments |
| [gem-image](https://github.com/nlink-jp/gem-image) | Go | Image generation and editing CLI via Vertex AI Gemini |
| [gem-query](https://github.com/nlink-jp/gem-query) | Go | Natural language data analysis CLI — SQL generation for DuckDB/SQLite via Vertex AI Gemini |
| [gem-rag](https://github.com/nlink-jp/gem-rag) | Python | Gemini-powered RAG CLI for Markdown documents — Vertex AI embeddings + DuckDB |
| [gem-scribe](https://github.com/nlink-jp/gem-scribe) | Go | Speech-to-text CLI and MCP server on Vertex AI's dedicated transcription model — speaker diarization, word timestamps |
| [gem-search](https://github.com/nlink-jp/gem-search) | Go | Agentic web search via Vertex AI Gemini with Google Search Grounding |
| [gem-summary](https://github.com/nlink-jp/gem-summary) | Go | Text summarisation CLI via Vertex AI Gemini — chunked/parallel fallback for long inputs |
| [gem-usage-lens](https://github.com/nlink-jp/gem-usage-lens) | Go | Token usage & cost analysis for gem-agent and nagent (Vertex AI Gemini) — transcripts into a durable SQLite store, list-price costing, calendar-month budget |
| [gem-usage-lens-gui](https://github.com/nlink-jp/gem-usage-lens-gui) | Swift | macOS menu-bar app showing today's gem-agent and nagent usage cost, with Swift Charts analysis and a monthly budget monitor |
| [grid-edit](https://github.com/nlink-jp/grid-edit) | Swift | Native macOS CSV/TSV editor (AppKit) — csv-editor's successor; Japanese-encoding & delimiter auto-detection, IME-safe editing |
| [image-forge](https://github.com/nlink-jp/image-forge) | Go | Local diffusion image-generation engine + model manager for Apple Silicon (stable-diffusion.cpp, CLI + MCP) |
| [image-forge-gui](https://github.com/nlink-jp/image-forge-gui) | Swift | Native macOS front-end for image-forge — composer, batch generation, gallery |
| [instant-translate](https://github.com/nlink-jp/instant-translate) | Swift | macOS menu-bar translator on the on-device Translation framework — no LLM, no network; reports its state and explains its failures. darwin/arm64 |
| [json-filter](https://github.com/nlink-jp/json-filter) | Go | Extract, validate, prettify, and repair JSON from arbitrary text streams |
| [json-to-sqlite](https://github.com/nlink-jp/json-to-sqlite) | Go | Load JSON data into SQLite with automatic schema inference and evolution |
| [json-to-table](https://github.com/nlink-jp/json-to-table) | Go | Format a JSON array into text, Markdown, HTML, CSV, PNG, or Slack Block Kit tables |
| [jstats](https://github.com/nlink-jp/jstats) | Go | SPL-style stats aggregations for JSON streams — count, avg, p95, stdev, values, and more |
| [jviz](https://github.com/nlink-jp/jviz) | Go | Visualize JSON arrays as interactive charts in the browser — bar, line, pie, table with live SSE updates |
| [load-spinner](https://github.com/nlink-jp/load-spinner) | Swift | macOS menu-bar CPU/GPU load indicator — spinner speed proportional to load. darwin/arm64 |
| [lookup](https://github.com/nlink-jp/lookup) | Go | Enrich JSON/JSONL streams by matching fields against CSV/JSON data sources |
| [mail-analyzer](https://github.com/nlink-jp/mail-analyzer) | Go | Suspicious email analyzer — rule-based indicators + Gemini content analysis for .eml/.msg |
| [mail-analyzer-gui](https://github.com/nlink-jp/mail-analyzer-gui) | Swift | macOS desktop GUI for mail-analyzer — drag & drop email analysis (Apple Mail multi-message supported) |
| [mail-analyzer-local](https://github.com/nlink-jp/mail-analyzer-local) | Go | Local LLM version of mail-analyzer — via OpenAI-compatible API (LM Studio, Ollama) |
| [menubar-spacer](https://github.com/nlink-jp/menubar-spacer) | Swift | Adjusts the spacing between macOS menu bar icons and puts it back exactly as it was — four presets drawn in the window at the widths measured on macOS 27, so they can be compared before anything is written; the state the Mac held beforehand is recorded before the first write and restored on demand. No permissions of any kind. darwin/arm64 |
| [mcp-bridge](https://github.com/nlink-jp/mcp-bridge) | Go | Bridges stdio MCP clients to Streamable HTTP MCP servers that require a pre-registered OAuth client (Slack, GitHub Apps, Entra ID) — zero dependencies |
| [mermaid-to-png](https://github.com/nlink-jp/mermaid-to-png) | Go | Turns one mermaid diagram into one PNG on this machine with no browser — the command-line front end to mermaid-render (flowchart, sequence, ER, state, gantt, pie, mindmap); bundled mermaid-to-png skill |
| [msg-to-jsonl](https://github.com/nlink-jp/msg-to-jsonl) | Go | Parse Outlook .msg files and output structured JSONL — same schema as eml-to-jsonl |
| [nagent-worker-gui](https://github.com/nlink-jp/nagent-worker-gui) | Swift | macOS menu-bar app for nagent’s autonomous worker — shows what is wrong and what waits for your decision, with the running task, schedules and 30 days of history. Approve, retry or pause from the panel. Calls the installed nagent; no network of its own. darwin/arm64 |
| [net-meter](https://github.com/nlink-jp/net-meter) | Swift | macOS menu-bar meter for one network interface — upstream/downstream rate as numbers and a scrolling graph, with a panel for history, addresses, peaks and totals. No permissions, nothing else. macOS 26+, darwin/arm64 |
| [nvme-lens](https://github.com/nlink-jp/nvme-lens) | Swift | macOS menu-bar monitor for NVMe SSD temperature and endurance — reads SMART through IOKit directly (no smartmontools, no root, no daemon) and judges on the hottest Temperature Sensor rather than the composite value, which understates the hotspot by 17–21 °C; six-hour sparklines in the panel, up to ninety days across seven metrics in History with outages drawn as gaps, and alerts on sustained heat, endurance, media errors and abnormal power-cycle rates. Internal and Thunderbolt/USB4 NVMe only — macOS has no SMART path to USB-attached drives, which are listed with the reason |
| [pptx-to-markdown](https://github.com/nlink-jp/pptx-to-markdown) | Python | Convert `.pptx` presentations to structured Markdown for LLM analysis |
| [report-studio-mcp](https://github.com/nlink-jp/report-studio-mcp) | Go | MCP server that typesets Markdown report manuscripts into PDF and Word with macOS Core Text — charts from JSON, mermaid diagrams, profiles; no browser, no third-party dependencies; bundled report-manuscript skill. darwin/arm64, macOS 26+ |
| [rex](https://github.com/nlink-jp/rex) | Go | Extract fields from text using named regex capture groups — outputs JSON |
| [sdate](https://github.com/nlink-jp/sdate) | Go | Calculate timestamps using Splunk-like relative time modifiers (e.g., `-1d@d`) |
| [sensor-lens](https://github.com/nlink-jp/sensor-lens) | Go | Collect SwitchBot temperature, humidity and CO2 into a local SQLite history — quota-aware polling, CSV backfill for what the API cannot serve |
| [sensor-lens-gui](https://github.com/nlink-jp/sensor-lens-gui) | Swift | macOS menu-bar readout of your SwitchBot sensors — six-hour sparklines, CO2 alerts, and it collects while it runs |
| [share-mounter](https://github.com/nlink-jp/share-mounter) | Swift | macOS menu-bar app that auto-mounts SMB shares at login without opening a Finder window (NetFS) |
| [splunk-mcp](https://github.com/nlink-jp/splunk-mcp) | Go | MCP server for Splunk search over the REST API — async job pattern, exact result counts |
| [status-lens](https://github.com/nlink-jp/status-lens) | Swift | macOS menu-bar watcher for Statuspage-hosted status pages (Claude, GitHub, …) — per-profile label + shape symbol, degradation/recovery notifications |
| [task-clock](https://github.com/nlink-jp/task-clock) | Go | Resident macOS scheduler that does not trust launchd timing — cron/watermark triggers, scheduled-vs-actual history with overrun accounting, persistent per-task pause, notification hooks, rotating daemon log, localhost HTTP trigger API. darwin/arm64 |
| [task-clock-gui](https://github.com/nlink-jp/task-clock-gui) | Swift | Menu-bar front end for task-clock — quiet-by-default label with overrun badge, pilot-lamp daemon control with a power switch, per-task on/off switches, per-second countdowns and a scheduled-vs-actual run-history view, notifications for overrun/failure/daemon-down. macOS 14+, darwin/arm64 |
| [timeout](https://github.com/nlink-jp/timeout) | C | Run a command with a time limit on macOS — POSIX.1-2024 `timeout` with the GNU coreutils options, so Linux scripts run unchanged. darwin/arm64 |
| [url-shelf](https://github.com/nlink-jp/url-shelf) | Swift | macOS menu-bar shelf of URL notes kept as plain `.webloc` files — per-entry private-window opening. darwin/arm64 |
| [video-studio-mcp](https://github.com/nlink-jp/video-studio-mcp) | Go | MCP server assembling narrated presentation MP4s from image + audio page manifests (ffmpeg); bundled presentation-video skill |
| [voice-scribe](https://github.com/nlink-jp/voice-scribe) | Go | Local speech-to-text with speaker diarization (whisper.cpp + sherpa-onnx); CLI and MCP server |
| [voice-studio-mcp](https://github.com/nlink-jp/voice-studio-mcp) | Go | MCP server for local multi-speaker Japanese speech synthesis (AivisSpeech Engine); bundled multi-actor-narration skill |
| [web-fetch](https://github.com/nlink-jp/web-fetch) | Go | One URL's readable text, fetched from this machine, as a CLI and MCP server — markdown / text / raw, paged by offset with a document id; no credentials, nothing on disk, a finite denied-address guard inside the HTTP dialer |
| [webhook-relay](https://github.com/nlink-jp/webhook-relay) | Go | Authenticated webhook receiver — writes payloads to GCS via Cloud Run Service |
| [zip-porter](https://github.com/nlink-jp/zip-porter) | Swift | Windows-safe ZIP creation/extraction GUI+CLI — junk-free, NFC/CP932 names, AES-256/ZipCrypto passwords; hardened extraction (zip-slip, decompression bombs, quarantine propagation). darwin/arm64 |

> **Archived projects moved:** projects archived out of this series now live
> in [archive-series](https://github.com/nlink-jp/archive-series) under `util/`.
> They are read-only — don't add rows for them back here.

## Design Philosophy

- **Pipe-friendly**: stdout is data, stderr is diagnostics. Every tool reads from stdin and writes to stdout.
- **Unix composable**: output in plain text or JSON; designed to work with `jq`, `grep`, `xargs`, and each other.
- **Single binary**: no runtime dependencies; download and run.
- **Minimal surface**: each tool does one thing well.

## Build

All tools use a unified `Makefile` with consistent targets:

```sh
make build      # Build for the current platform → dist/<binary>
make build-all  # Cross-compile for all platforms → dist/<binary>-<goos>-<goarch>[.exe]
make package    # Build and create .zip archives → dist/<binary>-<version>-<goos>-<goarch>.zip
make test       # Run the test suite
make clean      # Remove dist/
```

Target platforms: `linux/amd64`, `linux/arm64`, `darwin/arm64`, `windows/amd64`. darwin is arm64-only.

> **Note for `json-to-sqlite`**: this tool depends on `go-sqlite3` (CGO). Linux and Windows cross-compilation uses Podman (or Docker) containers.
>
> **Note for `pptx-to-markdown`**: this is a Python project managed with `uv`. It does not use `make`; use `uv sync` to install dependencies and `uv run pytest` to run tests.

## Shared Conventions

See [CONVENTIONS.md](CONVENTIONS.md) for coding, documentation, and release standards that apply across all tools in this series.

## Adding a New Tool

1. Develop in the workspace root `_wip/` following the org
   [CONVENTIONS.md](https://github.com/nlink-jp/.github/blob/main/CONVENTIONS.md)
   (Starting a New Project), then create the repository under `nlink-jp/`.
2. Add it as a submodule here: `git submodule add https://github.com/nlink-jp/<tool>.git`
3. Add a row to the table above (`check-org.sh` fails otherwise).
