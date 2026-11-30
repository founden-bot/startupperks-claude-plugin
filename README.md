# StartupPerks plugin for Claude

Find the startup credits and perks a company qualifies for, from [StartupPerks](https://startupperks.co)' catalog of more than 3,000 startup programs: cloud and AI credits (AWS Activate, Google for Startups, Microsoft for Startups, NVIDIA Inception), AI API and GPU credits, banking and card perks, developer tools, SaaS, marketing, finance, security, legal and HR. Every value and eligibility rule comes from the provider's own official page, with the date it was last read.

## What it adds

- **A skill, `startup-perks`**, that tells Claude to look programs up in the catalog when you ask what your startup can get, whether a company has a startup program, or how two programs compare, instead of answering from memory.
- **The StartupPerks MCP server** (`https://startupperks.co/mcp?client=claude-connector`), with three read-only tools:
  - `find_startup_perks`: rank the programs one startup qualifies for, from its stage, funding, amount raised, company age, region and needs.
  - `search_startup_perks`: search by provider, program or topic.
  - `get_startup_perk`: one program's full terms, eligibility, how to apply and alternatives.

No account or API key is needed.

## What it sends and fetches

The plugin runs nothing on your machine. When Claude uses a tool, it sends that tool's request (for example a stage, a funding type, a region and the kinds of products you need) to `https://startupperks.co/mcp` and receives the matching programs. StartupPerks does not store your prompt or conversation; it records each call as a count (the tool's name, the kind of app that called it, the time and the country of the request). Answers carry no referral or affiliate links and are ranked on stated value and eligibility only. Details are in section 7 of the [privacy policy](https://startupperks.co/legal/privacy).

## Setup

Install the plugin from Claude's directory, or in Claude Code:

```
/plugin install startupperks --marketplace founden-bot/startupperks-claude-plugin
```
 To use only the server, add `https://startupperks.co/mcp?client=claude-connector` as a custom connector. Setup for other clients is on [startupperks.co/mcp-server](https://startupperks.co/mcp-server).

## Support

hello@startupperks.co

## License

The plugin's files are MIT licensed (see LICENSE). The catalog data is licensed CC BY 4.0.
