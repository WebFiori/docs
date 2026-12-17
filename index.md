# Learning Center

Here you will find topics which can help you to get started with WebFiori framework. For new learners, it is recommended to start from the top to bottom. Note that the topics are applicable to version 3.x.x of the framework.

<meta name="description" content="A set of topics which helps in getting started with WebFiori Framework.">

## Getting Started
* [Introduction](learn/introduction) - Overview of WebFiori framework
* [Installation](learn/installation) - Set up your development environment
* [Folder Structure](learn/folder-structure) - Understand project organization
* [Basic Usage](learn/basic-usage) - Learn fundamental concepts
* [Examples](learn/examples) - Real-world example projects to learn from

## Core Features
* [Routing](learn/routing) - URL routing and request handling
* [The Class `Response`](learn/class-response) - HTTP response management
* [Web Pages](learn/web-pages) - Dynamic page creation
* [Web Services](learn/web-services) - API development
* [Middleware](learn/middleware) - Request/response filtering
* [Built-in Middleware](learn/built-in-middleware) - Rate limiting, CORS, CSRF, maintenance mode, HTTP caching

## User Interface
* [UI Package](learn/ui-package) - HTML component system
* [Themes](learn/themes) - Styling and theming
* [Internationalization](learn/i18n) - Multi-language support

## Data & Storage
* [Database Management](learn/database) - Database operations
* [Repository Pattern](learn/database-repository) - Repository, Active Record, eager loading, pagination
* [Migrations and Seeders](learn/migrations) - Schema versioning and data seeding
* [Sessions Management](learn/sessions-management) - User session handling
* [Caching](learn/caching) - Key-value cache with TTL, storage backends, and route caching
* [The Library WebFiori JSON](learn/webfiori-json) - JSON data handling
* [Uploading Files](learn/uploading-files) - File upload management
* [Streaming Uploads](learn/streaming-uploads) - Raw body uploads in constant memory
* [Resumable Uploads](learn/resumable-uploads) - Chunked uploads with pause/resume

## Advanced Topics
* [MVC Architecture](learn/mvc) - API Controllers, Repositories, and Entities
* [Sending Emails](learn/sending-emails) - Email functionality
* [Background Tasks](learn/background-tasks) - Asynchronous processing
* [Command Line Interface](learn/command-line-interface) - CLI tools
* [Job Queue](learn/job-queue) - Background job processing with retry and priority
* [Event Dispatcher](learn/event-dispatcher) - Decoupled event-driven architecture
* [Dependency Injection](learn/dependency-injection) - DI container with auto-resolution
* [Security & Authorization](learn/security) - RBAC, ABAC, SecurityContext, PreAuthorize
* [Health Checks](learn/health-checks) - Application dependency monitoring
* [Logging](learn/logging) - Structured file-based logging

## Configuration
* [Environment Variables](learn/env-vars) - Configuration management
* [Configuration](learn/configuration) - Config drivers, file composition with extends, write targets
* [Coding Standards](learn/coding-standards) - Best practices

## AI (Add-on Library)
The `webfiori/ai` package is a standalone, provider-agnostic AI library. It is not part of the framework core, so install it with `composer require webfiori/ai`.
* [Introduction to WebFiori AI](learn/ai-introduction) - Overview, installation, and core concepts
* [Basic Chat](learn/ai-basic-chat) - Send messages and read responses
* [AI Providers](learn/ai-providers) - Supported providers and feature matrix
* [AI Configuration](learn/ai-configuration) - Configure each provider client
* [Streaming](learn/ai-streaming) - Stream responses token by token
* [Request Cancellation](learn/ai-cancellation) - Abort in-flight requests with a CancellationToken
* [Tool Calling](learn/ai-tool-calling) - Let the model call your functions
* [Multi-Agent Runs](learn/ai-multi-agent) - Delegate to agents and track their cost, events and limits
* [Suspend and Resume](learn/ai-suspend-resume) - Pause the tool loop to ask the user, and resume with the answer
* [Embeddings](learn/ai-embeddings) - Vectorize text and run semantic search
* [Image Generation](learn/ai-image-generation) - Generate images from prompts
* [RAG](learn/ai-rag) - Ground answers in your own documents
* [Conversations](learn/ai-conversations) - Manage multi-turn chat history
* [Provider Fallback](learn/ai-provider-fallback) - Automatic failover across providers
* [Model Aliases and Routing](learn/ai-model-routing) - Logical model names and request routing
* [Caching](learn/ai-caching) - Cache responses to cut cost and latency
* [Observability](learn/ai-observability) - Metrics, audit logging, and health checks
* [Security and PII Redaction](learn/ai-security) - Keep secrets and PII out of logs
* [Testing](learn/ai-testing) - Test without live API calls

## Quick Links
- **New to WebFiori?** Start with [Introduction](learn/introduction) → [Installation](learn/installation)
- **Building APIs?** Check [Web Services](learn/web-services) → [Database Management](learn/database)
- **Creating Web Pages?** See [Web Pages](learn/web-pages) → [UI Package](learn/ui-package)
