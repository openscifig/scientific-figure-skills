# SciDraw AI Public MCP & REST Reference

- **MCP Endpoint:** `POST https://scidrawai.com/api/mcp` (Streamable HTTP, JSON-RPC 2.0, `2025-03-26` / `2024-11-05`)
- **Metadata:** `GET https://scidrawai.com/api/mcp`
- **OpenAPI 3.1.0:** `https://scidrawai.com/openapi.json`
- **APIs.json 0.18:** `https://scidrawai.com/apis.json`
- **Docs:** `https://scidrawai.com/mcp`
- **Authentication:** None required (CORS `*`, 128 KiB JSON request limit)

## 1. `generate_prisma_flowchart`

- **REST:** `POST https://scidrawai.com/api/public/prisma?format=json|svg`
- **Key fields:**
  - `useWorkedExample` (`boolean`)
  - `review` (`"new" | "updated"`)
  - `wording` (`"prisma2020" | "scr"`)
  - `palette` (`"color" | "grayscale"`)
  - `databases`, `registers` (`Array<{ label?: string, count: number }>`)
  - `duplicates`, `automation`, `removedOther`, `screened`, `excluded`, `sought`, `notRetrieved`, `assessed`, `studies`, `reports` (`integer >= 0`)
  - `exclusionReasons` (`Array<{ label: string, count: number }>`)
  - `title` (`string`)

## 2. `generate_consort_flowchart`

- **REST:** `POST https://scidrawai.com/api/public/consort?format=json|svg`
- **Key fields:**
  - `useWorkedExample` (`boolean`)
  - `design` (`"parallel" | "crossover" | "cluster" | "noninferiority"`)
  - `edition` (`"2025" | "2010"`)
  - `palette` (`"color" | "grayscale"`)
  - `assessed`, `randomised` (`integer >= 0`)
  - `excluded` (`{ total?: number, reasons?: Array<{ label: string, count: number }> }`)
  - `arms` (`Array<{ name: string, allocated?, received?, notReceived?, lost?, discontinued?, analysed?, excludedAnalysis?, perProtocol? }>`, 2–4 arms)
  - `title` (`string`)

## 3. `lookup_graphical_abstract_spec`

- **REST (GET):** `GET https://scidrawai.com/api/public/graphical-abstract-specs?specId=<id>&query=<kw>`
- **REST (POST):** `POST https://scidrawai.com/api/public/graphical-abstract-specs`
- **Key fields:**
  - `specId` (`"elsevier" | "mdpi" | "ieee" | "acs" | "rsc-advances" | "cell" | "wiley" | "springer-nature" | "taylor-francis" | "frontiers"`)
  - `query` (`string`)
  - `checkImage` (`{ widthPx: number, heightPx: number, dpi?: number, format?: "png" | "jpeg" | "tiff" | "gif" | "webp" | "bmp" | "unknown" }`)

## 4. `generate_well_plate_map`

- **REST:** `POST https://scidrawai.com/api/public/well-plate?format=json|svg|csv`
- **Key fields:**
  - `format` (`24 | 48 | 96 | 384`, default `96`)
  - `title` (`string`)
  - `palette` (`"okabe-ito" | "viridis" | "grayscale"`)
  - `groups` (`Array<{ id: string, name: string, short?: string, color?: "#rrggbb" }>`)
  - `assignments` (`Array<{ groupId: string, wells?: string[], rows?: number[], columns?: number[], range?: [string, string] }>`)

## 5. `calculate_poster_spec`

- **REST (GET):** `GET https://scidrawai.com/api/public/poster-spec?preset=48x36&orientation=landscape&width=...&height=...&unit=in`
- **REST (POST):** `POST https://scidrawai.com/api/public/poster-spec`
- **Key fields:**
  - `preset` (`"48x36" | "36x48" | "a0" | "a1"`)
  - `orientation` (`"portrait" | "landscape"`)
  - `width`, `height` (`number > 0`)
  - `unit` (`"in" | "cm" | "mm" | "ft"`)
  - `includeReferenceTable` (`boolean`)
