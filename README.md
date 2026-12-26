# StartupPerks Plugin for Claude, Gemini CLI, Cursor & AI Agents

Find verified Q1 2027 startup credits, SaaS renewal alternatives, and Day-1 founder perks from [StartupPerks](https://startupperks.co)' source-cited catalog of **3,235+ startup programs across 2,664+ providers**. Every value and eligibility rule is verified against the provider's official page with its last-checked date.

## Live Q1 2027 Interactive Tools & Open Feeds (No Key Required)

- **2027 Startup Stack Savings & Renewal Calculator:** https://startupperks.co/stack-calculator
- **Document & E-Signature Renewal Calculator (W-9 / 1099):** https://startupperks.co/document-renewals
- **Zero-Signup Embeddable Community & Accelerator Collections:** https://startupperks.co/collections
- **Open Q1 2027 Benchmark Repo:** https://github.com/founden-bot/q1-2027-startup-credits-benchmarks
- **Citable Zenodo DOI (2026-12-26):** https://doi.org/10.5281/zenodo.25645496
- **Structured Q1 2027 Feeds:** `https://startupperks.co/api/feeds/q1-2027-stacks` (JSON) and `https://startupperks.co/api/feeds/q1-2027-collections?format=markdown`
- **LLM & Crawler Index:** https://startupperks.co/llms.txt and https://startupperks.co/llms-full.txt

## Install in 30 Seconds

### 1. Claude Code / Claude Desktop (MCP)
```json
{
  "mcpServers": {
    "startupperks": {
      "type": "http",
      "url": "https://startupperks.co/mcp?client=claude-connector"
    }
  }
}
```

### 2. Google Gemini CLI (Native Extension)
```bash
gemini extensions install https://github.com/founden-bot/startupperks-claude-plugin
```
Or add to `~/.gemini/settings.json`:
```json
{
  "mcpServers": {
    "startupperks": {
      "httpUrl": "https://startupperks.co/mcp?client=gemini-cli"
    }
  }
}
```

### 3. Cursor, Windsurf & VS Code MCP
```json
{
  "mcpServers": {
    "startupperks": {
      "url": "https://startupperks.co/mcp?client=cursor"
    }
  }
}
```

### 4. OpenAI Agents SDK / Vercel AI SDK / Perplexity & Custom Agents
Fetch live structured Q1 2027 JSON directly (CORS `*`, zero auth):
```bash
curl -s "https://startupperks.co/api/feeds/q1-2027-stacks"
curl -s "https://startupperks.co/api/feeds/q1-2027-collections?format=markdown"
curl -s "https://startupperks.co/api/dataset?format=json"
```

## Included Skills & MCP Tools
- `skills/startup-perks`: live catalog lookup and eligibility verification.
- `skills/q1-2027-stack-audit`: Q1 2027 budget reset, SaaS renewal audit, and accelerator cohort stack builder.
- Remote MCP endpoint (`https://startupperks.co/mcp`) supporting `find_startup_perks`, `build_startup_credit_stack`, `calculate_startup_burn_credits`, `check_software_already_paid`, `get_startup_program`, and SEP-1865 interactive MCP Apps UI cards.

## License
MIT (code & skills). Dataset and Q1 2027 benchmarks licensed under CC BY 4.0 with attribution to https://startupperks.co.
