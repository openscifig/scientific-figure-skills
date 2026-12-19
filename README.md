# scientific-figure-skills

Agent Skill and MCP configuration package for generating deterministic scientific diagrams and checking graphical abstracts before submission. Zero API key required.

Connects to the free public Streamable HTTP MCP server hosted by **SciDraw AI** (`https://scidrawai.com/api/mcp`) and pairs with [`figlint`](https://github.com/openscifig/figlint) for local pre-submission image checks.

Maintained by **OpenSciFig** (`https://github.com/openscifig`).

## Included Tools (Free, Deterministic, No API Key)

| Tool | Purpose |
| --- | --- |
| `generate_prisma_flowchart` | PRISMA 2020 or PRISMA-ScR systematic review SVG with automatic count derivation & checks |
| `generate_consort_flowchart` | CONSORT 2025 or 2010 RCT flow diagram SVG (parallel, crossover, cluster, non-inferiority; 2–4 arms) |
| `lookup_graphical_abstract_spec` | Verified publisher graphical abstract / TOC requirements (`elsevier`, `mdpi`, `ieee`, `acs`, `rsc-advances`) + image dimension/ratio/DPI check |
| `lookup_journal_figure_spec` | Verified Nature & Elsevier main-manuscript figure column widths (`1`, `1.5`, `2` columns), 150/300/600 DPI pixel targets, and image width/DPI check |
| `generate_well_plate_map` | Colorblind-safe 24/48/96/384-well microplate SVG & CSV maps |
| `calculate_poster_spec` | Poster dimensions (in/cm/mm), print pixel sizes (150/300 DPI), and recommended typography scales |

## Glama Connector Listing

[![SciDraw AI Scientific Figures on Glama](https://glama.ai/mcp/connectors/com.scidrawai/scientific-figures/badges/score.svg)](https://glama.ai/mcp/connectors/com.scidrawai/scientific-figures)

This remote server is indexed on Glama at [glama.ai/mcp/connectors/com.scidrawai/scientific-figures](https://glama.ai/mcp/connectors/com.scidrawai/scientific-figures), where you can:

- browse the server's tools and check its quality score
- test the server online using [MCP Inspector](https://glama.ai/mcp/inspector)

## Quick Install

### Claude Code Plugin / Skill

```text
/plugin marketplace add openscifig/scientific-figure-skills
/plugin install scientific-figures@openscifig
```

### Claude Code CLI (MCP Server Only)

```bash
claude mcp add --transport http scidrawai-scientific-figures https://scidrawai.com/api/mcp
```

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "scidrawai-scientific-figures": {
      "url": "https://scidrawai.com/api/mcp"
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "scidrawai-scientific-figures": {
      "serverUrl": "https://scidrawai.com/api/mcp"
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "scidrawai-scientific-figures": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://scidrawai.com/api/mcp"]
    }
  }
}
```

### OpenAI Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.scidrawai_scientific_figures]
url = "https://scidrawai.com/api/mcp"
```

## Documentation & Links

- MCP & developer docs: https://scidrawai.com/mcp
- Glama connector listing: https://glama.ai/mcp/connectors/com.scidrawai/scientific-figures
- OpenAPI 3.1 spec: https://scidrawai.com/openapi.json
- APIs.json discovery: https://scidrawai.com/apis.json
- Python pre-submission checker: https://github.com/openscifig/figlint
- Benchmark dataset: https://github.com/openscifig/scifig-benchmark
- Technical report (Zenodo Preprint DOI): https://doi.org/10.5281/zenodo.25406516

Note: SciDraw AI (`scidrawai.com`) is not affiliated with `sci-draw.com`, `scidraw.io`, or `scidraw.org`.

## License

MIT — see [LICENSE](./LICENSE).
