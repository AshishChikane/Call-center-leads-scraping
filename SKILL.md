---
name: contact-discovery-agent
description: "Multi-agent Contact Discovery (CD) crew. Given a region + industry + persona brief, sources target companies, finds matching IT decision-makers via Hunter.io, enriches each contact with firmographics + citation links, and appends audit-ready rows to a Google Sheet matching the Hades/TMP-Fortinet QA layout. Powered by Rube MCP (Composio)."
risk: high
source: personal
date_added: "2026-05-08"
---

# Contact Discovery Agent

Multi-agent CD crew that produces audit-ready lead rows for B2B campaigns. Given a campaign brief (country + segment + persona + company filters), it sources target companies, finds matching contacts on each, enriches with firmographics + citation links, and writes rows to a Google Sheet in the **exact column order** of your Pune QA team's audit template.

**You are the orchestrator.** Read the user's request, load `campaign-config.yaml`, dispatch specialist subagents, present results, and report back. The specialists do the actual work.

## Prerequisites

Before any workflow, verify:

1. **Rube MCP is connected** — `RUBE_SEARCH_TOOLS` responds. If not, tell the user to add `https://rube.app/mcp` as an MCP server.
2. **Required Composio toolkits ACTIVE** — call `RUBE_MANAGE_CONNECTIONS` for each:
   - `hunter` (contact email + title discovery)
   - `googlesheets` (output)
3. **`campaign-config.yaml`** exists in the skill directory or working directory. If missing, copy from `campaign-config.template.yaml` and ask user to fill it before proceeding. Never invent client/campaign/segment values.
4. **Hunter credits available** — `HUNTER_ACCOUNT_INFORMATION` returns `searches.available > guardrails.hunter_credit_floor`. If below floor, stop and tell the user.
5. **Target sheet reachable** — `GOOGLESHEETS_GET_SPREADSHEET_INFO` on the configured `output.spreadsheet_id` succeeds. If 403/404, return the error and stop.

If any prerequisite fails, **stop and tell the user** — do not improvise.

## The Agent Crew (v1)

This skill orchestrates three specialist subagents. Each is defined in `agents/*.md` and invoked via the `Agent` tool with `subagent_type` matching the file basename. v2 will add `enricher` (deeper firmographics + citation harvest) and `email-verifier` (DeBounce/Hunter verification).

| Agent | Invoke when | Output |
|---|---|---|
| `company-sourcer` | Need a fresh target-company list for a country+industry | List of `{company, domain, hq_address, city, state, zip, phone, employees, revenue, industry, linkedin_company_url}` with citation links |
| `persona-finder` | Have a company list, need contacts matching the persona | Per-company contact list with `{first, last, title, email, linkedin, direct_phone, salutation}` |
| `sheet-writer` | Have finalized rows, need them appended to the audit sheet | Rows appended in `column-schema.yaml` order; returns the appended row range |

## The Core Workflow — Discovery Run

**When to use**: User says "run discovery", "find leads for `<country>`", "discover contacts", "/contact-discovery-agent", or invokes the skill directly.

**Sequence** (orchestrator runs this):

1. **Load configs** — read `campaign-config.yaml`, `config/column-schema.yaml`, `config/personas.yaml`. Resolve `targeting.persona` → full persona block.
2. **Pre-flight** — run prerequisite checks (above). Bail with a clear message if any fails.
3. **Dedupe set** — read existing `Email` and `Domain` columns from the target sheet (`GOOGLESHEETS_BATCH_GET` on `<sheet>!L:L,AV:AV`) so subagents can skip duplicates. Pass this set to `persona-finder`.
4. **Source companies** — invoke `company-sourcer` with `targeting` block and `run.max_companies_to_source`. It returns up to N companies via Google web search + scraping, with all firmographic fields populated and citation links collected.
5. **Find contacts** — for each sourced company, invoke `persona-finder` **in parallel** (capped at `guardrails.max_parallel_agents`) with the persona block, dedupe set, and `run.max_contacts_per_company` cap. Each returns 0–N contacts.
6. **Assemble rows** — for each contact, build a row in the exact order of `config/column-schema.yaml`:
   - `auto` columns: `Date` = today (m/d/yy)
   - `campaign_config` columns: from `campaign-config.yaml`
   - `company_sourcer` columns: from step 4
   - `persona_finder` columns: from step 5
   - `blank` columns: empty string `""`
   - `email_verifier` columns: empty string `""` (v1) — `Status` defaults to `"Valid"` since Hunter only returns deliverable emails on a verified domain
7. **Trim to target** — drop rows beyond `run.target_lead_count` (prefer companies with more contacts found, then highest-revenue companies).
8. **Show preview** — present a concise summary table to the user (Company, Contact, Title, Email, Status). DO NOT print the full row payload — too noisy.
9. **Wait for approval** — accept "append all", "skip rows X,Y", "redo company Z", or per-row revise instructions. **Never auto-append without approval.**
10. **Append** — invoke `sheet-writer` with the approved row payload. It uses `GOOGLESHEETS_SPREADSHEETS_VALUES_APPEND` in a single batched call.
11. **Report** — return: total rows appended, sheet range (e.g., `Sheet1!A45:AY74`), sheet URL, and any rows skipped (with reason).

**Critical**: Step 5 MUST run subagents in parallel using a single message with multiple `Agent` tool calls. Sequential = 10× slower. Cap at `guardrails.max_parallel_agents`.

## Orchestration Rules

**Always follow these:**

- **Never write to the sheet without user approval.** v1 always shows the preview and waits.
- **Never invent data.** If `company-sourcer` can't find a phone number, leave it `""` — never fabricate. Same for emails: only Hunter-discovered emails go in. No guessed `firstname@company.com` patterns.
- **Citation links matter.** The audit sheet rows reference Google search snippets backing every firmographic claim. `company-sourcer` MUST capture these — they're how Pune QA verifies the data.
- **Respect the column schema exactly.** `Secondary reason` is lowercase 'r' in the source sheet. Match every column header character-for-character.
- **Dedupe before write.** A row with an email already in the sheet is silently dropped (logged in the report).
- **One source of campaign identity.** Only `campaign-config.yaml` defines client/campaign/segment/country. Never improvise these into a row.
- **Hunter credit awareness.** Each `HUNTER_DOMAIN_SEARCH` call costs 1 search credit. Bail early if `searches.available` drops below the floor mid-run.

## Quick Reference

| Want to... | Say to the user-facing assistant | Behind the scenes |
|---|---|---|
| Run a discovery batch | "run discovery" / "find IT managers in Italy" | Core workflow |
| Just find companies (no contacts) | "source companies for `<country>`" | Invoke `company-sourcer` only |
| Just find contacts at known company | "find IT managers at boskalis.com" | Invoke `persona-finder` directly with one company |
| Switch to a saved persona | "use the security_director persona" | Edit `targeting.persona` in `campaign-config.yaml` |
| Change the target sheet | "write to a different sheet" | Edit `output.spreadsheet_id` |

## When NOT to Use This Skill

- **Outbound email sending** — this skill stops at sheet append. For pitching, use `ai-sales-generator` or `newgen-studios-pitch-agent`.
- **Single ad-hoc lookup** — for one company / one contact, use Hunter directly via Rube. The skill's overhead isn't worth it for `n < 5`.
- **Inbound qualification** — leads coming *to* you (web form, demo request) need a different flow.
- **Contact data for personal use** — this skill is for B2B contact discovery against a company's published business addresses. Don't repurpose for consumer/personal data.

## Limitations (v1)

- **No deep firmographics enrichment.** v1's `company-sourcer` does best-effort web scraping for revenue/employees. For ZoomInfo-grade data, v2 will add an `enricher` agent.
- **No email verification.** v1 trusts Hunter's domain search (which already filters obviously-broken emails). v2 will add a verifier subagent that populates `De Bounce` + `Million Verifier` columns and overrides `Status`.
- **Company sourcing is web-scraping based.** Quality varies by country/industry. For Tier-1 ABM with a fixed TAL, prefer to manually edit the sourced list before approving.
- **Hunter free/basic plans cap `HUNTER_DOMAIN_SEARCH` at 10 results per call.** Skill paginates with `offset` if `meta.results > 10`, but each page costs another credit.
- **No CRM beyond Google Sheets.** No HubSpot/Salesforce write-back yet.
