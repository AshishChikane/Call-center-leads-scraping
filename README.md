# Contact Discovery Agent

A multi-agent skill that produces audit-ready B2B Contact Discovery (CD) leads. Given a country + segment + persona + company-filter brief, it sources target companies, finds matching IT decision-makers, enriches with firmographics + citation links, and appends rows to a Google Sheet matching the Hades/TMP-Fortinet QA template.

Pre-configured for Pune-RA / Hades / TMP-Fortinet workflow but reusable for any CD campaign.

## Quick Start

### 1. Install (already done if you can see this)

The skill lives at `~/.claude/skills/contact-discovery-agent` (symlink to this directory). Claude Code auto-discovers it.

### 2. Verify Rube/Composio connections

Both must be ACTIVE on `https://rube.app/mcp`:

- **`hunter`** — Hunter.io API (already active on this account ✅)
- **`googlesheets`** — Google Sheets API (already active on this account ✅)

If either shows inactive, ask Claude to run `RUBE_MANAGE_CONNECTIONS` to reconnect.

### 3. Edit `campaign-config.yaml`

Pre-filled for the Hades/Fortinet/Netherlands campaign with sheet ID `1OQYi8gG9szOoBI_OcVbRfQ-PMgZehwju6JHD6e0COgY`. To run a different segment (e.g. Italy), change:

```yaml
campaign:
  segment: "SD-WAN ST Tier 1 - Italy - TAL"

targeting:
  country: "Italy"
```

To switch persona (IT Manager → Security Director, etc.), change `targeting.persona` to one of the keys in [`config/personas.yaml`](config/personas.yaml).

### 4. Run

In Claude Code:

```
/contact-discovery-agent run discovery
```

or natural language:

```
find IT managers in Netherlands using contact-discovery-agent
```

The orchestrator will:
1. Source ~25 target companies (web search + scrape)
2. Find ~3 IT-Manager contacts per company via Hunter (in parallel)
3. Show a preview table of ~30 finalized rows
4. **Wait for your approval** before appending
5. Append approved rows to `Sheet1!A:AY` of the configured sheet

## File Structure

```
contact-discovery-agent/
├── SKILL.md                      # orchestrator instructions (loaded by Claude Code)
├── README.md                     # you are here
├── campaign-config.yaml          # active config (sheet ID, segment, persona, filters)
├── campaign-config.template.yaml # blank template — copy to start a new campaign
├── agents/
│   ├── company-sourcer.md        # Google web search → target companies
│   ├── persona-finder.md         # Hunter.io → contacts matching persona
│   └── sheet-writer.md           # Google Sheets append (single batched write)
└── config/
    ├── column-schema.yaml        # 51-column audit layout — DO NOT reorder
    └── personas.yaml             # IT Manager / Security Director / etc. presets
```

## API Keys

You don't need to paste API keys anywhere in this skill. **Hunter and Google Sheets are accessed via Rube/Composio** which holds the credentials on its side.

If you ever want to run without Rube (direct Hunter API calls):
1. Store the key in `~/.config/contact-discovery/.env` (NOT in this directory — keys here would leak through git/screenshots/backups)
2. The current skill doesn't read .env — you'd need to extend agents/persona-finder.md to fall back to a direct REST call

For now: keep keys in Rube. The Hunter key you sent (`fb0a...0608`) was not saved to disk.

## v1 Limitations

- **No email verification.** v1 trusts Hunter's domain-search verification. v2 will add a `email-verifier` subagent populating the `De Bounce` and `Million Verifier` columns and overriding `Status`.
- **No deep enrichment.** v1's `company-sourcer` does best-effort web scraping. ZoomInfo-grade firmographics will land in v2's `enricher` subagent.
- **Web-scraping company sourcing** has variable quality. For Tier-1 ABM with a fixed TAL list, manually trim the sourced list before approving the append.
- **Hunter free/basic plan** caps `HUNTER_DOMAIN_SEARCH` at 10 contacts per call. Skill paginates if needed but each page is a credit.

## Roadmap

- **v2: enricher agent** — ZoomInfo / LinkedIn scraping for revenue/employees with citation harvest, populates the `Revenue Size`, `Exact Employee Size`, and `*_Link` columns more reliably.
- **v2: email-verifier agent** — DeBounce primary + Hunter secondary, populates `De Bounce` / `Million Verifier` / `Status` columns.
- **v3: TAL upload mode** — accept a CSV of pre-vetted target companies, skip company-sourcer, go straight to persona-finder.
- **v3: parallel multi-segment runs** — one campaign-config can list multiple country+segment combos run in a single batch.

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `Hunter credit floor breached` | < 20 search credits | Top up Hunter plan, or lower `guardrails.hunter_credit_floor` |
| `Header drift detected` | Sheet headers don't match `column-schema.yaml` | Either fix the sheet (preferred) or update the schema. Skill refuses to write rather than misalign columns. |
| `Sheet 403 PERMISSION_DENIED` | Composio account doesn't have access to the sheet | Share the sheet with the Google account in your Composio connection |
| `meta.results=0` from Hunter on every company | Persona filters too narrow OR companies are too small for Hunter coverage | Loosen `title_keywords_include` or pick larger companies (employees > 500) |
| `No rows after filter` from company-sourcer | Industry+country combo is too narrow | Add more industries to `targeting.industries[]` or widen size bands |
