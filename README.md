<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark_mode.svg" />
  <source media="(prefers-color-scheme: light)" srcset="light_mode.svg" />
  <img alt="astr4liteEx's GitHub profile" src="dark_mode.svg" />
</picture>

## Tools

A set of small Linux command-line tools for penetration-testing work: reading
scans, tracking a project's assets and judging them, and writing the report.
The tools pass JSON Lines records to each other, so their output can be chained
together with ordinary shell pipes.

### Start here: [suite](https://github.com/astr4liteEx/suite)

`suite` is the front door. One suite release pins one version of each public
tool, downloads each Linux archive, checks it against the release `SHA256SUMS`
and installs it, with no root and no edits to your `PATH`. Its
[example workflows](https://github.com/astr4liteEx/suite/blob/main/docs/workflows.md)
show the tools working together on invented projects: a first report, scan to
assets to report, knowledge and sources, and writing your own checks and
plugins.

### Scans and assets

| Repository | What it does |
| --- | --- |
| [scanparse](https://github.com/astr4liteEx/scanparse) | Reads Nessus and nmap scans and emits what is in them as JSON Lines records. |
| [assetlist](https://github.com/astr4liteEx/assetlist) | Keeps one project's assets, what runs on them and the evidence about them in one local file. |
| [assetcheck](https://github.com/astr4liteEx/assetcheck) | Judges a project's components as outdated, unsupported or vulnerable, and says what to do about them. |
| [sources](https://github.com/astr4liteEx/sources) | Fetches inventory facts, keeps their provenance and answers asset questions with dated evidence. |

### Reports

| Repository | What it does |
| --- | --- |
| [report](https://github.com/astr4liteEx/report) | A small report engine for penetration-testing deliverables. |
| [report-plugins](https://github.com/astr4liteEx/report-plugins) | Stock plugins for report: lint, spelling, style and secret checks, redaction, screenshots and a Markdown renderer. |
| [report-tui](https://github.com/astr4liteEx/report-tui) | A terminal interface for working on one report. |
| [prosecheck](https://github.com/astr4liteEx/prosecheck) | Offline review for writing before it goes out: Markdown lint, spelling and grammar, house style and secrets. |
| [knowledgebase](https://github.com/astr4liteEx/knowledgebase) | A typed, local knowledge base for report content, scanner correlations and command cheatsheets. |

### Shared

| Repository | What it does |
| --- | --- |
| [chainkit](https://github.com/astr4liteEx/chainkit) | Shared Go packages for the tools' records, commands and terminal views. |
