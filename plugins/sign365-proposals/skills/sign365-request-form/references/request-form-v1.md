# RequestFormV1

The connected Sign365 MCP server's tool schema is authoritative if this
reference differs.

## Tool input

`render_request_form` takes:

```json
{
  "form": {},
  "idempotency_key": "form:7f3k9q2m4x8b1n6p",
  "revises_form_id": "optional previous form ID"
}
```

`get_request_form` takes `request_form_id` and returns the stored
specification as `form`, plus the same summary as a render. A stored logo comes
back as `{ "fromFormId": "<that form's ID>" }` instead of image data, so the
specification can be sent back unchanged in a revision.

## Form shape

```ts
interface RequestFormV1 {
  version: '1.0'
  title: string
  intro?: string
  pageSize?: 'A4' | 'Letter'
  dateFormat?: 'DD/MM/YYYY' | 'MM/DD/YYYY' | 'YYYY-MM-DD'
  logo?:
    | { mediaType: 'image/png' | 'image/jpeg'; data: string; align?: Align; height?: number }
    | { fromFormId: string; align?: Align; height?: number }
  theme?: {
    accentColor?: string // #RRGGBB
    fontFamily?: 'sans' | 'serif' | 'mono'
    titleAlign?: 'left' | 'center'
    density?: 'compact' | 'normal' | 'relaxed'
  }
  sections: Array<{
    heading: string
    description?: string
    startOnNewPage?: boolean
    keepTogether?: boolean
    blocks: Block[]
  }>
  signatures?: {
    recipient?: SignatureBlock
    sender?: SignatureBlock
  }
}
type SignatureBlock = {
  label?: string
  includeName?: boolean
  includeDate?: boolean
  pageInitials?: { pages?: number[] }
}
type Align = 'left' | 'center' | 'right'
```

Every object is closed: unknown properties are rejected.

## Blocks

| `type` | Properties besides `type` | Pre-filled `value` |
| --- | --- | --- |
| `paragraph` | `text`, `align` | none |
| `text` | `name`, `label`, `required`, `helpText`, `width`, `maxLength` (1–500), `value` | string, within `maxLength` |
| `multiline` | `name`, `label`, `required`, `helpText`, `width`, `lines` (2–12), `maxLength` (1–4000), `value` | string, within `maxLength` |
| `email`, `phone`, `date` | `name`, `label`, `required`, `helpText`, `width`, `value` | an email address, a phone number, or a date in the form's `dateFormat` |
| `number` | `name`, `label`, `required`, `helpText`, `width`, `unit`, `value` | a number as a string, such as `"42"` or `"-3.5"`. The `unit` prints in brackets after the label, so use label `Leave taken` with unit `days`, not `Total days` |
| `checkbox` | `name`, `label`, `required`, `helpText`, `width`, `value` | `true` to tick it |
| `radio`, `dropdown` | `name`, `label`, `required`, `helpText`, `width`, `options`, `value` | one of `options` |
| `checkboxes` | `name`, `label`, `required`, `helpText`, `width`, `options`, `value` | a list of `options` to tick |
| `table` | `name`, `label`, `helpText`, `rows`, `requiredRows`, `columns`, `values` | `values`: leading rows, each a list of cell strings in column order (`""` leaves a cell blank) |

- `checkbox` is a single box; its `label` is the statement beside it.
- `radio` and `dropdown` store one choice; `checkboxes` allows several.
- `table` columns are `{ name, label, type? }`; column `type` is `text`
  (default), `number`, `date`, `email`, or `phone`. Pre-filled cells follow
  their column type.
- `date` fields and date columns show the date format as help text; PDF
  scripts are stripped, so formats are not enforced for the person filling in.
- Pre-filled values are always editable by whoever fills in the form.

## Layout hints

- `width` places blocks on a 12-column grid: `full` (12, default),
  `threeQuarters` (9), `twoThirds` (8), `half` (6), `third` (4), `quarter`
  (3). Consecutive blocks share a row while their widths add up to 12 or less.
  `paragraph` and `table` are always full width.
- `paragraph.align` is `left` (default), `center`, or `right`.
- A section with `startOnNewPage` begins at the top of a new page.
- A section with `keepTogether` stays on one page when it fits on a page.
- Section headings stay with the block that follows; tables and signature
  blocks are never split across pages. Coordinates are not supported.

## Logo and theme

- Send the logo once as `data` (standard base64) with `mediaType`; reuse it in
  later forms or revisions with `fromFormId`, which must be an earlier form you
  created. The image data passes through the conversation, so prefer small
  files.
- `align` is `left` (default), `center`, or `right`; `height` is the display
  height in points (default 40).
- `theme.accentColor` colours the title, section headings, and heading rules.
  It must have at least 3:1 contrast against white.
- `theme.fontFamily` sets printed text to Helvetica (`sans`, default), Times
  (`serif`), or Courier (`mono`). Field entries always use Helvetica.
- `theme.titleAlign` aligns the logo-free title block; `theme.density` sets
  the spacing between blocks.

## Limits

- `title`: 1-160 characters; `intro`: up to 2,000 characters
- `sections`: 1-20 entries; section headings 1-120 characters; section
  descriptions up to 1,000 characters
- up to 40 blocks per section
- paragraph text: 1-2,000 characters
- field labels: 1-160 characters; help text up to 300 characters; `unit` up
  to 24 characters
- `options`: 2-30 unique entries, 1-120 characters each
- table `rows`: 1-20; `requiredRows`: 0 to `rows`; up to 6 columns; column
  labels 1-60 characters; pre-filled cells up to 500 characters
- signature labels up to 120 characters
- logo: PNG or JPEG, at most 100 KB, height 24-96 points, 16 to 4,000 pixels
  per side; JPEG must be RGB or greyscale
- at most 150 fields in total, counting each table cell, each `checkboxes`
  option, and each signature, initials, name, and date field

## Names

`name` is lowercase snake_case starting with a letter, at most 64 characters,
and unique across the form (column names are unique within their table).
Names starting with `recipient_signature` or `sender_signature` are reserved.
Child fields are named `<table>.<row>.<column>` and
`<checkboxes>.<option index>`, with rows and options counted from 0.

## Signatures

The signature block is rendered at the end of the form. `recipient` and
`sender` each add a signature box (`recipient_signature`,
`sender_signature`) and, unless set to false, name and date fields. Signature,
name, and date fields cannot be pre-filled. Set `pageInitials` on a signature
block to add a required, separately fillable initials field in the footer of
each selected page. For example, `"pageInitials": { "pages": [1, 3] }` adds
initials to pages 1 and 3. Use `"pageInitials": {}` to include every rendered
page, including pages with the signature block. Page numbers must be distinct
and within the rendered PDF. The summary reports each such field with type
`page-initials` and its rendered `page`.

When the form is used in a proposal, `recipient` is required, and `sender` is
present only when the proposal requires a sender signature, with
`includeName` and `includeDate` set to false.
The form renderer provides one invitee signature block. Use the Portal Form
Designer when a fillable form needs fields for multiple invitees.

## Text

Text must use Windows-1252 characters: plain ASCII plus common accented
letters and typographic punctuation such as curly quotes and dashes. Emoji and
non-Latin scripts are rejected with `validation_failed`.

## Example

```json
{
  "version": "1.0",
  "title": "Equipment request",
  "intro": "Check the details we filled in and complete the rest.",
  "theme": { "accentColor": "#0B5394" },
  "sections": [
    {
      "heading": "Requester",
      "blocks": [
        { "type": "text", "name": "full_name", "label": "Full name", "required": true, "width": "twoThirds", "value": "Alex Chen" },
        { "type": "text", "name": "employee_id", "label": "Employee ID", "width": "third" },
        { "type": "email", "name": "email", "label": "Email", "required": true, "width": "half", "value": "alex.chen@example.com" },
        { "type": "phone", "name": "phone", "label": "Phone", "width": "half" }
      ]
    },
    {
      "heading": "Request",
      "blocks": [
        { "type": "dropdown", "name": "category", "label": "Category", "required": true, "width": "half", "options": ["Laptop", "Monitor", "Phone", "Other"], "value": "Laptop" },
        { "type": "date", "name": "needed_by", "label": "Needed by", "width": "half" },
        { "type": "multiline", "name": "justification", "label": "Business justification", "required": true, "lines": 4 }
      ]
    }
  ],
  "signatures": { "recipient": { "label": "Requester signature" } }
}
```

## Result

A render returns `id`, `title`, `revision`, `revisesFormId`,
`pageCount`, `fieldCount`, `requiredFieldCount`, `prefilledFieldCount`, a
`fields` summary (one entry per block with `name`, `type`, `label`,
`required`, `prefilled`, `page`, and `fieldCount`), `signatures`,
`viewUrl` (the form's only link: a Portal page that previews the form and
offers the PDF for download; give this to the user), and `expiresAt` (UTC).
Convert `expiresAt` to the user's timezone when reporting it.
