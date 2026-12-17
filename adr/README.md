# Architecture Decision Records

This directory contains Architecture Decision Records (ADRs) for the WebFiori Framework.

## What is an ADR?

An ADR is a short document that captures a significant design decision along with its context and consequences. ADRs are numbered sequentially and are immutable once accepted — if a decision is reversed, a new ADR supersedes the old one.

## Template

Use [0000-template.md](0000-template.md) when creating a new ADR.

## Index

| # | Title | Status | Date |
|---|-------|--------|------|
| 0001 | [Access::can() Role Resolution Strategy](0001-access-can-role-resolution.md) | Accepted | 2026-05-31 |
| 0002 | [Middleware Dependency Auto-Resolution](0002-middleware-dependency-auto-resolution.md) | Accepted | 2026-05-31 |
| 0003 | [#[RequiresAuth] Should Check SecurityContext Directly](0003-requires-auth-security-context.md) | Accepted | 2026-05-31 |
| 0004 | [Column Attribute Name Parameter Must Be Respected](0004-column-name-parameter-respected.md) | Accepted | 2026-05-31 |
| 0005 | [Replace WebServicesManager with RequestProcessor](0005-request-processor-replaces-manager.md) | Accepted | 2026-06-01 |
| 0006 | [ServiceRouter — Framework Integration](0006-service-router-framework-integration.md) | Accepted | 2026-06-01 |
| 0007 | [Validation Errors 422 With Messages](0007-validation-errors-422-with-messages.md) | Accepted | 2026-06-01 |
| 0008 | [Json: Auto-Detect Associative Arrays During Encoding](0008-json-auto-detect-associative-arrays.md) | Proposed | 2026-06-02 |
| 0009 | [Json: Include All Getter Return Values and Add #[JsonIgnore]](0009-json-include-null-false-and-json-ignore.md) | Proposed | 2026-06-02 |
| 0010 | [Json: Normalize Getter-Derived Names and Add #[JsonProperty]](0010-json-normalize-getter-names-and-json-property.md) | Proposed | 2026-06-02 |
| 0011 | [Json: Typed Deserialization With Nested Object Hydration](0011-json-typed-deserialization.md) | Proposed | 2026-06-02 |
| 0012 | [Json: Remove Error Suppression During Getter Calls](0012-json-remove-error-suppression.md) | Proposed | 2026-06-02 |
| 0013 | [Json: Deprecate Global Constants in Favor of Static Defaults](0013-json-deprecate-global-constants.md) | Proposed | 2026-06-02 |
| 0014 | [Json: Serialize INF/NaN as Strings (Never Crash)](0014-json-inf-nan-as-strings.md) | Accepted | 2026-06-02 |
| 0015 | [Json: Only Support `get*` Prefix for Auto-Mapping](0015-json-only-get-prefix.md) | Accepted | 2026-06-02 |
| 0016 | [Introduce FileInterface Abstraction](0016-file-interface-abstraction.md) | Proposed | 2026-06-02 |
| 0017 | [UI: Extract Renderer from HTMLNode](0017-ui-extract-renderer-from-htmlnode.md) | Proposed | 2026-06-03 |
| 0018 | [Collections: Add Vector (Array-Backed, O(1) Index Access)](0018-collections-add-vector.md) | Proposed | 2026-06-03 |
| 0024 | [CLI: Verbosity Levels Without Built-in Logging](0024-cli-verbosity-not-logging.md) | Proposed | 2026-06-13 |
| 0025 | [CLI: Command Metadata via PHP Attributes](0025-cli-attributes-for-metadata.md) | Proposed | 2026-06-13 |
| 0026 | [CLI: ANSI Colors On by Default (TTY Auto-Detection)](0026-cli-ansi-auto-detect.md) | Proposed | 2026-06-13 |
| 0027 | [AI Library as Standalone Package](0027-ai-standalone-package.md) | Accepted | 2026-07-06 |
| 0028 | [AI: Provider-Agnostic Interface Design](0028-ai-provider-agnostic-interface.md) | Accepted | 2026-07-06 |
| 0029 | [AI: cURL Behind a Custom Interface](0029-ai-curl-behind-interface.md) | Accepted | 2026-07-06 |
| 0030 | [AI: Exceptions Over Result Objects for Error Handling](0030-ai-exceptions-over-result-objects.md) | Accepted | 2026-07-06 |
| 0031 | [AI: Logging via Callback Instead of PSR-3](0031-ai-logging-via-callback.md) | Accepted | 2026-07-06 |
| 0032 | [SMTP: Stream Timeout and Connection Retry with Exponential Backoff](0032-smtp-timeout-and-retry-backoff.md) | Accepted | 2026-07-27 |
| 0033 | [AI: RAG via Tool Calling Instead of Pipeline Wrapping](0033-ai-rag-as-tool.md) | Accepted | 2026-08-16 |
| 0034 | [AI: SQLite3 Class Over PDO for SqliteVectorStore](0034-ai-sqlite3-over-pdo.md) | Accepted | 2026-08-16 |
| 0035 | [AI: Provider-Native Built-In Tools via Typed Enums](0035-ai-built-in-tools-enums.md) | Accepted | 2026-08-16 |
| 0036 | [AI: FileContentExtractor — Universal File-to-Text Tool](0036-ai-file-content-extractor.md) | Accepted | 2026-08-16 |
| 0037 | [AI: ModelRouter — Intelligent Multi-Provider Routing](0037-ai-model-router.md) | Accepted | 2026-08-16 |
| 0039 | [AI: FallbackProvider — Resilient Multi-Provider Failover](0039-ai-fallback-provider.md) | Accepted | 2026-08-19 |
| 0040 | [AI: Typed Configuration Objects for Provider Clients](0040-ai-typed-config-objects.md) | Accepted | 2026-08-19 |
| 0041 | [AI: Vertex AI Model Garden — GoogleAdapter Pattern](0041-ai-vertex-google-adapter.md) | Accepted | 2026-08-19 |
| 0042 | [AI: Response Recording & Replay — VCR-Style HTTP Fixtures](0042-ai-response-recording-replay.md) | Accepted | 2026-08-23 |
| 0043 | [AI: SummarizingWindowStrategy — Summarize Old Context Instead of Truncating](0043-ai-summarizing-window-strategy.md) | Accepted | 2026-08-23 |
| 0044 | [AI: Dynamic Temperature Strategy](0044-ai-dynamic-temperature-strategy.md) | Accepted | 2026-08-23 |
| 0045 | [AI: RagProviderInterface — Provider-Agnostic RAG](0045-ai-rag-provider-interface.md) | Accepted | 2026-08-23 |
| 0046 | [AI: AgentMemory — Persistent Learning for Agents and Clients](0046-ai-agent-memory.md) | Accepted | 2026-08-25 |
| 0047 | [AI: AgentProfile Inheritance via `extends` Key](0047-ai-agent-profile-inheritance.md) | Proposed | 2026-08-26 |
| 0047 | [Real-Time Session System with Conflict Resolution](0047-realtime-session-conflict-resolution.md) | Proposed | 2026-09-20 |
| 0048 | [AI: Context Window Usage Tracking](0048-ai-context-usage-tracking.md) | Proposed | 2026-08-30 |
| 0048 | [AI: Domain Boundaries — Guardrails for Off-Topic Questions](0048-ai-agent-domain-boundaries.md) | Accepted | 2026-09-20 |
| 0049 | [AI: Semantic Response Caching](0049-ai-semantic-cache.md) | Proposed | 2026-08-31 |
| 0050 | [HTTP: Per-Class Caching of WebService Annotation Configuration](0050-http-webservice-annotation-cache.md) | Accepted | 2026-09-21 |
| 0051 | [Environment Variable Resolution Strategy](0051-env-resolution-strategy.md) | Accepted | 2026-09-21 |
| 0052 | [Configuration System Design Review](0052-config-system-design-review.md) | Proposed | 2026-09-21 |
| 0053 | [JsonDriver Config File Composition via `extends`](0053-json-config-extends.md) | Accepted | 2026-09-21 |
| 0054 | [Per-Tool Outcome Reporting via Result Signal and Status Events](0054-ai-tool-outcome-reporting.md) | Accepted | 2026-09-29 |
| 0055 | [Redaction Detection API — Active Rules and Offset-Based `detect()`](0055-ai-redaction-detect-and-active-rules.md) | Accepted | 2026-09-29 |
| 0056 | [AI: Re-apply Context Window Strategy Between Tool Iterations](0056-ai-mid-loop-context-truncation.md) | Proposed | 2026-10-19 |
| 0057 | [AI: First-class request cancellation (`CancellationToken`)](0057-ai-request-cancellation.md) | Proposed | 2026-10-25 |
| 0058 | [AI: SqlServerVectorStore — SQL Server-Backed VectorStorageInterface](0058-ai-sqlserver-vector-store.md) | Proposed | 2026-10-25 |
| 0059 | [AI: Final Synthesis Pass When the Tool-Call Loop Hits Its Iteration Cap](0059-ai-final-synthesis-on-max-iterations.md) | Accepted | 2026-11-05 |
| 0060 | [AI: Streaming Auto-Execute Tool Loop](0060-ai-streaming-tool-loop.md) | Accepted | 2026-11-05 |
| 0061 | [Session Expiry as Storage Data via `ExpiringSessionStorage`](0061-session-expiring-storage.md) | Accepted | 2026-11-16 |
| 0062 | [AI: Cached Input Token Usage and Pricing](0062-ai-cached-token-usage-and-pricing.md) | Accepted | 2026-11-17 |
| 0063 | [Database: `getLastInsertId()` Returns `string\|int` and Supports UUID Keys](0063-db-last-insert-id-uuid-keys.md) | Proposed | 2026-11-19 |
| 0064 | [AI: `RunContext` — Explicit Per-Run State for Tools and Nested Runs](0064-ai-run-context.md) | Proposed | 2026-12-16 |
| 0065 | [AI: Handling Request Parameters a Model Refuses](0065-ai-refused-request-parameters.md) | Proposed | 2026-12-17 |
| 0066 | [AI: Suspend and Resume the Tool Loop for User Input](0066-ai-suspend-and-resume-tool-loop.md) | Proposed | 2026-12-17 |
