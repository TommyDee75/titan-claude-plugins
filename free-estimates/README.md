# Free Estimates X Contractor Scale Up

Your pocket contractor for Claude: rough estimates, material takeoffs, scopes of work, proposals, budgets, schedules, change orders, bid comparisons, draw schedules and margin checks, from Titan Impact Group and Contractor Scale Up.

| | |
| --- | --- |
| Display name | Free Estimates X Contractor Scale Up |
| Plugin id | `free-estimates` |
| Version | 1.0.1 |
| Publisher | Titan Impact Group |
| How-to guide | https://eli-10.com/toolbox/ |
| Support | info@titanimpactgroup.com |
| Privacy policy | https://eli-10.com/privacy/ |
| Terms of service | https://eli-10.com/terms/ |

## What's inside

- **Connector:** `free-estimates-x-contractor-scale-up` → `https://mcp.titanimpactgroup.com/free-estimates/mcp` (Streamable HTTP). Sign-in is OAuth through Titan Impact Group: an emailed one-time code or Google, no passwords. The server supports dynamic client registration, so no client ID is stored in this plugin.
- **Tools. Calculations run on your own figures and the inputs aren't stored; only what members choose to save (Brand Kit, saved takeoffs) is kept, as described under Data.** Results show as visual dashboards in apps that support them:
  - `get_account_status` (free): signed-in email, plan, and free estimates left this month
  - `rough_estimate` (free: 5 estimates a month; members: unlimited): materials cost × total-project multipliers → low / base / high planning budgets. Defaults 3.0 / 3.75 / 4.5; users can set their own.
  - `material_takeoff` (members): send plans, blueprints, drawings or dimensions; Claude reads them and the tool turns walls, openings, floors, ceilings, roof and concrete into quantities by trade using listed building-code rules (or takes hand-entered line items)
  - `save_takeoff`, `list_takeoffs`, `get_takeoff`, `delete_takeoff` (members): saved takeoffs with versions
  - **Document Creator** (members): `create_letterhead`, `create_contract` (Arizona A.R.S. 32-1158 items built in), `create_change_order`, `create_proposal`, `create_invoice` (invoice or draw request), `create_lien_waiver` (Arizona statutory forms)
  - `open_brand_kit`, `save_brand_kit` (members): logo, colors, company and license details used on every document
  - `request_free_estimates_help` (when available): sends the user's request to the Contractor Scale Up team, only with their consent
- **What the tools can send, change or delete (in plain words):**
  - **Sends:** `request_free_estimates_help` sends the user's name, email, optional phone number and message to Titan Impact Group's CRM (HighLevel) so the Contractor Scale Up team can follow up. Claude asks the user first and it sends only with their consent. No other tool sends, emails, posts or publishes anything.
  - **Deletes:** `delete_takeoff` permanently deletes one of the member's own saved takeoff projects, with all its versions, only when the user asks.
  - **Changes saved data:** `save_takeoff` and `save_brand_kit` create or update the member's own saved takeoffs and Brand Kit.
  - **Never:** no tool pays, moves money, signs, submits documents to anyone, or changes anyone's access. Documents are drafts the user saves and sends themselves.
- **Skills (13):** `documents`, `rough-estimate`, `damage-assessment`, `material-takeoff`, `scope-of-work`, `client-assessment`, `proposal`, `scheduling`, `budget`, `profitability`, `change-order`, `bid-leveling`, `draw-schedule`.

## Ground rules the skills follow

1. Facts are labeled: user provided, from photos/documents, researched (with source and date), assumed, or calculated. Measurements, prices and damage are never invented.
2. Math the tools cover runs through the tools, not by hand.
3. Photos are not an inspection; safety-sensitive conditions are flagged for licensed professionals.
4. The plugin drafts and recommends. It never signs, submits, publishes or pays for anything, and the only thing it sends is a help request to the Contractor Scale Up team, when you ask for one and agree.
5. Results are planning figures, not bids, quotes, appraisals, inspections, or legal, tax or engineering advice.

## Free and Member

Free: 5 Rough Estimates a month for anyone who signs in. Members: unlimited Rough Estimates, Material Takeoff from plans with saved versions, the Document Creator and the Brand Kit. Become a member at https://eli-10.com/free-estimates/ (use the same email you sign in with).

## Data

Signing in gives Titan Impact Group your email (and name with Google), which is checked against membership records. Calculator inputs are used only to compute the answer and aren't stored. For the free monthly allowance, the server records only that an estimate was used and when. Members' Brand Kit (logo and company details) and saved takeoffs are stored privately for their account until they delete them. If you ask for help from the team, your name, email, optional phone and message go to Titan Impact Group's CRM. See the privacy policy for details.

© 2026 Titan Impact Group. All rights reserved.

## Install in Claude Code

```
/plugin install free-estimates --marketplace TommyDee75/titan-claude-plugins
```
