# OboeLib MCP Server

Stateless, zero-authentication **Model Context Protocol (MCP)** server (`streamable-http` at `https://oboelib.com/api/mcp`) backed by deterministic French Conservatoire (*Système 6 bis*) oboe fingering tables, orchestral trill lever mappings, and millimeter-level reed scrape specifications. All 4 tools are public, free, and annotated `readOnlyHint: true` with no API keys required.

## Available MCP Tools (4 Read-Only Tools)

| Tool Name | Purpose & Domain Logic | Key Input Parameters | Safety |
| :--- | :--- | :--- | :---: |
| `lookup_oboe_fingering` | Look up 36 chromatic French Conservatoire fingerings (`Bb3–A6`), half-hole states (`Db5/D5/Eb5`), Left-F vs. Forked-F alternates, and 1st/2nd/3rd octave key switches. | `note`* (string) | `readOnly` |
| `check_oboe_f_fingering_choice` | Determine whether to finger Regular F, Left-Hand F, or Forked F given the preceding and following notes so fingers never slide across keys. | `previousNote`* (string), `nextNote`* (string) | `readOnly` |
| `diagnose_oboe_reed_response` | Diagnose sharp/flat `440 Hz / 442 Hz` pitch, hard attacks, or collapsed openings across North American long-scrape (`10.5 mm`) and European short-scrape (`6.8 mm`) oboe reeds. | `issue`* (string) | `readOnly` |
| `lookup_conservatory_oboe_trills` | Look up dedicated Conservatoire trill keys (`Tr1`, `Tr2`, upper-joint Side `Bb`, articulated `RH 1`, pinky `Eb/G#`) and anchor grips. | `trill`* (string) | `readOnly` |

## Live JSON-RPC 2.0 Verification Sample

Request (`POST https://oboelib.com/api/mcp`):

```bash
curl -s -X POST https://oboelib.com/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"lookup_oboe_fingering","arguments":{"note":"F4"}}}'
```

## Quick Client Setup (Claude Desktop / Cursor / Windsurf / CLI)

```json
{
  "mcpServers": {
    "oboelib": {
      "type": "streamable-http",
      "url": "https://oboelib.com/api/mcp"
    }
  }
}
```

Or run directly from any terminal via the official zero-dependency npm CLI:

```bash
npx oboelib-cli tools
npx oboelib-cli demo
```

## Technical Documentation & Engineering Notes

- **GitBook Technical Reference (4-Part Manual):** [OboeLib Technical Reference](https://abigaildavised.gitbook.io/oboelib-reference/) — full 36-note chromatic register mechanics (`Bb3–A6`), 8 orchestral trill lever specifications, and American vs. European reed micrometer tables.
- **TypeScript Architecture Note:** [Encoding 36 French Conservatoire Oboe Fingerings, Trill Linkages, and Acoustic Registers in Strict TypeScript](https://dev.to/abigaildavised/encoding-36-french-conservatoire-oboe-fingerings-trill-linkages-and-acoustic-registers-in-strict-3l0d) — how the static TypeScript schema powers SVG keywork rendering, SSR plain-text tables, and this MCP endpoint.

## Official Web Tools & Reference Modules

- **[OboeLib Home](https://oboelib.com)** — Free French Conservatoire oboe digital workbench
- **[Interactive Oboe Fingering Chart (Bb3–A6)](https://oboelib.com/fingering)** — Full 36-semitone keywork visualizer & acoustic matrix
- **[Oboe Trill Chart](https://oboelib.com/trill-chart)** — Semitone and whole-tone Conservatoire trill levers & anchor grips
- **[American Long Scrape vs. European Short Scrape](https://oboelib.com/schools/american-vs-european)** — Morphological and micrometer reed comparison
- **[Oboe Reed Doctor & 5-Zone Clinic](https://oboelib.com/reed-doctor)** — Tip, heart, spine, back, and staple diagnostics
- **[Printable A4 Fingering Poster](https://oboelib.com/chart/print)** — Vector 300-DPI sheet for rehearsal stands

## License

MIT License — maintained by **[OboeLib](https://oboelib.com)**.
