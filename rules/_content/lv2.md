# Slime Architecture Rules — Level 2 (Workflow + Middleware)

This project uses **Slime Architecture**, a progressive layered architecture for TypeScript/Node.js backends.
The current level is **Lv2**: routing, workflow orchestration, and middleware are separated into distinct files.

---

## Project Structure

```
src/
  route.ts        # HTTP routing only — no business logic
  workflow.ts     # Request orchestration
  middleware.ts   # Authentication, rate limiting, CORS, etc.
```

---

## Layer Rules

### route.ts
- Define HTTP routes only: method, path, middleware attachment, and which workflow handles the request.
- No business logic, no DB access, no response construction here.
- Middleware is attached **explicitly on each route** — never auto-applied by folder convention.
- Use `route.group({ prefix: '/api' })` to namespace API routes.

```ts
// OK
route.group({ prefix: '/api' }, (r) => {
  r.get('/users/:id', slime.auth(), GetUserWorkflow)
  r.post('/users',    slime.auth(), CreateUserWorkflow)
})

// NG — logic or response construction inside route.ts
route.get('/users/:id', async (req, res) => {
  const user = await db.users.find(req.params.id) // wrong layer
  res.json(user)
})
```

### middleware.ts
- Middleware is the **HTTP gate**. It has three jobs:
  1. HTTP-specific concerns: CORS, rate limiting, body size limits, webhook signature verification, request logging.
  2. Converting credentials (cookie, bearer token) into a **principal** — a value describing who the request runs as (a user, an external service, the system itself, or anonymous).
  3. Coarse role-based authorization (e.g., "admins only").
- Reads needed for the gate decision (e.g., session lookup) are allowed. Business judgment is not.
- Must not perform **resource-level authorization** (e.g., "only the author may edit this post"). That requires loading the resource first and belongs in the workflow (in `logic.ts` from Lv5).
- Returns standardized error responses on rejection (401, 403, 429, etc.).

```ts
// OK
export const authMiddleware = async (req, res, next) => {
  const token = req.headers.authorization
  if (!token) return res.status(401).json({ error: 'Unauthorized' })
  req.user = await verifyToken(token)
  next()
}
```

### workflow.ts
- Orchestrates one request end-to-end: receive input → process → return response.
- Each exported function corresponds to one HTTP operation.
- At Lv2, workflows may contain inline DB calls since `repository.ts` is not yet introduced.
- Must not contain reusable middleware logic (that belongs in `middleware.ts`).
- Keep each workflow function focused on a single operation — avoid a single workflow handling multiple unrelated responsibilities.

```ts
// OK
export const CreateUserWorkflow = async (req: Request, res: Response) => {
  const { email, name } = req.body
  const user = await db.users.create({ email, name })
  res.status(201).json(user)
}
```

---

## Error Handling

- **Auth/middleware rejection**: return 401, 403, 429 from middleware directly.
- **Unhandled throws**: framework maps to HTTP 500.
- Return 4xx errors explicitly with `res.status(4xx).json(...)` when the error is a known business condition.

---

## General Principles

- **No runtime magic**: routes are always declared explicitly. No file-based auto-routing.
- **No DI container auto-registration**: import and wire dependencies manually.
- **Static over dynamic**: naming conventions are enforced by Kaachan at lint time, not at runtime.

---

## What Kaachan Checks at Lv2

<!-- BEGIN GENERATED: kaachan-checks lv=2 （src/rules-catalog.ts から自動生成。手で編集しない） -->
Severity: 💡 Hint = information, ⚠️ Warning = likely problem, ❌ Error = violates this level's rules.

- ❌ Error — A file exceeds 300 lines (default; layer files with their own size check are excluded; split it by responsibility)
- ❌ Error — A folder holds more than 15 source files, tests excluded (default; split it into folders by concern)
- ❌ Error — An exception to the file or folder size limit is no longer needed (within the limit, nothing at that path, or not checked; delete the exception)
- ⚠️ Warning — A file in a layer location has a name close to, but not matching, a recognized layer file (e.g. `workfow.ts`); the FW will not pick it up and the level is misjudged
- ⚠️ Warning — `workflow.ts` imports an auth library directly (that is middleware's job)
- ⚠️ Warning — `workflow.ts` exceeds ~500 lines
- 💡 Hint — A file exceeds 200 lines (default; layer files with their own size check are excluded; consider splitting by responsibility while it is still easy)
- 💡 Hint — A folder holds more than 10 source files, tests excluded (default)
- 💡 Hint — API routes are defined outside an `/api` group
- 💡 Hint — A route handler does work other than HTTP I/O (store, logic, or DB calls)
- 💡 Hint — `workflow.ts` exceeds ~300 lines or ~10 functions
<!-- END GENERATED -->

---

## Next Step: Lv3

To advance to Lv3, introduce:
- `parse.ts` — request validation and transformation (move all `req.body` parsing out of workflows)

Run `slime level:next` to check what is needed.
