# Delivery setup and implementation plan

Configured 10 October 2026. This records actual setup separately from work still awaiting activation. Product authority: [project charter](https://github.com/arudaev/THD-Room-Finder/blob/main/PROJECT-CHARTER.md); contributor rules: [CONTRIBUTING.md](https://github.com/arudaev/THD-Room-Finder/blob/main/CONTRIBUTING.md).

## Project and scope

[THD Room Finder — Campus Study](https://github.com/users/arudaev/projects/8) contains a table, delivery board and roadmap. Fields include Status, Priority, Phase, assignees, linked PRs, native parent/sub-issue progress, Start date, Target date and Completed date. Target dates are deliberately unset; milestones express scope rather than invented deadlines.

| Issue | Scope | Initial state |
|---|---|---|
| [#15](https://github.com/arudaev/THD-Room-Finder/issues/15) | Planning and contributor setup | In progress |
| [#16](https://github.com/arudaev/THD-Room-Finder/issues/16) | M1 individual room focus and cohort discovery epic | Ready |
| [#17](https://github.com/arudaev/THD-Room-Finder/issues/17) | Service architecture, isolation and budgets | Ready |
| [#18](https://github.com/arudaev/THD-Room-Finder/issues/18) | Remembered identity, degree/batch and audience | Blocked by #17 |
| [#19](https://github.com/arudaev/THD-Room-Finder/issues/19) | Individual focus lifecycle | Blocked by #18 |
| [#20](https://github.com/arudaev/THD-Room-Finder/issues/20) | Authorized summaries and cohort-aware ranking | Blocked by #18/#19 |
| [#21](https://github.com/arudaev/THD-Room-Finder/issues/21) | Components, colors and map/list interaction | Ready for design |
| [#22](https://github.com/arudaev/THD-Room-Finder/issues/22) | Integrated privacy, cost and device verification | Blocked by #19/#20/#21 |
| [#23](https://github.com/arudaev/THD-Room-Finder/issues/23) | M2 multi-person and advance coordination | Later |
| [#24](https://github.com/arudaev/THD-Room-Finder/issues/24) | M3 verified organizations and events | Later |
| [#25](https://github.com/arudaev/THD-Room-Finder/issues/25) | M4 useful places and selected campus coverage | Later |
| [#26](https://github.com/arudaev/THD-Room-Finder/issues/26) | Scoped custom project automation activation | Blocked on merged workflow and credential |

#17–#22 are native sub-issues of #16. Blocking relationships use GitHub issue dependencies, not just prose. Labels describe type, area, later scope and design needs; Status lives on the board. Assign responsibility when work starts rather than assigning every future issue to the maintainer.

## Automation: active versus prepared

Native project workflows auto-add this repository's open issues/PRs and sub-issues, set newly added items to Backlog, linked PR work to In progress, requested changes to In progress, approved review to In review, and closed issues/merged PRs to Done. Reopened items return to Ready. Automatic issue closing from dragging a card to Done is disabled: a board move must not bypass review or close an epic prematurely.

The checked-in `project-sync.yml`/`project-sync.cjs` add draft-versus-ready review transitions, explicit linked-issue updates and start/completion dates. They are **prepared, not active**: they run from the default branch only after this PR is merged, and need a dedicated `PROJECTS_TOKEN`. No existing broad CLI/admin token is copied into Actions. Without that secret the workflow explains the missing setup and makes no API mutation.

Before activation, supply a project-capable credential limited to the required repository/project operations; prefer an appropriately authorized GitHub App where supported. Verify the credential model against [GitHub's Projects Actions guidance](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/automating-projects-using-actions). Disable overlapping native Item added, Item closed and PR-linked status setters once custom synchronization is tested, retaining native auto-add, review signals and reopen handling. Confirm draft → ready → changes requested → approved → merged and closed-unmerged behavior on a disposable test issue/PR. A merge into another stack layer does not close the child issue: delivery to `main` and explicit issue closure determine completion. Record the activation result in the tracking task; do not claim full automation merely because YAML exists.

Native workflows do not automatically release dependency-blocked cards or populate all date fields. Review blockers at triage; custom completion dates require activation. GitHub's standard Created/Updated/Closed timestamps remain available now.

## Branches, stacks and previews

Use `main` plus issue branches and Vercel PR previews. No permanent `dev` branch is required for this flow; existing `dev` work is preserved. CI now accepts PRs against any base so every stack layer is checked. Keep a coherent issue/PR per stack layer; independent issues stay independent. The official [github/gh-stack](https://github.com/github/gh-stack) extension was upgraded to **v0.2.1**. Native stacks reached [general availability on 6 October 2026](https://github.blog/changelog/2026-10-06-stacked-pull-requests-generally-available/); same-repository branches are required. See CONTRIBUTING for commands and branch/commit conventions. Agents never merge stacks or enable auto-merge.

Vercel previews must use preview credentials and isolated test data. A PR preview alone does not isolate a database. No production service, database, schema, credentials or deployment settings were changed in this task.

## Database staging decision

The reported paid Supabase account does not establish this project's current plan, branching entitlement or spend limit. [Supabase branching](https://supabase.com/docs/guides/deployment/branching) provides separate instances/credentials, with data-less branches by default and optional synthetic seeds. Ephemeral PR branches and persistent staging branches have different lifetimes. [Branch usage](https://supabase.com/docs/guides/platform/manage-your-usage/branching) is billed separately and is not covered by Spend Cap.

M1-S1 must verify the actual project/region/plan, auth redirect allowlist, RLS, synthetic users, branch cleanup, preview environment bindings, migration review and explicit spend limits before enabling integration. Start with the simplest isolated preview database justified by cost; do not create one branch per PR by default. Production users/data never seed previews. Integration auto-deployment of migrations to production must remain under maintainer control.

## Documentation publication

`docs/` is a separate wiki Git repository/submodule. This task pushes a documentation task branch there, then records its commit in the parent planning PR. The maintainer reviews/publishes the wiki default branch separately; no agent merges or rewrites it. Root charter/contributor files remain directly reviewable in the parent PR.
