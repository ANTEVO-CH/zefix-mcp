# Zefix MCP server: the Swiss company register, SHAB and Swiss trademarks

**A remote MCP server for Zefix, the Swiss commercial register, in ChatGPT, Claude and any MCP client.** Find a Swiss company by name or UID and open its file: the register entry, the dated changes published in the SHAB gazette, the group structure and the sanctions-list checks, every line with its source and date. A second server screens a brand name across 50+ trademark registers, Swiss marks included.

Nothing to install and nothing to run: paste an address into your client.

| Server | What it reads | Address | Account |
|---|---|---|---|
| **Antevo Companies** | Zefix, SHAB, group structure, SECO / EU / OFAC / UK sanctions lists | `https://api.antevo.ch/mcp/companies/mcp` | Any Antevo account (OAuth) |
| **Antevo Trademark** | 50+ trademark registers, Swiss, EU, UK and US included; Swiss company names; .ch and .com domains | `https://trademark.antevo.ch/mcp` | None |

## Ask it

- "Find Muster AG and open its company file."
- "What has changed at that company since 1 January?"
- "How did its file look on 30 June 2025?"
- "Watch it, and tell me when its register changes."
- "Rank these names for a fintech app: Lumira, Velora, Novara."
- "How long do I have to oppose a trademark filing in Switzerland?"

## Add it

- **ChatGPT:** Trademark is in the plugin directory. For Companies, go to Settings → Plugins (turn on Developer mode under Settings → Security if needed), create a plugin, paste the address and choose OAuth.
- **Claude:** Customize → Connectors → Add custom connector, paste the address. For Companies, choose Sign in now and Register automatically.
- **Claude Code, Cursor and other clients:** add the address as a remote (Streamable HTTP) MCP server.

Step by step: <https://antevo.ch/mcp/swiss-company-register/>

## Coverage

- **Zefix:** companies in the central business name index, by name or Swiss UID, with the SHAB notices behind each change.
- **Swissreg:** in part. Trademark holds about 90,000 Swiss marks from Swissreg (IPI) and TMview. That is not the whole Swiss register, and the Swissreg part has not been updated since 26 November 2026 while Antevo moves to the IPI's official data delivery. Before you file or rely on a Swiss mark, search [swissreg.ch](https://www.swissreg.ch/).

## Before you rely on it

A company file supports a KYC file; it is not a KYC, AML, sanctions-compliance or credit check. A trademark screen is not a clearance; counsel assesses legal questions. SHAB lines are not official publications: the authoritative text is on shab.ch.

Antevo is independent: it is not run by or affiliated with the Federal Office of Justice, which runs Zefix, or with the Swiss Federal Institute of Intellectual Property (IPI).

## More

- All of Antevo's MCP servers: [ANTEVO-CH/antevo-mcp](https://github.com/ANTEVO-CH/antevo-mcp)
- Official MCP registry: `ch.antevo/companies`, `ch.antevo/trademark`
- Developer reference (credits, rate limits, errors): <https://antevo.ch/mcp/developers/>
