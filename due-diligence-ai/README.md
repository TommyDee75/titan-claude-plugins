# Business Underwriter

Business due diligence for Claude, from Titan Impact Group: check who you are about to do business with, test the numbers behind a business, and keep what you find in a private workspace.

| | |
| --- | --- |
| Display name | Business Underwriter |
| Plugin id | `business-underwriter` |
| Version | 2.0.0 |
| Publisher | Titan Impact Group |
| How-to guide | https://eli-10.com/due-diligence-ai/ |
| Support | info@titanimpactgroup.com |
| Privacy policy | https://eli-10.com/privacy/ |
| Terms of service | https://eli-10.com/terms/ |

## What's inside

- **Connector:** Business Underwriter uses Titan Impact Group's own Due Diligence AI connector, `due-diligence-ai` → `https://mcp.titanimpactgroup.com/due-diligence-ai/mcp` (Streamable HTTP). Sign-in is OAuth through Titan Impact Group with a one-time code sent to your email; there are no passwords. The server supports dynamic client registration, so no client ID is stored in this plugin.
- **Tools (9):**
  - `get_account_status`: signed-in email, plan, and free tool uses left this month
  - `run_diligence_scan`: checks a company, nonprofit, trust or a person in a business role against the Consolidated Screening List (sanctions), SAM.gov exclusions, the HHS-OIG exclusion list, SEC EDGAR filings and, for health care, the NPI Registry, and returns red, yellow and green flags with sources and dates
  - `verify_claims`: checks claims from a resume or LinkedIn page (licenses, employers, titles, board seats, degrees); each comes back verified, partly verified, contradicted or could not be verified
  - `check_offer`: checks an investment pitch or private placement for SEC Form D filings, sanctions and exclusion listings, and common fraud warning signs in its wording
  - `build_ebitda`: works out EBITDA, adjusted EBITDA, SDE, margins, a value range and debt coverage from figures you give it, and can explain each step
  - `save_to_workspace`, `open_workspace`, `open_case`, `delete_case`: your private workspace of saved results and notes, grouped into cases
- **Skills (12):** `company-leadership-deep-dive`, `business-acquisition-underwriting`, `financial-statement-analysis`, `business-valuation`, `vendor-qualification`, `strategic-partner-assessment`, `joint-venture-diligence`, `litigation-regulatory-review`, `ownership-affiliation-mapping`, `document-contract-review`, `risk-negotiation-strategy`, `executive-diligence-report`.

## What the tools send, store and delete (in plain words)

- **Sends:** to run a check, `run_diligence_scan`, `verify_claims` and `check_offer` send only the name you enter, and a state, CIK or NPI if you give one, to public U.S. government sources: the Consolidated Screening List (trade.gov), SAM.gov, SEC EDGAR and the NPI Registry. Names are compared with the HHS-OIG exclusion list on Titan Impact Group's server, so they are not sent to HHS. `build_ebitda` and the workspace tools send nothing outside Titan Impact Group. No tool emails, posts, publishes or contacts anyone.
- **Stores:** a result is held on the server for 24 hours so you can save it by its result id. After that, only what you choose to save with `save_to_workspace` is kept, privately for your account. Free accounts can keep up to 5 saved items, deleted at month end (Arizona time); members' items stay until they delete them. For the free monthly allowance, the server records only that a tool use happened and when.
- **Deletes:** `delete_case` permanently deletes one of your own saved cases and everything in it, only when you ask.
- **Never:** no tool pays, moves money, signs, submits documents, or changes anyone's access.

## Ground rules the skills follow

1. Results are for business decisions only (partners, investors, sellers, buyers, vendors, lenders, deal counterparties). They are not consumer reports and must not be used for employment, tenant, credit or insurance decisions.
2. A person is never tied to a record on name alone; same-name records are labeled possible matches.
3. "Could not be verified" means no record turned up in the sources searched. It never means a claim is false.
4. Every finding cites its source and date, and sources that were not searched are listed.
5. Math the tools cover runs through the tools, not by hand.
6. Nothing here is legal, tax, investment or lending advice.

## Free and Member

Free: 5 tool uses a month in total, shared across `run_diligence_scan`, `verify_claims`, `check_offer` and `build_ebitda`, and up to 5 saved workspace items, cleared at month end. Member: unlimited tool uses and saved items. Membership details are at https://eli-10.com/due-diligence-ai/ (use the same email you sign in with).

## Data

Signing in gives Titan Impact Group your email address, which is checked against membership records. See the privacy policy for details. To ask for deletion of your data, email info@titanimpactgroup.com.

© 2026 Titan Impact Group. All rights reserved.
