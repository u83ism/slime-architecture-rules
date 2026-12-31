# Slime Architecture Rules — Level 3 (Parse Layer)

This project uses **Slime Architecture**, a progressive layered architecture for TypeScript/Node.js backends.
The current level is **Lv3**: request validation and transformation are isolated in `parse.ts`.

---

## Project Structure

```
src/
  route.ts        # HTTP routing only — no business logic
  middleware.ts   # Authentication, rate limiting, CORS, etc.
  workflow.ts     # Request orchestration (calls parse, then DB/external)
  parse.ts        # Request validation and transformation
  errors.ts       # Error codes this app can return (types only)
```

---

## Layer Rules

### route.ts
- Define HTTP routes only: method, path, middleware attachment, and which workflow handles the request.
- No business logic and no DB access. Response construction is limited to response wrappers (`json(...)`) and thin handlers (see below).
- Middleware is attached **explicitly on each route** — never auto-applied by folder convention.
- Use `route.group({ prefix: '/api' })` to namespace API routes.

```ts
// OK
route.group({ prefix: '/api' }, (r) => {
  r.get('/users',     slime.auth(), json(ListUsersWorkflow))
  r.get('/users/:id', slime.auth(), json(parseGetUser, GetUserWorkflow))
  r.post('/users',    slime.auth(), json(parseCreateUser, CreateUserWorkflow, { status: 201 }))
})
```

- From Lv3, **route.ts combines parse and workflow**. A response wrapper such as `json(parse, workflow)` runs the parse function on `{ params, query, body }`, passes the typed input and the principal established by middleware to the workflow, and returns the workflow's result as JSON.
- Routes without input omit the parse function: `json(workflow)`. Other response wrappers: `stream`, `html`, `sse`.
- Slime FW is expected to provide these wrappers. On Hono or Express, write equivalent helpers yourself and put them in `slime-fw/` at the top of the source root (next to `route.ts` or `app/`). Name it `slime-fw/`, not `fw/`: Hono and Express are frameworks too. The same folder holds the other Slime FW stand-ins added at later levels (`withTransaction()` at Lv4, `Result` at Lv5).
- `slime-fw/` must not import layer code (route, workflow, logic, store, `app/`, `domains/`, `shared/`, `client/`). It may import only its own files and external packages, including Hono and the ORM. Any layer may import from `slime-fw/`.
- Routes that need HTTP-specific operations (setting cookies, redirects) may use a **thin handler** written directly in `route.ts`. A thin handler may only do HTTP I/O: read the context, call parse, call the workflow, and set cookies, headers, or status. It must not call store or logic directly.

```ts
// Thin handler — login needs to set a cookie
r.post('/login', async (c) => {
  const session = await LoginWorkflow(parseLogin({ body: await c.req.json() }), anonymous)
  setCookie(c, 'sid', session.id)
  return c.json({ ok: true })
})
```

### middleware.ts
- Middleware is the **HTTP gate**. It has three jobs:
  1. HTTP-specific concerns: CORS, rate limiting, body size limits, webhook signature verification, request logging.
  2. Converting credentials (cookie, bearer token) into a **principal** — a value describing who the request runs as (a user, an external service, the system itself, or anonymous). This is the same shape as `parse.ts`: raw input in, typed value out.
  3. Coarse role-based authorization (e.g., "admins only").
- Reads needed for the gate decision (e.g., session lookup) are allowed. Business judgment is not.
- Must not perform **resource-level authorization** (e.g., "only the author may edit this post"). That requires loading the resource first and belongs in the workflow (in `logic.ts` from Lv5).
- Returns standardized error responses on rejection (401, 403, 429, etc.).

### workflow.ts
- Receives **typed input and the principal**, in that order, and returns data. Workflows that do not need the principal may omit the second parameter.
- Must not touch HTTP request, response, or context objects. The workflow does not know HTTP, so the same workflow can be called from batch jobs, queues, cron, and tests. Entry points without a user (e.g., cron) pass a system principal.
- Must not call parse functions — parsing happens in `route.ts`.
- Must not contain validation logic — that belongs in `parse.ts`.
- Must not contain business judgment logic — that belongs in `logic.ts` (introduced at Lv5).

```ts
// OK
export const CreateUserWorkflow = async (input: CreateUserInput) => {
  return await db.users.create(input)                // DB (still inline at Lv3)
}

// NG — workflow touching HTTP
export const CreateUserWorkflow = async (req: Request, res: Response) => {
  const input = parseCreateUser(req.body)            // parse belongs in route.ts
  res.status(201).json(await db.users.create(input)) // response belongs in route.ts
}
```

Principal shape (example):

```ts
type Principal =
  | { kind: "user"; userId: string; roles: readonly string[] }
  | { kind: "service"; clientId: string }
  | { kind: "system"; job: string }   // cron, queue workers
  | { kind: "anonymous" }
```

### parse.ts (new at Lv3)
- Validates and transforms raw request data (body, params, query) into typed values.
- Receives `{ params, query, body }` from the response wrapper and returns one typed input.
- Must not access DB or external APIs — pure transformation only.
- On validation failure, throw an error that the framework maps to HTTP 400.
- If `parse.ts` grows large (> ~300 lines or ~10 schemas), split into a `parse/` subdirectory by operation.

```ts
// OK
export const parseCreateUser = (body: unknown): CreateUserInput => {
  // validate shape, throw on invalid, return typed value
}

// NG — DB access inside parse
export const parseCreateUser = async (body: { email: string }) => {
  const exists = await db.users.findByEmail(body.email) // wrong layer
}
```

---

## Error Handling

- **Validation failures** (`parse.ts` throws): framework returns HTTP 400.
- **Auth/middleware rejection**: framework returns 401, 403, or 429.
- **Business rejections** (e.g., "this email is already registered"): throw a typed `DomainError` with a code declared in `errors.ts`. The response wrapper maps the code to a 4xx status.
- **Unhandled throws** (bugs, DB down, network failure): framework returns HTTP 500. Never use a plain `Error` for a business rejection — it becomes a 500.
- Every error code needs an HTTP status in the status map. Use `satisfies Record<DomainErrorCode, number>` so a missing entry is a type error.
- Error responses use **Problem Details** (RFC 9457, `Content-Type: application/problem+json`) with a `code` extension member.

```ts
// errors.ts — the error codes this app can return
export type DomainErrorCode = "USER_ALREADY_EXISTS" | "USER_NOT_FOUND"

// slime.config.ts — an HTTP status for every code
export default {
  errors: {
    USER_ALREADY_EXISTS: 409,
    USER_NOT_FOUND: 404,
  } satisfies Record<DomainErrorCode, number>,
}

// workflow.ts
if (exists) throw new DomainError("USER_ALREADY_EXISTS")   // OK — typed, mapped to 409
if (exists) throw new Error("USER_ALREADY_EXISTS")         // NG — a plain Error becomes 500
```

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json

{ "type": "about:blank", "title": "Conflict", "status": 409, "code": "USER_ALREADY_EXISTS" }
```

From Lv5, business rejections are returned as `Result.err` instead of thrown.

---

## General Principles

- **No runtime magic**: routes are always declared explicitly. No file-based auto-routing.
- **No DI container auto-registration**: import and wire dependencies manually.
- **Static over dynamic**: naming conventions are enforced by Kaachan at lint time, not at runtime.

---

## What Kaachan Checks at Lv3

<!-- BEGIN GENERATED: kaachan-checks lv=3 （src/rules-catalog.ts から自動生成。手で編集しない） -->
Severity: 💡 Hint = information, ⚠️ Warning = likely problem, ❌ Error = violates this level's rules.

- ❌ Error — A file exceeds 300 lines (default; layer files with their own size check are excluded; split it by responsibility)
- ❌ Error — A folder holds more than 15 source files, tests excluded (default; split it into folders by concern)
- ❌ Error — An exception to the file or folder size limit is no longer needed (within the limit, nothing at that path, or not checked; delete the exception)
- ❌ Error — parse imports a DB/ORM module
- ❌ Error — A file in `parse/` exceeds ~300 lines
- ⚠️ Warning — A file in a layer location has a name close to, but not matching, a recognized layer file (e.g. `workfow.ts`); the FW will not pick it up and the level is misjudged
- ⚠️ Warning — A route handler does work other than HTTP I/O (store, logic, or DB calls)
- ⚠️ Warning — `workflow.ts` imports an auth library directly (that is middleware's job)
- ⚠️ Warning — `workflow.ts` exceeds ~500 lines
- ⚠️ Warning — A workflow touches HTTP request, response, or context objects
- ⚠️ Warning — A workflow parses raw input directly (e.g., `JSON.parse()`)
- ⚠️ Warning — A workflow throws a plain `Error` (a business rejection would become HTTP 500; use `DomainError` at Lv3–4 and `err()` from Lv5)
- ⚠️ Warning — `parse.ts` exceeds ~500 lines (split into `parse/`)
- ⚠️ Warning — `slime-fw/` (stand-ins for Slime FW) imports layer code
- 💡 Hint — A file exceeds 200 lines (default; layer files with their own size check are excluded; consider splitting by responsibility while it is still easy)
- 💡 Hint — A folder holds more than 10 source files, tests excluded (default)
- 💡 Hint — A file in a layer location has a name the conventions do not define (e.g. `service.ts`, `utils.ts`); move it to the layer it belongs to
- 💡 Hint — API routes are defined outside an `/api` group
- 💡 Hint — `workflow.ts` exceeds ~300 lines or ~10 functions
- 💡 Hint — A workflow calls a parse function (parsing belongs in route)
- 💡 Hint — `slime.config.ts` is missing (it maps error codes to HTTP status codes)
- 💡 Hint — `parse.ts` exceeds ~300 lines or ~10 functions (shared schemas are allowed)
<!-- END GENERATED -->

---

## Next Step: Lv4

To advance to Lv4, introduce:
- `repository.ts` — all DB reads and writes
- `client.ts` — all external API calls

Run `slime level:next` to check what is needed.
