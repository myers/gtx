# `gh project` command surface

Research for https://github.com/myers/gtx/issues/3 (map: https://github.com/myers/gtx/issues/1).

**Source pinned:** cli/cli tag `v2.103.2` (commit `4f2cfe92e3`). `git diff v2.103.2 eeb44bc4` (main on 2026-11-03) is empty for `pkg/cmd/project`, `pkg/cmdutil` and `internal/ghcmd`, so this covers both the latest release and current main. All source links below are relative to
`https://github.com/cli/cli/blob/v2.103.2/`. `S/` means `pkg/cmd/project/shared/queries/`.

The gh manual pages (`https://cli.github.com/manual/gh_project_<sub>`) are generated from the same cobra definitions. I spot-checked `gh_project_item-edit` and it matches the source flag for flag. Behaviour marked **(observed)** was run against the local `gh 2.103.2` binary. Those were local-validation paths only; the token had no `project` scope, so no API calls succeeded.

## 1. Cross-cutting behaviour

### Project addressing
- The project is addressed by **positional `[<number>]` plus `--owner <login>`**. No subcommand accepts a project URL or node ID as the positional. The exception is `item-edit`, which takes `--project-id` (a node ID) in ID mode.
- The number is parsed with `strconv.ParseInt(arg, 10, 32)`. A bad value raises the FlagError `invalid number: <arg>`. Every subcommand that takes a number uses `cobra.MaximumNArgs(1)`, apart from `link`/`unlink`, which have no `Args` validator, and `create`/`list`/`field-delete`, which take no number.
- `--owner` is resolved by `Client.NewOwner` (`S/queries.go`):
  - `@me` or `""` queries `viewer { login id }` (operation name `ViewerOwner`) and yields owner type `VIEWER`. All later queries use `viewer { projectV2(number:) }` with no login.
  - Any other login runs **one** query, `UserOrgOwner`, with both `user(login:){login id}` and `organization(login:){login id}`. The NOT_FOUND error on one of them decides USER vs ORGANIZATION. A login that resolves to neither printed `unknown owner type`, exit 1 **(observed)**.
  - If `--owner` is omitted and stdin/stdout is a TTY, gh prompts "Which owner would you like to use?". The choices are the viewer plus the orgs where `viewerCanCreateProjects` is true (query `ViewerLoginAndOrgs`, `organizations(first:100, after:)`, paginated). Without a TTY it fails with `owner is required when not running interactively` (exit 1) **(observed)**.
  - Exception: `list` defaults an empty `--owner` to `@me` and never prompts.
- The number is resolved by `Client.NewProject`:
  - A non-zero number runs `UserProject` / `OrgProject` / `ViewerProject`, i.e. `user|organization(login:)|viewer { projectV2(number: $number) { … } }`, with `firstItems:0`, `firstFields:0`. `view` passes `firstFields:100`.
  - With no number on a TTY, gh lists projects (`Projects`, limit 30) and prompts "Which project would you like to use?" with options formatted `"<title> (#<n>)"`. If there are none: `no projects found for <login>`. Without a TTY: `project number is required when not running interactively`.
- Host: the project GraphQL client uses `os.Getenv("GH_HOST")` (`pkg/cmd/project/shared/client/client.go`). `link`/`unlink` resolve the host from `[HOST/]OWNER/REPO` or the config default host. `list --web` hardcodes `https://github.com/...` (a `// TODO: support non-github.com hostnames` in `list/list.go`).

### Item addressing
- **Project item node IDs** (`PVTI_…`, from `item-list` or the `item-add`/`item-create` JSON `id`) via `--id` are used by `item-edit`, `item-delete` and `item-archive`.
- **Issue/PR URLs** via `--url` are used by `item-add`, which resolves to the content ID with `resource(url:)` (`GetIssueOrPullRequest`), and `item-edit` in name mode, which resolves to the project item ID by walking `resource(url:){… on Issue|PullRequest {projectItems(first:100){nodes{id project{id}}}}}` (`GetProjectItemByURL`, `S/resolve.go`) and matching `project.id`.
- **Draft issue content IDs** (`DI_…`, **not** `PVTI_`) are required by `item-edit --title/--body`. The error is `ID must be the ID of the draft issue content which is prefixed with \`DI_\``. In `item-list --format json` this is `items[].content.id` for drafts.

### `--format json` / `--jq` / `--template`
`cmdutil.AddFormatFlags` (`pkg/cmdutil/json_flags.go`) adds `--format {json}`, `-q/--jq <expr>` and `-t/--template <tpl>` to every subcommand **except `link` and `unlink`**. There is no `--json <fields>` field selection: `ExportData(_ []string)` ignores the field list and the whole object is always emitted.
- `--jq` or `--template` without `--format json` fails with ``cannot use `--jq` without specifying `--format json` `` (same message pattern for `--template`) **(observed)**.
- `--web` together with `--format` fails with ``cannot use `--web` with `--format` `` **(observed)**.
- `--format yaml` fails with `invalid argument "yaml" for "--format" flag: valid values are {json}` **(observed)**.
- Output is one JSON document followed by a newline (`json.Encoder`, `SetEscapeHTML(false)`). It is colorised and indented two spaces only when color is enabled; otherwise it is compact. `--jq` indents with two spaces only when stdout is a TTY.
- When stdout is **not a TTY**, most mutating commands print **nothing** without `--format` (their `printResults` returns early). `item-add` is the exception: it prints the new item ID.

### Shared JSON shapes (`S/queries.go`)
**Project**, from `Project.ExportData` / `ProjectMutationQuery.ExportData`, which are identical:
```json
{"number":1,"url":"https://github.com/users/x/projects/1","shortDescription":"","public":false,
 "closed":false,"title":"T","id":"PVT_…","readme":"",
 "items":{"totalCount":0},"fields":{"totalCount":0},
 "owner":{"type":"User|Organization","login":"x"}}
```
`template` is deliberately **not** queried or emitted, because of GHES 3.8 (https://github.com/cli/cli/issues/8103; the comment is in `S/queries.go`). Mutations query `items`/`fields` with `first:0`, so `totalCount` is the real count.

**Field** (`ProjectField.ExportData`): `{"id","name","type"}` plus `"options":[{"id","name"}]`, the latter only for single-select fields with options. `type` is the GraphQL `__typename` (`ProjectV2Field`, `ProjectV2IterationField`, `ProjectV2SingleSelectField`), **not** `dataType`. Iteration configuration is not emitted.

**Item, flat** (`ProjectItem.ExportData`), used by item mutations: `{"id":"PVTI_…","title","body","type":"Issue|PullRequest|DraftIssue"}`, with `"url"` present only when non-empty.

**Item, detailed** (`serializeProjectWithItems`), used by `item-list` only:
```json
{"items":[{"id":"PVTI_…",
           "content":{"type":"Issue","body","title","number","repository":"o/r","url"},
           "<camelCase field name>": <value>, …}],
 "totalCount": N}
```
- `content` for a draft is `{"type":"DraftIssue","title","body","id":"DI_…"}`. For an unknown type (e.g. a redacted item) it is `null`.
- Field keys are the field name with the first letter lower-cased (`camelCase` only lowers char 0, so `"Linked pull requests"` becomes `"linked pull requests"`). They are keyed from the first page of fields (`firstFields:100`); values for fields beyond that page land under the key `""`.
- Value encoding by type:
  - date: string
  - number: float
  - text and single-select: string (the option name)
  - iteration: `{title,startDate,duration,iterationId}`
  - milestone: `{title,description,dueOn}`
  - labels: `[name]`, first 10
  - linked PRs: `[url]`, first 10
  - repository: url string
  - assignees (user value): `[login]`, first 10
  - reviewers: `[team name or user login]`, first 10
- `fieldValues(first:100)` per item.

### Errors and exit codes (`internal/ghcmd/cmd.go`)
- Exit codes:
  - 0: success, and also `cmdutil.NoResultsError`. Its message goes to stderr only when stdout is a TTY.
  - 1: any error, and `SilentError`.
  - 2: user cancelled a prompt.
  - 4: auth error.
- Error text goes to stderr. For `cmdutil.FlagError` (all `FlagErrorf`, `MutuallyExclusive`, enum and invalid-number errors), gh prints the message, a blank line, then the command's usage. When gh detects an AI agent it prints the full help instead **(observed)**. Cobra "required flag(s) \"x\" not set", "accepts at most 1 arg(s), received 2" and plain `fmt.Errorf` errors print one line, with no usage **(observed)**.
- When GraphQL returns `INSUFFICIENT_SCOPES`, `handleError` rewrites the message to `error: your authentication token is missing required scopes [read:project]\nTo request it, run:  gh auth refresh -s read:project` **(observed)**. The scope list is parsed from the server message.
- Top-level help: "The minimum required scope for the token is: `project`" (`pkg/cmd/project/project.go`).

### Pagination limits
`LimitDefault = 30`, `LimitMax = 100` (page size). `--limit N` fetches pages of up to 100 until N is reached (`paginateAttributes`, `Projects`).

### Enum flag quirk
`cmdutil.StringEnumFlag` matches case-insensitively (`strings.EqualFold`) but **stores the value as typed** (`pkg/cmdutil/flags.go`, `enumValue.Set`). As a result:
- `edit --visibility public` passes validation but matches neither `== "PUBLIC"` nor `== "PRIVATE"` in `editArgs`, so `public` is left unset and the mutation runs with no visibility change.
- `field-create --data-type text` sends `dataType: "text"` to GraphQL. The SINGLE_SELECT-without-options check compares `== "SINGLE_SELECT"` case-sensitively, so `single_select` skips it. The manual's own example uses `--data-type "text"`. Whether the API accepts lower-case enum values was not verified.

## 2. Per-subcommand reference

GraphQL operation names are the first argument to `Query`/`Mutate`. "Resolve" means the `NewOwner` + `NewProject` steps from §1.

### `list` (alias `ls`): `list/list.go`
- Flags:
  - `--owner` (default `@me`, no prompt)
  - `--closed` (include closed)
  - `-w/--web`
  - `-L/--limit` (30)
  - format flags
- GraphQL: `UserProjects` / `OrgProjects` / `ViewerProjects`, i.e. `…{ projectsV2(first:$first, after:$after) { totalCount pageInfo nodes {…} } login }`. Closed projects are filtered **client-side** after fetching, so `--limit` counts closed ones too and `totalCount` is the server total, closed included.
- JSON: `{"projects":[Project…],"totalCount":N}`.
- Table: `Number  Title  State(open/closed)  ID`. Empty result: NoResultsError `No projects found for <owner>` (exit 0).
- `--web` opens `https://github.com/{users|orgs}/<login>/projects`, plus `?query=is%3Aclosed` with `--closed`. For `@me` it runs `Viewer`; otherwise it runs `UserOrgOwner` to choose between users and orgs.

### `view [<number>]`: `view/view.go`
- Flags: `--owner`, `-w/--web` (opens `project.url`), format flags.
- GraphQL: resolve with `firstFields:100`.
- JSON: Project.
- TTY/plain output is markdown, rendered with glamour, with these sections: Title, Description (` -- ` if empty), Visibility (Public/Private), URL, Item count, Readme, and "Field Name (Field Type)", where the type is `__typename`.

### `create`: `create/create.go`
- Flags: `--title` (required), `--owner` (prompts if empty on a TTY), format flags.
- GraphQL: `NewOwner`, then mutation `CreateProjectV2` (`createProjectV2(input:{ownerId,title}){projectV2{…}}`).
- JSON: Project. TTY: prints the project URL. Non-TTY: nothing.

### `edit [<number>]`: `edit/edit.go`
- Flags:
  - `--owner`
  - `--title`
  - `-d/--description` (maps to `shortDescription`)
  - `--readme`
  - `--visibility {PUBLIC|PRIVATE}`
  - format flags
- If none of title, description, readme or visibility is given: `no fields to edit` (plain error, exit 1) **(observed)**. Empty-string values count as "not given".
- GraphQL: resolve, then `UpdateProjectV2` (`updateProjectV2(input:{projectId,title?,shortDescription?,readme?,public?})`).
- JSON: Project. TTY: URL.

### `close [<number>]`: `close/close.go`
- Flags: `--owner`, `--undo` (reopen), format flags.
- GraphQL: resolve, then mutation operation name **`CloseProjectV2`**, which is actually `updateProjectV2(input:{projectId, closed: !undo})`. There is no separate reopen mutation.
- JSON: Project (`closed` reflects the new state). TTY: URL.

### `delete [<number>]`: `delete/delete.go`
- Flags: `--owner`, format flags. No confirmation prompt and no `--yes`.
- GraphQL: resolve, then `DeleteProject` (`deleteProjectV2(input:{projectId}){projectV2{…}}`).
- JSON: the deleted Project. TTY: `Deleted project <n>`.

### `copy [<number>]`: `copy/copy.go`
- Flags:
  - `--source-owner`
  - `--target-owner` (each prompts on a TTY if empty; there is **no** `--owner`)
  - `--title` (required)
  - `--drafts` (include draft issues)
  - format flags
- GraphQL: `NewOwner` ×2, resolve the project under the source owner, then `CopyProjectV2` (`copyProjectV2(input:{ownerId,projectId,title,includeDraftIssues})`).
- JSON: the new Project. TTY: the new project's URL.

### `link [<number>]` / `unlink [<number>]`: `link/link.go`, `unlink/unlink.go`
- The two files are identical apart from the mutation and wording.
- Flags:
  - `--owner`
  - `-R/--repo <[HOST/]OWNER/]REPO>`
  - `-T/--team <[HOST/]OWNER/]TEAM>`
  - **no format flags**
- If neither `--repo` nor `--team` is given, gh uses the current directory's base repo (`f.BaseRepo()`) and, if `--owner` is empty, that repo's owner.
- Validation:
  - Both flags given: ``specify only one of `--repo` or `--team` `` (FlagError) **(observed)**.
  - More than 3 slash parts: `expected the "[HOST/]OWNER/REPO" or "REPO" format, got "<v>"` (or the `TEAM` variant) **(observed)**.
  - An owner in the slug that differs from `--owner`: `'<v>' has different owner from '<owner>'`.
- GraphQL: resolve. For a repo, `api.GitHubRepo` (repository ID), then `LinkProjectV2ToRepository` / `UnlinkProjectV2FromRepository`. For a team, `api.OrganizationTeam`, then `LinkProjectV2ToTeam` / `UnlinkProjectV2FromTeam`. The mutations select only `clientMutationId`.
- Output (TTY only): `Linked '<owner>/<target>' to project #<n> '<title>'` or `Unlinked '<owner>/<target>' from project #<n> '<title>'`.

### `mark-template [<number>]`: `mark-template/mark_template.go`
- Flags: `--owner` ("Login of the org owner."), `--undo`, format flags.
- GraphQL: resolve, then `MarkProjectTemplate` (`markProjectV2AsTemplate`) or, with `--undo`, `UnmarkProjectTemplate` (`unmarkProjectV2AsTemplate`).
- JSON: the Project. Quirk: with `--undo` it exports the *pre-mutation* project from the resolve step, not the mutation payload.
- TTY: `Marked project <n> as a template.` / `Unmarked project <n> as a template.`

### `field-list [<number>]`: `field-list/field_list.go`
- Flags: `--owner`, `-L/--limit` (30), format flags.
- GraphQL: `UserProjectWithFields` / `OrgProjectWithFields` / `ViewerProjectWithFields`, which run `projectV2(number:){… fields(first:,after:){totalCount nodes{__typename … on ProjectV2Field{id name dataType} … on ProjectV2IterationField{…} … on ProjectV2SingleSelectField{… options{id name}}} pageInfo}}`, paginated. A resolve step runs only when no number is given.
- JSON: `{"fields":[Field…],"totalCount":N}`.
- Table: `Name  Data type  ID`, where "Data type" is the `__typename`. Empty result: NoResultsError `Project <n> for owner <login> has no fields`.

### `field-create [<number>]`: `field-create/field_create.go`
- Flags:
  - `--owner`
  - `--name` (required)
  - `--data-type {TEXT|SINGLE_SELECT|DATE|NUMBER}` (required)
  - `--single-select-options a,b,c` (a string slice; required for `SINGLE_SELECT`)
  - format flags
- Errors: `passing \`--single-select-options\` is required for SINGLE_SELECT data type` (plain). An invalid type gives `invalid argument "BOOL" for "--data-type" flag: valid values are {TEXT|SINGLE_SELECT|DATE|NUMBER}` **(observed)**. ITERATION cannot be created.
- GraphQL: resolve, then `CreateField` (`createProjectV2Field(input:{projectId,dataType,name,singleSelectOptions?[{name,color:GRAY}]}){projectV2Field{…}}`). Every option gets the colour GRAY and no description.
- JSON: Field. TTY: `Created field`.

### `field-delete`: `field-delete/field_delete.go`
- Flags: `--id <field node ID>` (required), format flags. No number or owner, and no API call besides the mutation.
- GraphQL: `DeleteField` (`deleteProjectV2Field(input:{fieldId}){projectV2Field{…}}`).
- JSON: the deleted Field. TTY: `Deleted field`.

### `item-list [<number>]`: `item-list/item_list.go`
- Flags:
  - `--owner`
  - `-L/--limit` (30)
  - `--query <Projects filter syntax>`
  - `--field <name>` (repeatable)
  - `--field-id <id>` (repeatable)
  - format flags
- Validation:
  - ``only one of `--field` or `--field-id` may be used `` and ``cannot use `--format` with `--field` or `--field-id` `` (FlagErrors) **(observed)**.
  - `--query` on a GHES host without `ProjectV2.items(query:)` (before 3.20): ``the `--query` flag is not supported on this GitHub host ``. github.com always supports it (`internal/featuredetection`).
- GraphQL:
  - `UserProjectWithItems` / `OrgProjectWithItems` / `ViewerProjectWithItems`: `projectV2(number:){… items(first:,after:[,query:]){pageInfo totalCount nodes{id content{__typename …} fieldValues(first:100){…}}} fields(first:100){…}}`, paginated on items.
  - `--field` names are resolved case-insensitively against the returned fields. If the fields have more pages, gh refetches them all with `*ProjectWithFields`.
  - Name errors: `field "<n>" not found in project; available fields: …`, or ``field "<n>" is ambiguous; … (use `--field-id` with one of: …)``. ID error: `field with ID "<id>" not found in project; available fields: name (id), …` (`S/resolve_fields.go`).
- JSON: detailed items (§1), the only command that emits field values.
- Table: `Type  Title  Number  Repository  ID`, plus one column per `--field`/`--field-id`, rendered single-line with multi-values joined by `", "`. Empty result: NoResultsError `Project <n> for owner <login> has no items`.
- The item query does not select `isArchived`, so archived status is never shown. Whether the API includes archived items was not verified.

### `item-add [<number>]`: `item-add/item_add.go`
- Flags: `--owner`, `--url <issue|PR URL>` (required), format flags.
- GraphQL: resolve, then `GetIssueOrPullRequest` (`resource(url:){__typename … on Issue{id} … on PullRequest{id}}`). Anything else: `resource not found, please check the URL`. Then `AddItem` (`addProjectV2ItemById(input:{projectId,contentId}){item{…}}`).
- JSON: flat Item. TTY: `Added item`. **Non-TTY: prints the new item ID (`PVTI_…`)**.

### `item-create [<number>]`: `item-create/item_create.go`
- Flags: `--owner`, `--title` (required), `--body`, format flags.
- GraphQL: resolve, then `CreateDraftItem` (`addProjectV2DraftIssue(input:{projectId,title,body}){projectItem{…}}`). `body` is always sent, `""` if not given.
- JSON: flat Item (its `id` is `PVTI_…`). TTY: `Created item`.

### `item-edit [<number>]`: `item-edit/item_edit.go`
There are two addressing modes.

**ID mode:** `--id <PVTI_…|DI_…>`, `--field-id`, `--project-id`, and one value flag: `--text`, `--number <float>`, `--date YYYY-MM-DD`, `--single-select-option-id` or `--iteration-id`. Alternatively `--clear`. No number or owner is needed, and there is no lookup.

**Name mode:** positional number, plus `--owner`, `--url <issue|PR URL>`, `--field <name>` and `--value <v>`.
- `--value` is dispatched on the field's `dataType`:
  - SINGLE_SELECT: option name, matched case-insensitively, mapped to the option ID.
  - TEXT: used as-is.
  - NUMBER: parsed as a float.
  - DATE: used as-is.
  - ITERATION: error ``setting an iteration field by name is not supported; use `--iteration-id` ``.
- Option errors: `option "<v>" not found on field "<f>"; available options: …`; `… is ambiguous … (use --single-select-option-id with one of: …)`; `field "<f>" has data type "<T>", but "SINGLE_SELECT" was expected`.
- If the URL's issue/PR is not on the project: ``<url> is not an item in project <n>; add it first with `gh project item-add` ``.
- Resolve uses `ProjectFields(owner, number, 100)`, i.e. `*ProjectWithFields`, then `GetProjectItemByURL`.

**Draft edit:** `--title`/`--body` with `--id DI_…`. When only one of the two is given, gh first fetches the draft (`DraftIssueByID`, `node(id:){… on DraftIssue{id title body}}`) to preserve the other.

**Precedence:** `--clear`, then draft title/body, then a value. If nothing is set, gh prints `error: no changes to make` to stderr and returns SilentError (exit 1).

**FlagErrors, all observed or read in source:**
- ``only one of `--text`, `--number`, `--date`, `--single-select-option-id`, `--iteration-id` or `--value` may be used ``
- ``only one of `--field` or `--field-id` may be used ``
- ``only one of `--url` or `--id` may be used ``
- ``cannot use … in conjunction with `--clear` ``
- ``` `--value` cannot be used with `--field-id`; name the field with `--field` to use `--value` ```
- ``` `--field` cannot be used with `--id`; use `--url` to address the item when editing by name ```
- ``` `--value` requires `--field` ```
- ``specify the item to edit with `--id` or `--url` ``
- ``provide the project number as an argument when using `--url`, `--field`, or `--value` ``
- In ID mode: `field-id and project-id must be provided` / `field-id must be provided` / `project-id must be provided`.
- A bad date is the raw `time.Parse` error (not a FlagError).
- Only one field can be updated per invocation.

**GraphQL:**
- `UpdateItemValues`: `updateProjectV2ItemFieldValue(input:{projectId,itemId,fieldId,value:{text|number|date|singleSelectOptionId|iterationId}}){projectV2Item{…}}`.
- `ClearItemFieldValue`: `clearProjectV2ItemFieldValue(input:{projectId,itemId,fieldId}){projectV2Item{…}}`.
- `EditDraftIssueItem`: `updateProjectV2DraftIssue(input:{draftIssueId,title,body}){draftIssue{id title body}}`.

**Output:**
- JSON: flat Item for a value set or clear. For a draft edit: `{"title","body","type":"DraftIssue","id":"DI_…"}`.
- TTY: `Edited item "<title>"` / `Edited draft issue "<title>"`.

### `item-delete [<number>]`: `item-delete/item_delete.go`
- Flags: `--owner`, `--id <PVTI_…>` (required), format flags. No confirmation.
- GraphQL: resolve (for the project ID), then `DeleteProjectItem` (`deleteProjectV2Item(input:{projectId,itemId}){deletedItemId}`).
- JSON: `{"id":"<deletedItemId>"}`. TTY: `Deleted item`.

### `item-archive [<number>]`: `item-archive/item_archive.go`
- Flags: `--owner`, `--id <PVTI_…>` (required), `--undo` (unarchive), format flags.
- GraphQL: resolve, then `ArchiveProjectItem` (`archiveProjectV2Item(input:{projectId,itemId}){item{…}}`) or, with `--undo`, `UnarchiveProjectItem` (`unarchiveProjectV2Item`).
- JSON: flat Item. TTY: `Archived item` / `Unarchived item`.

## 3. Summary table

| Subcommand | Project addressed by | Item addressed by | `--format json` emits | GraphQL mutation (query) |
|---|---|---|---|---|
| list | `--owner` (default @me) | – | `{projects:[Project],totalCount}` | (`*Projects`) |
| view | number + `--owner` | – | Project | (`*Project`) |
| create | `--owner` | – | Project | `createProjectV2` |
| edit | number + `--owner` | – | Project | `updateProjectV2` |
| close [`--undo`] | number + `--owner` | – | Project | `updateProjectV2{closed}` |
| delete | number + `--owner` | – | Project (deleted) | `deleteProjectV2` |
| copy | number + `--source-owner`/`--target-owner` | – | Project (new) | `copyProjectV2` |
| link / unlink | number + `--owner` | `--repo`/`--team` (or cwd repo) | *no format flags* | `(un)linkProjectV2To/FromRepository`, `…Team` |
| mark-template [`--undo`] | number + `--owner` | – | Project (pre-mutation on undo) | `(un)markProjectV2AsTemplate` |
| field-list | number + `--owner` | – | `{fields:[Field],totalCount}` | (`*ProjectWithFields`) |
| field-create | number + `--owner` | – | Field | `createProjectV2Field` |
| field-delete | – | `--id` (field ID) | Field | `deleteProjectV2Field` |
| item-list | number + `--owner` | – | `{items:[detailed],totalCount}` | (`*ProjectWithItems`) |
| item-add | number + `--owner` | `--url` | flat Item | `addProjectV2ItemById` |
| item-create | number + `--owner` | – | flat Item | `addProjectV2DraftIssue` |
| item-edit | number + `--owner` **or** `--project-id` | `--url` **or** `--id` (`PVTI_`/`DI_`) | flat Item / DraftIssue | `updateProjectV2ItemFieldValue`, `clearProjectV2ItemFieldValue`, `updateProjectV2DraftIssue` |
| item-delete | number + `--owner` | `--id` | `{id}` | `deleteProjectV2Item` |
| item-archive [`--undo`] | number + `--owner` | `--id` | flat Item | `(un)archiveProjectV2Item` |

## 4. Things a faithful copy must decide on
- These are quirks that a "copy gh faithfully" port would reproduce, or would deliberately not. They are listed, not resolved here:
  - the enum case quirk (§1)
  - `mark-template --undo` exporting the stale project
  - `list` counting closed projects against `--limit`
  - the `item-list` JSON key for overflow fields being `""`
  - `field-list` "Data type" being `__typename`
- The non-TTY output contract matters to scripts. Mutating commands are silent, except `item-add`, which prints the ID.
- Every subcommand's JSON is fixed-shape. There is no `--json field,field`.
