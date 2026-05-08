# Install — Org Member Quickstart

## 1. Clone

```bash
git clone <org-repo-url> ~/Code/contact-discovery-agent
```

(or wherever you keep your dev repos)

## 2. Symlink into Claude Code's skills directory

```bash
ln -sfn ~/Code/contact-discovery-agent ~/.claude/skills/contact-discovery-agent
```

Restart Claude Code. The skill should appear as `contact-discovery-agent` in your skills list.

## 3. Connect Rube/Composio

Add `https://rube.app/mcp` as an MCP server in Claude Code if you haven't already, then ensure these toolkits are ACTIVE on your Rube workspace:

- `hunter` (Hunter.io API)
- `googlesheets` (Google Sheets API)

In Claude Code:

```
ask claude: connect hunter and googlesheets via rube
```

Claude will run `RUBE_MANAGE_CONNECTIONS` and return auth links if needed.

## 4. Create your campaign config

```bash
cp campaign-config.template.yaml campaign-config.yaml
```

Edit `campaign-config.yaml` and fill in:

- `campaign.client_name` / `campaign_name` / `segment`
- `targeting.country` / `industries[]` / `persona`
- `output.spreadsheet_id` — the Google Sheet ID where rows should land
- `run.target_lead_count` — usually 20–50

The template has comments next to every field explaining what it does.

## 5. Make sure your sheet is ready

The skill writes to the columns defined in [`config/column-schema.yaml`](config/column-schema.yaml) (51 columns). Either:

- **Use a fresh sheet** — the `sheet-writer` agent will write headers on first run, OR
- **Use an existing sheet** — make sure row 1 matches the schema headers exactly. The skill refuses to write on header drift to prevent column misalignment.

Ensure your Composio Google account has Editor access to the sheet.

## 6. Run

In Claude Code, in any working directory:

```
run contact discovery
```

or invoke directly:

```
/contact-discovery-agent
```

The orchestrator sources companies → finds contacts via Hunter → shows preview → waits for your approval → appends to sheet.

## Multi-Campaign Tip

To run different campaigns from the same machine, keep multiple config files outside the skill directory:

```bash
~/configs/contact-discovery/
├── hades-fortinet-nl.yaml
├── hades-fortinet-it.yaml
└── acme-saas-us.yaml
```

Then either symlink the active one:

```bash
ln -sfn ~/configs/contact-discovery/hades-fortinet-nl.yaml \
        ~/.claude/skills/contact-discovery-agent/campaign-config.yaml
```

…or tell Claude which config to load:

```
run discovery with config ~/configs/contact-discovery/hades-fortinet-it.yaml
```

## Troubleshooting

See [README.md § Troubleshooting](README.md#troubleshooting).
