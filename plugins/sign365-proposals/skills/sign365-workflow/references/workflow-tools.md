# Sign365 Workflow MCP behavior

The connected Sign365 MCP server's tool schemas and responses are
authoritative if this reference differs. Tool availability depends on the
signed-in account. Workflow members see the request and preview tools, Workflow admins
also see the definition and template management tools, and copying a request form to a template also
needs request form access.

## Tools

| Tool | Kind | Use |
| --- | --- | --- |
| `get_workflow_context` | Read | Workspace name and type, `canCreateRequest`, `canConfigure`, and the three generation allowances. Optional capacity objects (`ongoingRequestCapacity`, and for admins `definitionCapacity` and `activeTemplateCapacity`) have `used` and `limit`. Ongoing requests are those in `Draft`, `InApproval` or `Returned`. |
| `list_workflow_definitions` | Read | Active definitions by default, with `id`, `name`, `version`, `active`, an optional `description`, and `stages` in order. Each stage has a `name`, an `approvalMode` (`ALL` approvers or `ANY` one) and `approvers`. Show these when the user chooses a definition or asks to see the approval workflow. `include_inactive` is for admins and adds inactive definitions with a `designerUrl`. For admins, `revisionOf` is the ID of the original definition that a personal revision belongs to. |
| `list_workflow_templates` | Read | Active PDF templates by default, with `id`, `name` and `status`. `include_inactive` is for admins and adds `Draft` and `Inactive` templates; drafts have an `editorUrl`. |
| `list_workflow_requests` | Read | The connected user's own requests, newest first. |
| `get_workflow_request` | Read | One owned request: `definitionName` and `definitionVersion`, `status`, `stage`, `attempt`, up to 10 recent history events, `definitionReviewRequired`, `detailUrl` and, for `Draft` or `Returned`, `editorUrl`. |
| `create_workflow_request_draft` | Write | Saves a `Draft` from the active definition the user chose and an active template. The definition cannot be changed afterwards through these tools. Returns the request and its `editorUrl`. |
| `create_workflow_definition_draft` | Write, admin | Saves an inactive definition and returns its `designerUrl`. |
| `activate_workflow_definition` | Write, admin | Makes the selected inactive definition available for new requests and returns it with its `stages`, and `generation` for an MCP-generated definition. This is the same as publishing it in the Portal. In a personal workspace it replaces the active version in the same family, and saved drafts using that version can no longer be submitted. An already active definition stays unchanged. An archived definition cannot be activated. |
| `deactivate_workflow_definition` | Write, admin | Makes the selected definition unavailable for new requests and returns it. Submitted and returned requests continue with the approval stages they started with. Request drafts are kept but cannot be submitted until the definition is active again. It uses no generation and does not free a definition slot. An already inactive definition stays unchanged. |
| `create_workflow_template_from_request_form` | Write, admin | Copies an unexpired request form the user rendered into a `Draft` template and returns its `editorUrl`. The copy stays usable after the form link expires. |
| `preview_workflow_template` | Read | Returns a page of the saved PDF as an image with its page count and Portal link. `page` defaults to 1. Members can preview active templates. Admins can preview every template status in their workspace. `portalUrl` opens the Workflow template list, not the selected template. |
| `activate_workflow_template` | Write, admin | Sets the selected draft or inactive template to `Active` and returns its status, with `generation` for an MCP-generated template. An already active template stays unchanged. |
| `deactivate_workflow_template` | Write, admin | Sets an active template to `Inactive`, freeing its active slot. Submitted requests continue. Request drafts are kept but cannot be submitted until the template is active again. A `Draft` template cannot be deactivated. |
| `delete_workflow_template` | Write, admin | Permanently deletes an unused template and its PDF after the user confirms. Returns the template ID, name and `deleted: true`. |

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
`generation: { counted, allowance }`. Drafts and previews use no generation.
Sign365 counts a request's first successful submission and the first activation
of a definition or template, in chat or in the Portal, for MCP-generated records only.
Replays, resubmissions after a return, deactivation and reactivation use none. Workflow allowances are separate from
proposal and request form allowances.

## Errors

Results use `{ok: false, error: {code, message, details?}}`. Handle the code,
not the message.

| Code | Behavior |
| --- | --- |
| `workflow_access_required` | The account lacks Workflow access, membership or admin rights for this action. Explain which is needed and that a workspace admin grants it. Do not retry. |
| `workflow_not_found` | The record is missing or outside the user's scope, or a member tried to preview a template that is not active. Do not guess another ID; list the records again. |
| `state_conflict` | A record's status or request references prevent the action. Refresh the current state and explain the reported conflict. If a selected definition or template is no longer active, show the current choices and ask the user to choose. A template linked to any request, including a draft, cannot be deleted; offer deactivation. |
| `validation_failed` | The input was rejected, for example a missing name, an invalid definition, an approver who is no longer an enabled Workflow member, a template without a PDF, a preview page beyond `pageCount`, or a PDF that cannot be previewed. Fix only the reported fields; ask the user for missing facts. For a failed preview, give the Portal link. |
| `workflow_ongoing_request_limit`, `workflow_definition_limit`, `workflow_active_template_limit` | Workspace capacity is full; `details.limit` gives the limit. Explain the limit. For ongoing requests, the user can delete a draft or cancel a request in the Portal. A Workflow admin can free a template slot by deactivating another template on request, or a personal workspace’s definition slot by archiving a definition in the Portal. Deactivating a definition does not free its slot. |
| `workflow_generation_limit_reached`, `workflow_definition_generation_limit_reached`, `workflow_template_generation_limit_reached` | The Workflow allowance is used up for that kind. The saved draft remains. Explain that submission or activation waits for more allowance. Do not suggest activating in the Portal instead: the same limit applies there. |
| `workflow_definition_review_required` | The definition changed since the draft was created. Ask the user to review the current stages and approvers in the Portal before submitting. |
| `idempotency_conflict` | The key was already used, possibly in an earlier chat, with different input or for a record deleted since. This call saved nothing. List the existing records. If the write the user asked for is not there, repeat it with a new random key. |
| `rate_limited` | Wait and follow the returned retry guidance. |
| `internal_error`, `backend_timeout`, `backend_unavailable`, `backend_invalid_response`, `upstream_unavailable`, `backend_http_5xx` | A write may have succeeded. Retry the exact input with the same key, or list current records first. Never retry a write with a new key. |

Other `backend_http_<status>` codes below 500 are definitive rejections.
Explain them without retrying.

## Idempotency keys

Every write needs a key of 16 to 128 characters using letters, digits, `.`,
`_`, `:` or `-`. Generate it once per intended write as
`<operation>:<random suffix>` with at least 12 random characters, for example
`wf-request:7f3k9q2m4x8b`. Never build a key from a name, date or counter:
keys are remembered across chats, so `leave-request-20261222-01` can collide with
an earlier one. Use a different key for each write. The Backend
replays an exact retry for 24 hours by default. After that window, list the
existing records before saving again so a lost response does not create a
duplicate.

Report success only after a tool returns `ok: true`.
