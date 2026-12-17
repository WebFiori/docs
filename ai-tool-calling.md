# Tool Calling

Tool calling (also called function calling) lets the model invoke functions you define, whether to fetch data, run calculations, or take actions, and then use the results in its reply. WebFiori AI supports both an automatic execution loop and a manual loop, on every provider.

<meta name="description" content="Define and call tools (functions) with WebFiori AI: the Tool class, auto-execute mode, the manual loop, multi-modal ToolResponse, LazyTool, asking the user a question, and which tool interface to use.">

## Defining a Tool

A `Tool` has a name, a description, a JSON-Schema parameter definition, and a handler that receives the decoded arguments:

```php
use WebFiori\Ai\Tool\Tool;

$weatherTool = new Tool(
    'get_weather',
    'Get the current weather for a location',
    [
        'type' => 'object',
        'properties' => [
            'location' => ['type' => 'string', 'description' => 'City name'],
        ],
        'required' => ['location'],
    ],
    function (array $args): string {
        $data = [
            'location' => $args['location'] ?? 'Unknown',
            'temperature' => 22,
            'condition' => 'sunny',
        ];

        return json_encode($data);
    }
);
```

The description and schema are what the model uses to decide when and how to call the tool, so make them clear.

## Auto-Execute Mode

The simplest approach is to pass your tools and set `auto_execute_tools`. The library then runs the whole loop for you: the model requests tools, the library executes them and feeds the results back, and this repeats until the model produces a final answer.

```php
use WebFiori\Ai\ChatOption;
use WebFiori\Ai\Message;

$response = $client->chat(
    [
        new Message('system', 'You are a helpful assistant. Use tools when appropriate.'),
        new Message('user', 'What is the weather in London?'),
    ],
    [
        ChatOption::TOOLS               => [$weatherTool],
        ChatOption::AUTO_EXECUTE_TOOLS  => true,
        ChatOption::MAX_TOOL_ITERATIONS => 5,   // safety cap on the loop
    ]
);

echo $response->getMessage()->getContent();
```

## Manual Mode

For full control, omit `auto_execute_tools`. Detect tool calls, execute them yourself, append the results as `tool` messages, and call `chat()` again:

```php
use WebFiori\Ai\Message;
use WebFiori\Ai\Tool\ToolResult;

$messages = [
    new Message('system', 'Use tools when appropriate.'),
    new Message('user', 'What is the weather like in Paris?'),
];

$response = $client->chat($messages, [ChatOption::TOOLS => [$weatherTool]]);

if ($response->hasToolCalls()) {
    $messages[] = $response->getMessage();      // record the assistant's tool request

    foreach ($response->getMessage()->getToolCalls() as $call) {
        $result = $weatherTool->execute($call->getArguments());
        $messages[] = new Message('tool', '', [], new ToolResult($call->getId(), (string) $result));
    }

    $response = $client->chat($messages, [ChatOption::TOOLS => [$weatherTool]]);
}

echo $response->getMessage()->getContent();
```

Each `ToolCall` exposes `getId()`, `getName()`, and `getArguments()`; the matching `ToolResult` ties the output back to the call via the tool-call ID.

## Tools That Return Images

A tool can return a `ToolResponse` carrying both text and image parts, so the model can *see* generated visuals (e.g. a chart) and describe them:

```php
use WebFiori\Ai\ContentPart;
use WebFiori\Ai\Tool\Tool;
use WebFiori\Ai\Tool\ToolResponse;

$chartTool = new Tool(
    'generate_chart',
    'Generates a chart image',
    ['type' => 'object', 'properties' => ['title' => ['type' => 'string']]],
    function (array $args): ToolResponse {
        $png = generateChartPng($args['title']); // your image generation

        return ToolResponse::withImages(
            json_encode(['title' => $args['title'], 'status' => 'generated']),
            [ContentPart::imageBase64(base64_encode($png), 'image/png')]
        );
    }
);

$response = $client->chat(
    [new Message('user', 'Generate a Q3 revenue chart and describe it.')],
    [ChatOption::TOOLS => [$chartTool], ChatOption::AUTO_EXECUTE_TOOLS => true]
);
```

## Deferred Construction with LazyTool

If a tool is expensive to set up (e.g. a database connection), use `LazyTool`. Its factory runs only when the tool is actually called:

```php
use WebFiori\Ai\Tool\LazyTool;

$dbTool = new LazyTool(
    'search_database',
    'Search the product database',
    ['type' => 'object', 'properties' => ['query' => ['type' => 'string']], 'required' => ['query']],
    function () {
        $db = connect_to_database();               // runs on first call only
        return function (array $args) use ($db): string {
            return json_encode($db->search($args['query']));
        };
    }
);
```

## Ending the Loop with a Tool Result

When a tool's output is already the answer, return `ToolResponse::final()`. If every tool called in an iteration returns a final result, the loop ends without asking the model again: the response text is the tool text, its finish reason is `ChatResponse::FINISH_TOOL_FINAL`, and its usage covers the requests sent so far. The `COMPLETED` status carries `ended_by_tool`.

```php
use WebFiori\Ai\Tool\ToolResponse;

$report = new Tool('monthly_report', 'Builds the monthly report', ['type' => 'object', 'properties' => []],
    fn (array $args): ToolResponse => ToolResponse::final(buildReport())
);
```

- Several final results in one iteration are joined with a blank line.
- If only some results of an iteration are final, the loop continues and the model sees them like any result.
- An error result is never final. With streaming, the text is sent as one chunk.

> **Since 1.9.0**

## Asking the User a Question

A tool can pause the loop to ask the user, and the run resumes later with the answer:

```php
$chooseTeam = new Tool('choose_team', 'Ask the user which team should handle the request', ['type' => 'object', 'properties' => []],
    fn (array $args): ToolResponse => ToolResponse::needsInput('Which team should handle this?', ['billing', 'technical'])
);

$response = $client->chat($messages, [ChatOption::TOOLS => [$chooseTeam], ChatOption::AUTO_EXECUTE_TOOLS => true]);

if ($response->isPaused()) {
    // Store $response->getPausedRun()->toArray(), ask the user, then:
    $response = $client->resume($response->getPausedRun(), 'billing', $options);
}
```

See [Suspend and Resume](learn/ai-suspend-resume) for storing the state safely, several questions, streaming and nested agents.

> **Since 1.9.0**

## Choosing a Tool Interface

Every tool implements `ToolInterface`. Two optional interfaces extend it for tools that need more from the loop:

| Your tool | Use |
|-----------|-----|
| Takes arguments and returns a result. | `Tool` with a handler, or your own class that implements `ToolInterface`. |
| Is expensive to build. | `LazyTool`, which builds the tool on its first call. |
| Starts a nested `chat()` of its own, or needs the cancellation token or the id of its tool call. | `RunAwareToolInterface`. The loop calls `executeInRun($arguments, $run)` instead of `execute()`. See [Multi-Agent Runs](learn/ai-multi-agent#calling-chat-from-your-own-tool). |
| Asks the user and must act on the answer, for example to confirm a deletion. | `InputAwareToolInterface`. The loop calls `executeWithAnswer($arguments, $answer, $run)` on resume. See [Suspend and Resume](learn/ai-suspend-resume#confirming-before-acting). |
| Asks the user, and the model only needs to read the answer. | Any tool that returns `ToolResponse::needsInput()`. The answer becomes its result. |
| Delegates a task to another agent. | `AgentTool`. See [Multi-Agent Runs](learn/ai-multi-agent). |

A class can implement both optional interfaces. The loop calls `executeInRun()` when the call runs and `executeWithAnswer()` when it gets an answer. A tool that wraps another tool should implement both and forward the calls, as `LazyTool` does, so the wrapped tool keeps its abilities.

## Agents as Tools

An `AgentTool` delegates a task to another agent. See [Multi-Agent Runs](learn/ai-multi-agent) for the usage, cost, events and limits of such requests.

## Where to Next

See [Streaming](learn/ai-streaming) to stream responses token by token, or [RAG](learn/ai-rag) to ground responses in your own documents.
