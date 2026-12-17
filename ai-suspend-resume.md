# Suspend and Resume

A tool can ask the user a question in the middle of a tool loop. The loop pauses, `chat()` returns the state of the run, and the application stores it. A later request resumes the run with the user's answer. The tool results gathered before the pause are kept, so no work is repeated and no tokens are spent twice.

<meta name="description" content="Pause the WebFiori AI tool loop to ask the user a question: ToolResponse::needsInput(), PausedRun, resume(), InputAwareToolInterface, several questions, signing the stored state, streaming and nested agents.">

> **Since 1.9.0**

## Asking a Question

A tool returns `ToolResponse::needsInput()` with the question and, optionally, the answers to offer:

```php
use WebFiori\Ai\ChatOption;
use WebFiori\Ai\Message;
use WebFiori\Ai\Tool\Tool;
use WebFiori\Ai\Tool\ToolResponse;

$chooseTeam = new Tool(
    'choose_team',
    'Ask the user which team should handle the request',
    ['type' => 'object', 'properties' => []],
    fn (array $args): ToolResponse => ToolResponse::needsInput('Which team should handle this?', ['billing', 'technical'])
);

$options = [ChatOption::TOOLS => [$chooseTeam], ChatOption::AUTO_EXECUTE_TOOLS => true];
$response = $client->chat([new Message('user', 'I was charged twice.')], $options);

if ($response->isPaused()) {
    $paused = $response->getPausedRun();

    foreach ($paused->getPendingInputs() as $question) {
        // Show $question->getQuestion() and $question->getOptions().
    }
    $_SESSION['paused_run'] = $paused->toArray();
}
```

The other tool calls of the iteration run first. Then the loop stops without asking the model again.

- The response text is empty, and its finish reason is `ChatResponse::FINISH_PAUSED`.
- Its usage covers the requests sent so far.
- A `Status::PAUSED` event lists the questions, and the `COMPLETED` event carries `paused: true`.

The options of `needsInput()` are for display. The library does not enforce them. A tool that needs a valid answer checks it, as in [Confirming Before Acting](#confirming-before-acting).

## Resuming

On the next request, rebuild the state and pass the answer:

```php
use WebFiori\Ai\Run\PausedRun;

$state = PausedRun::fromArray($_SESSION['paused_run']);
$response = $client->resume($state, 'billing', $options);
```

The same call through `chat()` works with `FallbackProvider`, `ModelRouter` and anything else that passes options on:

```php
$response = $client->chat([], $options + [
    ChatOption::RESUME => $_SESSION['paused_run'],   // a PausedRun, or the stored array
    ChatOption::RESUME_ANSWER => 'billing',
]);
```

The answered call gets a result and the loop continues where it stopped:

- A tool that implements `InputAwareToolInterface` handles the answer itself (see the next section).
- Any other tool gets the answer as its result: `The user answered: billing`.

The state carries the conversation, so the messages of a resuming call must be empty. The call needs `AUTO_EXECUTE_TOOLS` and the tools of the paused run in `TOOLS`. Its options apply to the rest of the run. A different model logs a warning. A `Status::RESUMED` event carries `paused_run_id` and `answered`, the tool call ids that got an answer.

The run continues as one run:

- The iteration count continues, so `MAX_TOOL_ITERATIONS` counts the iterations before the pause.
- The usage of the final response covers the requests before and after the pause.
- The nested runs before the pause are reported, and `MAX_AGENT_CALLS` keeps the counts and the limit of the paused run. A resume cannot reset them.
- The context window strategy is applied once, after the answers are added.

`ChatOption::RESUME => null` is a normal call, as if the option were absent. `RESUME_ANSWER` without a state is an error.

## Confirming Before Acting

A tool with a side effect asks first and acts only when the user confirms. It implements `InputAwareToolInterface`. Its `executeWithAnswer()` receives the arguments of the call that asked, so the action uses exactly what the user saw:

```php
use WebFiori\Ai\Run\RunContext;
use WebFiori\Ai\Tool\InputAwareToolInterface;
use WebFiori\Ai\Tool\ToolResponse;

class DeleteRecordsTool implements InputAwareToolInterface {
    // getName(), getDescription() and getParameters() as for any tool

    public function execute(array $arguments): string|ToolResponse {
        return ToolResponse::needsInput("Delete all records older than {$arguments['before']}?", ['yes', 'no']);
    }

    public function executeWithAnswer(array $arguments, string $answer, RunContext $run): string|ToolResponse {
        return match ($answer) {
            'yes' => $this->delete($arguments['before']),
            'no' => 'The user cancelled. Nothing was deleted.',
            default => ToolResponse::needsInput('Please answer yes or no.', ['yes', 'no']),
        };
    }
}
```

Returning `needsInput()` again pauses the run again, without a request to the model. A tool that wraps another tool should implement the interface and forward the call, as `LazyTool` does.

Do not act in `execute()` before asking. The other tools of the iteration run before the pause, and a tool that acts and then asks has already acted when the user says no.

## Several Questions

When several tools of one iteration ask, all their questions are pending together. Answer them with a map from tool call id to answer:

```php
$client->resume($state, ['call_2' => 'billing', 'call_3' => 'high'], $options);
```

A string answer is only accepted when exactly one question is pending.

## Storing the State Safely

The state goes back to the model as is. A state changed where it was stored could inject messages, fake tool results or answers. Keep it where only your application can change it, such as the server-side session or your database. If it passes through the browser or another untrusted place, sign it:

```php
$stored = $response->getPausedRun()->toArray($key);

$response = $client->chat([], $options + [
    ChatOption::RESUME => $stored,
    ChatOption::RESUME_ANSWER => $answer,
    ChatOption::RESUME_SIGNING_KEY => $key,
    ChatOption::RESUME_MAX_AGE => 3600,
]);
```

- The signature is an HMAC-SHA256 of the canonical JSON of the state. The state survives storage as JSON.
- The key is a string of at least 32 bytes. Load it from your secrets store. The library never reads it from the environment and never logs it.
- When keys rotate, pass a list: `[$newKey, $oldKey]`. `toArray()` signs with the first key, and any key of the list verifies.
- `PausedRun::fromArray($data, $key)` verifies too. With `RESUME_SIGNING_KEY`, a `PausedRun` read without a key is rejected.
- Without a key, nothing is signed or checked. A signed array resumed without a key is accepted, and the warning `signed resume state accepted without verification` is logged. It usually means one server is missing its key.
- `RESUME_MAX_AGE` is in seconds. A state created more than 60 seconds in the future (`PausedRun::CLOCK_SKEW`) is rejected too.

A state that fails a check throws `ResumeStateException` before any request is sent. `getReason()` tells which check failed:

| Reason | Meaning |
|--------|---------|
| `invalid_format` | The data is not a paused run. |
| `unsupported_version` | The state has a format version this library cannot read. |
| `missing_signature` | A key was given, but the state has no signature, or was read without a key. |
| `bad_signature` | The state was changed, or signed with another key. |
| `expired` | The state is older than `RESUME_MAX_AGE`, or from the future. |
| `missing_answer` | A question has no answer. |
| `unknown_answer` | An answer is for a tool call that did not ask. |
| `tool_not_available` | A tool that asked is not in `TOOLS`. |

Wrong option values, such as a short key, throw `InvalidConfigException`.

Signing does not cover the following:

- **Secrecy.** A signed state can still be read. Keep it on the server when the conversation is private.
- **Replay.** A valid state can be resumed twice. Record `getRunId()` on resume, or delete the stored state, to refuse a second resume. `RESUME_MAX_AGE` limits the window.
- **Binding to a user.** A signature proves your application created the state, not which user resumes it. Keep states in the user's session.

## Streaming

`streamChat()` pauses the same way. `onComplete` receives the paused response, and no tokens of the paused turn are streamed, as for any turn that calls tools. Pass `RESUME` and `RESUME_ANSWER` to `streamChat()` to stream the rest of the run:

```php
$client->streamChat([], $onToken, $onComplete, null, $options + [
    ChatOption::RESUME => $state,
    ChatOption::RESUME_ANSWER => 'billing',
]);
```

A state paused by `chat()` can be resumed by `streamChat()`, and the other way.

## Nested Agents

Only the top-level run can pause for now. A tool inside an `AgentTool`'s sub-agent that returns `needsInput()` gets an error result that says pausing inside an agent is not supported yet. A `TOOL_FAILED` event with error type `Status::TOOL_ERROR_INPUT_NOT_SUPPORTED` and a debug log line report it. The sub-agent's model can ask the question in its answer, and the parent model can pass it on. Pausing inside agents is tracked in [#234](https://github.com/WebFiori/ai/issues/234).

## Other Rules

- A cancelled call never pauses. Cancelling a resume behaves like cancelling any call.
- Paused responses are never cached.
- `ChatResponse::toArray()` keeps the paused run, so a paused response can be stored as a whole.

The design is recorded in [ADR-0066](https://github.com/WebFiori/docs/blob/main/adr/0066-ai-suspend-and-resume-tool-loop.md). A runnable example is in [examples/41-suspend-resume](https://github.com/WebFiori/ai/tree/main/examples/41-suspend-resume).

## Where to Next

See [Tool Calling](learn/ai-tool-calling) for the tool interfaces, or [Multi-Agent Runs](learn/ai-multi-agent) for agents.
