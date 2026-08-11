name: cicd-deploy-checklist description: Use this skill when preparing a deployment, reviewing a CI/CD pipeline, working with database migrations (especially Alembic), or setting up background task processing. Trigger on requests like "review this deployment", "is this migration safe", "check the CI/CD pipeline", "set up a background task", "pre-deploy checklist", or any work involving database schema migrations, deployment automation, or background/async job processing.

# CI/CD & Deployment Checklist Skill

## Purpose

Encode a pre-deployment verification workflow, with specific attention to database migration safety (Alembic) and background task session hygiene — two of the most common sources of production incidents in backend services.

## Alembic migration safety checks

Before approving/running a migration, verify:

1. Reversibility: does `downgrade()` actually reverse `upgrade()`, or is it a no-op/pass? A migration with no real downgrade path is a risk — flag it even if not blocking.
2. Backward compatibility during rollout: if this is a rolling deployment (old and new code running simultaneously during rollout), does the migration break the OLD code? Common issue: dropping a column the old code still reads/writes. Prefer expand-contract pattern: add new column → deploy code using it → backfill → later migration drops old column.
3. Lock duration on large tables: does this migration do anything that takes a long table lock (adding a NOT NULL column with a default on a large table, adding an index without `CONCURRENTLY` on Postgres)? Flag for off-peak scheduling or a safer multi-step approach.
4. Data migrations mixed with schema migrations: schema changes and bulk data backfills in the same migration file make rollback harder and can time out. Prefer separating them.
5. Idempotency: if the migration needs to be re-run (e.g. after a partial failure), does it fail cleanly or corrupt state? Check for `IF NOT EXISTS` / existence checks where applicable.

## Background task session hygiene checks

For any background/async task (Celery, background workers, cron jobs):

1. DB session scope: is a fresh database session created per task execution, not reused across tasks or held open indefinitely? A shared session across tasks is a common source of stale-data and connection-leak bugs.
2. Explicit commit/rollback: does the task explicitly commit on success and rollback on failure, rather than relying on process-exit or an outer framework default?
3. Idempotency under retry: if the task queue retries failed tasks, does re-running the task from scratch produce the same end state (safe to retry), or could it double-process (e.g. double-charge, duplicate record)? Flag any task without a dedup/idempotency key.
4. Timeout and dead-letter handling: is there a max retry count and a defined behavior when a task permanently fails (dead-letter queue, alert, etc.), or does it retry forever / silently drop?

## Pre-deploy checklist (general)

Before marking a deploy ready:

* [ ] All migrations reviewed against the checks above
* [ ] CI passing on the exact commit being deployed (not a rebased/newer one)
* [ ] Feature flags default OFF for anything not fully tested in prod-like env
* [ ] Rollback plan documented — specifically, what happens to any in-flight background tasks if this deploy gets rolled back mid-way
* [ ] Any new environment variables/secrets confirmed present in target environment before deploy, not after

## Output format

Structure findings the same way as other review skills for consistency:

```
## Finding: [short title]
Severity: [Critical / High / Medium / Low]
Location: [migration file / task name]
Issue: [what's wrong]
Risk: [what could go wrong in production]
Fix: [concrete suggested change]
```
