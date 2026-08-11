name: authz-review description: Use this skill when reviewing backend code, API endpoints, or system designs for authorization and access-control gaps. Trigger on requests like "review this endpoint for security", "check the permission logic", "audit this for authorization gaps", "does this API handle access control correctly", or when reviewing any code that grants, checks, or evaluates permissions for human users or AI agents. Also trigger when designing new authorization logic, RBAC/ABAC systems, or reviewing code where an AI agent acts on behalf of a human user.

# Authorization Review Skill

## Purpose

Systematically review code for authorization gaps, with special attention to the failure modes that matter most in systems where both humans AND AI agents can request access: implicit privilege inheritance, fail-open defaults, and missing audit trails.

## Review checklist (apply in this order)

### 1. Fail-open vs fail-closed

* Does every code path that can't resolve a permission default to DENY?
* Look for `if not found: return True` or similar — this is a common silent fail-open bug. Flag it immediately, it's the highest-severity finding.

### 2. Agent vs human privilege boundaries

* If the code has any concept of an "agent" or "automated" actor acting on behalf of a human, check: does the agent's permission check use the agent's OWN role/scope, or does it fall back to the human principal's permissions?
* Red flag pattern: `permissions = user.permissions` used inside a code path that also handles agent-initiated requests. This means an agent silently inherits full human privilege — flag as a privilege escalation risk even if no exploit is demonstrated.
* Good pattern: agent identity is a distinct principal with its own scoped role (e.g. `agent:readonly`), and human roles are never checked when the requester `is_agent == True`.

### 3. Resource + action granularity

* Is the permission check scoped to (resource, action) or just (resource)? A check that only asks "can this subject touch invoices" without distinguishing read vs write vs delete is too coarse — flag it.

### 4. Auditability

* Does every allow/deny decision get logged with: subject id, resource, action, decision, and WHICH rule/role matched?
* If only denials are logged (not allows), flag this — compliance and incident response usually need both.

### 5. Where the check actually happens

* Is the authorization check enforced server-side, at the point of action, or only in UI/client code? Client-side-only checks are always a finding, regardless of framework.
* Is the check done once at session start and cached, or re-evaluated per request? Stale cached permissions after a role change is a common bug — ask how permission changes propagate.

## Output format

When reviewing, structure findings as:

```
## Finding: [short title]
Severity: [Critical / High / Medium / Low]
Location: [file:line or endpoint]
Issue: [what's wrong, in plain terms]
Risk: [what could go wrong because of it]
Fix: [concrete suggested change]
```

Order findings by severity, critical first. Don't pad the review with low-value stylistic nitpicks — focus on things that would actually cause a privilege escalation, data leak, or missed audit trail.

## What NOT to do

* Don't rewrite the whole auth system unprompted — flag issues and suggest fixes, let the user decide the scope of the change.
* Don't assume a framework's default is secure — verify (e.g. some ORMs default to permissive scopes unless explicitly restricted).
