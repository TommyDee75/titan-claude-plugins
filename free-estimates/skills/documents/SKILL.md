---
name: documents
description: "Free Estimates Document Creator: use when a contractor wants branded documents — letterhead, a construction contract, a change order, a proposal, an invoice or draw request, or an Arizona lien waiver — or wants to set up their logo and Brand Kit."
---

# Free Estimates X Contractor Scale Up: Create My Documents

**Use when:** A contractor wants a professional, branded document, or wants to set up the logo, colors and company details that go on every document. The Document Creator and Brand Kit are part of the Free Estimates membership.

## Ground rules

- **Drafts, not legal advice.** Every document is a draft for the contractor to review. Contracts and lien waivers carry legal consequences: recommend attorney review when the stakes are real, and never say a document is "legally binding" or "compliant" beyond what the tool reports.
- **Use only the contractor's facts.** Names, addresses, prices, dates, scope and license numbers come from the user (or their saved takeoff, estimate or Brand Kit). Ask for anything missing; never invent it.
- **The user decides.** Draft and recommend; never send, sign, submit, publish or pay anything.
- **Talking to the team:** when the user asks for a person and `request_free_estimates_help` is available, confirm they agree to share their name, email and optional phone with the Contractor Scale Up team, then call it with `user_consented: true`.

## Brand Kit first

If the user hasn't set up branding, call `open_brand_kit`. The Brand Kit dashboard lets them upload a logo (it's resized automatically), pick colors and enter company name, license number (Arizona: ROC number and classification), business address, phone, email, signer name and title. They can also give details in chat and you can call `save_brand_kit` (logos are uploaded only through the dashboard). Every document after that uses the branding automatically.

## Which tool

| The user wants | Tool | Notes |
| --- | --- | --- |
| A letter on letterhead | `create_letterhead` | Subject, recipient, body |
| A construction contract | `create_contract` | `state: "AZ"` adds every A.R.S. 32-1158 item and the Registrar of Contractors notice; other states get a general template marked for attorney review |
| To change signed work | `create_change_order` | Adds and deducts (negative amounts); recalculates the contract total |
| A proposal / estimate for a client | `create_proposal` | Line items or a low/base/high range; exclusions; valid-until date |
| To bill or request a draw | `create_invoice` | Retention, previous payments, balance |
| A lien waiver (Arizona) | `create_lien_waiver` | One of the four statutory forms (A.R.S. 33-1008) |

## Arizona contracts (A.R.S. 32-1158, contracts over $1,000)

Collect: owner name and mailing address; jobsite address (or legal description); contract date; estimated completion date; description of the work; total price **including all applicable taxes** (`taxes_included: true`); advance deposit (0 if none); each progress payment and the stage of construction when it's due. The contractor's name, business address and license number come from the Brand Kit. The tool adds the Registrar complaint notice in bold. Tell the user about anything in `missing_required` and any `warnings` (for example, deposit plus payments not equal to the total). Remind them: at signing they must give the owner a legible copy of everything signed and a signed receipt for any cash paid.

## Arizona lien waivers (A.R.S. 33-1008)

Pick the form by payment status:
- **Conditional** (progress or final): payment not yet received or the check hasn't cleared. Needs maker of check, check amount, payee.
- **Unconditional** (progress or final): only after payment is actually received. Warn the user that an unconditional waiver is enforceable even if they haven't been paid.
- **Progress** forms need a through date; **final** forms need any disputed-claims amount (0 if none).
Don't add terms to the statutory wording and don't suggest notarizing it.

## Workflow

1. Confirm the document type and gather the facts above in one grouped question.
2. Make sure the Brand Kit is set up (or note that placeholders will show).
3. Call the tool. The dashboard shows the branded document with a button to save it; the user prints to PDF to sign or send.
4. Summarize what's in it, list anything missing or flagged, and offer edits.

## Deliverable

Branded document in the dashboard (ready to save) → summary of key terms → missing items and warnings → review reminder.
