# ProposalDocumentV1

The connected Sign365 MCP server's tool schema is authoritative if this
reference differs.

Read this reference before calling `create_proposal_draft`.

## Request envelope

The draft-creation input contains proposal workflow metadata separately from
the generated document:

```json
{
  "proposal_name": "Website redesign proposal",
  "recipient": {
    "name": "Alex Client",
    "email": "alex@example.com"
  },
  "expires_at": "2026-11-30T09:00:00Z",
  "otp_required": true,
  "sender_signature_required": false,
  "document": {},
  "idempotency_key": "client-generated-stable-key"
}
```

`proposal_name` is 1–200 characters; envelope recipient names are 1–160
characters and email must be valid. Document party names are limited to 120
characters; ask for an approved shorter display name if necessary rather than
silently truncating an identity. Keep `preparedFor` consistent with the recipient;
use account identity for `preparedBy` only when relevant.

For generated proposals, optionally add `additional_signers` with `name`
and `email` for each invitee after the primary recipient, in order. Use
`page_initials` for one entry per signer who must initial. Each entry has a
`signer` (an invited email or `"sender"`) and optional `pages`. Pages are
one-based content page numbers. Omit `pages` for every content page.
For example, `"page_initials": [{"signer":"alex@example.com","pages":[1,2]}]`
requests Alex's initials on pages 1 and 2. The renderer adds the full
signature fields on separate pages. Sender initials require
`sender_signature_required: true`. These inputs apply to `document` drafts.

`expires_at` is a future RFC 3339 timestamp with an explicit offset (or `Z`).
Resolve dates and relative deadlines in the user's stated timezone, otherwise
in `defaults.timezone`; if neither is known, ask. A date-only expiry means
23:59 on that date in the resolved timezone (for example, 30 November 2026 in
`Australia/Perth` is `2026-11-30T23:59:00+08:00`). When the
user leaves expiry unspecified, `defaults.expiryDays` may supply it;
`defaults.maxExpiryDays` is a maximum, not a suggested duration. Never invent
a deadline when neither user nor account defaults supply one. Clarify a
requested deadline beyond the maximum rather than silently clamping it.
Account defaults may also supply unspecified OTP and sender-signing settings;
state the settings used, and the expiry with its timezone, in the saved-draft
report.

## Document shape

```ts
interface ProposalDocumentV1 {
  version: '1.0'
  title: string
  preparedFor: {
    name: string
    company?: string
  }
  preparedBy?: {
    name?: string
    company?: string
  }
  summary: string
  sections: Array<{
    heading: string
    paragraphs?: string[]
    bullets?: string[]
  }>
  pricing?: Array<{
    item: string
    description?: string
    quantity?: number
    unitPrice?: string
    total?: string
  }>
  timeline?: Array<{
    milestone: string
    dateOrDuration: string
  }>
  assumptions?: string[]
  terms?: string[]
  currency?: string
}
```

## Document limits

Use the current contract bounds:

- `title`: 1-160 characters;
- person and company names: 1-120 characters;
- `summary`: 1-2,000 characters;
- `sections`: 1-12 entries;
- section headings: 1-120 characters;
- up to 8 paragraphs per section, 2,000 characters each;
- up to 20 bullets per section, 500 characters each;
- `pricing`: up to 30 entries;
- `timeline`: up to 20 entries;
- `assumptions` and `terms`: up to 30 entries each, 1,000 characters each; and
- `currency`: an uppercase ISO 4217 code when pricing is present.

Each section requires at least one non-empty `paragraphs` or `bullets` array.
Omit unknown optional fields and empty optional arrays; `preparedBy`, if
present, requires at least a name or company. Use only the documented fields:
unknown fields at any level are rejected.
Pricing item names are limited to 160 characters, descriptions to 500, and
`unitPrice`/`total` strings to 64. Quantity must be positive and at most
1,000,000. Timeline milestones and date/duration strings are at most 160
characters. `pricing` requires `currency`.

Use plain text only. Do not include HTML, scripts, remote images, data URLs,
embedded files, storage URLs, or markup intended to escape the renderer.

## Material-fact rules

The model may improve clarity, structure, and tone, but it must not create a
commercial or legal commitment the user did not provide. In particular:

- preserve supplied amounts and currency exactly;
- do not calculate tax, discount, totals, or exchange rates unless the inputs
  and requested calculation are explicit;
- do not convert a rough timing statement into a guaranteed completion date;
- do not add warranties, indemnities, renewal clauses, cancellation terms, or
  payment terms on the user's behalf; and
- omit optional sections when their facts are unknown.

The Sign365 renderer adds required signature fields. Do not encode signature
images, consent, OTPs, or signing tokens in this document.
