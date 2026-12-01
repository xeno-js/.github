# Xeno.JS

**Xeno.JS** is an open-source **application architecture framework for TypeScript** and **Node.js**. It helps you structure applications around explicit boundaries between application logic, domain logic, dependencies, and infrastructure. 

It is not an HTTP framework and does not replace the framework used to expose your application. Fastify, Express, Hono, a CLI, a worker, or a user interface remains responsible for transport or presentation; Xeno.JS operates beneath them, in the application layer. 

> **Your HTTP framework handles HTTP. Xeno.JS handles the application.**
> 

## Why Xeno.JS exists

As a TypeScript application grows, responsibilities such as business rules, use cases, database access, external services, authentication, validation, jobs, caching, logging, and transport tend to accumulate and become coupled. Xeno.JS addresses this by making the application architecture explicit in code instead of allowing it to emerge implicitly. 

It is designed for applications with meaningful business logic, where architectural clarity and long-term evolution are part of the problem. For very small applications with little business logic, an application architecture framework may not be necessary. 

## Core idea

Xeno.JS is built around one principle:

> **Make application architecture explicit in code.**
> 

In practice, the project makes explicit:

- The boundaries between application, domain, and infrastructure.
- Dependencies, through dependency injection declared in TypeScript code.
- Service lifecycles, through `Singleton`, `Scoped`, and `Transient` registrations.
- Application use cases, through commands, queries, handlers, and pipelines.
- Cross-cutting concerns, such as performance, concurrency, caching, and idempotency.
- Application composition, through a composition root.

## Architecture

Xeno.JS separates the application model from the way it is executed and hosted. 

```
Transport / Host
HTTP · CLI · Worker · UI

        ↓

Application
Commands / Queries
Application Services
Pipelines
Dependency Injection
Request Context

        ↓

Domain
Business rules
Aggregates
Value Objects
Domain Events

        ↓

Infrastructure
Database
Cache
External services
```

The transport receives and returns data; the application layer executes use cases; the domain contains business rules; and infrastructure provides the concrete implementations required by the application. 

Xeno.JS does not start from the transport, as many traditional frameworks do. It starts from the application:

```
Transport
    ↓
Application Use Case
    ↓
Domain
    ↓
Infrastructure
```

This separation keeps application logic independent from the way a request enters the system. 

## The two foundational packages

| Package | Responsibility |
| --- | --- |
| `@xeno-js/shared` | Provides domain primitives, application contracts, types, interfaces, errors, `Result`, aggregates, value objects, domain events, and shared utilities.  |
| `@xeno-js/core` | Provides the runtime and composition APIs: dependency injection, scopes, request context, CQRS pipelines, modules, and infrastructure boundaries. |

The mental model is:

```
@xeno-js/shared
    defines the language

        ↓

@xeno-js/core
    executes the architecture

        ↓

your application
    defines the business behavior

        ↓

your transport / infrastructure
    hosts and connects the system
```

`@xeno-js/shared` can also be used independently of `@xeno-js/core` when only domain primitives and application contracts are needed. 

## What the Core provides

`@xeno-js/core` is the composition root and runtime of the Xeno.JS architecture. It manages dependency injection, isolated request contexts, and command/query pipelines, keeping use cases independent from transport and provider-specific implementations.

### Application bootstrap

Composition is performed through `XenoAppBuilder`, a fluent API that queues module configuration and initializes modules in increasing priority order when `build()` is called.

```tsx
import { XenoAppBuilder, withConsoleLogger, LOG_LEVEL } from '@xeno-js/core'
import type { ApplicationRegistry } from '@xeno-js/shared'

import { IPaymentService, PaymentService } from './payments'

interface AppRegistry extends ApplicationRegistry {
  paymentService: IPaymentService
}

const app = await new XenoAppBuilder<AppRegistry>()
  .addLogger(
    withConsoleLogger((opts) => {
      opts.level = LOG_LEVEL.INFO
      opts.isEnabled = true
    }),
  )
  .addServices((container) => {
    container.addSingleton(
      'paymentService',
      (c) => new PaymentService(c.resolve(TOKENS.LOGGER)),
    )
  })
  .build()
```

The builder composes the backend runtime, but it does not automatically start an HTTP server: if HTTP modules are connected, you must call `.listen()`.

### Dependency injection

Xeno.JS uses explicit dependency injection based on factories and registry keys, rather than decorators or constructor metadata discovered at runtime. 

The model is:

```
Application Registry
│
▼
Service Container
│
▼
Registration Factory
│
▼
Active Service Scope
├── resolve dependency A
├── resolve dependency B
└── create service
```

Three lifetimes are available:

- `Singleton`
- `Scoped`
- `Transient`

The container isolates execution context using `AsyncLocalStorage` and explicitly prevents *captive dependencies*—that is, injecting a `Scoped` service into a `Singleton`.

To execute code outside the transport, for example in workers or CLIs, use `runInScope()`:

```tsx
await app.runInScope(
  async (services) => {
    const processor = services.paymentProcessor
    await processor.execute()
  },
  {
    identity: {
      userId: 'usr_123',
      tenantId: 'tenant_abc',
    },
  },
)
```

`runInScope()` creates a synthetic request context with a trace ID and network context; disposable instances are tracked and automatically disposed when the operation completes, whether it succeeds or fails.

### CQRS and pipelines

Xeno.JS represents application operations through commands and queries. 

```
Command
   │
   ▼
Application handler
   │
   ▼
Domain
```

```
Query
   │
   ▼
Application handler
   │
   ▼
Read model / data source
```

Pipelines separate the execution of a use case from the cross-cutting behavior that wraps it. Configuration is performed with `addPipeline()`, and `PipelinePlugin` implementations decorate the `Mediator` dispatch process through a chain of responsibility.

```tsx
import {
  withPerformance,
  withConcurrency,
  withIdempotency,
} from '@xeno-js/core'

const app = await new XenoAppBuilder()
  .addPipeline([
    withPerformance((opts) => {
      opts.thresholdMs = 500
    }),
    withConcurrency((opts) => {
      opts.maxRetries = 3
      opts.delayConfig = {
        baseDelayMs: 100,
        maxJitterMs: 40,
      }
    }),
    withQueryCaching(),
    withIdempotency(),
  ])
  .build()
```

`addPipeline()` orchestrates the flow, but does not provide concrete infrastructure implementations: validation schemas, caching storage, or idempotency storage must be supplied through adapters, such as `@xeno-js/zod` or `@xeno-js/redis`.

## What Shared provides

`@xeno-js/shared` defines the common language of the ecosystem: framework-neutral domain primitives and application contracts. 

It includes building blocks for:

- Domain-Driven Design
- Aggregates and value objects
- Domain events
- Entities and domain errors
- Application flows based on `Result`
- CQRS contracts
- Repositories and data sources
- Application services and policies
- Request and execution context
- Transactions and infrastructure boundaries

### Aggregate root

`AggregateRoot` is the base abstraction for aggregates that need explicit identity, versioning, domain-event application, loading from an event history, and tracking of uncommitted events. 

```tsx
import { AggregateRoot } from '@xeno-js/shared'

class UserId extends UniqueId<'UserId'> {}

interface UserProps {
  name: string
}

type UserEvent =
  | { type: 'UserCreated'; name: string }
  | { type: 'UserRenamed'; name: string }

class User extends AggregateRoot<UserProps, UserEvent, UserId> {
  private name = ''

  public rename(name: string): void {
    this.raise({
      eventType: 'UserRenamed',
      payload: {
        type: 'UserRenamed',
        name,
      },
    })
  }

  protected apply(
    event: IDomainEvent<UserEvent, UserId>,
    isNew: boolean,
  ): void {
    switch (event.eventType) {
      case 'UserRenamed':
        this.name = event.payload.name
        break
    }
  }
}
```

`AggregateRoot` does not provide an event store. It provides the aggregate-side primitives for modeling and tracking domain events. 

### Value objects

Value objects represent domain concepts whose meaning derives from their value rather than from the identity of the object. 

```tsx
import { ValueObject } from '@xeno-js/shared'

interface EmailProps {
  value: string
}

class Email extends ValueObject<EmailProps> {
  private constructor(props: EmailProps) {
    super(props)
  }

  public static create(value: string): Email {
    return new Email({ value })
  }
}

const first = Email.create('user@example.com')
const second = Email.create('user@example.com')

first.equals(second) // true
```

### Result and errors

Xeno.JS includes `Result` primitives together with application and domain errors. This lets you explicitly represent an expected failure without turning every business outcome into an exception. 

```
Operation
   │
   ├── success → Result success
   │
   └── expected failure → Result failure
```

## Xeno CLI

**Xeno CLI** (`@xeno-js/cli`) is the official command-line entry point for creating and generating Xeno projects. It helps you start from an explicit application structure instead of rebuilding the same architecture manually.

> **Start with the architecture. Not the scaffolding.**
> 

The CLI can:

- Create a new Xeno backend project.
- Create a Xeno Vue project.
- Generate commands and queries.
- Let you choose the infrastructure modules your project needs.
- Generate the initial configuration and composition files.

### Installation

Run it on demand:

```bash
npx @xeno-js/cli --help
```

Or install it globally:

```bash
npm install -g @xeno-js/cli
```

The CLI targets Node.js 20 or later.

### Create a project

```bash
xeno-js new <project-name> [--core | --vue]
```

- `-core` is the default target. Use `-vue` for a Vue project:

```bash
xeno-js new my-api --core
xeno-js new my-web --vue
```

The `new` command creates the project, writes its composition and configuration files, and installs the selected dependencies. It asks which integrations to configure and whether to initialize Git; then it runs `npm install` in the project directory. 

### Backend projects

During Core setup, you select one target:

| Target | Generated entry point |
| --- | --- |
| `Console` | `src/main.ts`, passing command-line arguments to `main(...args)` |
| `Node` | `src/main.ts` and the Node HTTP adapter |
| `Fastify` | `src/main.ts` and the Fastify HTTP adapter |
| `Vercel` | `api/index.ts`, `vercel.json`, and `public/index.html` |

HTTP route generation is available only for Node, Fastify, and Vercel targets. 

Core options include PostgreSQL, SQLite, or no database; Axios; Cockatiel; Supabase Auth; Redis; Pino; Sentry; and Zod. Environment variables for the selected integrations must be configured before starting the application. 

For Vercel, the generated configuration rewrites `/api/*` to the serverless entry point and other paths to the static index page. 

Start a Console, Node, or Fastify project with:

```bash
cd my-api
npm run start
```

For a Vercel project, `npm run start` runs `vercel dev`. 

### Vue projects

The Vue scaffold includes Pinia for request context. Optional integrations include Vue Router, Tailwind CSS, Axios, Cockatiel, Supabase Auth, Sentry, and Zod. 

```bash
cd my-web
npm run dev
```

The generated Vue project can include:

- Xeno frontend bootstrap
- Vue configuration
- Application registry
- Routing
- Pinia
- Authentication
- HTTP data sources
- Validation
- Logging
- Styling 

The UI remains the presentation layer. Application behavior remains outside the component whenever the architecture requires it.

### Generate a use case

After creating a project, generate application components without manually rebuilding the surrounding structure:

```bash
npx @xeno-js/cli g command CreateUser --core
```

Or generate a query:

```bash
npx @xeno-js/cli g query FindUser --core
```

For Vue:

```bash
npx @xeno-js/cli g command CreateUser --vue
```

The `g` alias is available for faster iteration:

```bash
xeno-js g command CreateUser --core
```

You can also specify an output path:

```bash
xeno-js g command CreateUser --core --output src/features/users
```

The generator can be used both to create a new project and to add commands or queries to an existing project.

### Generated project metadata

The scaffold creates `xeno.json` alongside the application files. The CLI uses it to detect the project type, selected integrations, and managed sections when generating features and operations. 

Keep this file and its managed section markers intact. The generator is designed for projects created by the current CLI, not arbitrary existing projects. 

### What the CLI creates

A new project starts from explicit building blocks such as:

```
Application
├── composition root
├── configuration
├── registry
├── CQRS
├── domain contracts
└── infrastructure boundaries
```

The exact generated files depend on the project type and the modules you select.

The important part is the boundary:

```
Transport
    ↓
Application
    ↓
Domain
    ↓
Infrastructure
```

The CLI provides the starting structure. Your application defines the business behavior.

### CLI and Xeno

The CLI is one part of the Xeno ecosystem:

```
@xeno-js/shared
    defines domain primitives
    and application contracts

          ↓

@xeno-js/core
    executes the application architecture

          ↓

@xeno-js/vue
    brings the model to the browser

          ↓

@xeno-js/cli
    creates the starting structure
```

A useful mental model is:

> **Shared defines the language. Core executes the architecture. Vue hosts the architecture in the browser. CLI gets you started.**
> 

## Xeno Skills

**Xeno Skills** bring Xeno.JS knowledge directly into AI coding assistants that support `SKILL.md` files, including Claude, Gemini, and GitHub Copilot. 

The Xeno.JS skill is an agent specialized in writing Xeno.JS code. Invoke it with:

```
/xeno-js
```

It helps you create, extend, and maintain Xeno.JS applications while following the framework’s architectural conventions: explicit dependency injection, CQRS, application boundaries, domain modeling, pipelines, and integration with the Xeno ecosystem. 

Use the skill when you want an AI assistant to:

- Understand the Xeno.JS application model.
- Scaffold backend or Vue projects with Xeno CLI conventions.
- Write commands, queries, handlers, services, and domain models.
- Compose dependencies and infrastructure boundaries correctly.
- Apply Xeno.JS patterns consistently across an existing codebase.

For the complete skill instructions and installation details, see the official repository:

- https://github.com/xeno-js/skills

## Ecosystem

Xeno.JS is not a single runtime package. It is an ecosystem of packages and repositories. 

| Component | Role |
| --- | --- |
| `@xeno-js/shared` | Domain primitives, contracts, types, and shared utilities.  |
| `@xeno-js/core` | Application runtime, DI, scopes, request context, pipelines, and CQRS. |
| `@xeno-js/cli` | Scaffolding and generation of the application structure. [ |
| `@xeno-js/vue` | Frontend integration with Vue 3 and Pinia.  |
| `@xeno-js/fastify` | Fastify adapter as an HTTP transport.  |
| `@xeno-js/node` | Native Node.js HTTP server adapter with routing.  |
| `@xeno-js/postgresql` | PostgreSQL integration through Drizzle ORM and node-postgres.  |
| `@xeno-js/sqlite` | SQLite/libSQL integration through Drizzle ORM, with transactional outbox and background worker support.  |
| `@xeno-js/redis` | Caching, atomic operations, counters, distributed locks, and ioredis support.  |
| `@xeno-js/zod` | Zod validation for request pipelines, schemas, commands, and queries.  |
| `@xeno-js/pino` | Structured logging with Pino, automatic data redaction, and TypeScript support.  |
| `@xeno-js/axios` | Axios HTTP client with Cockatiel resilience policies and tracing propagation.  |
| `@xeno-js/supabase` | Supabase authentication integration, standard and SSR, with session management and claims mapping.  |
| `@xeno-js/vercel` | Vercel Serverless Functions and Edge runtime integration for BFF deployment.  |
| `@xeno-js/sentry-node` | Sentry error tracking and observability for Node.js, with performance tracing.  |
| `@xeno-js/sentry-vue` | Sentry error tracking and observability for Vue 3, with router tracing and session replay.  |
| `ecommerce-example` | Isomorphic e-commerce example with Clean Architecture, shared business logic, and replaceable server plugins.  |
| `benchmarks` | Benchmark repository.  |
| `skills` | Xeno.JS skills for AI coding assistants.  |
| `xeno-website` | Project website and documentation.  |

## Vue and frontend

`@xeno-js/vue` brings the application model to the browser, integrating Vue 3 and Pinia. It manages client-side request contexts, tracing, and service injection into Vue components. 

```bash
npm install @xeno-js/vue pinia
```

The package requires `@xeno-js/core` and Vue 3 as dependencies. 

```tsx
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import { XenoAppBuilder } from '@xeno-js/core'
import { withPiniaContext, ServicesUtils } from '@xeno-js/vue'

const pinia = createPinia()
const vueApp = createApp(App)
vueApp.use(pinia)

const xenoApp = await new XenoAppBuilder()
  .addContext(withPiniaContext({ requestIdWindowMs: 3000 }))
  .build()

ServicesUtils.provide(vueApp, xenoApp)
vueApp.mount('#app')
```

`withPiniaContext()` creates a frontend service scope, initializes the Pinia-based `VueRequestContext` store, and registers `Mediator` and `ContextModule` in the container. 

Services are accessed in components through `ServicesUtils.useApp()`:

```tsx
import { defineComponent } from 'vue'
import { ServicesUtils } from '@xeno-js/vue'

export default defineComponent({
  setup() {
    const services = ServicesUtils.useApp()
    return {}
  },
})
```

If services have not been provided through `ServicesUtils.provide()`, `useApp()` throws a descriptive runtime error. 

`@xeno-js/vue` handles only the Vue and Pinia integration, context state, and frontend service injection. It does not handle server-side network transport or database persistence. 

## Integrations

Integrations are optional.

`@xeno-js/core` connects to infrastructure and presentation layers through adapter packages registered through the builder’s extension points.

Examples include:

- `@xeno-js/fastify` for HTTP transport.
- `@xeno-js/postgresql` for data access with Drizzle/PostgreSQL.
- `@xeno-js/redis` for caching and idempotency storage.

The CLI can configure modules for databases, Redis, authentication, HTTP clients, resilience, logging, validation, and application pipelines.

## Direct installation

For the complete application runtime:

```bash
npm install @xeno-js/core
```

`@xeno-js/shared` is a peer dependency required by `@xeno-js/core`.

To use only domain primitives and contracts:

```bash
npm install @xeno-js/shared
```

For the Vue frontend:

```bash
npm install @xeno-js/vue pinia
```

## Project principles

Xeno.JS is founded on these principles: 

1. Make application architecture explicit.
2. Keep application logic independent from transport.
3. Make dependencies explicit.
4. Compose the application in a defined composition root.
5. Treat dependency lifetimes and scopes as architectural concerns.
6. Make application execution composable through explicit pipelines.
7. Use a shared architectural language across the Xeno.JS ecosystem.

`@xeno-js/shared` adds its own principles: explicit contracts, domain first, infrastructure at the boundary, framework independence, and composition over “magic”. 

## Development and contributions

Official repositories use the `develop` branch as the base for development and require `npm run check` before opening a pull request. 

The project follows Conventional Commits, with messages such as:

```
feat(cli): add generator
fix(generator): correct scaffold output
refactor(dispatcher): simplify command dispatch
docs(readme): improve getting started
```

In the `shared` repository, available scripts include `build`, `typecheck`, `lint`, `format`, `test`, `test:watch`, `test:coverage`, `check`, and `changelog`. 

## License

Xeno.JS is an open-source project released under the **MIT License**.

## Useful links

- Website and documentation: [https://www.xeno-js.it
- Introduction: https://www.xeno-js.it/docs/introduction
- Architecture: https://www.xeno-js.it/docs/introduction/architecture-overview
- Core principles: https://www.xeno-js.it/docs/introduction/core-principles
- Dependency injection: https://www.xeno-js.it/docs/fundamentals/dependency-injection
- CLI: https://www.xeno-js.it/docs/cli/new-project
- GitHub organization: https://github.com/orgs/xeno-js/repositories
- Core: https://github.com/xeno-js/core
- Shared: https://github.com/xeno-js/shared
- Vue: https://github.com/xeno-js/vue
- CLI: https://github.com/xeno-js/xeno-cli
- Skills: https://github.com/xeno-js/skills
