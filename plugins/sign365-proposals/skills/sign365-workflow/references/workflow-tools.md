# Sign365 Workflow MCP behavior

The connected Sign365 MCP server's tool schemas and responses are
authoritative if this reference differs. Tool availability depends on the
signed-in account. Workflow members see the request, approval and preview tools, Workflow admins
also see the definition, template and user management tools, and copying a request form to a template also
needs request form access.

## Tools

| Tool | Kind | Use |
| --- | --- | --- |
| `get_workflow_context` | Read | Workspace name and type, `canCreateRequest`, `canConfigure`, and the three generation allowances. Optional capacity objects (`ongoingRequestCapacity`, and for admins `definitionCapacity` and `activeTemplateCapacity`) have `used` and `limit`. Ongoing requests are those in `Draft`, `InApproval` or `Returned`. |
| `list_workflow_definitions` | Read | Active definitions by default, with `id`, `name`, `version`, `active`, an optional `description`, and `stages` in order. Each stage has a `name`, an `approvalMode` (`ALL` approvers or `ANY` one) and `approvers`. Show these when the user chooses a definition or asks to see the approval workflow. `include_inactive` is for admins and adds inactive definitions with a `designerUrl`. For admins, `revisionOf` is the ID of the original definition that a personal revision belongs to. |
| `list_workflow_templates` | Read | Active PDF templates by default, with `id`, `name` and `status`. `include_inactive` is for admins and adds `Draft` and `Inactive` templates; drafts have an `editorUrl`. |
| `list_workflow_requests` | Read | The connected user's own requests, newest first. Filter with `status` and `query` (text in the name). `organisation: true` lets business Workflow admins list everyone's requests, with `requestorName` on those of colleagues. |
| `get_workflow_request` | Read | One owned request: `definitionName` and `definitionVersion`, `status`, `stage`, `attempt`, up to 10 recent history events, `definitionReviewRequired`, `detailUrl`, `progress`, `cancelRevision` when it can be cancelled, `canDelete` for a draft that can be deleted, and, for `Draft` or `Returned`, `editorUrl`. `progress` lists each attempt and stage with its `approvals`: approval `id`, `approver`, `status`, `comment`, `decidedAt`, and for a guest who has not decided, `invitation` (`state`, `resendsRemaining`, `resendAvailableAt`). Workflow admins can also read a colleague's request, without the owner's links and actions. |
| `create_workflow_request_draft` | Write | Saves a `Draft` from the active definition the user chose and an active template. The definition cannot be changed afterwards through these tools. Returns the request and its `editorUrl`. |
| `get_workflow_request_form` | Read | The form `fields` in an owned request’s PDF, in page order: `name`, `label`, `type`, `page`, `value`, and where set `options`, `allowsOther`, `required`, `readOnly`, `multiline` and `maxLength`. A completed signature field has the value true. Also `revision`, `canFill`, `signed` and `missingRequired`. A group of checkboxes marked as required on the page is not listed in `missingRequired`, because the PDF does not record it, so check the preview. |
| `fill_workflow_request_form` | Write | Saves values into the PDF of a `Draft` or `Returned` request. Takes the latest `revision` and `fields` as `name` and `value` pairs: text, an exact option, true or false, or null to clear. Other fields keep their values. If any value is rejected, nothing is saved. Returns a new `revision`, `updated`, `missingRequired` and `clipped`, without repeating the values. Does not submit the request. |
| `preview_workflow_request` | Read | Returns a page of the PDF saved in an owned request, like the template preview. For a `Draft` or `Returned` request it adds `submission`: `canSubmit`, `missingRequired` (with `name`, `label`, `type` and `page`), `blockedReason`, `stages`, `definitionVersion`, `definitionChanged`, `attempt`, `usesGeneration`, `allowance`, and the `revision` to submit with, which is present only when `canSubmit` is true. |
| `submit_workflow_request` | Write | Submits a `Draft`, or resubmits a `Returned` request, after the user confirms the preview. Takes `submission.revision` from that preview. Starts the first approval stage and notifies its approvers. Refused when a required field is empty, or when the PDF, stages or attempt changed since the preview. Returns the request with `status` `InApproval`, `stage`, `attempt`, and `generation` for an MCP-generated request. |
| `cancel_workflow_request` | Write | Permanently cancels a request in `InApproval` or `Returned` after the user confirms. Takes `cancelRevision` from the latest status. Closes the open approval tasks and notifies the approvers at the current stage. Frees a place in the ongoing request limit, but does not restore a generation. Refused when the status, attempt or stage changed since. Returns the request with `status` `Cancelled`. |
| `delete_workflow_request` | Write | Permanently deletes an owned `Draft` and its PDF in a personal workspace after the user confirms. Frees a place in the ongoing request limit. Business drafts and submitted requests cannot be deleted. |
| `list_workflow_approvals` | Read | Approvals assigned to the connected user, `Pending` by default. Set `status` for other states or `all`. Each has `requestName`, `requestorName`, `stage`, `approvalMode`, `attempt`, `status`, `assignedToMe`, `canDecide` and `portalUrl`. `organisation: true` is for business Workflow admins. |
| `preview_workflow_approval` | Read | Returns a page of the PDF as submitted, with `approval`: the summary, `progress`, `history` and, when the user can decide, `revision`. Admins can inspect a colleague's approval, without a `revision`. |
| `decide_workflow_approval` | Write | Records `approve` or `reject` for the connected user's own assigned approval after they confirm. Takes `approval.revision` and an optional `comment` of up to 1,000 characters, visible to the requestor. An approval can start the next stage or complete the request. A rejection returns the request. Final. Refused when the PDF, stage or attempt changed since the preview. |
| `resend_workflow_invitation` | Write, admin | Sends a new invitation to a guest approver who has not decided, in a personal workspace. The earlier link stops working. There is a waiting time and a maximum number of resends. |
| `get_workflow_definition` | Read, admin | One full definition: `definition` with stages, approver emails and notification copy, and a `revision` when it can be edited. |
| `update_workflow_definition` | Write, admin | Replaces the content of an inactive definition. Takes the `revision`, the complete `definition` and an optional `version` and `description`. The name inside `definition` renames it. Not possible while active or, in a personal workspace, once activated. |
| `archive_workflow_definition` | Write, admin | Permanently archives a definition and all its revisions in a personal workspace after the user confirms. Frees a definition slot. Submitted requests continue. |
| `create_workflow_definition_draft` | Write, admin | Saves an inactive definition and returns its `designerUrl`. |
| `activate_workflow_definition` | Write, admin | Makes the selected inactive definition available for new requests and returns it with its `stages`, and `generation` for an MCP-generated definition. This is the same as publishing it in the Portal. In a personal workspace it replaces the active version in the same family, and saved drafts using that version can no longer be submitted. An already active definition stays unchanged. An archived definition cannot be activated. |
| `deactivate_workflow_definition` | Write, admin | Makes the selected definition unavailable for new requests and returns it. Submitted and returned requests continue with the approval stages they started with. Request drafts are kept but cannot be submitted until the definition is active again. It uses no generation and does not free a definition slot. An already inactive definition stays unchanged. |
| `create_workflow_template_from_request_form` | Write, admin | Copies an unexpired request form the user rendered into a `Draft` template and returns its `editorUrl`. The copy stays usable after the form link expires. |
| `list_forms_templates` | Read, admin | The connected user's own Sign365 Forms templates, with `id`, `name`, `revision` and `updated`. Needs Forms access. |
| `create_workflow_template_from_forms_template` | Write, admin | Copies the chosen Forms template to a `Draft` Workflow template. Takes its `revision`, so a template saved again since is refused. The first activation uses one template generation. |
| `preview_workflow_template` | Read | Returns a page of the saved PDF as an image with its page count and Portal link. `page` defaults to 1. Members can preview active templates. Admins can preview every template status in their workspace. `portalUrl` opens the Workflow template list, not the selected template. |
| `activate_workflow_template` | Write, admin | Sets the selected draft or inactive template to `Active` and returns its status, with `generation` for an MCP-generated template. An already active template stays unchanged. |
| `deactivate_workflow_template` | Write, admin | Sets an active template to `Inactive`, freeing its active slot. Submitted requests continue. Request drafts are kept but cannot be submitted until the template is active again. A `Draft` template cannot be deactivated. |
| `delete_workflow_template` | Write, admin | Permanently deletes an unused template and its PDF after the user confirms. Returns the template ID, name and `deleted: true`. |
| `list_workflow_users` | Read, admin | People with a Workflow membership in a business workspace: `userId`, `membershipId`, `name`, `email`, `role` and `enabled`. `available: true` lists organisation users without one instead. |
| `add_workflow_user` | Write, admin | Gives an organisation user (`user_id`) the role `Workflow User` or `Workflow Admin`. |
| `update_workflow_user` | Write, admin | Changes the `role` or `enabled` state of a membership (`membership_id`). |
| `remove_workflow_user` | Write, admin | Removes a membership after the admin confirms. The Sign365 account stays. |

A definition has 1 to 5 stages. Names can have 100 characters, versions 32,
descriptions 1,000, email subjects 200 and email messages 4,000, as in the
Portal designer.

List results contain `items` and `meta` (`page`, `limit`, `totalItems`,
`totalPages`). Read the next `page` when `page` is below `totalPages`; a
partial page is not proof that a record is missing.

Request statuses are `Draft`, `InApproval`, `Returned`, `Approved` and
`Cancelled`. Report `InApproval` as "in approval" with the current `stage`.
History entries contain an event type and time only. Read who decided, and
their comments, from `progress`.

## Generation allowances

Allowances have `used`, `limit` and `remaining`; `limit` and `remaining` are
both null when unlimited. Never show null as zero. Write results may include
`generation: { counted, allowance }`. Drafts, filling and previews use no generation.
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
| `state_conflict` | A record's status or request references prevent the action. When filling, it can also mean that the PDF was saved again since its fields were read: read the form again, check the new values with the user where they differ, and then fill with a new key. When submitting, it can mean that the PDF or approval stages changed since the preview, or that the request was already submitted: check its status, then preview it and ask the user again. When cancelling, it means that the request moved on or can no longer be cancelled: get its status again and ask the user before trying again. When deciding, it means that the PDF, stage or approval changed or was already decided: preview the approval again and ask the user again. When editing a definition, it means that the definition is active or was saved again: read it again and reapply the user’s change. Some actions depend on the workspace type: drafts are deleted, definitions archived and invitations resent only in personal workspaces, and users managed only in business workspaces. A signed PDF can only be changed in the Portal. Refresh the current state and explain the reported conflict. If a selected definition or template is no longer active, show the current choices and ask the user to choose. A template linked to any request, including a draft, cannot be deleted; offer deactivation. |
| `validation_failed` | The input was rejected, for example a missing name, an invalid definition, an approver who is no longer an enabled Workflow member, a template without a PDF, a preview page beyond `pageCount`, or a PDF that cannot be previewed or read. For a rejected fill, `details.fields` lists each field name in `path` with a `message`, and nothing was saved. Fix only the reported fields; ask the user for missing facts. Text in scripts such as Chinese, Arabic or Vietnamese cannot be filled here; give the Portal editor link for those fields and do not transliterate without the user’s agreement. For a refused submission, `details.fields` lists the required fields that are empty, and nothing was submitted. For a failed preview, give the Portal link. |
| `workflow_ongoing_request_limit`, `workflow_definition_limit`, `workflow_active_template_limit` | Workspace capacity is full; `details.limit` gives the limit. Explain the limit. For ongoing requests, the user can have you cancel a request that is in approval or returned or, in a personal workspace, delete a draft. A Workflow admin can free a template slot by deactivating another template on request, or a personal workspace’s definition slot by archiving a definition. Deactivating a definition does not free its slot. |
| `workflow_generation_limit_reached`, `workflow_definition_generation_limit_reached`, `workflow_template_generation_limit_reached` | The Workflow allowance is used up for that kind. The saved draft remains. Explain that submission or activation waits for more allowance. Do not suggest submitting or activating in the Portal instead: the same limit applies there. |
| `workflow_definition_review_required` | The definition changed since the draft was created. Preview the request, show the current stages and approvers, and ask the user to confirm them before submitting. |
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
