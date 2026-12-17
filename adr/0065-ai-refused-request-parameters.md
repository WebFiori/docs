# ADR-0065: AI: Handling Request Parameters a Model Refuses

**Date:** 2026-12-17
**Status:** Proposed

> **Amended 2026-12-17:** Implemented on `feat/209-211-refused-parameters`.
> Streaming refusals depended on WebFiori/ai#231 (an HTTP error response to a
> streaming request was swallowed), which was fixed first on the same branch.
> Details found while implementing are recorded below: the exception carries the
> model through `withModel()`, the retry counts every request in the run's trace,
> and `dropOptions` is not part of the configs' `toArray()`.

## Context

Models of one provider accept different request parameters. Claude Sonnet 5.5
rejects `temperature`, `top_p` and `top_k`. Claude Haiku 4.5 accepts each of
them but rejects `temperature` together with `top_p`. Gemini rejects a
`temperature` outside its range. An application that sends the same options to
every model, which is the normal case when one code path serves several models,
fails on the models that refuse one of them.

Today every such failure is a plain `ProviderException` with the provider's
message. An application can only recognize it by parsing message text, which
differs between providers. Issues WebFiori/ai#209, #210 and #211 ask for three
remedies: a specific exception, a way to declare which options a model must not
receive, and an optional retry without the refused option.

Error bodies captured from the live APIs on 2026-12-17:

| Provider, model | Request | Response (HTTP 400) |
|-----------------|---------|---------------------|
| Anthropic `claude-sonnet-5-5` | `temperature` (also `top_p`, `top_k`) | `invalid_request_error`: "`temperature` is deprecated for this model." |
| Anthropic `claude-haiku-4-5` | `temperature` + `top_p` | `invalid_request_error`: "`temperature` and `top_p` cannot both be specified for this model. Please use only one." |
| Anthropic | `frequency_penalty` | `invalid_request_error`: "frequency_penalty: Extra inputs are not permitted" |
| Gemini 2.5 (Vertex AI) | `temperature: 5`, `top_p: 3` | `INVALID_ARGUMENT`: "Unable to submit request because it has a temperature value of 5 but the supported range is from 0 (inclusive) to 2.0001 (exclusive)." |

OpenAI documents `{"error": {"code": "unsupported_parameter" | "unsupported_value",
"param": "temperature", ...}}`. It could not be captured, because the OpenAI test
key had expired. Bedrock passes Claude's messages through; it could not be
captured either.

## Decision

### 1. `UnsupportedParameterException`

```php
namespace WebFiori\Ai\Exception;

class UnsupportedParameterException extends ProviderException {
    public const REASON_CONFLICT = 'conflict';                   // cannot be sent together
    public const REASON_OUT_OF_RANGE = 'out_of_range';           // value outside the allowed range
    public const REASON_UNSUPPORTED = 'unsupported';             // the model does not accept it
    public const REASON_UNSUPPORTED_VALUE = 'unsupported_value'; // accepted, but not this value

    public function getParameter(): string;     // the first refused parameter, as a ChatOption key
    public function getParameters(): array;     // all of them, in the order the provider named them
    public function getReason(): string;        // one of the REASON_* constants
    public function getModel(): ?string;
    public function getProvider(): string;
    public function withModel(string $model): self;  // copy with the model of the call
}
```

The provider's error body does not name the model, so `AbstractClient` adds the
model of the call (after `ChatOption::MODEL` and model aliases) with `withModel()`
on every chat path: the first request, tool-loop iterations, the final synthesis
and `streamChat()`.

- It extends `ProviderException`, so existing `catch (ProviderException)` blocks
  keep working, and it keeps the status code, the provider error code and the
  provider's message.
- Parameter names are reported as `ChatOption` keys (`temperature`, `top_p`),
  so they can be compared with the options the application passed. Gemini's
  `topP` is reported as `top_p`.
- An out-of-range value is a refusal too (reason `out_of_range`). The reason
  field lets an application treat its own mistake differently from a model's
  restriction.
- A conflict names every parameter involved (`['temperature', 'top_p']`).
- Each provider maps an error only when its text or fields identify the
  parameter. Anything else stays a plain `ProviderException`, so the change
  never misclassifies an error.

| Provider | Recognized | Reason |
|----------|------------|--------|
| Anthropic, Bedrock (Claude) | "`x` is deprecated for this model" | `unsupported` |
| Anthropic, Bedrock (Claude) | "`x` and `y` cannot both be specified" | `conflict` |
| Anthropic, Bedrock (Claude) | "x: Extra inputs are not permitted" | `unsupported` |
| OpenAI | `code: unsupported_parameter`, `param` | `unsupported` |
| OpenAI | `code: unsupported_value`, `param` | `unsupported_value` |
| Gemini | `INVALID_ARGUMENT`, "has a x value of … but the supported range is" | `out_of_range` |

### 2. `dropOptions` on the client config

Every provider config (`ClientConfig`) takes `dropOptions`, either a list that
applies to every model of the client, or a map from model name to a list:

```php
new AnthropicClientConfig(apiKey: $key, model: 'claude-sonnet-5-5',
    dropOptions: [ChatOption::TEMPERATURE, ChatOption::TOP_P]);

new AnthropicClientConfig(apiKey: $key, model: 'claude-haiku-4-5',
    dropOptions: ['claude-sonnet-5-5' => [ChatOption::TEMPERATURE, ChatOption::TOP_P]]);
```

- The map is matched against the model the call actually uses, after
  `ChatOption::MODEL` and model aliases are resolved, so a call that switches to
  another model gets that model's list.
- `AbstractClient` removes the options before the request is built, for
  `chat()`, `streamChat()`, every tool-loop iteration and the final synthesis.
- A dropped option is logged once per call at debug level.
- The library has no table of which model accepts what. The application declares
  it for the models it uses.

### 3. Optional retry without a refused sampling hint

`ChatOption::RETRY_WITHOUT_REFUSED_HINTS => true` (off by default, set per call):
when a request fails with `UnsupportedParameterException` and every refused
parameter is a sampling hint, the request is sent once more without the hint.

- Sampling hints: `temperature`, `top_p`, `top_k`, `frequency_penalty`,
  `presence_penalty`. Options that change what the answer is (`max_tokens`,
  `stop`, `n`, tools, response format) are never dropped; their refusal is
  thrown as is.
- For a conflict, only the last-named parameter is dropped, so one hint
  survives, as the provider's message suggests.
- At most one retry per call. The dropped hint stays dropped for the rest of the
  call, including later tool-loop iterations.
- The retry logs a warning naming the model, the parameter, the reason and the
  refused value, so the developer can add it to `dropOptions`.
- It applies to `chat()`, `streamChat()` (the refusal arrives before any token),
  the streaming and non-streaming tool loop, and the final synthesis. The
  refused request is counted in the run's `RunTrace` (ADR-0064), so
  `RunResult::getRequestCount()` includes it.
- A streaming refusal is detected because the HTTP client reports an error
  status of a streaming request as `HttpErrorResponseException` (#231).

## Alternatives Considered

**A table of supported parameters per model in the library.** It would reject
before sending, but goes out of date with every model release and needs a library
release to fix. The provider already validates and explains. Rejected.

**An error code on `ProviderException` instead of a subclass.** Callers could not
`catch` it directly. Rejected.

**Treat a conflict as a plain `ProviderException`.** Neither parameter is refused
alone, but the application still cannot recover without parsing text. Rejected.

**Treat out-of-range values as a plain `ProviderException`.** It keeps a caller's
mistake visible, but the retry could then not save the answer. Rejected in favour
of a reason field and a warning on retry.

**Apply `dropOptions` to every model of a client, or only to its default model.**
The first strips options other models accept; the second is easy to miss when a
call overrides the model. Rejected in favour of a list or a per-model map.

**A client-level flag for the retry.** More convenient, but a second place to
look. Rejected in favour of a per-call option, like
`FINAL_SYNTHESIS_ON_MAX_ITERATIONS`.

**Always retry silently.** It hides configuration mistakes and costs a failed
round trip on every call. Rejected.

## Consequences

**Easier:**
- Applications can catch `UnsupportedParameterException` and react on purpose.
- One code path can serve models with different rules by declaring `dropOptions`.
- A model the application has not configured yet still answers when the retry is on.

**Harder:**
- The recognized error texts are provider-specific and can change. When a text is
  not recognized, the error falls back to a plain `ProviderException`, so the
  feature degrades to today's behavior instead of breaking.
- OpenAI and Bedrock mappings are based on documentation, not on captured errors.
- Each provider config constructor gains a parameter.
