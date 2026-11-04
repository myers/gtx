# Optimistic locking across all issue fields

Research for https://github.com/myers/gtx/issues/5 (map: https://github.com/myers/gtx/issues/1).

**Question.** Could Gitea's optimistic locking cover every issue and PR mutation, not only the body? What would that cost?

**Short answer.** Yes, for every field except a PR's base branch, and that one already has its own compare-and-swap. The database part is easy. Every issue mutation is DB-only, already runs in `db.WithTx`, and nests into an outer transaction. The hard part is the side effects. Each service fires `notify_service.*` right after its own transaction. Some notifiers run git synchronously (Actions workflow detection), and some write more issue changes (project workflows). Inside an outer transaction those calls would run before the commit. So a full fix needs one of two changes: an after-commit hook in `models/db`, or services that return their notifications instead of firing them. A version counter alone does not fix partial writes. It only makes a stale write detectable. Neither GitHub nor GitLab offers write preconditions on its public REST issue or MR update endpoint.

Sources are pinned to go-gitea/gitea `origin/main` at `ab295e62e4c708d87600efa77fca44195bacfa17` (fetched 2026-11-04) unless noted.

## 1. What exists today

- `Issue.ContentVersion` is an `int` column (`models/issues/issue.go:68`). Only body edits increment it. `ChangeIssueContent` runs a compare-and-swap, `UPDATE ... SET content, content_version WHERE content_version = ?`, and returns `ErrIssueAlreadyChanged` when no row is affected (`models/issues/issue_update.go:316-339`).
- Comments carry their own `ContentVersion`, with the same CAS (`models/issues/comment.go:326`, `:1202-1204`).
- `EditIssue` (`routers/api/v1/repo/issue.go:647`) and `EditPullRequest` (`routers/api/v1/repo/pull.go:556`) fail fast with 409 when `form.ContentVersion` differs from the loaded value. They then apply each field in sequence, and each field change commits separately. The TODO at `issue.go:706` reads: "wrap all mutations in a transaction to fully prevent partial writes."
- The fail-fast check is read-then-act. Two requests can both pass it. After that, only the body CAS stops the second one, and only when that request changes the body.
- Close and reopen already use a state CAS: `WHERE is_closed = ?` returns `ErrIssueAlreadyChanged` (`models/issues/issue_update.go:77-83`, `:113-119`).
- `UpdatedUnix` is an xorm `updated` column (`models/issues/issue.go:94`). `CreateComment` bumps it through `updateCommentInfos`, which ends with `UpdateIssueCols(ctx, opts.Issue, "updated_unix")` (`models/issues/comment.go:967`). Most mutations write a timeline comment, so most of them bump it, but only to the second.
- Gitea has no `If-Match` support anywhere. `modules/httpcache` only handles `If-None-Match` and `If-Modified-Since` for GET caching (`modules/httpcache/httpcache.go:57`).
- The web UI's body editor also sends `content_version` (`routers/web/repo/issue.go:307`). Bumping `content_version` on non-body changes would therefore cause false "already changed" errors in the web editor.

### Upstream discussion

On https://github.com/go-gitea/gitea/pull/37035 (merged 2026-03-30), bircni noted that a stale `content_version` still let `ChangeTitle` persist before the 409 (https://github.com/go-gitea/gitea/pull/37035#discussion_r3006818648). wxiaoguang replied (https://github.com/go-gitea/gitea/pull/37035#discussion_r3007044625):

> To "completely" fix, it needs transaction (but it is a more complex problem for PR because there are git operations)
> I'd like to suggest to keep the things simple. We can just move the "ChangeContent" to before "ChangeTitle" to make it fail fast.
> At least, it doesn't make the situation worse: old code can still partially succeed and then fail in `UpdateAssignees`, `RemoveDeadline` and even more.

The PR shipped the fail-fast pre-check and the TODO. Searches of go-gitea/gitea issues for "optimistic locking", "If-Match", "ETag issue", "content_version" and "lost update" found no other relevant issue.

## 2. Mutation inventory

The table covers the API edit paths, plus the column moves from the project API (`routers/api/v1/api.go:791-794`). "Own tx" means the mutation already runs in `db.WithTx`. Because `WithTx` reuses a transaction already in the context (`models/db/context.go:143-154`), each of these would join an outer transaction unchanged.

| Mutation | Entry point | Git operations? | Own tx | Could share one transaction? |
|---|---|---|---|---|
| Title | `issue_service.ChangeTitle` → `issues_model.ChangeIssueTitle` (`services/issue/issue.go:92`) | DB: no. Removing a PR's WIP prefix runs `PullRequestCodeOwnersReview`, which opens the base repo and reads CODEOWNERS (`services/issue/issue.go:121`, `services/issue/pull.go:268`) | yes | Yes. Move the CODEOWNERS step after the commit; it already runs after the DB write. |
| Body | `ChangeContent` → `ChangeIssueContent` (`issue_update.go:316`) | no | yes, with CAS | Yes |
| Ref | `ChangeIssueRef` | no | yes | Yes |
| Deadline | `issues_model.UpdateIssueDeadline` (`issue_update.go:531`), called straight from the router and writes a comment | no | yes | Yes |
| Assignees | `UpdateAssignees` (`services/issue/assignee.go`), toggles in one tx, then notifies | no | yes | Yes |
| Milestone | `ChangeMilestoneAssign` (`services/issue/milestone.go`), updates counters and writes a comment | no | yes | Yes |
| Labels (PR edit) | `EditPullRequest` calls `issues_model.ReplaceIssueLabels` directly (`pull.go:712`) and sends no label notification | no | yes | Yes |
| Labels (issue) | `/issues/{index}/labels` endpoints (`services/issue/label.go`); `EditIssue` has no labels field | no | yes | Yes, if folded into the edit |
| State | `CloseIssue` / `ReopenIssue` (`services/issue/status.go`), with `is_closed` CAS and stopwatch | no | yes | Yes |
| Projects | `AssignOrRemoveProjects` → `IssueAssignOrRemoveProject` (`models/issues/issue_project.go:70`) | no | yes | Yes |
| Column move or sorting | `services/projects/issue.go` (`AddIssueToColumn`, `MoveIssueToColumn`, `MoveIssuesOnProjectColumn`), writes `CommentTypeProjectColumn` | no | yes | Yes; a separate endpoint today |
| PR base branch | `pull_service.ChangeTargetBranch` (`services/pull/pull.go:226`) | **yes**: takes a global per-PR lock (`:227`), runs `IsHeadEqualWithBranch` (`:271`) and `checkPullRequestBranchMergeable` (`:303`), then a short tx with its own CAS, `UpdateColsIfNotMerged` (`:317`) | its final write | **Not well.** Git work inside a DB transaction holds row locks, and on SQLite the single write lock, for the whole merge check, and rollback can't undo it. Keep the git work outside, as today. |
| PR allow-maintainer-edit | `pull_service.SetAllowEdits` → `UpdateAllowEdits` | no | single UPDATE | Yes |
| Delete | `issue_service.DeleteIssue`, which runs `git.RemoveRef` after the tx (`services/issue/issue.go`) | yes, after the tx | yes | Not part of PATCH |

### The real obstacle: notifications

Every service above calls `notify_service.*` right after its own `WithTx`. Notifiers are called synchronously (`services/notify/notify.go:30` registers them, and each `notify_service` function loops over them inline). In an outer transaction, the inner `WithTx` does not commit, so these calls would run **before the outer commit**:

- The Actions notifier opens the git repo and runs `DetectWorkflows` synchronously (`services/actions/notifier_helper.go:124-207`). That is git I/O inside the transaction.
- The project workflow notifier mutates the issue again: column moves, labels, close or reopen (`services/projects/workflow_notifier.go:144-170`). Those writes would join the caller's transaction.
- Webhooks, mail, UI notifications and websockets would be queued for changes that might still roll back.

`models/db` has no after-commit hook. Searching for `AfterCommit`, `OnCommit` and `AfterTx` finds nothing relevant.

So wxiaoguang's "git operations" concern holds for PR base-branch changes. For every other field the cost is the notification plumbing, not git.

## 3. Designs and their costs

### A. One transaction per PATCH, with deferred notifications (fixes partial writes)

Open `db.WithTx` in `EditIssue` and `EditPullRequest`. The first statement takes the row lock and checks the version, for example `UPDATE issue SET version = version + 1 WHERE id = ? AND version = ?`. All field mutations then run inside the transaction. Notifications fire after the commit.

- **Cost:** add an after-commit queue to `models/db` (for example `db.AfterTx(ctx, func())`, run on commit and dropped on rollback). Then change about ten services to register their `notify_service` calls through it. Every caller that is not in a transaction keeps working, because the hook runs right away when no transaction is open.
- **PR base branch:** run `ChangeTargetBranch` outside the transaction, either first (its own CAS protects it) or reject it together with a version precondition. This leaves one documented non-atomic field.
- **Risk:** a longer transaction per PATCH. Fine on Postgres and MySQL. On SQLite all writers wait for it, but it holds no git work, so it stays short.
- **Upstream appeal:** it resolves the TODO the maintainers wrote. It also fixes the existing problem that a later `UpdateAssignees` failure leaves earlier fields written.

### B. One version that every mutation bumps (detects stale writes)

Add a new `issue.version` column, or reuse `updated_unix`, and bump it in every mutation path: API, web, project workflows, Actions bot and migrations. Each write then compare-and-swaps against it.

- **Do not reuse `content_version`.** The web body editor relies on it (`routers/web/repo/issue.go:307`), and a label change would make an open edit form fail. A new column needs a migration and a field in the API structs.
- **Cost:** touch every write path, more than ten model functions, and keep it that way as the code changes. A missed path silently weakens the guarantee.
- **Limit:** without A, a multi-field PATCH can still pass the check and then write only some of its fields. B catches lost updates between clients. It does not make one request all-or-nothing.

### C. `updated_unix` as the precondition (`If-Unmodified-Since`)

It already exists and the API already returns it. Comments bump it on most changes (`comment.go:967`).

- **Cost:** nearly zero to expose.
- **Limit:** one-second resolution, so two writes in the same second collide. Not every write path is guaranteed to bump it. It is only usable as a coarse guard.

### D. HTTP `ETag` plus `If-Match`

Serve an `ETag` on GET for an issue or PR. On PATCH, return 412 when `If-Match` does not match.

- The ETag needs a source: either B's version (cheap), or a hash of the full representation. A hash means loading labels, assignees, projects and milestone on every check.
- The check-then-write race is the same as today's fail-fast, unless it runs inside A's transaction against a version column.
- **Cost:** the same as B plus header plumbing. The gain is standard HTTP semantics, so generic clients and proxies understand it. Gitea has no `If-Match` code today.

### E. Targeted atomic operations (cheapest for claims)

Add conditional single-field operations: move a card only if it is still in column X, assign only if unassigned, or a `from_column_id` field on the project issue move endpoint. Each is one CAS in its existing transaction, with no cross-field work.

- **Cost:** small, local and easy to review.
- **Limit:** it does not answer "every field". It does cover the claim and lock use case in https://github.com/myers/gtx/issues/10.

### Rough ranking

E is cheapest and directly useful. A + B (with D as the header form of B) is the complete answer. Its cost is mostly the after-commit notification refactor plus one migration. C works as a stopgap. Changing `content_version`'s meaning is not viable.

## 4. Precedents

### GitHub

- REST conditional requests only cover reads. ["Best practices for using the REST API"](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api) describes `etag` with `if-none-match` and `last-modified` with `if-modified-since` returning 304. It also says: "Conditional requests for unsafe methods, such as `POST`, `PUT`, `PATCH`, and `DELETE` are not supported" unless an endpoint's docs say otherwise.
- ["Update an issue"](https://docs.github.com/en/rest/issues/issues#update-an-issue) documents no version field and no `If-Match` header. Its listed responses are 200, 301, 403, 404, 410, 422 and 503, with no 409 or 412. `labels` and `assignees` replace the whole set, last write wins.
- So GitHub offers no optimistic locking for issue edits. gh-compatible gtx commands cannot rely on one.

### GitLab

- The `issues` and `merge_requests` tables both have `lock_version integer DEFAULT 0` (gitlab-org/gitlab `db/structure.sql`, master, fetched 2026-11-04). That is Rails optimistic locking: every save of the row checks and increments it.
- The web UI uses it. The MR controller permits `:lock_version` (`app/controllers/projects/merge_requests/application_controller.rb:98`). `IssuableBaseService#update` copies the client's `lock_version` onto the record before saving (`app/services/issuable_base_service.rb:322`). `IssuableActions` rescues `ActiveRecord::StaleObjectError` and returns 409 with "Someone edited this ... at the same time you did" (`app/controllers/concerns/issuable_actions.rb:72-73`, `:200-215`). `realtime_changes` sends `lock_version` to the frontend (`:85`).
- The public REST API does not expose it. ["Update an issue"](https://docs.gitlab.com/api/issues/) and ["Update a merge request"](https://docs.gitlab.com/api/merge_requests/) list no `lock_version` or precondition parameter. The only general 409 the MR doc lists is "if a resource lock conflict exists."
- The REST precondition GitLab does have is git-shaped. "Merge a merge request" takes `sha`: "If present, this SHA must match the HEAD of the source branch." When it doesn't, the response is `409 SHA does not match HEAD of source branch`. The file API has a similar optional `last_commit_id` (https://gitlab.com/gitlab-org/gitlab-ce/merge_requests/11694).
- Limit, inferred from how Rails optimistic locking works: `lock_version` guards only saves of the issue or MR row. Labels and assignees live in join tables. Whether their changes bump the row was not verified.

### Takeaway

Neither GitHub nor GitLab offers write preconditions on its public REST issue or MR update endpoint. GitLab's design is the closest to B: one row version, checked on save, returning 409, used only by its own web UI. A Gitea PR that adds a whole-issue version would go beyond both, so it needs to make its own case.

## 5. Open points

- Whether reordering cards inside one column writes a comment, and so bumps `updated_unix`, was not checked. That matters only for design C.
- The web UI mutation handlers (`routers/web/repo/issue.go` and others) take the same service paths. They were not inventoried one by one.
