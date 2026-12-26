# StartupPerks plugin for Claude

Find the startup credits and perks a company qualifies for, from [StartupPerks](https://startupperks.co)' catalog of more than 3,200 startup programs: cloud and AI credits (AWS Activate, Google for Startups, Microsoft for Startups, NVIDIA Inception), AI API and GPU credits, banking and card perks, developer tools, SaaS, marketing, finance, security, legal and HR. Every value and eligibility rule comes from the provider's own official page, with the date it was last read.

## What it adds

- **A skill, `startup-perks`**, that tells Claude to look programs up in the catalog when you ask what your startup can get, whether a company has a startup program, or how two programs compare, instead of answering from memory.
- **The StartupPerks MCP server** (`https://startupperks.co/mcp?client=claude-connector`), with read-only tools:
  - `check_software_already_paid`: check which startup programs still take a company that already pays for software, what yearly billing saves, and where an accounting firm gets partner pricing (for founders, accountants, bookkeepers and fractional CFOs).
  - `when_credits_run_out`: calculate when existing credits or free plans expire or run out, what the bill becomes after, and what to do before.
  - `find_startup_perks`: rank the programs one startup qualifies for, from its stage, funding, amount raised, company age, region and needs.
  - `build_startup_credit_stack`: build an ordered Year-1 claim queue and stage/entity credit playbook (US C-Corp, bootstrapped, non-US founder, AI/GPU, SaaS MVP, Q1 renewals).
  - `extend_startup_credit_runway`: calculate Year-1 runway dollars saved and extra software runway months from team size and monthly burn.
  - `calculate_startup_burn_credits`: estimate 2027 annual software burn, Year-1 savings and a 5-track claim plan (banking, cloud credits, email & CRM, e-sign, spend & travel).
  - `compare_startup_banking`: compare startup business bank accounts and corporate cards side by side for US and international founders.
  - `search_startup_perks`: search 3,200+ programs by provider, program or topic (cloud, AI/GPU, banking, e-signatures, PDF editors, accounting, incorporation, CRM, payroll).
  - `get_startup_perk`: one program's full terms, eligibility, claim guide, head-to-head comparisons and open alternatives.

No account or API key is needed.

## What it sends and fetches

The plugin runs nothing on your machine. When Claude uses a tool, it sends that tool's request (for example a stage, a funding type, a region and the kinds of products you need) to `https://startupperks.co/mcp` and receives the matching programs. StartupPerks does not store your prompt or conversation; it records each call as a count (the tool's name, the kind of app that called it, the time and the country of the request). Answers carry no referral or affiliate links and are ranked on stated value and eligibility only. Details are in section 7 of the [privacy policy](https://startupperks.co/legal/privacy).

## Setup

Install the plugin from Claude's directory, or in Claude Code:

```
/plugin install startupperks --marketplace founden-bot/startupperks-claude-plugin
```
 To use only the server, add `https://startupperks.co/mcp?client=claude-connector` as a custom connector. Setup for other clients is on [startupperks.co/mcp-server](https://startupperks.co/mcp-server).

## Open Q1 2027 Benchmarks, Feeds & Embeddable Collections

- **Open GitHub Benchmarks (CC BY 4.0 Markdown, CSV & JSON):** https://github.com/founden-bot/q1-2027-startup-credits-benchmarks
- **Zero-Signup Embeddable 2027 Cohort Collections:** https://startupperks.co/collections
- **Q1 2027 Collections JSON & Markdown Feed:** https://startupperks.co/api/feeds/q1-2027-collections
- **Q1 2027 Stack Savings & Renewal Calculator Feed:** https://startupperks.co/api/feeds/q1-2027-stacks
- **Full Open Dataset & LLM Index:** https://startupperks.co/data | https://startupperks.co/llms.txt

## Support

hello@startupperks.co

## License

The plugin's files are MIT licensed (see LICENSE). The catalog data is licensed CC BY 4.0.
