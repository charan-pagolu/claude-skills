name: voice-agent-session-debug description: Use this skill when debugging multi-turn conversational or voice agent issues — context window growth, session state leaking between turns or between users, unexpected behavior that only appears after several turns, or turn-boundary bugs. Trigger on requests like "the agent forgets context after turn N", "session state is leaking", "this only breaks on long conversations", "context window is filling up too fast", or any debugging session involving a multi-turn conversational agent's session/state management.

# Voice/Conversational Agent Session Debugging Skill

## Purpose

Structured debugging workflow for multi-turn agent issues, focused on the failure modes specific to long-running conversational sessions: state leakage, context bloat, and turn-boundary bugs that don't show up in single-turn testing.

## Debugging workflow

### 1. Reproduce with turn count, not just "it broke"

Before diagnosing, establish:

* At what turn number does the issue first appear?
* Is it deterministic at that turn count, or does it vary by content?
* Does it happen in a fresh session every time, or only in reused/resumed sessions?

This distinguishes context-window issues (turn-count-dependent) from state-leak issues (session-reuse-dependent) early.

### 2. Check session boundary hygiene

* Is session state (conversation history, user context, tool results) correctly scoped per session ID, or is there any shared mutable state (module-level variables, unscoped caches) that could leak between concurrent sessions?
* If using a session store (Redis, in-memory dict, DB), verify TTL/cleanup logic — stale sessions accumulating unbounded is a common memory leak and can also cause "ghost context" from old conversations bleeding in.

### 3. Context window inspection

* What's actually being sent to the model each turn? Log or dump the full message list at the point of failure — don't assume what's in context, verify it.
* Check for: duplicated tool results being re-appended each turn, full audio/transcript history retained when only a summary is needed, system prompt being re-injected redundantly.
* If context is growing unbounded, identify: is anything summarizing or truncating older turns, or is it pure accumulation?

### 4. Turn-boundary state bugs

* Does any state get mutated mid-turn that should only be committed after the turn fully completes (e.g. partial tool call results being treated as final)?
* For voice specifically: check for race conditions between speech-to-text finalization and the agent's turn-taking logic — a common bug is the agent processing a partial/interim transcript as if it were final.

### 5. Isolate: model vs infrastructure

* Does the same failing conversation reproduce with a scripted/replayed transcript (bypassing live audio/STT)? If yes, it's a logic/context bug. If it only fails live, suspect timing/infrastructure (race conditions, interim transcript handling).

## Output format

Summarize findings as:

```
Turn where issue appears: [N]
Reproducible: [always / intermittent / session-reuse only]
Likely category: [context bloat / state leak / turn-boundary race / other]
Evidence: [what you found — e.g. "message list at turn 12 contains duplicate tool_result blocks from turns 4, 7, 9"]
Suggested fix: [concrete change]
```

## What NOT to do

* Don't guess at fixes before confirming the actual message/context content at the failure point — conversational bugs are rarely obvious from code review alone; always ask to see or generate a logged reproduction first.
