# ADR-0064: AI: `RunContext` — Explicit Per-Run State for Tools and Nested Runs

**Date:** 2026-12-16
**Status:** Proposed

## Context

A multi-agent request is a tree of runs: a parent `chat()` calls an `AgentTool`,
which calls the sub-agent's `chat()`, which may call more tools. Issue
WebFiori/ai#215 asks for four things across that tree: the real cost
(#216, #217), connected status events (#218), bounded work (#220), and fewer
model turns (#221). #219 adds per-run tool resolution and run hooks.

Each of these needs state that belongs to **one run**, not to a tool or a
client. The library has no object for that. It passes per-run state to tools in
three ad hoc ways:

1. **Setters on the shared tool instance.** `AbstractClient::executeTools()`
   calls `AgentTool::setCancellationToken($token)` before `execute()` and
   `setCancellationToken(null)` in a `finally` (ADR-0057), and
   `setConversationContext($messages)` for `FULL_HISTORY` agents (ADR-0045).
2. **`instanceof AgentTool` branches in the client.** `executeTools()` has three
   (conversation context, set token, clear token).
3. **State on the client instance.** The status emitter, log callback and
   metrics callback belong to the client, so every run on that client shares
   them.

These work for one level of nesting and break beyond it:

- **Not re-entrant.** If agent A calls B and B calls A through the same
  `AgentTool` instance, the inner `finally` runs `setCancellationToken(null)` and
  the outer run silently loses its cancellation token. The same applies to
  `setConversationContext()`.
- **No place for per-run counters.** Depth, calls per run and a result collector
  cannot live on a shared tool or client without leaking between runs.
- **Events cannot be attributed.** A nested `chat()` on the same client emits
  into the same emitter. A consumer sees `completed` from the inner run and
  cannot tell it from the outer one (#218).
- **Every new feature adds another setter** and another `instanceof` branch.

`ToolInterface::execute(array $arguments)` is implemented by every user tool, so
it cannot gain a parameter without a breaking change.

## Decision

Introduce an immutable `RunContext` object that represents one `chat()` or
`streamChat()` run. It is created by the loop, passed to tools as an argument,
and handed to nested runs through a chat option. Nothing is stored on tools.

### 1. The `RunContext` object

`RunContext`, `RunStats`, `RunTrace` and `RunResult` live in the new namespace
`WebFiori\Ai\Run`. `RunAwareToolInterface` lives in `WebFiori\Ai\Tool`, next to
`ToolInterface`, so tool authors find both in one place.

```php
namespace WebFiori\Ai\Run;

final class RunContext {
    public function getRunId(): string;                      // unique per run
    public function getDepth(): int;                         // 0 = top-level run
    public function getAgent(): ?string;                     // null at the top level
    public function getParentRunId(): ?string;
    public function getParentToolCallId(): ?string;          // tool call that started this run
    public function getToolCallId(): ?string;                // tool call being executed in this run
    public function getCancellationToken(): ?CancellationToken;
    public function getStats(): RunStats;                    // shared by the whole run tree
    public function getTrace(): RunTrace;                    // what this run did (its own)
    public function withToolCall(string $toolCallId): self;  // copy for executing one tool call
    public function child(?string $agent = null): self;      // context of a nested run
}
```

The loop gives a tool a context made with `withToolCall()`, so the tool does not
need the call id as a separate argument. `child()` records that id as the
parent tool call of the nested run.

- A context never changes after construction. `withToolCall()` returns a copy
  with the same run id and the given tool call id. `child()` returns a new
  context with `depth + 1`, a new run id, and the same `RunStats` and
  cancellation token.
- `RunTrace` is owned by one run. The tool loop records the requests it sends and
  the tools it calls, with their outcome. Whoever starts a nested run reads the
  child's trace afterwards to build its `RunResult`. Copies made with
  `withToolCall()` share the trace, because they are the same run.
- `RunStats` is the only mutable object shared across runs. It is created once per top-level run
  and shared by every child. It holds the agent call counter, the configured
  limits (`maxDepth`, `maxCalls`, from #220) and the list of `RunResult` values
  collected from nested runs (#217).

### 2. Where a context comes from

- `chat()` and `streamChat()` read `ChatOption::RUN_CONTEXT`. When it is absent,
  they create a root context (depth 0, new `RunStats`). When it is present, they
  use it as the context of this run.
- The option is public so that an application can pass a context into a nested
  `chat()` it makes itself from a tool handler. This is how same-client nesting
  (#218) is attributed.

### 3. How tools receive it

Add an **optional** interface. `ToolInterface` is unchanged.

```php
namespace WebFiori\Ai\Tool;

use WebFiori\Ai\Run\RunContext;

interface RunAwareToolInterface extends ToolInterface {
    public function executeInRun(array $arguments, RunContext $run): string|ToolResponse;
}
```

`executeTools()` calls `executeInRun()` when the tool implements the interface,
and `execute()` otherwise. Existing tools are unaffected. `AgentTool` implements
the interface. Its cancellation token, conversation context and counters come
from the arguments of that call, not from its fields.

### 4. How nested runs and events use it

- `AgentTool::executeInRun()` calls the sub-agent with
  `ChatOption::RUN_CONTEXT => $run->child($this->name)`. The nested
  `chat()` then runs at `depth + 1` with the same `RunStats`.
- Every event the loop emits goes through one helper in `AbstractClient` that
  tags it with `RunContext::tag()`: `run_id` always, and for nested runs `depth`,
  `parent_tool_call_id` and, for an agent, `agent`. Keys the event already has
  are kept. Top-level events gain only `run_id`.
- The root context holds the emitter of the client that started the request (its
  event sink). Every nested run sends its tagged events there, so the consumer of
  the request sees the whole tree. A nested run on a client with a different
  emitter also emits its events to that emitter, untagged, as before.
- `AgentTool` emits `AGENT_STARTED`, `AGENT_COMPLETED` and `AGENT_FAILED` on the
  calling run, with `agent`, `tool_call_id`, `duration_ms`, `ok` and `error`.

### 5. What each part of the epic builds on it

| Issue | Uses |
|-------|------|
| #217 nested usage and tool calls | `AgentTool` adds a `RunResult` to `getStats()`; the top-level response exposes them |
| #218 tagged events | per-run emitter reads `getAgent()`, `getDepth()`, `getParentToolCallId()` |
| #219 tools resolver and hooks | `setToolsResolver()` and `setRunHooks()` receive the `RunContext`; the after hook always runs and gets the `RunResult` |
| #220 depth and call limits | `RunStats::findExceededLimit()` returns a `RunLimit`; `AgentTool` returns an error result and emits `AGENT_LIMIT_REACHED`; a nested `chat()` past the depth limit throws `RunLimitException` |
| #221 final tool result | `ToolResponse::final()` and the `AgentTool` `finalAnswer` option; does not need the context |

Those issues keep their own acceptance criteria. This ADR fixes the shared
mechanism, not their public API.

### 6. Results survive caching and serialization

Nested run results collected in `RunStats` are plain value objects (`RunResult`):
agent name, model, `Usage`, request count, tools called (name and ok or failed),
duration, an error message when the run failed, and the cost when pricing is
configured on the provider that ran it. They are attached to the top-level
`ChatResponse`.

- `ChatResponse::getTotalCost()` is the run's own cost plus the cost of every
  nested result. It is null when the costs are in different currencies, because
  they cannot be added. Each result keeps its own cost.

- `ChatResponse::getNestedRuns()` returns them as a flat list in the order the
  nested runs finished, including runs nested more than one level deep. Only the
  top-level run reports them. The response of a nested run has none.
- `ChatResponse::getTotalUsage()` is the run's own usage plus the usage of every
  nested result. `getUsage()` stays the run's own requests. Each result covers
  only the requests of its own run, so nothing is counted twice.
- A run that throws is still reported. `AgentTool` adds a result with the error
  message and the usage of the requests that were sent before the failure, taken
  from the `RunTrace`, then rethrows. Its model is empty because there is no
  response. The total therefore does not under-count failed work.
- A provider that is not built on `AbstractClient` does not fill the trace, so
  its agent reports 0 requests and no tool calls, and the usage and cost of the
  response it returns. Wrappers that pass the options on, such as
  `FallbackProvider` and `ModelRouter`, are tracked like any client.

- `ChatResponse::toArray()` writes them and `fromArray()` restores them, so a
  response that an application stores or a cache serializes keeps its nested
  runs. The built-in chat cache does not store responses of auto-executed tool
  loops, so this matters for applications that persist responses themselves.
- Data serialized before this change has no such key and loads with an empty
  list, as `Usage` does for the cache counters (ADR-0062).
- `getTotalUsage()` is computed from the response's own usage plus the nested
  results, not stored, so it cannot disagree with them.
- A cache hit reports the usage recorded when the response was produced. That is
  how cached responses behave today and is not changed here.

### 7. Limits are set once, at the top level

`ChatOption::MAX_AGENT_DEPTH` and `ChatOption::MAX_AGENT_CALLS` (#220) are read
only by the top-level run, when it creates the root context. The values are
stored in `RunStats` and enforced for the whole run tree.

- A nested run ignores these options if they appear in its own options. A
  sub-agent cannot raise or remove a limit set by its caller.
- The per-tool `maxCallsPerRun` on `AgentTool` is separate. It limits calls to
  that tool and is checked in addition to the shared limits.
- Both limits are off by default, as in #220. They must be non-negative integers.
- A limit is checked before the agent starts. A refused agent runs no hooks, is
  not counted as a call, and reports no `RunResult`. The loop records the call as
  a failed tool call. `AGENT_LIMIT_REACHED` carries `limit` (`depth`, `calls` or
  `agent_calls`) and `max`.
- `chat()` and `streamChat()` check the depth of a nested context they are given
  and throw `RunLimitException` before sending anything. A chain of tool handlers
  that call `chat()` therefore cannot bypass the depth limit.

### 8. What counts toward depth and agent calls

Depth measures how deeply runs nest. The agent-call counter measures how often
an agent was invoked.

| Case | Depth | Agent calls |
|------|-------|-------------|
| A plain tool that does not call `chat()` | no change | no change |
| A plain tool whose handler calls `chat()` and passes the context | +1 | no change |
| An `AgentTool` | +1 | +1 |
| A handler that calls `chat()` without passing the context | not tracked (new root run) | not tracked |

- `RunContext::child()` takes an optional agent name. With a name, the child
  counts as an agent call. Without one, it only adds depth and its events carry
  no `agent` key.
- A helper call inside a tool handler therefore cannot use up the agent budget,
  and a chain of handler calls cannot bypass `MAX_AGENT_DEPTH`.
- Passing the context is what links a nested call to its parent. The
  documentation must say so, because omitting it hides the run from limits,
  events and results.

### 9. Tools that wrap other tools

A wrapper that holds another tool (for example `LazyTool`) implements
`RunAwareToolInterface` and forwards the context:

- If the wrapped tool implements `RunAwareToolInterface`, the wrapper calls its
  `executeInRun($arguments, $run)`.
- Otherwise it calls `execute($arguments)`.

The loop never unwraps tools or checks for specific wrapper types. A wrapper that
does not implement the interface still works, but a nested run behind it is not
attributed to the parent. The built-in wrappers implement the interface, and the
documentation tells authors of custom wrappers to do the same.

### 10. Compatibility

- Additive. No existing signature changes.
- `AgentTool::setCancellationToken()` and `setConversationContext()` stay for one
  minor version, marked `@deprecated`, and are still used when the tool is run
  through `execute()` (for example by an old subclass).
- `RUN_CONTEXT` is an option key, so it is ignored by providers that do not read
  it.
- A class that extends `AgentTool` and overrides `execute()` is not called by the
  loop any more, because the loop calls `executeInRun()` on tools that implement
  `RunAwareToolInterface`. Such a subclass must override `executeInRun()`
  instead. This is the one source-level break and is listed in the release
  notes. Tools that only implement `ToolInterface` are not affected.

### 11. Streaming

`streamChat()` and `streamToolLoop()` create and pass the context in the same way,
so the streaming path has the same attribution, limits and results as `chat()`.

## Alternatives Considered

**Keep the setters and add a run id (smallest change).**
Fixes nothing structural. The shared instance still cannot hold per-run state, so
the re-entrancy problem stays and every feature adds another setter. Rejected.

**Add a second parameter to `ToolInterface::execute()`.**
Cleanest signature, but every user-written tool breaks. Rejected. The optional
interface gives the same result for tools that need it.

**Pass an array of per-run values instead of an object.**
Less code, but no type safety and no place for behavior such as `child()`.
Rejected.

**A global "current run" stack (dynamic scope).**
No signature changes. State is hidden, order-dependent, and breaks with fibers
and with a run suspended and resumed later (see WebFiori/ai#224). Rejected.

**Events only, aggregated by the application.**
Smallest library change. Every application re-implements usage sums, tagging and
limits, and cannot enforce limits, because events cannot stop a run. Rejected.

**Store the context on the client instance.**
The same-client nested call is exactly where this fails: two runs on one client
would share it. Rejected.

## Consequences

**Easier:**
- Features of #215 become small additions on one mechanism, not four.
- An `AgentTool` can be reused inside itself and across requests without leaking
  state.
- Consumers can attribute every event to a run and an agent.
- Cancellation, limits and result collection use the same path.

**Harder:**
- A new public concept (`RunContext`, `RunStats`, `RunAwareToolInterface`,
  `ChatOption::RUN_CONTEXT`) to document and keep stable.
- `AbstractClient` emit calls move behind a per-run emitter. This touches many
  lines and needs careful tests for ordering.
- A decorator that wraps a tool (for example `LazyTool`) must forward
  `executeInRun()`, or the nested run is not attributed (section 9). This needs
  tests for each built-in wrapper.
- Subclasses of `AgentTool` that override `execute()` must move to
  `executeInRun()` (section 10).

## Open Questions

None. Earlier questions are settled in sections 1 (names and namespaces), 6 (caching),
7 (limits), 8 (what counts) and 9 (wrappers).
