# Deal Hunter X LandShark

Real estate underwriting calculators and deal skills from Titan Impact Group.

| | |
| --- | --- |
| Display name | Deal Hunter X LandShark (also known as Deal Hunter by LandShark) |
| Plugin id | `deal-hunter` |
| Version | 1.0.6 |
| Publisher | Titan Impact Group |
| Membership / upgrade | https://landshark-dealhunter.com/ |
| Support | info@titanimpactgroup.com |
| Privacy policy | https://www.eli-10.com/privacy/ |
| Terms of service | https://www.eli-10.com/terms/ |
| Icon | `assets/icon.png` (512 × 512) |

## What's inside

- **Connector:** `deal-hunter-x-landshark` → `https://mcp.titanimpactgroup.com/deal-hunter/mcp` (Streamable HTTP). Sign-in is OAuth; the server advertises its authorization endpoints and supports dynamic client registration, so no client ID is stored in this plugin. You'll be asked to sign in the first time a tool is used.
- **Tools:** account status, Run This Deal (free accounts: 5 deals a month; members unlimited), six calculators, deal report dashboard, Deep Dive area feasibility study, knowledge search, LandShark help requests, and saved deals for members. Several tools show dashboards in the chat (MCP Apps).
- **Skills (11):** `instructions` (core rules + routing), `deal-analysis`, `strategy-underwriting`, `funding-capital`, `diligence-investigation`, `deal-hunting`, `negotiation-acquisition`, `land-development`, `deal-documents`, `portfolio-growth`, `transaction-execution`.
- **Knowledge:** the Run This Deal framework, the Deep Dive framework and the Knowledge & Actions Master live on the server (`run_this_deal`, `deep_dive_this_deal`, `search_deal_hunter_knowledge`), not in the plugin.

## Ground rules the skills follow

1. Numbers come from the user — Deal Hunter never estimates NOI, rents, comps, ARV, costs or rates; it asks.
2. Math runs through the calculators, not by hand.
3. Free users who hit a member-only calculator get a friendly explanation, a nudge to check `get_account_status`, and the link to join or upgrade at https://landshark-dealhunter.com/.
4. Disclaimer: arithmetic on user-supplied numbers only; not investment, legal or tax advice.

## Install for testing

- **Claude Code:** `claude --plugin-dir /path/to/deal-hunter`, then run `/mcp` to sign in to `deal-hunter-x-landshark`.
- **Claude app:** upload `deal-hunter.plugin` (or the zip) where your organization allows custom plugins.

## Install in Claude Code

```
/plugin install deal-hunter --marketplace TommyDee75/titan-claude-plugins
```
