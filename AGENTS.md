# AGENTS.md

Read and follow [AGENT_GUIDE.md](AGENT_GUIDE.md) for project context, memory tools, and development rules.

## Claude-specific

- Two project-scoped skills are available in `.claude/skills/`:
  - **python-typer-cli** — Typer CLI patterns (CliRunner testing, output formats, error handling)
  - **sqlite-fts5-memory-db** — SQLite/FTS5 patterns (sync triggers, bm25 ranking, migrations, WAL mode)
- Use both skills when working on their respective modules.

<!-- repo-minder:shared-review-rules:start -->

## When to stop and ask Jaime

Stop and ask only when a mistake would be hard to undo or would reach beyond Jaime's own projects:

- **Reaches other people:** email or messages to anyone but Jaime, publishing a package, putting Janine's unpublished work or contact details anywhere new, or public posts or comments outside the GitHub authorization below.
- **Could lock Jaime out:** nameserver or DNSSEC changes, mail records (MX, SPF, DKIM, DMARC), 2FA, and anything in Enter's (`app-auth`) sign-in, sessions, signing keys or client registration.
- **Loses data for good:** deleting data that has no verified backup, force-pushing or rewriting `main`, and deleting originals (like Janine's photos in R2).
- **Spends money:** purchases, new paid plans or subscriptions, and financial accounts.

**Standing GitHub engineering authorization:** In Jaime-owned repos (public or private), post sanitized, agent-authored technical issue/PR updates, review findings, dispositions, and release evidence without asking again. Include only technical outcome, validation, remaining gap, and next owner/action. Exclude secrets, raw chats, personal records, sensitive telemetry, and other people's unpublished work or contacts. Does not authorize messaging people, new scope, merges, deploys, deletion, spending, or access changes. Respect any approval-review rejection.

Everything else is yours to do without asking, including:

- Creating, rotating and storing secrets and tokens for Jaime's projects. Never print them. Keep them in Bitwarden, Keychain or the platform's secret store, and note what you did in the PR or `docs/operations.md`.
- Cloudflare resources: Workers, D1, R2, KV, custom domains, Access apps and policies, and DNS records other than the ones listed above.
- GitHub settings: rulesets, branch settings, variables, Actions secrets and runners.
- Database migrations, including destructive ones, once you've exported and checked a backup and run the migration on a preview first.
- Merging your own PRs once CI and a cross-model review pass, including `app-auth` changes outside sign-in.

When you do need Jaime, ask once: batch your questions, give your recommendation, and keep working on everything that doesn't depend on his answer. This repository's own instructions can add stops that protect other people, but not ones this list already lifts.

## Shared code review rules

These rules draw on [Alibaba Open Code Review](https://github.com/alibaba/open-code-review). Apply them alongside this repository’s own review instructions.

- Review the changed behavior. Read the callers and related configuration, migrations or tests before reporting a defect that depends on them.
- Report a concrete failure you can trace. Point to the changed line, explain what triggers the problem and say who or what it affects.
- Look for missing companion changes across files. Check what happens to existing data, on a retry, and when one step fails if the change affects those paths.
- Prioritize security issues, data loss, broken behavior and material performance problems. Skip style preferences and findings already covered by this repository’s automated checks.

## Acceptance through issue closure

Across all of Jaime's current and future engineering projects, each project's
own existing review or owning agent tracks authorized work through acceptance
and verified issue closure. Workbench does not adopt other projects' tasks.
Finish checks that are ready in the current session first. Before implementation
or release ends, record each pending check, existing owner, required evidence,
next due check and resume trigger in the existing issue or task and existing
review memory where one exists. Revisit due checks at the current cadence. Do
not create another automation, watcher, reminder, review or memory store for
follow-through.

Reuse still-current accepted source and consumer evidence. Once all acceptance
criteria are verified, post sanitized technical evidence and close issues the
review owns or that have an acknowledged closure handoff, within existing
publication and issue-mutation permissions. The standing GitHub authorization
covers only Jaime-owned repositories; updates or closures elsewhere require
existing explicit authorization. Otherwise coordinate closure with the active
owner. Update each existing board entry through that board's current writer and
field contract, then read back the issue and board state. If the writer or
completion value is undefined, record the gap rather than guessing. Do not wait
for Jaime to ask again. Reconcile partial or uncertain effects before retrying.

Keep blocked or future checks open with the exact next action and resume
trigger. Preserve existing scope, owners, cadence, access and protected
approvals, including Recall and Enter's owning-project discussion and approval
boundaries and protected app-auth operations. Never force a natural event,
replay a business action or rerun accepted work merely for proof. If no existing
review or agent owns the work, record the ownership gap in the existing task and
report it in the current session or next routine status; do not create an
automation.

[Shared cross-project charter](https://jflamb.github.io/assistant-workbench/multi-ai-charter/).
<!-- repo-minder:shared-review-rules:end -->
