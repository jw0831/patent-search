# patent-search

> Claude Code skill for patent search — built for IP/patent departments. Pairs with [insane-search](https://github.com/fivetaku/insane-search) and [academic-search](https://github.com/jw0831/academic-search).

Patent search is a different game from web search — CPC/IPC classification, claim analysis, family tracking, and legal status are what matter. This skill indexes the right DB for each task and includes a CPC map specialized for lithium-ion batteries and chemistry.

## What it covers

### Public APIs (free / free-registration)

| DB | Access |
|----|--------|
| **USPTO PatentsView** | `search.patentsview.org/api/v1/` (free API key) — US, 1976~ |
| **USPTO Open Data Portal** | `api.uspto.gov` + Bulk Data |
| **EPO Open Patent Services (OPS)** | `ops.epo.org/3.2/rest-services/` (OAuth, 4GB/month free) — DOCDB / INPADOC family, 100+ countries |
| **WIPO PATENTSCOPE** | Web only — PCT + national phase |
| **Google Patents** | Unofficial xhr API + `patents-public-data` BigQuery dataset |
| **The Lens** | `api.lens.org/patent/search` (free registration) — patent ↔ scholarly cross-navigation |

### Korea-specific

| Service | Access |
|---------|--------|
| **KIPRIS Plus** | `plus.kipris.or.kr/openapi/rest/` (free ServiceKey) — Korean patents / utility models |
| **특허로 (KIPO Patent Portal)** | Login required — application prosecution history |
| **국가법령정보센터 (law.go.kr)** | DRF Open API — patent law, precedents, administrative rules |

### Commercial DBs (login session via Playwright Phase 3)

WIPS ON, Keywert, Derwent Innovation, PatSnap — each with usage guidance and session-management notes. These DBs' ToS generally prohibit mass scraping; the skill documents manual-augmented workflows only.

## Battery / chemistry CPC map (included)

Pre-mapped CPC codes for common battery-industry queries — keyword-only searches drown in noise:

| Tech | CPC |
|------|-----|
| NCM cathode | H01M4/525 |
| LFP / LMFP | H01M4/58 |
| Silicon anode | H01M4/38 |
| Graphite anode | H01M4/587 |
| Solid-state (oxide) | H01M10/0562 |
| Polymer electrolyte | H01M10/0565 |
| Separator (PE/PP) | H01M50/403, H01M50/449 |
| Cell-to-Pack / Chassis | H01M50/20 |
| Recycling | H01M10/54, Y02W30 |

Plus key assignee lists (LG Energy Solution, Samsung SDI, SK On, POSCO Future M, CATL, BYD, Panasonic, Toyota, etc.) with search-string variants.

## Install

Requires Claude Code.

```bash
/plugin marketplace add https://github.com/jw0831/patent-search.git
/plugin install patent-search
```

Or drop `skills/patent-search/` into your vault's `.claude/skills/`.

## Phase 0 → Phase 3 workflow

```
Phase 0: Patent-DB public APIs (USPTO / EPO / KIPRIS / Lens / law.go.kr)
  ↓ query = CPC/IPC + keyword
Phase 0.5: Google Patents xhr — family cross-check
  ↓ commercial DB needed (WIPS, Keywert, Derwent)
Phase 3: Playwright MCP — maintain login session, operate search UI
  ↓ login fails or session drops
"commercial DB subscription required"

Sidecar (parallel):
  - The Lens for patent ↔ scholar bridge
  - DOI → academic-search for non-patent literature (NPL)
```

## Core principles

1. **Start with CPC/IPC** — keyword alone generates too much noise
2. **Track families** — one invention, many jurisdictions (Espacenet / Google Patents)
3. **Verify legal status** — granted / pending / rejected / expired
4. **Read Claim 1** — don't judge by title/abstract
5. **Cross with NPL** — patents alone miss academic prior art (pair with academic-search)
6. **Priority date, not publication date** — anchor for prior-art comparison

## File structure

```
patent-search/
├── .claude-plugin/plugin.json
├── LICENSE
├── README.md
├── README.ko.md
└── skills/patent-search/
    ├── SKILL.md
    └── references/
        ├── uspto.md                 # PatentsView + ODP + BigQuery
        ├── kipris.md                # KIPRIS Plus API + 특허로
        ├── espacenet.md             # EPO OPS (OAuth, CQL, family)
        ├── google-patents.md        # xhr API + BigQuery + The Lens
        ├── wipo.md                  # PATENTSCOPE + PCT numbers
        ├── korean-law.md            # law.go.kr DRF API + 특허심판원
        ├── korean-commercial.md     # WIPS / Keywert / Derwent / PatSnap
        └── battery-chemistry.md     # CPC/IPC map for battery + chemistry
```

## Pairs with

- [insane-search](https://github.com/fivetaku/insane-search) — automatic fallback when patent sites block access
- [academic-search](https://github.com/jw0831/academic-search) — non-patent literature (NPL) prior art

## License

MIT © 2026 jw0831

## Disclaimer

This skill describes general access paths to public and commercial patent databases. Respect each provider's terms of service. Commercial DB automation is not endorsed — documentation here assumes manually-augmented workflows.
