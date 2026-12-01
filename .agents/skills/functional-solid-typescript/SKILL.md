---
name: functional-solid-typescript
description: Design and implement maintainable TypeScript applications using functional programming, SOLID principles, Zod-first schemas, reusable validation results, explicit function contracts, higher-order factory functions, closures, dependency injection, and domain-scoped service composition. Use when creating, refactoring, reviewing, or architecting TypeScript code where this functional architecture is appropriate.
---

# Functional SOLID TypeScript Architecture

## Purpose

Use this skill to build maintainable TypeScript applications with a functional, composition-oriented architecture.

The default approach is to express application behaviour through:

1. Zod schemas as the runtime source of truth for data validation.
2. TypeScript types inferred from those schemas.
3. Reusable validation functions that return explicit success or failure results.
4. Explicit, exported function types as contracts.
5. Independent implementations of those contracts.
6. Higher-order factory functions that receive dependencies and return application functions or service objects.
7. Closures to encapsulate dependencies and private state.
8. Domain-scoped service modules that compose concrete implementations and export application service methods.

Apply SOLID as a set of design principles, not as a requirement to use classes or inheritance.

This is a multi-paradigm TypeScript approach. Prefer functions, composition, immutability, and explicit dependencies by default. Use classes or other object-oriented constructs when they are genuinely the clearest tool for a particular integration or library.

## Core conventions

### 1. Use Zod schemas first

For domain and application data that needs runtime validation, define Zod schemas and infer TypeScript types from them. Avoid maintaining a separate handwritten type that duplicates a schema.

```typescript
import { z } from "zod";

// Schemas

export const todoSchema = z.object({
  id: z.number().int().positive(),
  title: z.string().trim().min(1).max(200),
  description: z.string(),
  isComplete: z.boolean(),
  isArchived: z.boolean(),
  dueDate: z.date().nullable(),
});

export const todoCreateSchema = todoSchema.pick({
  title: true,
  description: true,
});

export const todoUpdateSchema = todoSchema
  .pick({
    title: true,
    description: true,
    isComplete: true,
    dueDate: true,
  })
  .partial();

// Inferred models

export type Todo = z.infer<typeof todoSchema>;
export type TodoCreate = z.infer<typeof todoCreateSchema>;
export type TodoUpdate = z.infer<typeof todoUpdateSchema>;
```

Rules:

- Export schemas and inferred types when they are part of a module's public contract.
- Use schema composition (`pick`, `omit`, `extend`, `partial`, `merge`, unions, discriminated unions) rather than duplicating shapes.
- Use `.parse()` when invalid input should throw a Zod error and that exception behaviour is intentional.
- Prefer `.safeParse()` when validation failure is an expected outcome that should be handled explicitly.
- Use the shared `getValidationResult()` helper for reusable boundary validation.
- Validate untrusted data at system boundaries: HTTP requests, environment variables, external APIs, queues, files, and database results when appropriate.
- Do not add Zod validation mechanically to every internal function when the value is already trusted and typed. Validate at meaningful boundaries.
- Distinguish input schemas from persisted/output schemas when their constraints differ.
- Do not use `z.infer` as a substitute for understanding input/output transformations. Use `z.input<typeof schema>` and `z.output<typeof schema>` when transforms or coercions make the distinction important.
- Keep business invariants consistent with schema constraints. If a rule defines a maximum title length, the relevant schema should enforce the same constraint where appropriate.

### 2. Define explicit method contracts

Declare function types independently from their implementations. Export contracts that are shared between application code and infrastructure adapters.

```typescript
export type CreateTodo = (
  data: TodoCreate
) => Promise<Todo>;

export type GetTodoById = (
  id: number
) => Promise<Todo | null>;

export type UpdateTodo = (
  id: number,
  data: TodoUpdate
) => Promise<Todo>;

export type DeleteTodo = (
  id: number
) => Promise<void>;
```

Rules:

- Give function contracts meaningful names, usually describing the operation.
- Make inputs and outputs explicit.
- Represent absence honestly (`T | null`, `T | undefined`, or an appropriate result type) rather than pretending a record always exists.
- Use `Promise<T>` for asynchronous operations.
- Use `unknown` at untrusted boundaries, not `any`.
- Keep contracts focused. Prefer one function type per capability when consumers need operations independently.
- Avoid creating a large generic repository contract by default if each consumer only needs one or two operations.
- Do not couple a contract to a particular database, HTTP client, framework, or vendor SDK.
- Use an explicit result type when expected failure outcomes are part of the operation's public contract.
- Do not introduce result wrappers mechanically when a simple `T | null` or `Promise<T>` expresses the contract clearly.

A contract describes what a caller can rely on, not how an implementation performs the work.

### 3. Implement contracts independently

Concrete implementations should satisfy the function contracts without importing application factories.

```typescript
export const createTodoInMemory: CreateTodo = async (data) => {
  return {
    ...data,
    id: 1,
    isComplete: false,
    isArchived: false,
    dueDate: null,
  };
};
```

A database implementation can be a factory when it needs a database client:

```typescript
export const createTodoPostgres = (
  db: Database
): CreateTodo => {
  return async (data) => {
    const result = await db.query(
      `INSERT INTO todos (title, description, is_complete, is_archived)
       VALUES ($1, $2, false, false)
       RETURNING id, title, description, is_complete, is_archived,
                 due_date`,
      [data.title, data.description]
    );

    // Map and validate the database row as appropriate.
    return todoSchema.parse(mapTodoRow(result.rows[0]));
  };
};
```

Rules:

- Implementations must satisfy the same exported contract.
- Keep infrastructure concerns in infrastructure modules.
- Do not let application factories import concrete infrastructure implementations.
- Keep database mapping, HTTP transport details, SDK calls, and serialization inside adapters.
- Use dependency-taking implementation factories when an implementation needs a client, connection, configuration, or other resource.
- Do not pretend a demo implementation is production-ready. For example, a hardcoded in-memory ID is illustrative only; real implementations must handle uniqueness and concurrency correctly.
- Preserve the behavioural guarantees of the contract, not merely its TypeScript signature.

### 4. Use higher-order factory functions for application behaviour

A factory receives the dependencies an application operation needs and returns a function that uses those dependencies.

```typescript
export const createTodoFactory = (
  createTodo: CreateTodo
) => {
  return async (data: unknown): Promise<Todo> => {
    const validatedData = todoCreateSchema.parse(data);

    return createTodo(validatedData);
  };
};
```

Usage:

```typescript
const createTodo = createTodoFactory(createTodoInMemory);

const todo = await createTodo({
  title: "Learn functional programming",
  description: "Study functional SOLID architecture",
});
```

The factory:

- Accepts dependencies as arguments.
- Can validate input at the application boundary.
- Coordinates application behaviour.
- Returns a function or a small object of related functions.
- Does not know which concrete infrastructure implementation it received.

Prefer this style over a class whose constructor stores dependencies and whose instance methods perform the application operations.

When validation failure should be returned rather than thrown, use `getValidationResult()` instead of `.parse()`. See the Validation and Error Handling section.

### 5. Use closures for encapsulation

A factory's returned functions close over the dependencies and private state declared in its lexical scope.

```typescript
type TodoDependencies = {
  createTodo: CreateTodo;
  getTodoById: GetTodoById;
};

export const createTodoService = ({
  createTodo,
  getTodoById,
}: TodoDependencies) => {
  const create = async (data: unknown): Promise<Todo> => {
    const validated = todoCreateSchema.parse(data);
    return createTodo(validated);
  };

  const getById = async (id: number): Promise<Todo | null> => {
    return getTodoById(id);
  };

  return {
    create,
    getById,
  };
};
```

Use closures to:

- Keep dependencies private.
- Encapsulate mutable state when stateful behaviour is required.
- Expose only intended operations.
- Share configuration or resources across returned functions.
- Avoid exposing implementation details to consumers.

Do not introduce mutable closure state unnecessarily. Prefer pure functions and immutable data transformations when state is not required.

### 6. Use dependency objects when a factory has multiple dependencies

For one dependency, a positional argument is clear:

```typescript
export const createTodoFactory = (createTodo: CreateTodo) => {
  // ...
};
```

For multiple dependencies, prefer a named object:

```typescript
type TodoDependencies = {
  createTodo: CreateTodo;
  getTodoById: GetTodoById;
  updateTodo: UpdateTodo;
  deleteTodo: DeleteTodo;
};

export const createTodoService = ({
  createTodo,
  getTodoById,
  updateTodo,
  deleteTodo,
}: TodoDependencies) => {
  // ...
};
```

This makes wiring self-documenting and avoids fragile argument ordering.

Do not create an elaborate dependency container for a tiny function. Choose the simplest form that keeps dependencies explicit.

## Applying SOLID functionally

### S --- Single Responsibility Principle

A function should have one clear responsibility and one primary reason to change.

Split validation, business rules, persistence, notification, logging, and orchestration into separate functions when they represent distinct responsibilities.

```typescript
export const validateTodo = (data: unknown): TodoCreate => {
  return todoCreateSchema.parse(data);
};

export const createTodoFactory = (createTodo: CreateTodo) => {
  return async (data: unknown): Promise<Todo> => {
    const validated = validateTodo(data);
    return createTodo(validated);
  };
};
```

Do not interpret SRP as "every line needs its own function." Group cohesive behaviour and avoid unnecessary fragmentation.

### O --- Open/Closed Principle

Make behaviour extensible by injecting functions that satisfy stable contracts.

```typescript
export const createTodoFactory = (createTodo: CreateTodo) => {
  return async (data: unknown): Promise<Todo> => {
    const validated = todoCreateSchema.parse(data);
    return createTodo(validated);
  };
};
```

The same factory can use an in-memory, PostgreSQL, or remote API implementation:

```typescript
const createTodoMemory = createTodoFactory(createTodoInMemory);
const createTodoDatabase = createTodoFactory(createTodoPostgres(db));
const createTodoRemote = createTodoFactory(createTodoApi(httpClient));
```

Add new implementations rather than adding provider-specific conditionals to the application factory.

Do not claim OCP is satisfied merely because a function accepts a callback. The extension point must be a meaningful, stable contract, and the design should avoid forcing existing business logic to change for every new implementation.

### L --- Liskov Substitution Principle

Any implementation that satisfies a contract must be usable wherever that contract is expected without breaking the caller's assumptions.

```typescript
export type CreateTodo = (
  data: TodoCreate
) => Promise<Todo>;
```

Every implementation must satisfy both:

1. The static TypeScript contract.
2. The behavioural contract.

Behavioural guarantees may include valid returned data, correct persistence semantics, expected error behaviour, and domain invariants.

TypeScript structural typing verifies shape compatibility. It cannot prove that an implementation behaves correctly. Use tests to verify substitutability.

Do not use an implementation that returns fake success, silently ignores input, violates invariants, or introduces undocumented failure behaviour simply because it type-checks.

### I --- Interface Segregation Principle

Consumers should depend only on the capabilities they need.

Prefer focused function contracts:

```typescript
export type GetTodoById = (
  id: number
) => Promise<Todo | null>;

export type DeleteTodo = (
  id: number
) => Promise<void>;
```

A read-only feature should receive only `GetTodoById`. A deletion workflow should receive only `DeleteTodo`.

```typescript
export const getTodoFactory = (
  getTodoById: GetTodoById
) => {
  return (id: number) => getTodoById(id);
};
```

Do not force a consumer to accept a large object containing create, read, update, delete, export, archive, and administrative operations when it needs only one capability.

Related contracts can still be grouped into a dependency object when a service genuinely uses several of them.

### D --- Dependency Inversion Principle

High-level application logic should depend on stable contracts, not infrastructure details.

The application factory accepts a function type. Infrastructure provides an implementation of that function type. The domain's service module connects them.

```typescript
// Application contract
export type CreateTodo = (
  data: TodoCreate
) => Promise<Todo>;

// Application factory
export const createTodoFactory = (
  createTodo: CreateTodo
) => {
  return async (data: unknown): Promise<Todo> => {
    const validated = todoCreateSchema.parse(data);
    return createTodo(validated);
  };
};

// Domain service composition
const createTodoImplementation = createTodoPostgres(db);

export const createTodo = createTodoFactory(
  createTodoImplementation
);
```

The dependency direction should point inward:

- Domain code should not depend on infrastructure.
- Application code should depend on domain types and declared contracts.
- Infrastructure should implement application-facing contracts.
- Service modules are allowed to know about both application factories and concrete infrastructure implementations.
- Each domain's service module should compose only the services and dependencies that belong to that domain.

## Functional core, imperative shell

Prefer a functional core and an imperative shell.

### Functional core

Keep domain decisions and transformations pure wherever practical:

- Validation and normalization.
- Filtering and ranking.
- Calculations.
- Eligibility rules.
- State transitions.
- Data transformations.

Keep business rules and state transformations in separate modules when that separation makes their responsibilities clearer.

For example, a state transformation belongs in `todo.operations.ts`:

```typescript
export const markTodoComplete = (todo: Todo): Todo => ({
  ...todo,
  isComplete: true,
});
```

### Imperative shell

Keep side effects at the edges:

- Database access.
- HTTP requests.
- Filesystem operations.
- Queue publishing.
- Notifications.
- Logging.
- Process and framework integration.

Inject side-effecting operations through explicit contracts. Keep orchestration readable and testable.

Do not force pure functions to perform I/O or hide side effects inside functions that appear pure.

## Domain-scoped service composition

Compose concrete infrastructure implementations with application factories inside domain-specific service modules.

Do not place every service, dependency, and application factory into one large `composition.ts`, `container.ts`, or global service file.

Instead, use a `services/` directory with a separate folder for each domain. Each domain owns its composition and exports its public service methods through its own `index.ts`.

The root `services/index.ts` re-exports the domain service APIs.

This keeps each domain self-contained while still providing a convenient central import path for consumers.

### 1. Compose services inside their domain

For example, `services/users/index.ts` owns the composition of user infrastructure implementations and application factories.

```typescript
// services/users/index.ts

import { db } from "@/infrastructure/database";

import {
  createUserPostgres,
  getUserByIdPostgres,
} from "@/infrastructure/users/users.postgres";

import {
  createUserFactory,
  getUserFactory,
} from "@/application/users/users.factory";

// Infrastructure implementations

const createUserImplementation = createUserPostgres(db);
const getUserByIdImplementation = getUserByIdPostgres(db);

// Composed application services

export const createUser = createUserFactory(
  createUserImplementation
);

export const getUser = getUserFactory(
  getUserByIdImplementation
);
```

The domain service module:

- Imports the infrastructure implementations it needs.
- Creates dependency-taking adapters using shared resources.
- Injects those implementations into application factories.
- Exports the resulting application service methods.
- Keeps its composition details private.

The same approach applies to other domains.

For example, `services/todos/index.ts`:

```typescript
// services/todos/index.ts

import { db } from "@/infrastructure/database";

import {
  createTodoPostgres,
  getTodoByIdPostgres,
  updateTodoPostgres,
  deleteTodoPostgres,
} from "@/infrastructure/todos/todos.postgres";

import {
  createTodoFactory,
  getTodoFactory,
  updateTodoFactory,
  deleteTodoFactory,
} from "@/application/todos/todos.factory";

// Infrastructure implementations

const createTodoImplementation = createTodoPostgres(db);
const getTodoByIdImplementation = getTodoByIdPostgres(db);
const updateTodoImplementation = updateTodoPostgres(db);
const deleteTodoImplementation = deleteTodoPostgres(db);

// Composed application services

export const createTodo = createTodoFactory(
  createTodoImplementation
);

export const getTodo = getTodoFactory(
  getTodoByIdImplementation
);

export const updateTodo = updateTodoFactory(
  updateTodoImplementation
);

export const deleteTodo = deleteTodoFactory(
  deleteTodoImplementation
);
```

Each domain is responsible for its own service composition. User services should not need to know how todo services are constructed, and todo services should not need to know how user services are constructed.

### 2. Export domain services through the root services index

Each domain folder exposes its public API through its own `index.ts`.

The root `services/index.ts` re-exports those domain APIs:

```typescript
// services/index.ts

export * from "./users";
export * from "./todos";
```

This provides one convenient import path without creating a monolithic composition file.

Consumers can import services from the root:

```typescript
import {
  createUser,
  getUser,
  createTodo,
  getTodo,
} from "@/services";
```

Alternatively, consumers can import directly from a domain when that makes the dependency clearer:

```typescript
import { createTodo } from "@/services/todos";
```

### 3. Keep service exports intentional

A domain's `index.ts` is its public service API.

Export the service methods that other modules are intended to use. Keep internal implementation details private.

Do not automatically re-export every infrastructure adapter, internal helper, or application factory through the services barrel.

For example:

```typescript
// services/todos/index.ts

export const createTodo = createTodoFactory(
  createTodoImplementation
);

export const getTodo = getTodoFactory(
  getTodoByIdImplementation
);
```

The infrastructure implementation and its wiring remain private to the module.

### 4. Keep shared resources separate from service composition

Shared resources such as database clients, Redis connections, HTTP clients, and configuration can be initialised at the appropriate application boundary.

Domain service modules can import those shared resources and use them when constructing their own adapters.

Do not initialise a separate database connection inside every domain service module if the application is intended to share one connection pool.

Do not use a global service locator that allows arbitrary modules to retrieve hidden dependencies. Prefer explicit dependencies and domain-scoped composition.

### 5. Avoid circular service dependencies

Domain service modules should not import each other casually.

If one domain needs functionality from another domain, depend on the other domain's public service contract or extract a shared capability where appropriate.

Avoid circular imports between `services/users`, `services/todos`, and other domain service modules.

Keep cross-domain orchestration in an appropriate application-level workflow rather than hiding it inside unrelated domain services.

## Domain Rules and Business Invariants

Domain rules define the business constraints and conditions that determine what is allowed within a domain.

They belong in the domain layer and should generally be implemented as pure functions.

### 1. Responsibilities

Domain rules should answer questions such as:

- Is this operation allowed?
- Is this entity in a valid state?
- Does this value satisfy a business constraint?
- Can this entity transition from its current state to another state?
- Does this operation violate a business invariant?

Examples include:

- Whether a Todo can be completed.
- Whether an archived Todo can be modified.
- Whether an order can be cancelled.
- Whether an account has sufficient balance for a withdrawal.
- Whether a user is eligible for a particular operation.

A domain rule determines whether an operation is allowed. A domain operation performs a pure transformation or calculation.

Keep those responsibilities separate when the distinction improves clarity.

### 2. File organisation

For smaller domains, keep related rules in a single `*.rules.ts` file.

Example:

```text
domain/
└── todos/
    ├── todo.schema.ts
    ├── todo.types.ts
    ├── todo.rules.ts
    └── todo.operations.ts
```

As the domain grows, split rules into focused files based on business concepts rather than creating one large rules file.

Example:

```text
domain/
└── todos/
    ├── rules/
    │   ├── todo-validation.rules.ts
    │   ├── todo-lifecycle.rules.ts
    │   └── todo-scheduling.rules.ts
    ├── operations/
    │   └── todo.operations.ts
    ├── todo.schema.ts
    └── todo.types.ts
```

Do not create additional files without a genuine need.

Do not create a separate file for every individual function. Group cohesive rules and operations together.

### 3. Implementation example

A Todo domain might have the following business rules:

```typescript
import type { Todo } from "./todo.types";

export const isValidTodoTitle = (title: string): boolean =>
  title.trim().length > 0 && title.trim().length <= 200;

export const canCompleteTodo = (todo: Todo): boolean =>
  !todo.isComplete && !todo.isArchived;

export const canModifyTodo = (todo: Todo): boolean =>
  !todo.isArchived;

export const canSetDueDate = (
  dueDate: Date,
  now: Date,
): boolean => dueDate >= now;
```

These functions:

- Must not perform I/O.
- Must not access databases or external services.
- Must not depend on application frameworks.
- Should not mutate their arguments.
- Should return predictable results for the same inputs.

Pass external values such as the current time as arguments rather than accessing system time inside domain rules. This keeps rules deterministic and easy to test.

The `isValidTodoTitle` rule should remain consistent with the corresponding Zod schema. Avoid maintaining two conflicting definitions of the same business constraint.

### 4. Domain operations

Domain operations perform pure calculations or state transformations.

For example, `todo.operations.ts`:

```typescript
import type { Todo } from "./todo.types";

export const markTodoComplete = (todo: Todo): Todo => ({
  ...todo,
  isComplete: true,
});

export const archiveTodo = (todo: Todo): Todo => ({
  ...todo,
  isArchived: true,
});
```

Rules:

- Keep operations pure wherever practical.
- Return new values instead of mutating existing objects.
- Do not perform persistence or other side effects.
- Use domain rules to determine whether a transformation is allowed.
- Keep operations separate from application orchestration.

An operation does not automatically enforce every business rule. The application use case should evaluate the relevant rules before applying a state transformation.

### 5. Testing domain rules and operations

Use Vitest to test domain rules and operations independently.

```typescript
import { describe, expect, it } from "vitest";

import {
  canCompleteTodo,
  canModifyTodo,
  isValidTodoTitle,
} from "./todo.rules";

import { markTodoComplete } from "./todo.operations";

const todo = {
  id: 1,
  title: "Learn functional programming",
  description: "Study functional SOLID architecture",
  isComplete: false,
  isArchived: false,
  dueDate: null,
};

describe("Todo rules", () => {
  it("allows an active Todo to be completed", () => {
    expect(canCompleteTodo(todo)).toBe(true);
  });

  it("does not allow an archived Todo to be completed", () => {
    expect(
      canCompleteTodo({
        ...todo,
        isArchived: true,
      }),
    ).toBe(false);
  });

  it("does not allow an archived Todo to be modified", () => {
    expect(
      canModifyTodo({
        ...todo,
        isArchived: true,
      }),
    ).toBe(false);
  });

  it("rejects an empty Todo title", () => {
    expect(isValidTodoTitle("   ")).toBe(false);
  });

  it("rejects a title longer than 200 characters", () => {
    expect(isValidTodoTitle("a".repeat(201))).toBe(false);
  });
});

describe("Todo operations", () => {
  it("returns a completed copy of the Todo", () => {
    const result = markTodoComplete(todo);

    expect(result).toEqual({
      ...todo,
      isComplete: true,
    });

    // The original object remains unchanged.
    expect(todo.isComplete).toBe(false);
  });
});
```

Guidelines:

- Test rules against allowed and disallowed states.
- Test edge cases and boundary values.
- Test immutable transformations without mocking dependencies.
- Keep domain tests independent of infrastructure.
- Test business invariants directly rather than relying only on application-level tests.

## Validation and Error Handling

Prefer explicit result objects over throwing exceptions for expected validation failures and business-rule violations.

Use Zod schemas to validate untrusted data at application and integration boundaries. Use reusable validation functions to produce a consistent result that callers can handle explicitly.

Reserve exceptions for unexpected failures, such as database connection failures, unavailable external services, or programming errors.

### 1. Shared validation result

Create a reusable validation utility that accepts an input value and a Zod schema.

The helper should return a consistent result regardless of which schema is used.

**`shared/validation.ts`**

```typescript
import { ZodError, ZodType } from "zod";
import { fromError } from "zod-validation-error";

export type ValidationResult<T> =
  | { success: true; value: T }
  | { success: false; error: string };

type SafeParseResult<T> =
  | { success: true; data: T }
  | { success: false; error: ZodError };

export const isValid = <T>(
  _: unknown,
  parseResult: SafeParseResult<T>
): _ is T => parseResult.success;

export const getValidationResult = <T>(
  input: unknown,
  schema: ZodType<T>
): ValidationResult<T> => {
  const parseResult = schema.safeParse(input);

  if (parseResult.success) {
    return { success: true, value: parseResult.data };
  } else {
    return {
      success: false,
      error: fromError(parseResult.error).toString(),
    };
  }
};
```

Install and use the `zod-validation-error` package alongside Zod.

The helper provides:

- A reusable function that accepts any Zod schema.
- Runtime validation through `safeParse()`.
- A consistent success/failure structure.
- A readable validation error string instead of exposing the raw Zod error object.
- A validated value on success.

The caller does not need to know how Zod errors are formatted or how validation is performed internally.

The `isValid` helper can be used as a type guard when the supplied parse result was generated from the same input value. Do not use it to assert that an unrelated value has been validated.

### 2. Validate data at application and integration boundaries

Use `getValidationResult()` whenever data enters the application from an untrusted source.

Examples include:

- HTTP request bodies.
- External API responses.
- Webhook payloads.
- Queue messages.
- Environment variables.
- Imported files.
- Third-party integrations.
- Database results when their shape is not already trusted.

For example, an incoming API request can be validated using a domain schema:

```typescript
import { getValidationResult } from "@/shared/validation";
import { todoCreateSchema } from "@/domain/todos/todo.schema";

export const validateIncomingTodo = (input: unknown) => {
  return getValidationResult(input, todoCreateSchema);
};
```

The caller handles the result explicitly:

```typescript
const result = validateIncomingTodo(requestBody);

if (!result.success) {
  return {
    status: 400,
    body: {
      error: result.error,
    },
  };
}

const todo = result.value;
```

The validated value is available through `value`. Invalid data returns a readable error string.

Do not allow unvalidated external data to flow directly into application or domain operations.

### 3. Reuse validation across different boundaries

The validation function should be generic. It should not be tied to a particular domain, API endpoint, or integration.

For example:

```typescript
const todoResult = getValidationResult(
  incomingTodo,
  todoSchema
);

const userResult = getValidationResult(
  incomingUser,
  userSchema
);

const configResult = getValidationResult(
  environmentVariables,
  configSchema
);
```

Each call uses the appropriate schema but returns the same `ValidationResult<T>` structure.

This keeps validation behaviour consistent throughout the application.

### 4. Validate external API responses

Validation is not limited to incoming requests from users. It is equally important when consuming external services.

Do not assume an external API will always return the structure described by its TypeScript types or documentation.

Treat external responses as `unknown`, validate them, and only use the validated value.

For example:

```typescript
import { getValidationResult } from "@/shared/validation";
import { externalUserSchema } from "./external-user.schema";

export const getExternalUser = async (userId: string) => {
  const response = await fetch(
    `https://api.example.com/users/${userId}`
  );

  if (!response.ok) {
    throw new Error(
      `External user API returned status ${response.status}.`
    );
  }

  const payload: unknown = await response.json();

  const result = getValidationResult(
    payload,
    externalUserSchema
  );

  if (!result.success) {
    throw new Error(
      `External user API returned an invalid response: ${result.error}`
    );
  }

  return result.value;
};
```

The example throws when an external response is invalid because the adapter cannot fulfil its expected contract. An application may instead translate this into an explicit integration failure result if that failure is part of the calling operation's expected contract.

Do not confuse invalid external response data with invalid user input. The presentation layer should map failures according to their origin. For example, invalid client input may become a 400 response, while an invalid upstream response may become a 502 response.

### 5. Expected failures versus unexpected exceptions

Use explicit result objects for failures that are expected and meaningful to the caller.

Examples:

- Invalid input.
- Missing records.
- Invalid state transitions.
- Duplicate resources.
- Insufficient permissions.
- Business-rule violations.

Use exceptions for unexpected failures.

Examples:

- Database connection failures.
- Unexpected database errors.
- External service outages.
- Programming errors.
- Unexpected failures in third-party libraries.

Do not use exceptions as the normal mechanism for handling expected validation or business outcomes.

Do not silently catch unexpected exceptions and return a successful result.

### 6. Represent application and domain operation failures explicitly

Use a small, consistent result structure for expected operation failures.

For example, an application operation can use:

```typescript
export type OperationResult<T> =
  | { success: true; value: T }
  | { success: false; error: string };
```

This follows the same success/failure convention as `ValidationResult<T>`.

The distinction is semantic:

- `ValidationResult<T>` describes whether input conforms to a schema.
- `OperationResult<T>` describes whether an application operation succeeded.

Both use an explicit success flag and a readable error message.

Keep these types in a shared module when they are reused across the application.

Do not create multiple result abstractions with different property names or success conventions without a clear reason.

For simple lookups, `T | null` can still be more appropriate than a result wrapper. Choose the return type that best describes the operation.

### 7. Domain rules and business failures

Domain rules should determine whether an operation is allowed. They should remain pure functions and should not throw exceptions for ordinary business-rule violations.

For example:

```typescript
import type { Todo } from "./todo.types";

export const canCompleteTodo = (todo: Todo): boolean =>
  !todo.isComplete && !todo.isArchived;
```

The application use case evaluates the rule and returns an explicit failure when it is violated.

```typescript
import type { Todo } from "@/domain/todos/todo.types";

import { canCompleteTodo } from "@/domain/todos/todo.rules";
import { markTodoComplete } from "@/domain/todos/todo.operations";

import type { TodoRepository } from "./todo-repository";
import type { OperationResult } from "@/shared/result";

export const completeTodo =
  (repository: TodoRepository) =>
  async (todoId: number): Promise<OperationResult<Todo>> => {
    const todo = await repository.findById(todoId);

    if (!todo) {
      return {
        success: false,
        error: "Todo not found.",
      };
    }

    if (todo.isArchived) {
      return {
        success: false,
        error: "Archived Todos cannot be completed.",
      };
    }

    if (!canCompleteTodo(todo)) {
      return {
        success: false,
        error: "Todo is already completed.",
      };
    }

    const completedTodo = markTodoComplete(todo);

    await repository.update(completedTodo);

    return {
      success: true,
      value: completedTodo,
    };
  };
```

The caller handles the result:

```typescript
const result = await completeTodo(repository)(todoId);

if (!result.success) {
  console.error(result.error);
  return;
}

console.log(result.value);
```

This approach keeps expected business failures explicit without introducing exception classes or unnecessary error hierarchies.

### 8. Domain error messages

Return meaningful error messages that explain why an operation failed.

For example:

```typescript
{
  success: false,
  error: "Archived Todos cannot be completed."
}
```

Error messages should:

- Explain the reason for failure.
- Be understandable to the caller.
- Avoid leaking database or infrastructure details.
- Avoid including sensitive information.
- Remain independent of HTTP status codes and UI frameworks.

For applications that require localisation or programmatic error handling, stable error codes can be returned alongside messages.

For example:

```typescript
export type OperationError = {
  code: string;
  message: string;
};

export type OperationResult<T> =
  | { success: true; value: T }
  | { success: false; error: OperationError };
```

Only introduce this additional structure when the application actually needs stable error codes, localisation, or more advanced error handling.

Do not introduce a large error hierarchy or custom error classes for ordinary business failures.

### 9. Infrastructure exceptions

Use native or custom exceptions for unexpected infrastructure failures.

Custom error classes are appropriate when an exceptional failure needs distinct handling or diagnostic information.

For example:

**`infrastructure/database/database.errors.ts`**

```typescript
export class DatabaseConnectionError extends Error {
  constructor(cause?: unknown) {
    super("Unable to connect to the database.", { cause });
    this.name = "DatabaseConnectionError";
  }
}

export class DatabaseQueryError extends Error {
  constructor(cause?: unknown) {
    super("Database query failed.", { cause });
    this.name = "DatabaseQueryError";
  }
}
```

Custom exceptions should:

- Extend the native `Error` class.
- Set a descriptive error name.
- Preserve the original cause when wrapping another exception.
- Avoid framework-specific dependencies.
- Be created only when they provide meaningful handling or diagnostic value.

Use native `Error` for unexpected programming failures when a dedicated error type is unnecessary.

Do not create custom error classes for every possible business failure when a simple result object is clearer.

### 10. Error handling responsibilities

Keep error handling aligned with architectural boundaries.

| Layer | Responsibility |
|---|---|
| Domain | Defines business rules and determines whether operations are allowed. |
| Application | Coordinates use cases and returns expected operation failures. |
| Infrastructure | Validates external data and handles external dependency failures. |
| Presentation | Converts validation and application failures into HTTP responses, UI messages or other interface-specific responses. |

Do not place HTTP status codes, response objects or framework-specific exceptions in the domain layer.

Keep error messages and failure representations independent of presentation frameworks.

### 11. Error handling principles

- Use Zod schemas as the source of truth for runtime validation.
- Use `safeParse()` when validation failure is an expected outcome.
- Use `getValidationResult()` for reusable boundary validation.
- Return explicit result objects for expected application and business failures.
- Keep validation reusable across domains and integrations.
- Do not duplicate schema validation logic.
- Do not allow untrusted data to enter domain operations without appropriate validation.
- Reserve exceptions for unexpected failures.
- Do not silently swallow exceptions.
- Avoid custom error classes for ordinary validation or business failures.
- Preserve the original cause when wrapping infrastructure exceptions.
- Keep framework-specific error handling in the presentation layer.
- Avoid creating multiple competing result conventions.

**Key principle:** Expected validation and business failures should be represented explicitly and handled by callers. Unexpected failures should use exceptions and be handled at appropriate architectural boundaries.

## Application layer integration

Application use cases orchestrate operations and call domain rules when business decisions are required.

Use `getValidationResult()` when an application operation accepts untrusted input and validation failure should be returned explicitly.

Use `OperationResult<T>` when a use case has expected business failure outcomes.

For example:

```typescript
import { getValidationResult } from "@/shared/validation";

import type { OperationResult } from "@/shared/result";

import { todoCreateSchema } from "@/domain/todos/todo.schema";
import type { Todo } from "@/domain/todos/todo.types";

import type { CreateTodo } from "./todo.contracts";

export const createTodoFactory = (
  createTodo: CreateTodo
) => {
  return async (
    input: unknown
  ): Promise<OperationResult<Todo>> => {
    const validation = getValidationResult(
      input,
      todoCreateSchema
    );

    if (!validation.success) {
      return {
        success: false,
        error: validation.error,
      };
    }

    const todo = await createTodo(validation.value);

    return {
      success: true,
      value: todo,
    };
  };
};
```

Keep responsibilities separate:

- **Domain:** Defines business rules, operations and domain constraints.
- **Application:** Validates application input when appropriate, decides when to evaluate domain rules, orchestrates use cases and returns expected operation failures.
- **Infrastructure:** Performs persistence and external operations. Validates untrusted external responses before using them.

Do not move repository access, application orchestration or infrastructure logic into domain rules.

## Testing application use cases

Test application use cases independently by injecting fake dependencies.

Verify both the returned result and the interactions with dependencies.

For example:

```typescript
import { describe, expect, it, vi } from "vitest";

import { completeTodo } from "./complete-todo";
import type { TodoRepository } from "./todo-repository";

const todo = {
  id: 1,
  title: "Learn functional programming",
  description: "Study functional SOLID architecture",
  isComplete: false,
  isArchived: false,
  dueDate: null,
};

describe("completeTodo", () => {
  it("returns an error when the Todo does not exist", async () => {
    const repository: TodoRepository = {
      findById: vi.fn().mockResolvedValue(null),
      update: vi.fn(),
    };

    const result = await completeTodo(repository)(1);

    expect(result).toEqual({
      success: false,
      error: "Todo not found.",
    });

    expect(repository.update).not.toHaveBeenCalled();
  });

  it("returns an error when the Todo is archived", async () => {
    const repository: TodoRepository = {
      findById: vi.fn().mockResolvedValue({
        ...todo,
        isArchived: true,
      }),
      update: vi.fn(),
    };

    const result = await completeTodo(repository)(1);

    expect(result).toEqual({
      success: false,
      error: "Archived Todos cannot be completed.",
    });

    expect(repository.update).not.toHaveBeenCalled();
  });

  it("returns an error when the Todo is already completed", async () => {
    const repository: TodoRepository = {
      findById: vi.fn().mockResolvedValue({
        ...todo,
        isComplete: true,
      }),
      update: vi.fn(),
    };

    const result = await completeTodo(repository)(1);

    expect(result).toEqual({
      success: false,
      error: "Todo is already completed.",
    });

    expect(repository.update).not.toHaveBeenCalled();
  });

  it("completes an active Todo", async () => {
    const repository: TodoRepository = {
      findById: vi.fn().mockResolvedValue(todo),
      update: vi.fn().mockResolvedValue(undefined),
    };

    const result = await completeTodo(repository)(1);

    expect(result).toEqual({
      success: true,
      value: {
        ...todo,
        isComplete: true,
      },
    });

    expect(repository.update).toHaveBeenCalledWith({
      ...todo,
      isComplete: true,
    });
  });
});
```

Guidelines:

- Test each expected use-case outcome.
- Verify that invalid states do not trigger side effects.
- Verify that the correct domain operations are applied.
- Inject fake dependencies instead of connecting to real infrastructure.
- Test unexpected dependency failures according to the project's exception-handling conventions.

## Recommended project structure

Adapt the structure to the project size and framework. Do not create empty folders or excessive abstraction for a small application.

```text
src/
├── domain/
│   ├── users/
│   │   ├── user.schema.ts
│   │   ├── user.types.ts
│   │   └── user.rules.ts
│   │
│   └── todos/
│       ├── todo.schema.ts
│       ├── todo.types.ts
│       ├── todo.rules.ts
│       └── todo.operations.ts
│
├── application/
│   ├── users/
│   │   ├── users.contracts.ts
│   │   └── users.factory.ts
│   │
│   └── todos/
│       ├── todos.contracts.ts
│       ├── complete-todo.ts
│       └── todo-repository.ts
│
├── infrastructure/
│   ├── database/
│   │   ├── database.ts
│   │   └── database.errors.ts
│   │
│   ├── users/
│   │   ├── users.memory.ts
│   │   └── users.postgres.ts
│   │
│   └── todos/
│       ├── todos.memory.ts
│       ├── todos.postgres.ts
│       ├── todos.redis.ts
│       └── todos.api.ts
│
├── services/
│   ├── users/
│   │   └── index.ts
│   │
│   ├── todos/
│   │   └── index.ts
│   │
│   └── index.ts
│
├── shared/
│   ├── validation.ts
│   └── result.ts
│
└── index.ts
```

Responsibilities:

- `domain`: schemas, inferred domain types, pure business rules, domain operations, and domain invariants.
- `application`: function contracts, use-case factories, orchestration, and expected operation outcomes.
- `infrastructure`: database, network, filesystem, queue, and vendor-specific implementations.
- `services/<domain>`: domain-specific dependency composition and exported application service methods.
- `services/index.ts`: deliberate re-exports of domain service APIs.
- `shared`: small, genuinely reusable primitives such as validation and operation result types.
- `index.ts`: application-level public exports, where useful.

For smaller projects, combine files where doing so improves clarity. Preserve dependency direction even if the folder layout differs.

Do not create every file shown in this structure automatically. Create files when they provide a meaningful separation of responsibility.

## Testing strategy

Use **Vitest** as the default testing framework for TypeScript projects, unless the project already uses another established test runner.

Test contracts and behaviours, not just implementation details.

Structure tests around the functional architecture:

- Unit tests for pure domain rules and operations.
- Unit tests for shared validation utilities.
- Unit tests for application factories with injected fake dependencies.
- Contract tests for interchangeable implementations.
- Integration tests for real infrastructure boundaries.

### 1. Unit-test pure functions

Test domain rules and transformations with ordinary inputs and edge cases.

```typescript
import { describe, expect, it } from "vitest";

import { markTodoComplete } from "./todo.operations";

describe("markTodoComplete", () => {
  it("returns a completed copy of the Todo", () => {
    const todo = {
      id: 1,
      title: "Learn functional programming",
      description: "Study functional SOLID architecture",
      isComplete: false,
      isArchived: false,
      dueDate: null,
    };

    const result = markTodoComplete(todo);

    expect(result).toEqual({
      ...todo,
      isComplete: true,
    });

    // The original object remains unchanged.
    expect(todo.isComplete).toBe(false);
  });
});
```

Guidelines:

- Test inputs, outputs, and edge cases.
- Verify that immutable transformations do not modify their inputs.
- Avoid mocking pure functions.
- Keep tests independent of infrastructure.

### 2. Test shared validation utilities

Test `getValidationResult()` independently of API endpoints and application factories.

Verify both successful validation and invalid input.

```typescript
import { describe, expect, it } from "vitest";
import { z } from "zod";

import { getValidationResult } from "./validation";

const userSchema = z.object({
  id: z.number().int().positive(),
  email: z.string().email(),
});

describe("getValidationResult", () => {
  it("returns the validated value when input is valid", () => {
    const input = {
      id: 1,
      email: "user@example.com",
    };

    const result = getValidationResult(input, userSchema);

    expect(result).toEqual({
      success: true,
      value: input,
    });
  });

  it("returns a readable error when input is invalid", () => {
    const input = {
      id: -1,
      email: "not-an-email",
    };

    const result = getValidationResult(input, userSchema);

    expect(result.success).toBe(false);

    if (!result.success) {
      expect(result.error).toEqual(expect.any(String));
      expect(result.error.length).toBeGreaterThan(0);
    }
  });
});
```

Guidelines:

- Test valid inputs.
- Test invalid inputs.
- Verify the returned value is the parsed value, including any schema transformations.
- Verify invalid input returns a readable error.
- Test the helper independently of the schema's individual business meaning.
- Test schema-specific constraints separately where appropriate.

### 3. Test application factories with injected fakes

Application factories receive dependencies through function arguments. This makes them easy to test without connecting to a real database or external service.

Use `vi.fn()` to create mock implementations of the existing function contracts.

```typescript
import { describe, expect, it, vi } from "vitest";

import type { CreateTodo } from "./todo.contracts";
import { createTodoFactory } from "./todo.factory";

describe("createTodoFactory", () => {
  it("validates input and invokes the injected dependency", async () => {
    const fakeCreateTodo = vi.fn<CreateTodo>().mockResolvedValue({
      id: 123,
      title: "Learn functional programming",
      description: "Study functional SOLID architecture",
      isComplete: false,
      isArchived: false,
      dueDate: null,
    });

    const createTodo = createTodoFactory(fakeCreateTodo);

    const result = await createTodo({
      title: "Learn functional programming",
      description: "Study functional SOLID architecture",
    });

    expect(result.success).toBe(true);
    expect(fakeCreateTodo).toHaveBeenCalledOnce();

    expect(fakeCreateTodo).toHaveBeenCalledWith({
      title: "Learn functional programming",
      description: "Study functional SOLID architecture",
    });
  });

  it("returns a validation error before calling the dependency", async () => {
    const fakeCreateTodo = vi.fn<CreateTodo>();

    const createTodo = createTodoFactory(fakeCreateTodo);

    const result = await createTodo({
      title: "",
      description: "Study functional SOLID architecture",
    });

    expect(result.success).toBe(false);
    expect(fakeCreateTodo).not.toHaveBeenCalled();
  });
});
```

This verifies two important behaviours:

1. The factory validates untrusted input using the Zod schema.
2. The factory only invokes its injected dependency after successful validation.

The test does not need to know whether the dependency uses PostgreSQL, an in-memory implementation, or an external API.

Guidelines:

- Inject fake dependencies instead of relying on real infrastructure.
- Verify the behaviour of the factory, not its internal implementation.
- Test successful execution and failure conditions.
- Confirm that invalid input does not trigger external side effects.

### 4. Test contract implementations

When multiple implementations satisfy the same function contract, create a shared contract test suite.

This helps verify the Liskov Substitution Principle: implementations must be interchangeable without changing expected behaviour.

For example, `createTodoInMemory` and `createTodoPostgres(db)` both implement `CreateTodo`.

Create a reusable contract test:

```typescript
import { describe, expect, it } from "vitest";

import type { CreateTodo } from "./todo.contracts";

export const createTodoContract = (
  name: string,
  createTodo: CreateTodo,
) => {
  describe(`${name} contract`, () => {
    it("creates a Todo and returns a valid Todo object", async () => {
      const result = await createTodo({
        title: "Learn functional programming",
        description: "Study functional SOLID architecture",
      });

      expect(result).toMatchObject({
        title: "Learn functional programming",
        description: "Study functional SOLID architecture",
        isComplete: false,
        isArchived: false,
        dueDate: null,
      });

      expect(result.id).toEqual(expect.any(Number));
    });
  });
};
```

Run the same contract against different implementations:

```typescript
import { createTodoContract } from "./todo.contract";

import { createTodoInMemory } from "./todo.memory";
import { createTodoPostgres } from "./todo.postgres";

createTodoContract(
  "In-memory implementation",
  createTodoInMemory,
);

createTodoContract(
  "PostgreSQL implementation",
  createTodoPostgres(testDatabase),
);
```

The PostgreSQL implementation should use a dedicated test database with appropriate setup and cleanup.

Guidelines:

- Define shared behavioural expectations.
- Run the same contract tests against every implementation.
- Verify edge cases and error behaviour consistently.
- Do not let individual implementations silently change the contract.
- Ensure each test starts with an isolated or appropriately reset state.

### 5. Test infrastructure separately

Use integration tests to verify that real infrastructure works correctly.

Examples include:

- PostgreSQL repository implementations.
- External API integrations.
- File-system operations.
- Message queues and event publishers.

Use a dedicated test environment and clean up resources after each test.

Vitest provides lifecycle hooks such as `beforeAll`, `afterAll`, `beforeEach`, and `afterEach` for managing test setup and teardown.

Do not rely exclusively on mocks to establish that infrastructure implementations work correctly.

### 6. Use Vitest mocking utilities appropriately

Vitest provides several useful utilities:

| Utility | Purpose |
|---|---|
| `describe()` | Group related tests |
| `it()` / `test()` | Define individual tests |
| `expect()` | Assert expected behaviour |
| `vi.fn()` | Create mock functions and inspect calls |
| `vi.spyOn()` | Observe or replace an existing method |
| `vi.mock()` | Mock imported modules |
| `beforeEach()` | Prepare test state |
| `afterEach()` | Clean up test state |

Prefer **dependency injection with `vi.fn()`** over extensive module mocking. This keeps dependencies explicit and makes tests reflect the architecture.

### Testing principles

- Test behaviour, not implementation details.
- Test pure functions without mocks.
- Test shared validation utilities independently.
- Inject fake implementations into higher-order factories.
- Verify validation happens before side effects.
- Reuse contract tests for interchangeable implementations.
- Use integration tests for real infrastructure boundaries.
- Keep tests deterministic and isolated.
- Test expected operation failures and successful outcomes.
- Treat testability as an architectural requirement, not something added afterwards.

## Naming conventions

Prefer names that communicate the role of each function.

| Role | Example |
|---|---|
| Schema | `todoCreateSchema` |
| Inferred type | `TodoCreate` |
| Function contract | `CreateTodo` |
| Concrete implementation | `createTodoInMemory` |
| Dependency-taking adapter factory | `createTodoPostgres` |
| Application factory | `createTodoFactory` |
| Domain service method | `createTodo` |
| Domain service module | `services/todos/index.ts` |
| Root services barrel | `services/index.ts` |
| Domain rule | `canCompleteTodo` |
| Pure domain operation | `markTodoComplete` |
| Validation result type | `ValidationResult<T>` |
| Validation helper | `getValidationResult` |
| Operation result type | `OperationResult<T>` |
| Shared validation module | `shared/validation.ts` |
| Shared result module | `shared/result.ts` |

Use the project's existing naming conventions if they are already consistent. Avoid ambiguous names such as `handler`, `processor`, or `manager` when a more precise name is available.

## Anti-patterns to avoid

Do not:

- Default to classes, inheritance, abstract base classes, or repository class hierarchies for ordinary application logic.
- Create one enormous service function that validates, persists, sends notifications, logs, and transforms data.
- Couple application factories directly to PostgreSQL, Redis, HTTP clients, or framework-specific APIs.
- Define duplicate handwritten model types when they can be inferred from Zod schemas.
- Use `any` to bypass contracts.
- Create giant interfaces when consumers need only a small number of capabilities.
- Assume matching TypeScript signatures prove behavioural substitutability.
- Hide dependencies in module-level mutable globals or service locators.
- Add a factory around every function without a concrete need for dependency injection, configuration, composition, or encapsulated state.
- Overuse closures to hold mutable state that could be represented more clearly as immutable data.
- Add unnecessary abstractions, generic frameworks, or layers to small features.
- Return placeholder values from production adapters.
- Validate the same trusted data repeatedly without a reason.
- Let infrastructure-specific types leak throughout the domain and application layers.
- Put every domain's dependency wiring and exported methods into one monolithic `composition.ts` or `container.ts` file.
- Make domain service modules responsible for composing unrelated domains.
- Re-export internal infrastructure adapters as part of the public services API without a clear reason.
- Introduce circular imports between domain service modules.
- Put repository access or side effects inside domain rules.
- Mix domain rules and state transformations into one large module when separate modules would make their responsibilities clearer.
- Use exceptions for expected validation or business outcomes that callers should handle explicitly.
- Create custom error classes for every expected business failure.
- Create multiple competing result types with inconsistent success and failure properties.
- Put HTTP status codes or framework-specific exceptions in domain code.
- Expose raw Zod errors or internal infrastructure error details to external clients without considering information disclosure.
- Treat invalid external API responses as invalid user input.
- Create files or abstractions simply because they appear in the recommended project structure.

## Workflow for implementing a feature

When asked to implement a feature, follow this sequence:

1. Inspect the existing project structure, conventions, TypeScript configuration, dependencies, and test setup.
2. Identify the domain entities and data boundaries.
3. Define Zod schemas for data that needs runtime validation.
4. Infer and export the corresponding TypeScript types.
5. Identify the external and internal data boundaries where validation is required.
6. Use `getValidationResult()` to validate untrusted input where validation failure should be handled explicitly.
7. Identify the domain rules, invariants, and pure operations involved.
8. Identify the application operations and define explicit function contracts.
9. Decide how each operation represents expected outcomes: an operation result, a nullable return value, or a plain return value.
10. Implement infrastructure adapters independently of application factories.
11. Write small application factory functions that receive the contracts they need.
12. Use closures for dependency encapsulation where appropriate.
13. Add or update the relevant domain's `services/<domain>/index.ts` file to compose its concrete implementations with application factories.
14. Update `services/index.ts` to re-export the domain service API when introducing a new domain.
15. Add unit tests for pure functions, validation helpers and application factories using Vitest.
16. Add integration or contract tests for infrastructure implementations.
17. Run the project's formatter, linter, type checker, and tests where available.

Before introducing an abstraction, explain what change it isolates or what dependency it inverts. Prefer the smallest design that satisfies the requirement.

When modifying an existing project, follow its established architecture unless the task explicitly asks for a refactor. Do not rewrite unrelated modules merely to impose this skill's preferred structure.

## Code review checklist

Before considering an implementation complete, verify:

- [ ] Runtime schemas are defined with Zod where validation is required.
- [ ] TypeScript types are inferred from schemas rather than duplicated.
- [ ] Schema constraints and domain invariants are consistent.
- [ ] Untrusted data is validated at appropriate boundaries.
- [ ] Shared validation uses `getValidationResult()` where explicit validation outcomes are required.
- [ ] Validation results expose a consistent success/failure structure.
- [ ] External API responses are validated before being used.
- [ ] Public contracts are explicit and exported where appropriate.
- [ ] Contracts describe behaviour without depending on infrastructure vendors.
- [ ] Concrete implementations are independent of application factories.
- [ ] Application factories receive dependencies explicitly.
- [ ] Closures expose only intended functionality and do not introduce unnecessary mutable state.
- [ ] Consumers depend only on the capabilities they need.
- [ ] Implementations satisfy behavioural as well as structural contracts.
- [ ] Side effects are isolated at appropriate boundaries.
- [ ] Domain rules are pure and separate from application orchestration.
- [ ] Domain operations do not perform hidden side effects.
- [ ] Expected validation and business failures are represented explicitly.
- [ ] Unexpected failures are handled using the project's exception conventions.
- [ ] Error messages are meaningful and do not leak sensitive infrastructure details.
- [ ] Each domain composes its own dependencies inside `services/<domain>/index.ts`.
- [ ] The root `services/index.ts` deliberately re-exports domain service APIs.
- [ ] Domain service modules do not introduce unnecessary circular dependencies.
- [ ] Tests cover pure logic, validation, factory behaviour, expected use-case outcomes, and important adapter contracts using Vitest where appropriate.
- [ ] There are no unnecessary abstractions or class hierarchies.
- [ ] Type checking, linting, formatting, and relevant tests pass.

## Final design principle

The default pattern is:

**Zod schemas → inferred models → reusable boundary validation → domain rules and operations → explicit function contracts → independent implementations → higher-order factory functions → closure-based composition → domain-scoped service exports.**

Use SOLID to guide separation of responsibilities, extension points, substitutability, focused contracts, and dependency direction. Implement those principles with functional techniques wherever they make the design simpler and clearer.

Use explicit result objects for expected validation and business failures. Keep validation generic and reusable through Zod schemas. Reserve exceptions for unexpected failures.

The objective is not to make every part of TypeScript functional at all costs. The objective is to produce code that is explicit, composable, testable, maintainable, and easy to change.
