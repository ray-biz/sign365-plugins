# Sign365 proposal MCP behavior

The connected Sign365 MCP server's tool schemas and responses are
authoritative if this reference differs; availability depends on the
connected server.

## Tools

### `get_account_context`

Read-only. Call before a persisted generation. It should return the connected
user and organisation, proposal defaults, role/capabilities, plan, allowance
used/limit/remaining, and a safe billing URL. Workflow defaults are `expiryDays`,
`maxExpiryDays`, `otpRequired`, `senderSignatureRequired`, and optional
`timezone` (IANA name used to resolve date-only or relative expiry when the
user has not stated a timezone). Capability fields
are `canCreateProposal`, `canListOrganisationProposals`, `canSendProposal`, and
`canDelegateSenderSigning`. Allowance `used` counts MCP-generated proposals
that have been sent (through MCP or the Portal), not drafts. `limit` and
`remaining` are both null for an unbounded allowance; do not display it as
zero. `billing.requestFormAllowance`, when present, has the same shape but
counts request forms rendered (see the `sign365-request-form` skill); it is
not a proposal allowance. An optional `resetsAt` is reserved for periodic allowances; when it is
absent the allowance does not reset. Do not infer allowance from plan names or
assume a fixed trial size.

### `create_proposal_draft`

Write, not metered. It accepts the request envelope described in
`proposal-document-v1.md`, renders the unsigned proposal, and atomically
persists the draft. Drafting does not consume a generation and succeeds even
when `remaining=0`; the generation is counted when the proposal is first sent.
Draft creation is rate limited per user per hour (`rate_limited`); idempotent
replays are not limited. It never sends email.

Use one stable idempotency key per logical creation. Reuse the same key only to
resolve an ambiguous result for the same exact payload; never reuse it for a
different proposal.

Supply exactly one document source: `document` (ProposalDocumentV1), or
`request_form_id` for an unexpired form from `render_request_form`, which
becomes the whole proposal document. A form's `signatures.recipient` is
required, and `signatures.sender` must be present exactly when
`sender_signature_required` is true, with `includeName` and `includeDate`
false. A mismatch returns `validation_failed` with JSON-pointer `problems`;
revise the form (render with `revises_form_id`, which does not use a request
form generation) rather than changing the user's sender-signing choice. Form-based proposals report `source="generated"` and
support delegated sender signing.

Expected safe result fields include:

- proposal ID and status;
- proposal and recipient summary;
- Portal preview URL;
- current allowance used/limit/remaining (unchanged by drafting); and
- next action, including a sender-signing Portal URL when needed.

### `get_proposal`

Read-only. Retrieve a safe summary and current state for a known proposal,
not document content or full audit history. Do not claim to have reviewed the
PDF from this summary alone. It must not return invitation secrets, OTPs,
signing-session tokens, or private storage locations.

Optional eligibility fields: `source` (`generated` or `uploaded`) and
`createdByCurrentUser`. Delegated signing requires `source="generated"` and
`createdByCurrentUser=true`. When either field is absent, do not assume a value;
rely on the Backend's response: `forbidden` for a non-creator and
`validation_failed` for a proposal that was not generated through MCP.

### `list_proposals`

Read-only. Find recent or matching proposals in the authenticated user's
permitted scope. Do not imply organisation-wide visibility unless the account
capability confirms it. Optional inputs are `query`, `status`, `cursor`, and `limit`
(1–50, default 20); results contain `items` and nullable `nextCursor`.

### `send_proposal`

Consequential write. Call only after current-conversation confirmation of the
exact proposal and recipient, including an existing unambiguous instruction
for the unchanged proposal. Fetch current state first. Inputs are `proposal_id`,
`confirmed_proposal_name`, `confirmed_recipient_email`, and `idempotency_key`.
Use the current returned name/email exactly. It freezes an eligible proposal
and triggers the existing Sign365 invitation/outbox flow. If required sender
signing is still outstanding, expect
`action_required` with `actionUrl` and hand control to the Portal unless a
separately authorized delegated-signing workflow is requested. Return fields
include `proposal`, `deliveryStatus` (`sent`, `queued`, or `action_required`),
optional `actionUrl`, and, after delivery, `allowance`. The first delivery of an
MCP-generated proposal consumes one generation; a replay with the same key, an
`action_required` handoff, and a Portal resend do not. With no generations
left it returns `generation_limit_reached` and leaves the draft unsent; the
Portal send is blocked the same way. Sending is separate from signing and
recipient completion. This tool is not the Portal resend command.

### `get_billing_status`

Read-only. Requires `billing:read`, which is separate from the proposal
scopes. Use it for plan, subscription, renewal, and allowance questions. Return
the current plan, subscription status, proposal allowance, request form
allowance (`requestFormAllowance`, when present), and safe Portal billing URL.
If it is forbidden, fall back to the allowance in `get_account_context`.
Subscription changes remain a human Portal workflow.

### `request_agent_signing`

Requires `proposals:sign`. Requests one delegated sender-signing authorization
for an existing generated draft with `senderSignatureRequired=true`. Supply
`proposal_id`, `document_sha256` from `get_proposal`, exact
`confirmed_proposal_name`, `confirmed_recipient_email`, and `idempotency_key`.
Returns `authorizationId`, status, document hash, expiry, and `approvalUrl`.
It does not sign, send, or approve. The sender may consent explicitly in
the chat, recorded with `record_agent_signing_consent`, or review and
approve in the Portal. Reuse the same input/key after an ambiguous request
result.

### `sign_proposal_as_agent`

Requires `proposals:sign`. Supply the same proposal facts/document hash plus
`authorization_id` and a distinct signing `idempotency_key`. Requires a current
approved authorization owned by the proposal creator. The Backend
checks the full document/workflow snapshot, applies **Signed through Agent**,
seals the PDF, and atomically consumes the authorization. Returns proposal
state and `signingLabel`. Never sends or signs for a recipient.

`get_proposal` returns `documentSha256`, optional `agentSigning` state, and
`senderSigningLabel` after agent signing. Authorization states are `pending`,
`approved`, `consumed`, `revoked`, `expired`, and `invalidated`. Fetch current
state after returning from the Portal; do not treat an idempotent request
replay as current approval state.

### `record_agent_signing_consent`

Requires `proposals:sign`. Records an explicit user signing instruction given
in the chat. Supply the exact proposal ID/name,
recipient email, `document_sha256`, `authorization_id`, a distinct stable
`idempotency_key`, `consent_accepted=true`,
`consent_version="proposal-agent-signing-v1"`, and the relevant verbatim
`user_statement` (1–1000 characters). The statement must have been given after
the user was told the PDF will show **Signed through Agent** on their behalf;
an instruction given before that disclosure is not recordable consent. It approves the pending one-document
authorization without signing or sending. Returns the authorization with
`consentSource="agent_chat"`. Portal approvals have `consentSource="portal"`.
The source describes how consent reached the Backend; chat statements are
reported by the authenticated agent and are not independently verified chat
transcripts. Never fabricate or substitute a user statement.

## Structured errors

Handle stable error codes instead of matching prose:

| Code | Behavior |
| --- | --- |
| `authentication_required` | Ask the user to connect or reconnect Sign365. |
| `forbidden` | Explain that the current account lacks the required role or capability. |
| `validation_failed` | From create: ask only for the rejected or missing fields. From a signing tool: the proposal is ineligible (for example not generated through MCP); explain and hand off to the Portal. |
| `render_failed` | The generated PDF failed document validation. Revise the document content; do not replay it unchanged. |
| `generation_limit_reached` | From `send_proposal`: stop; no generations remain on the current plan and the draft stays unsent. Show the returned upgrade URL; do not suggest sending from the Portal. |
| `idempotency_conflict` | The key was already used with different details. Stop; never retry changed data under that key. If the change is intended, it is a new operation with a new key and fresh authorization. |
| `state_conflict` | Fetch the proposal and explain its current state. |
| `confirmation_mismatch` | Fetch current facts and obtain authorization for changed material facts before retrying. |
| `proposal_not_found` | Explain that the proposal is unavailable in the permitted scope; do not broaden access. |
| `request_form_not_found` | The `request_form_id` is not available to this user; do not guess another ID. |
| `request_form_expired` | The form's retention period ended; render the specification again and use the new ID. A render that is not a revision uses a request form generation. |
| `form_generation_limit_reached` | From `render_request_form`: no request form generations remain, so no new form was created. Do not retry. Show the returned upgrade URL; an existing form can still be revised or used in a proposal. |
| `rate_limited`, `backend_http_429` | Too many drafts or forms in the last hour. Respect the returned retry guidance; do not create a new idempotency key. |
| `internal_error`, `backend_timeout`, `backend_unavailable`, `backend_invalid_response`, `upstream_unavailable`, `backend_http_5xx` | Outcome unknown. Fetch current state or replay the exact input with the same key; never use a new key. |

`action_required` is not an error code. It arrives as `deliveryStatus` in an
`ok: true` `send_proposal` result, with `actionUrl`: return that Portal handoff
URL and stop. Other `backend_http_<status>` codes below 500 are definitive
rejections; explain them without retrying.

## Response and retry rules

Tool results use `structuredContent` with `{ok: true, data: ...}` or
`{ok: false, error: {code, message, details?}}`; inspect the structured result,
not just the text summary. An `ok: true` send result can still require action.

All mutation keys must be 16–128 characters using letters, digits, `.`, `_`,
`:`, or `-`. Generate each key once as `<operation>:<random suffix>` with at
least 12 random characters; never derive it only from proposal content,
recipient, or date. Use distinct keys for creation, sending, authorization
requests, consent, and signing. Retain the exact input/key for each logical
operation. After any outcome-unknown code above, fetch current state or replay
the exact input with the same key. Do not infer that no write occurred from a
generic error message. `backend_invalid_response` after a mutation may mean
the write succeeded. If unresolved, report
uncertainty and stop; do not loop or issue a replacement mutation. A corrected
payload after a definitive validation rejection is a new operation, not a replay.

Do not report success unless a tool returned a successful persisted result.

