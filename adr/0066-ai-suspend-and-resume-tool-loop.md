# ADR-0066: AI: Suspend and Resume the Tool Loop for User Input

**Date:** 2026-12-17
**Status:** Proposed

> **Amended 2026-12-17:** Implemented on `feat/222-suspend-resume-tool-loop`. The
> follow-up for pausing inside nested agents is WebFiori/ai#234. Details settled
> while implementing:
>
> - `toArray()` takes a list of keys too, like `fromArray()`, and signs with the
>   first, so the value of `RESUME_SIGNING_KEY` can be passed to both.
> - With `RESUME_SIGNING_KEY`, a `PausedRun` object (not an array) must be
>   verified: `PausedRun::isVerified()` is true for a state the library created
>   and for one read by `fromArray()` with a key. One read without a key fails
>   with `missing_signature`.
> - The warning for a signed state read without a key is logged by the client,
>   when `RESUME` is an array. `fromArray()` itself has no logger.
> - `RESUME_MAX_AGE` allows a clock skew of 60 seconds (`PausedRun::CLOCK_SKEW`)
>   before a state from the future is `expired`, for servers whose clocks differ.
> - A resume cannot set `RUN_CONTEXT` at all: it always starts a new top-level run,
>   with a new run id, whose counters and limits come from the state.
>   `Status::RESUMED` carries `paused_run_id`.
> - Memory recall and the domain-boundary check are not repeated on resume: the
>   run passed them when it started.
> - The answered iteration is sent even when the resuming call has a lower
>   `MAX_TOOL_ITERATIONS` than the paused iteration. The cap applies after it.
> - A question inside a nested run is a `TOOL_FAILED` event with the error type
>   `Status::TOOL_ERROR_INPUT_NOT_SUPPORTED`.

## Context

A tool cannot ask the user anything in the middle of a tool loop. The loop is one
blocking `chat()` call, and a PHP request cannot wait for a person. Applications
that need "ask the user, then continue" have to end the run with a text answer
that contains the question and start a new run on the reply. Examples are an
assistant that is unsure which specialist should handle a request, or a tool that
must confirm a destructive action. That loses the work the loop has already done,
or repeats it, which costs more tokens and more model turns (WebFiori/ai#222,
epic #224).

What already exists on `dev`:

- `Message`, `ToolCall`, `ToolResult`, `ContentPart`, `ChatResponse` and
  `RunResult` have `toArray()` and `fromArray()`, so the conversation and the
  results of a loop can be serialized.
- `RunContext`, `RunStats` and `RunTrace` (ADR-0064) hold the per-run state a
  resumed run needs back: the run id, limits, agent call counters, nested results
  and request counts.
- `ToolResponse` already carries special results (`error()`, `final()`).
- The library leaves storage to the application. `ConversationStorageInterface`
  is an interface the application implements, not storage the library owns.

## Decision

### 1. A tool asks with `ToolResponse::needsInput()`

```php
return ToolResponse::needsInput('Which team should handle this?', ['billing', 'support']);
```

- `question` is the text shown to the user. `options` is an optional list of
  allowed answers, for display. The library does not enforce it; a tool that
  needs a valid answer checks it (section 5).
- A `needsInput()` result is never an error and never final.

### 2. The loop pauses after running the whole iteration

When at least one tool call of an iteration returns `needsInput()`:

- Every tool call of that iteration runs. The ones that do not ask keep their
  results. This is required anyway, because a provider needs a result for every
  tool call of an assistant turn before the next request.
- The loop sends no further request. It returns a `ChatResponse` with:
  - `isPaused(): bool` true, and `getPausedRun(): ?PausedRun`;
  - finish reason `ChatResponse::FINISH_PAUSED` (`'paused'`) and empty content;
  - the usage and nested runs of the requests before the pause.
- `Status::PAUSED` is emitted with the questions, and `COMPLETED` carries
  `paused: true`.
- A `needsInput()` and `ToolResponse::final()` results in the same iteration: the
  pause wins. The final texts are kept as the results of their calls and sent to
  the model after the resume.

All questions of the iteration are asked together. `PausedRun::getPendingInputs()`
returns a list, each with `tool_call_id`, `tool`, `question` and `options`.

Because the other tools of the iteration run before the user answers, a tool with
a side effect must ask before it acts and act only in `executeWithAnswer()`
(section 5). The documentation states this as the rule for action tools.

### 3. The application stores the paused state

`PausedRun` is a value object. The library never stores it.

```php
[
    'version'        => 1,
    'run_id'         => 'a1b2c3d4e5f6a7b8',
    'created_at'     => 1765960000,
    'provider'       => 'anthropic',
    'model'          => 'claude-haiku-4-5',
    'messages'       => [...],      // whole conversation, Message::toArray()
    'pending_inputs' => [...],      // tool_call_id, tool, arguments, question, options
    'iteration'      => 2,
    'usage'          => [...],
    'nested_runs'    => [...],
    'stats'          => ['agent_calls' => 1, 'max_depth' => 2, 'max_agent_calls' => 5],
    'signature'      => 'hmac-sha256:…',   // only when signed (section 6)
]
```

`PausedRun::toArray(string|array|null $signingKey = null)` and
`PausedRun::fromArray(array $data, string|array|null $signingKey = null)`
convert it.

### 4. Resuming

Two entry points with one implementation:

- `AbstractClient::resume(PausedRun $state, string|array $answer, array $options = [])`
  is the readable form. It is not added to `ProviderInterface`, so custom
  providers do not break.
- `chat()` with `ChatOption::RESUME` and `ChatOption::RESUME_ANSWER` calls
  `resume()`. This is the form that works through `FallbackProvider`,
  `ModelRouter` and `AgentTool`, which pass options on. `streamChat()` accepts
  the same options.

The value of `ChatOption::RESUME`:

| Value | Behavior |
|-------|----------|
| a `PausedRun` | resume |
| an array | `PausedRun::fromArray()`, then resume |
| `null` | a normal call with the given messages, as if the option were absent |
| anything else, or an array that cannot be read | `InvalidConfigException` before any request |

`RESUME_ANSWER` is a string when exactly one question is pending, or a map
`tool_call_id => answer`. `RESUME_ANSWER` without `RESUME`, or `RESUME` (not null)
without `RESUME_ANSWER`, is an `InvalidConfigException`.

On resume:

- Each answered call gets its result (section 5), and the loop continues from the
  paused iteration with the restored messages.
- Usage, nested runs and `RunStats` carry over, so the response covers the whole
  run and a pause cannot reset `MAX_AGENT_CALLS`. The iteration count continues.
  If the cap is reached, the final synthesis runs as usual.
- The options of the resuming call apply, including `dropOptions`, the retry of
  ADR-0065 and the context window strategy. A model different from the paused one
  is allowed, but logged as a warning, because the conversation was built for the
  other model.
- `Status::RESUMED` is emitted. A resumed run can pause again.

### 5. How a tool receives its answer

A new, optional interface:

```php
interface InputAwareToolInterface extends ToolInterface {
    public function executeWithAnswer(array $arguments, string $answer, RunContext $run): string|ToolResponse;
}
```

- If the tool that asked implements it, the loop calls it with the original
  arguments of that call (stored in the paused state) and the answer. Its return
  value is the result of the call. It can return `needsInput()` again, for
  example after an invalid answer.
- Otherwise the answer itself becomes the result of the call
  ("User answered: billing"), and the model decides what to do next.
- It extends `ToolInterface`, not `RunAwareToolInterface`. A tool can implement
  both. `LazyTool` implements it and forwards to the wrapped tool, as ADR-0064
  requires of wrappers.

This is how action tools work safely: `execute()` only asks, `executeWithAnswer()`
acts, with exactly the arguments the user confirmed and without another model turn.

### 6. Integrity of the stored state

The state goes back to the model as is, so a changed state can inject messages,
fake tool results or answers.

**Optional signing.** With a key, `toArray()` adds an HMAC-SHA256 signature over
the canonical JSON of every other field (sorted keys, fixed flags). Verification,
through `fromArray()` or `ChatOption::RESUME_SIGNING_KEY`, compares with
`hash_equals()`.

- The application passes the key. The library never reads it from the environment
  and never logs it or stores it in the state. A key shorter than 32 bytes is an
  `InvalidConfigException`.
- `RESUME_SIGNING_KEY` may be a list of keys for rotation. New states are signed
  with the first key, and any key in the list verifies.
- No key: no signature is added and none is checked. A state that has a signature
  but is read without a key is accepted with a warning, because that usually means
  one server is missing its key.
- A key, but no signature in the state: rejected, so removing the signature does
  not get around the check.

**Checks on every resume**, before any request, each failing with
`ResumeStateException extends AiException` and a reason:

| Check | Reason |
|-------|--------|
| expected keys and supported `version` | `invalid_format`, `unsupported_version` |
| with a key: a signature that matches | `missing_signature`, `bad_signature` |
| with `ChatOption::RESUME_MAX_AGE`: `now - created_at` within it, and `created_at` not in the future | `expired` |
| every pending input answered, every answer for a pending call | `missing_answer`, `unknown_answer` |
| every pending tool still in `ChatOption::TOOLS` | `tool_not_available` |

**Not covered, and documented:**

- Signing does not hide the content. A state kept by a browser can be read.
  Store it on the server when it is private.
- A valid state can be resumed twice. `PausedRun::getRunId()` lets the
  application record used states, for example by deleting the stored state on
  resume, and `RESUME_MAX_AGE` limits the window.
- Signing proves the application created the state, not which user resumes it.
  Applications bind states to their users, for example through the session.

### 7. Streaming

`streamChat()` pauses the same way. `onComplete` receives the paused
`ChatResponse`, and no tokens of the paused turn are streamed, as with any
tool-call turn. A resume through `streamChat()` streams the rest of the run.

### 8. Nested agents

The first version pauses only in the top-level run. A `needsInput()` returned by
a tool inside a nested run (an `AgentTool`'s sub-agent) fails that call with an
error result that says pausing inside an agent is not supported yet. A status
event and a debug log line carry the same message, and the parent model can ask
in text instead.

Pausing inside a nested run, with the question reaching the top-level caller and
the answer routed back down, is a follow-up in its own sub-issue. The paused
state would then become a stack of runs, linked through `RunContext`'s parent ids.

### 9. Other rules

- A cancelled call never pauses. Cancelling a resume behaves like cancelling any
  call. A paused state has no expiry of its own beyond `RESUME_MAX_AGE`.
- Paused responses are never cached (tool-loop responses already are not).

## Alternatives Considered

**The library stores the state behind a storage interface, and the caller keeps
an id.** Easier for callers, but it adds an interface, an implementation and
expiry handling to a library that does not store anything today. Rejected; it
can be added on top later.

**A `resume()` method on `ProviderInterface` only.** Breaks every custom provider
and leaves wrappers out. Rejected in favor of `resume()` on `AbstractClient` plus
the chat option.

**`null` in `ChatOption::RESUME` as an error.** Catches a lost session, but every
caller needs an `if`. Rejected; `null` means a normal call.

**Ask one question per pause.** Simpler for one-at-a-time UIs, but more round
trips, each carrying the whole state. Rejected.

**Stop running the iteration's tools at the first question.** The model wrote all
calls of a turn before any result, so later calls cannot use the answer anyway,
and call order is not a dependency. It only adds state. Rejected. Running none of
the other tools until all answers arrive was also considered. It is the most
cautious, but loses the results being ready on resume, and `executeWithAnswer()`
already keeps side effects behind their own confirmation.

**Pause in nested agents from the first version.** Doubles the first version and
delays the top-level case. Deferred to a follow-up.

**No signing, only checks and documentation.** The obvious storage, a cookie-based
session, would be unsafe. Rejected.

**Mandatory signing.** Safest, but applications that keep the state in their own
database gain nothing from it. Rejected.

**The answer always becomes the tool's result.** Needs nothing from tools, but a
confirmed action costs another model turn, and the model may call the tool again
with different arguments. Kept as the fallback for tools without
`InputAwareToolInterface`.

**A callback stored with `needsInput()`.** Closures cannot be serialized.
Rejected.

**`InputAwareToolInterface extends RunAwareToolInterface`.** One chain, but every
tool that asks would need an `executeInRun()` it may not need. Rejected.

## Consequences

**Easier:**
- A tool can ask the user and the run continues where it stopped, without lost
  work or repeated requests.
- Action tools get a safe confirm-then-act pattern with the exact arguments the
  user saw.
- The state is plain data. Applications store it wherever they store sessions or
  conversations.

**Harder:**
- Applications must store the state, bind it to a user, and sign it if it passes
  through the client. The documentation must make this hard to miss.
- A third tool interface (`ToolInterface`, `RunAwareToolInterface`,
  `InputAwareToolInterface`). The documentation needs a clear guide on when to use
  which one. That guide is written with the documentation of this feature.
- The paused state is a serialized format with a version that must stay readable
  across library releases.
- Nested pausing is not available in the first version.

## Implementation Plan

Each step is one commit, with tests written first, 100% coverage of new and
changed code, and the mutation check:

1. `ToolResponse::needsInput()`, `PausedRun`, `PendingInput`, and the pause in
   `chat()` (sections 1 to 3).
2. Resume: `resume()`, `ChatOption::RESUME` and `RESUME_ANSWER`, and
   `InputAwareToolInterface` with `LazyTool` forwarding (sections 4 and 5).
3. Integrity: signing, the checks, `ResumeStateException` (section 6).
4. Streaming (section 7).
5. Nested runs report that pausing is not supported (section 8).
6. Example, live test, and docs, including the guide to the tool interfaces.

The follow-up for pausing inside nested agents gets its own sub-issue of #224.
