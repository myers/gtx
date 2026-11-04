# Project item webhooks: GitHub's precedent and Gitea's webhook architecture

Research for https://github.com/myers/gtx/issues/4, feeding the design ticket https://github.com/myers/gtx/issues/9.

Sources were read on 2026-11-04:

- GitHub: the OpenAPI description at `github/rest-api-description` (`descriptions/api.github.com/api.github.com.json`, key `x-webhooks`). It is the machine-readable source behind https://docs.github.com/en/webhooks/webhook-events-and-payloads. Also the rendered docs page and https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows.
- Gitea: `origin/main` at `ab295e62e4c708d87600efa77fca44195bacfa17`. All `path:line` references below are at that commit.
- Upstream discussion: go-gitea/gitea issues and PRs, read with `gh`.

## 1. GitHub's design

### `projects_v2_item` (Projects, the current ones)

- **Who receives it:** organization webhooks and GitHub Apps only. The schema's `x-github.supported-webhook-types` is `["organization"]`, with `enabledForGitHubApps: true`. Repository webhooks never get it. User-owned projects have no webhook at all, because the event is described as "activity relating to an item on an organization-level project".
- **Permission:** an App needs read access to the "Projects" **organization** permission.
- **Status:** "Webhook events for projects are currently in public preview and subject to change" (feedback goes to https://github.com/orgs/community/discussions/17405).
- **Top-level payload:** `action`, `projects_v2_item`, `organization` and `sender` are required. `changes` and `installation` are optional. There is **no `repository` key**, even when the item is an issue.
- **`projects_v2_item` object:** `id`, `node_id`, `project_node_id`, `content_node_id`, `content_type` (`Issue` | `PullRequest` | `DraftIssue`), `creator`, `created_at`, `updated_at`, `archived_at`. The object holds no issue body, no field values and no position. Receivers must call GraphQL to learn anything beyond node IDs.

| action | meaning (GitHub's wording, condensed) | `changes` |
|---|---|---|
| `created` | item added to a project | none |
| `deleted` | item deleted from a project | none |
| `edited` | field value, draft body, or state changed | **oneOf** `{field_value: {field_node_id, field_type, field_name, project_number, from, to}}` or `{body: {from, to}}`. `from` and `to` are nullable and are a string, integer, single-select option or iteration setting. |
| `reordered` | "an item was moved above or below another item in the table or board layout" | required: `{previous_projects_v2_item_node_id: {from, to}}`, both nullable |
| `archived` / `restored` | archived or unarchived | required: `{archived_at: {from, to}}` |
| `converted` | draft issue converted to an issue | required: `{content_type: {from, to}}` |

A **column move** on a GitHub board is an `edited` event in which `field_value.field_name` is the Status field and `from`/`to` are single-select options. The schema does not list the possible `field_type` values. **Position** is relative: it is given as the node ID of the item before this one, not as a number.

### `projects_v2` and `projects_v2_status_update`

- `projects_v2` also goes to organization hooks only. Its actions are `created`, `edited`, `closed`, `reopened` and `deleted`. `edited` carries `changes` for `title`, `description`, `short_description` and `public`. The `projects_v2` object includes `owner`, `creator`, `number`, `public`, `closed_at`, `deleted_at` and `deleted_by`.
- `projects_v2_status_update` (actions `created`, `edited`, `deleted`) is likewise organization-only.

### Classic `project`, `project_card` and `project_column` (retired)

- **Who received them:** repository, organization and App hooks (`["repository","organization","app"]`), with read access to the "Projects" repository or organization permission. They carried a `repository` key when the project belonged to a repo.
- `project_card` actions were `created`, `edited`, `moved`, `converted` and `deleted`. On `moved`, `changes` was optional: `changes.column_id.from` appeared only when the card changed column. Its description reads: "moved to another column or to another position in its column". Card fields were `id`, `node_id`, `note`, `archived`, `column_id`, `column_url`, `content_url`, `project_url`, `after_id`, `creator`, `created_at`, `updated_at` and `url`. Position was again relative (`after_id`).
- `project_column` actions were `created`, `edited` (with `changes.name`), `moved` and `deleted`. It also carried `after_id`.
- `project` actions were `created`, `edited`, `closed`, `reopened` and `deleted`.
- **Retirement:** github/docs added the sunset notice in commit `b96ee45664` on 2024-05-23 ("Projects (classic) sunset"). Commit `13e63c8403` on 2024-09-16 ("Deprecate Projects (classic)") gated the classic content to GHES (`{% ifversion projects-v1 %}`). Commit `1d7c2feb80` on 2025-04-10 removed the remaining mentions.

### Actions triggers

The current "Events that trigger workflows" page lists **none** of `project`, `project_card`, `project_column`, `projects_v2` or `projects_v2_item`. The classic three used to be workflow triggers. The 2024-09-16 commit above put them behind the GHES-only `projects-v1` flag. `projects_v2*` were never triggers. The documented workaround for outside activity is `repository_dispatch` (default branch only). In short, GitHub never let a repository workflow react to an organization-level project event.

## 2. Gitea's design

### How an event is defined

To add an event, Gitea code has to touch each of these places:

| What | Where |
|---|---|
| Event constant and `AllEvents()` list | `modules/webhook/type.go:10-74` |
| Delivery name (`X-Gitea-Event`). Sub-events collapse, e.g. `issue_label` becomes `issues`. | `modules/webhook/type.go:77-95` |
| Hook subscription: `HasEvent` | `models/webhook/webhook.go:171-184`. **`SendEverything` returns true for every event**, so existing "all events" hooks start receiving a new event without opting in. |
| Subscriptions are stored as JSON in `webhook.events`, so adding one needs no migration | `models/webhook/webhook.go:133-134`, `modules/webhook/events.go:6-20` |
| API create/edit event parsing | `routers/api/v1/utils/hook.go:163-197` |
| Web form mapping | `routers/web/repo/setting/webhook.go:175-207`, `services/forms/repo_form.go:218` (fields) |
| Settings checkbox, one template for repo, owner and system hooks | `templates/repo/settings/webhook/settings.tmpl` (e.g. `:337` workflow_run) |
| Locale strings | `options/locale/locale_en-US.json:2355-2356` (workflow_job pattern) |
| Payload struct (`api.Payloader`) | `modules/structs/hook.go` (e.g. `WorkflowJobPayload` at `:703-723`) |
| Per-type rendering: every chat convertor must implement a new interface method, or `newPayload` returns "unsupported event" | `services/webhook/payloader.go:19-34`, `:44-91`. The nine implementations are dingtalk, discord, feishu, matrix, msteams, packagist, slack, telegram and wechatwork. |

The most recent precedent touching all of these is `workflow_job`: `git grep HookEventWorkflowJob origin/main` and `services/webhook/notifier.go:1003-1035`.

### How a payload is built and routed

- `services/webhook/notifier.go` implements `notify_service.Notifier`. Each method builds an `api.*Payload` using `services/convert` and calls `PrepareWebhooks(ctx, EventSource{...}, event, payload)`.
- `EventSource{Repository, Owner}` is defined at `services/webhook/webhook.go:72-75`. `PrepareWebhooks` (`services/webhook/webhook.go:207-254`) collects:
  - the **repo's hooks**, if `Repository` is set. The owner is then *derived from the repo* (`:212-223`).
  - the **owner's hooks**, for the org or user (`:226-235`).
  - **system hooks**, always (`:238-242`).
- `PrepareWebhook` (`:162-204`) filters by `HasEvent` and the branch filter, then stores the payload as-is in a `HookTask`.
- **Owner-only precedent:** package events pass `EventSource{Repository: pd.Repository, Owner: pd.Owner}` with a nil repository for packages not linked to a repo (`services/webhook/notifier.go:976-1001`). Such an event reaches owner and system hooks and no repo hook. This is the existing mechanism that a GitHub-style "organization-only" event would use.

### Notifier hook points that already exist for projects

PR https://github.com/go-gitea/gitea/pull/30205 (project workflows, merged 2026-10-23) added these methods:

- `IssueChangeProjects(doer, issue, addedProjectIDs, removedProjectIDs)` and `IssueChangeProjectColumn(doer, issue, oldColumnID, newColumn)`, at `services/notify/notifier.go:45-46`, with fan-out in `services/notify/notify.go:342-356`.
- Callers: `services/projects/issue.go:47`, `:61`, `:98` and `:110` through `notifyColumnMoves` (`:119-123`), plus `services/issue/project.go:19`, `services/issue/issue.go:86` (new issue) and `services/pull/pull.go:198` (new PR). The PR's review history says these "now fire once, after commit, from every path including the API board endpoints" (bircni, 2026-10-07).
- The only implementation is `services/projects/workflow_notifier.go:32-42`. `services/webhook` and `services/actions` implement neither method.

Gaps a project-item webhook would have to fill:

1. **Reorder within a column is silent.** `moveIssuesOnProjectColumn` adds an issue to `moves` only when `oldColumnID != column.ID` (`services/projects/issue.go:179-194`). The `sorting` update at `:200` is not reported. `IssueChangeProjectColumn` also carries no sorting value.
2. **Bulk moves are silent by design.** Deleting a column moves its issues to the default column without notifying anyone: "bulk moves intentionally don't trigger project workflows" (`models/project/column.go:192-204`). Deleting a project removes all `project_issue` rows with no per-item notification (`models/project/project.go:420-448`).
3. **Project and column lifecycle has no notifier methods.** No methods exist for create, edit, close, delete or reorder of projects or columns. `services/projects/project.go:23` (`UpdateProject`) does not notify.
4. **Workflow-originated changes.** Moves made by project workflows run under `issues_model.IsProjectWorkflowContext(ctx)` (`models/issues/comment.go:269`). `workflow_notifier.go:73`/`:85` use it to stop cascades. A webhook notifier would have to decide whether to report these; GitHub does report automation-driven changes.

### Actions

- Actions is repo-scoped. `newNotifyInput` requires a repository (`services/actions/notifier_helper.go:76`). Owner events without a repo are dropped: "the repository could be nil, however, actions can't support that yet. See https://github.com/go-gitea/gitea/pull/17940" (`services/actions/notifier_helper.go:492-498`, packages).
- Workflow event names map to Gitea hook events in `canGithubEventMatch` (`modules/actions/github.go:72-129`). Unknown names fall through to `eventName == string(triggedEvent)`. Activity-type matching is per event in `detectWorkflowMatch` (`modules/actions/workflows.go:288-388`), and the default branch logs "unsupported event" (`:385`). `IsDefaultBranchWorkflow` (`modules/actions/github.go:29-69`) lists events that only run from the default branch. A project event would belong there, like `issues`.
- The jobparser already accepts `on: project` syntactically (`modules/actions/jobparser/model_test.go:101`), but nothing emits it.

### Scoping and visibility

- Project types: repository projects have `RepoID` set and `OwnerID` 0; owner projects (org or user) have `RepoID` 0. An owner project can only hold issues from repos of that same owner, per `CanBeAccessedByOwnerRepo` (`models/project/project.go:176-181`), which is enforced in `IssueAssignOrRemoveProject` (`models/issues/issue_project.go:114`). Owner hooks therefore already receive every repo event of every repo that could appear on the owner's projects.
- Read access to an org's projects follows the **Projects unit across the org's repos**, `AnyRepoUnitPermission(..., unit.TypeProjects)` (`models/organization/org.go:278`, used by `reqProjectsUnitAccess` in `routers/api/v1/api.go:752-766`). It is separate from read access to any one repo. An outside collaborator on one repo of a private org can read that repo's issues without being able to read the org's projects.
- **Existing leak on main:** issue payloads already embed `projects`. `ToAPIIssue` loads every linked project (`services/convert/issue.go:98-103`, `models/issues/issue_project.go:16-28`), and `ToProjectList` does not filter by the doer (`services/convert/project.go:181-188`). Every issue webhook sent to a **repo** hook therefore includes the titles of owner-level projects. The local fix branch `feat/api-issue-project-columns` (commit `55b39f80dc`, "fix: hide linked projects the viewer cannot read") filters API and web output. That fix, like all of Gitea's payload conversion, filters for the **doer**, not for whoever reads the hook, so it cannot by itself make a repo-hook payload safe.

## 3. Upstream history

- https://github.com/go-gitea/gitea/issues/12984 (2020-09-30, closed 2024-03-13): "Add project(kanban) webhook and API". It was merged into https://github.com/go-gitea/gitea/issues/14299 by denyskon with no design discussion.
- https://github.com/go-gitea/gitea/issues/14299 (2021-01-10, closed 2026-08-08): "API for projects". It was closed by https://github.com/go-gitea/gitea/pull/38691 ("feat(api): add project APIs", silverwind, merged 2026-08-08), which covers the **API half only**. In 2025-04 lunny redirected the "webhook on column move" request in that thread to https://github.com/go-gitea/gitea/pull/30205. Several API attempts preceded it: https://github.com/go-gitea/gitea/pull/20208, https://github.com/go-gitea/gitea/pull/28111, https://github.com/go-gitea/gitea/pull/28209, https://github.com/go-gitea/gitea/pull/31769, https://github.com/go-gitea/gitea/pull/36831 (closed), https://github.com/go-gitea/gitea/pull/37036 and https://github.com/go-gitea/gitea/pull/36784 (merged). None of them added webhooks.
- https://github.com/go-gitea/gitea/issues/17925 (2021-12-07, **open**, labels `type/proposal`, `topic/webhooks`, `topic/projects`): asks for "a webhook that reflects any edits done to the board", plus admin-only locking of board moves. It has no comments and no design.
- https://github.com/go-gitea/gitea/pull/30205 ("feat: Allow automatic project actions on events", lunny, opened 2024-03-31, merged 2026-10-23) is the closest prior work. It added the notifier methods above and in-process project workflows, but no external events. Its review settled points that bear on webhooks: notifications fire once after commit, moving a card on an owner-level board requires read access to the issue, and workflows of closed projects do not run.
- Searching go-gitea/gitea for "project webhook", "kanban webhook", `project_card`, `projects_v2` and similar finds **no PR that ever implemented project webhooks**. (https://github.com/go-gitea/gitea/issues/16730 "Project Webhook fails" concerns a repo push hook and is unrelated.)

## 4. Design constraints for https://github.com/myers/gtx/issues/9

1. **Owner-level projects must not reach repo hooks.** GitHub sends `projects_v2_item` to organization hooks only. In Gitea, project read access is not implied by repo access (see scoping above). An owner-project item event should therefore use `EventSource{Owner: project.Owner}` with no repository, as the package precedent does, and go to owner and system hooks only. A repo hook with "send everything" would otherwise get it automatically (`HasEvent`, `models/webhook/webhook.go:172`). Repository projects can use `EventSource{Repository: repo}` (repo, owner and system hooks), as classic GitHub did.
2. **Owner hooks are already trusted with every repo's events,** because an owner project only holds issues of that owner's repos. Embedding the full `api.Issue` in an owner-hook payload therefore reveals nothing new. This differs from GitHub, which sends only `content_node_id`.
3. **Visibility filtering is doer-based, not recipient-based.** Payloads should not carry `projects`/`project_columns` lists of *other* projects. This matches the map's decision that issue payloads carry no projects.
4. **Actions cannot see owner-project events** without the unsolved "Actions without a repo" problem (`services/actions/notifier_helper.go:492-498`). GitHub dropped project triggers entirely. A Gitea trigger is plausible only for repository projects, delivered to the issue's repo.
5. **Column moves map cleanly onto the existing `IssueChangeProjectColumn`.** Add, remove and reorder need new or extended notifier signals: reorder is silent today, and bulk moves and deletes are silent by design.
6. **Position:** GitHub reports relative order (`previous_projects_v2_item_node_id`, classic `after_id`). Gitea stores an integer `sorting` (`services/projects/issue.go:200`), which is only meaningful once sorting is unique (https://github.com/go-gitea/gitea/pull/37701, open).
7. **Cost of a new event:** one interface method per chat convertor (nine files), plus API and web plumbing, swagger, locale and the template checkbox. A single `project_item` event with an `action` field, instead of several hook events, keeps that cost to one of each.
8. **Interaction with project workflows:** workflows run in-process from the same notifier signals. The design must say whether workflow-driven moves emit webhooks; `IsProjectWorkflowContext` makes either choice easy.
