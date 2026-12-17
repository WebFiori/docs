# Multi-Agent Runs

An `AgentTool` lets one model delegate a task to another agent: a specialist with its own provider, system prompt and tools. The parent calls it like any tool. This page covers what the library tracks for such a request: what each agent cost, what it did, how its progress is reported, and how to bound the work.

<meta name="description" content="Run multi-agent requests with WebFiori AI AgentTool: nested usage and cost, tagged status events, per-run tools and hooks, depth and call limits, final answers, and RunContext.">

> **Since 1.9.0**

## Delegating to an Agent

```php
use WebFiori\Ai\ChatOption;
use WebFiori\Ai\Message;
use WebFiori\Ai\Tool\AgentProfile;
use WebFiori\Ai\Tool\AgentTool;

$billing = new AgentTool(
    name: 'billing',
    description: 'Answers questions about invoices and refunds.',
    provider: $billingClient,
    profile: new AgentProfile(identity: 'You are a billing specialist.', tools: [$invoiceLookup]),
);

$response = $client->chat(
    [new Message('user', 'Why was I charged twice?')],
    [ChatOption::TOOLS => [$billing], ChatOption::AUTO_EXECUTE_TOOLS => true]
);
```

The agent runs a complete `chat()` of its own, which can be a tool loop with its own tools and its own agents. That inner call is a **nested run** of the request.

## What a Request Really Cost

`getUsage()` and `getCost()` cover the requests the parent sent. The nested runs are reported separately, and the totals add them up:

```php
$response->getUsage();       // the parent's own requests
$response->getTotalUsage();  // the parent plus every nested run
$response->getTotalCost();   // the same for cost, when pricing is configured

foreach ($response->getNestedRuns() as $run) {
    echo $run->getAgent(), ' ', $run->getModel(), ' ';
    echo $run->getUsage()?->getTotalTokens(), ' tokens, ';
    echo $run->getRequestCount(), ' requests, ';
    echo $run->getCost()?->getTotal(), ' ', $run->getCost()?->getCurrency(), PHP_EOL;

    foreach ($run->getToolCalls() as $call) {
        echo '  ', $call['name'], $call['ok'] ? ' ok' : ' failed', PHP_EOL;
    }

    if ($run->getError() !== null) {
        echo '  failed: ', $run->getError(), PHP_EOL;
    }
}
```

- `getNestedRuns()` is a flat list in the order the runs finished, including agents called by agents. Only the top-level response has it.
- Each nested run is priced by the provider that ran it, with that provider's `PricingConfig`.
- `getTotalCost()` is `null` when the costs are in different currencies, because they cannot be added. Each run still has its own cost.
- An agent that fails is still reported, with its error and the usage and cost of the requests it sent before failing. The failure reaches the parent model as a tool error.
- Nested runs are written by `ChatResponse::toArray()` and restored by `fromArray()`.

An agent whose provider does not extend `AbstractClient` reports its response's usage and cost, but 0 requests and no tool calls. `FallbackProvider` and `ModelRouter` pass the run on and are tracked like any client.

## Following Progress

Every status event carries a `run_id`. Events of a nested run also carry `depth` (1 for an agent called by the top-level run), `parent_tool_call_id` and, for an agent, `agent`. They are sent to the status emitter of the client that started the request, so one emitter sees the whole request:

```php
use WebFiori\Ai\CallbackStatusEmitter;
use WebFiori\Ai\Status;

$client->setStatusEmitter(new CallbackStatusEmitter(function (string $status, array $context) {
    if ($status === Status::COMPLETED && !isset($context['depth'])) {
        // The whole request is done. A completed event with a depth belongs to an agent.
    }
}));
```

The agent's own client still receives its events on its own emitter, without these keys, as before.

`AgentTool` also emits these statuses on the calling run:

| Status | Context |
|--------|---------|
| `Status::AGENT_STARTED` | `agent`, `tool_call_id` |
| `Status::AGENT_COMPLETED` | `agent`, `tool_call_id`, `duration_ms`, `ok` |
| `Status::AGENT_FAILED` | `agent`, `tool_call_id`, `duration_ms`, `ok`, `error` |
| `Status::AGENT_LIMIT_REACHED` | `agent`, `tool_call_id`, `limit`, `max` |

`StatusMessageFormatter` has default messages for all four.

## Bounding the Work

Agents that call agents multiply cost and latency. Set limits on the top-level call:

```php
$response = $client->chat($messages, [
    ChatOption::TOOLS => [$billing],
    ChatOption::AUTO_EXECUTE_TOOLS => true,
    ChatOption::MAX_AGENT_DEPTH => 1,   // agents may not call agents
    ChatOption::MAX_AGENT_CALLS => 5,   // at most 5 agent runs in the whole request
]);

$billing = new AgentTool(/* ... */, maxCallsPerRun: 2); // this agent at most twice per request
```

- All limits are off by default. Only the top-level call reads `MAX_AGENT_DEPTH` and `MAX_AGENT_CALLS`, and an agent cannot change them.
- When a limit is reached, the agent does not run. The model gets an error result that says which limit was reached, so it can answer with what it has, and `AGENT_LIMIT_REACHED` is emitted.
- A refused agent is not counted as a call and runs no hooks.

## Ending the Request with the Agent's Answer

When a specialist's reply is the answer, sending it back to the parent model only makes the parent rewrite it. Mark the agent's answer final:

```php
$billing = new AgentTool(/* ... */, finalAnswer: true);
```

When every tool called in one iteration returns a final result, the request ends with that text and no further request is sent. See [Tool Calling](learn/ai-tool-calling) for `ToolResponse::final()`.

## Choosing an Agent's Tools per Request, and Wrapping Its Runs

```php
use WebFiori\Ai\Run\RunContext;
use WebFiori\Ai\Run\RunResult;

$billing->setToolsResolver(function (array $arguments, RunContext $run): array {
    return currentUser()->isAdmin() ? [$invoiceLookup, $issueRefund] : [$invoiceLookup];
});

$billing->setRunHooks(
    function (array $arguments, RunContext $run): void {
        AgentScope::enter('billing');
    },
    function (array $arguments, RunContext $run, ?RunResult $result, ?\Throwable $error): void {
        AgentScope::leave();   // always runs, even when the agent failed
    }
);
```

The resolver replaces the profile's tools for that run. Leaving agent tools out also keeps agents from nesting further.

## Calling `chat()` from Your Own Tool

A tool that starts a nested `chat()` itself can link it to the request, so its events are tagged and the depth limit applies. Implement `RunAwareToolInterface` and pass a child of the run it receives:

```php
use WebFiori\Ai\ChatOption;
use WebFiori\Ai\Run\RunContext;
use WebFiori\Ai\Tool\RunAwareToolInterface;
use WebFiori\Ai\Tool\ToolResponse;

class SummarizeTool implements RunAwareToolInterface {
    // getName(), getDescription(), getParameters() and execute() as for any tool

    public function executeInRun(array $arguments, RunContext $run): string|ToolResponse {
        return $this->client->chat(
            [new Message('user', 'Summarize: '.$arguments['text'])],
            [ChatOption::RUN_CONTEXT => $run->child()]
        )->getMessage()->getContent();
    }
}
```

- A nested call without a context is a separate request: it is not tagged, limited or reported.
- `child()` without an agent name adds depth but does not count as an agent call.
- A nested call deeper than `MAX_AGENT_DEPTH` throws `RunLimitException` before anything is sent.
- A tool that wraps another tool should implement `RunAwareToolInterface` and pass the run on, as `LazyTool` does.

> **Upgrading:** the tool loop now calls `AgentTool::executeInRun()`. A subclass of `AgentTool` that overrides `execute()` must override `executeInRun()` instead. `AgentTool::setCancellationToken()` is deprecated: the token now comes from the run.

The design is recorded in [ADR-0064](https://github.com/WebFiori/docs/blob/main/adr/0064-ai-run-context.md).

## Asking the User from an Agent

Only the top-level run can pause to ask the user (see [Suspend and Resume](learn/ai-suspend-resume)). A tool inside an agent that returns `ToolResponse::needsInput()` gets an error result instead, with error type `Status::TOOL_ERROR_INPUT_NOT_SUPPORTED`, and the agent's model can ask in its answer. Give the question tool to the top-level run when the user must answer before the work continues.

## Where to Next

See [Tool Calling](learn/ai-tool-calling) for the tool loop itself, or [Observability](learn/ai-observability) for metrics and audit logging.
