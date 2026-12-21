# Sign365 Workflow MCP behavior

The connected Sign365 MCP server's tool schemas and responses are
authoritative if this reference differs. Tool availability depends on the
signed-in account: Workflow members see the request tools, Workflow admins
also see the definition tool, and copying a request form to a template also
needs request form access.

## Tools

| Tool | Kind | Use |
| --- | --- | --- |
| `get_workflow_context` | Read | Workspace name and type, `canCreateRequest`, `canConfigure`, and the three generation allowances. Optional capacity objects (`ongoingRequestCapacity`, and for admins `definitionCapacity` and `activeTemplateCapacity`) have `used` and `limit`. |
| `list_workflow_definitions` | Read | Active definitions by default, with `id`, `name`, `version` and `active`. `include_inactive` is for admins and adds inactive drafts with a `designerUrl`. |
| `list_workflow_templates` | Read | Active PDF templates by default, with `id`, `name` and `status`. `include_inactive` is for admins and adds `Draft` and `Inactive` templates; drafts have an `editorUrl`. |
| `list_workflow_requests` | Read | The connected user's own requests, newest first. |
| `get_workflow_request` | Read | One owned request: `status`, `stage`, `attempt`, up to 10 recent history events, `definitionReviewRequired`, `detailUrl` and, for `Draft` or `Returned`, `editorUrl`. |
| `create_workflow_request_draft` | Write | Saves a `Draft` from an active definition and template. Returns the request and its `editorUrl`. |
| `create_workflow_definition_draft` | Write, admin | Saves an inactive definition and returns its `designerUrl`. |
| `create_workflow_template_from_request_form` | Write, admin | Copies an unexpired request form the user rendered into a `Draft` template and returns its `editorUrl`. The copy stays usable after the form link expires. |

List results contain `items` and `meta` (`page`, `limit`, `totalItems`,
`totalPages`). Read the next `page` when `page` is below `totalPages`; a
partial page is not proof that a record is missing.

Request statuses are `Draft`, `InApproval`, `Returned`, `Approved` and
`Cancelled`. Report `InApproval` as "in approval" with the current `stage`.
History entries contain an event type and time only; do not infer who
approved from them.

## Generation allowances

Allowances have `used`, `limit` and `remaining`; `limit` and `remaining` are
both null when unlimited. Never show null as zero. Write results may include
`generation: { counted, allowance }`. Drafts use no generation. The Portal
counts one request generation on a request's first successful submission, one
definition generation on its first publication, and one template generation
on its first activation. Requests created manually in the Portal, replays and
resubmissions after a return use none. Workflow allowances are separate from
proposal and request form allowances.

## Errors

Results use `{ok: false, error: {code, message, details?}}`. Handle the code,
not the message.

| Code | Behavior |
| --- | --- |
| `workflow_access_required` | The account lacks Workflow access, membership or admin rights for this action. Explain which is needed and that a workspace admin grants it. Do not retry. |
| `workflow_not_found` | The record is missing or outside the user's scope. Do not guess another ID; list the records again. |
| `state_conflict` | A selected definition or template is no longer active, or the request changed. Refresh the lists, show the current choices and ask the user to choose. |
| `validation_failed` | The input was rejected, for example a missing name, an invalid definition, or a template without a PDF. Fix only the reported fields; ask the user for missing facts. |
| `workflow_ongoing_request_limit`, `workflow_definition_limit`, `workflow_active_template_limit` | Workspace capacity is full; `details.limit` gives the limit. Nothing was saved. Explain the limit and that the user can free a slot in the Portal. |
| `workflow_generation_limit_reached`, `workflow_definition_generation_limit_reached`, `workflow_template_generation_limit_reached` | The Workflow allowance is used up for that kind. The saved draft remains. Explain that submission, publication or activation waits for more allowance. |
| `workflow_definition_review_required` | The definition changed since the draft was created. Ask the user to review the current stages and approvers in the Portal before submitting. |
| `idempotency_conflict` | The key was already used with different input. Stop. A changed request is a new operation with a new key. |
| `rate_limited` | Wait and follow the returned retry guidance. |
| `internal_error`, `backend_timeout`, `backend_unavailable`, `backend_invalid_response`, `upstream_unavailable`, `backend_http_5xx` | The outcome is unknown and a draft may exist. Retry the exact input with the same key, or list current records first. Never retry with a new key. |

Other `backend_http_<status>` codes below 500 are definitive rejections.
Explain them without retrying.

## Idempotency keys

Every write needs a key of 16 to 128 characters using letters, digits, `.`,
`_`, `:` or `-`. Generate it once per intended save as
`<operation>:<random suffix>` with at least 12 random characters, for example
`wf-request:7f3k9q2m4x8b`. Use a different key for each save. The Backend
replays an exact retry for 24 hours by default. After that window, list the
existing records before saving again so a lost response does not create a
duplicate.

Report success only after a tool returns `ok: true`.
