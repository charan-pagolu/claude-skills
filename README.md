# claude-skills

A collection of Claude Code skills for backend security review, healthcare data validation, conversational agent debugging, and deployment safety.

## Skills

### authz-review
Reviews backend code, API endpoints, and system designs for authorization and access-control gaps. Focuses on fail-open defaults, human/agent privilege boundary confusion, coarse-grained permission checks, and missing audit trails.

### fhir-resource-validator
Validates FHIR resource payloads for structural correctness, generates safe synthetic test fixtures, and reviews code for HIPAA-unsafe logging of clinical data (e.g. full resource bodies leaking into application logs or error trackers).

### voice-agent-session-debug
A structured debugging workflow for multi-turn conversational and voice agents, targeting session state leakage between users, unbounded context window growth, and turn-boundary race conditions.

### cicd-deploy-checklist
A pre-deployment review checklist covering Alembic migration safety (reversibility, rollout compatibility, lock duration) and background task session hygiene (DB session scope, commit/rollback, retry idempotency).
