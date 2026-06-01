---
name: zombie-build-tools
description: Patterns and gotchas for authoring V8 serverless tools in the Zombie Brains sandbox. Use whenever the user is building or modifying a V8 tool (create_tool / update_tool), debugging a sandbox execution, or deciding between env.mcp / env.tool / env.zombie / env.dataset / env.datastore. Covers the env.* decision tree, mcp_dependencies declaration, timeout_ms, the USE WHEN description contract, test_tool workflow (sync + async with get_execution / list_executions / cancel_execution, including act-as-agent), fetch User-Agent quirk, console.log capture, and the most common authoring mistakes.
---

# Zombie Build Tools — V8 Sandbox Authoring Guide

A V8 tool is a serverless JavaScript function that runs inside a workerd isolate. Zombie Brains hands it args, an env surface, and a callback channel. You return a value; the platform persists it on a `sandbox_executions` row alongside captured logs.

This skill assumes you've already decided you want a V8 tool. If you haven't — read the next section first.

## V8 tool vs. MCP relay — which one am I building?

- **V8 tool** = your own JavaScript code in our sandbox. You wrote it. You own its inputs, outputs, retries, logging. Use when the work is *yours* (composing other tools, calling REST APIs without an MCP server, scripting business logic).
- **MCP relay** = a thin wrapper that exposes a third-party MCP server's tools (Gmail, Fathom, Apify, HubSpot) to your agents. The upstream owns the implementation; ZB owns auth + tenancy. Use when the integration already exists as an MCP server — registering the relay is one `register_mcp_relay` call.

If a V8 tool of yours needs to *call* a third-party MCP server, you don't switch to writing a relay — you stay in V8 and reach the relay's tools through `env.mcp.<slug>.<tool>(args)` after declaring it in `mcp_dependencies`.

## Tool shape

Every V8 tool is a single async arrow function. ZB will wrap it and dispatch it; you only author the function body:

```js
async (args, env) => {
  // args = whatever you declared in input_schema (zod-validated)
  // env  = the surface described below
  return { /* whatever JSON-serializable thing you want to return */ };
}
```

That string is what you pass as `document_content` to `manage(action: 'create_tool', ...)`. Pass `async function main(args, env) { ... }` works too; the runner accepts any function-expression form.

The return value is wrapped server-side as the `result` field on the execution row. Throwing — or letting an exception propagate — is how you signal failure; ZB persists `error` + `stack` and surfaces them to the caller. No special "ok / not ok" envelope to construct.

## The env.* decision tree

`env` is a Proxy. Six surfaces hang off it; each one fits a specific need. Choose the wrong surface and the tool author burns iterations.

```
env.<VAR_NAME>          → plain string variable (credential or config)
env.helpers.<fn>(...)   → pure utility (no I/O, no auth)
env.mcp.<slug>.<tool>(args)               → third-party MCP relay
env.tool.<sibling>(args)                  → another serverless V8 tool you can reach
env.zombie.<native>(args)                 → PLATFORM-native tool (search_memory, brain_overview, …)
env.dataset.<slug>.<table>.<op>(args)     → workspace-scoped structured data (Phase 2)
env.datastore.<name>.<op>(args)           → brain-scoped structured data (Phase 1)
```

Use this decision tree, in order:

1. **Does the value live on a row in env (a string)?** Use `env.X`. Credentials (`env.ANTHROPIC_API_KEY`), config (`env.DEFAULT_BRAIN_ID`), feature flags. The runner filters hidden bindings (`__ZB_*`) so you cannot accidentally exfiltrate callback tokens.
2. **Is this a pure utility (encoding, hashing, escaping)?** Use `env.helpers`. Currently exposes `rfc2047`, `base64utf8`, `base64url`, `hmacSha256Hex`, `escapeHtml`. Don't roll your own.
3. **Is this a Zombie Brains *platform* tool — `search_memory`, `brain_overview`, `add_memory`, `read_document`, etc.?** Use `env.zombie.<name>`. This is the surface for things the MCP server itself exposes. The agent's `tool_permissions` gates each call server-side.
4. **Is this a *sibling* V8 tool the same caller can access (e.g. `causeiq_org`, `hubspot_search`)?** Use `env.tool.<name>`. No declaration required. Authorization is checked per-call against the caller's grant set, so revoking access mid-chain takes effect immediately. Hard depth cap of 5.
5. **Is this a third-party *MCP server*'s tool (Gmail, Fathom, Apify, HubSpot)?** Use `env.mcp.<slug>.<tool>`. You MUST declare the slug (or canonical name) in `mcp_dependencies` at create_tool time, or the runner throws.
6. **Is this typed structured data the caller owns?** `env.dataset` for Phase 2 (workspace-scoped, Airtable-style — has `dataset_slug` + `table_name`). `env.datastore` for Phase 1 (brain-scoped). See cross-references at the bottom.

The most-confused surfaces (in observed practice):

- **`env.zombie.search_memory(...)` vs. `env.tool.search_memory(...)`.** `search_memory` is a *platform-native* tool, not a serverless sibling. Use `env.zombie`. Authors confuse this because both surfaces are "things ZB lets me call" — but `env.tool` is for *your own* serverless tools.
- **`env.mcp.causeiq.org_lookup(...)` vs. `env.tool.causeiq_org(...)`.** `causeiq_*` tools are serverless V8 tools, not an MCP relay. If you declare `mcp_dependencies: ["causeiq"]` you get a teaching error pointing at the sibling. Same for `web` (no MCP relay; use a serverless web-search sibling or inline fetch).
- **Dataset ops are `env.dataset.<slug>.<table>.<op>(...)` — NOT `env.tool.dataset_*`, NOT `env.zombie.dataset_*`.** `dataset_query` / `dataset_aggregate` / `dataset_upsert` etc. are `manage` *actions*, not serverless siblings and not platform-native tools — so they have a dedicated surface. Inside a tool the warehouse is bound directly: `await env.dataset['kdp-ads-performance-warehouse'].daily_rollup.aggregate({ where: [...] })`. The binding only appears when the running caller has dataset access (so test under the agent/owner that owns the dataset).
- **`manage` is NOT available inside V8 at all — there is no `env.zombie.manage` / `env.tool.manage`.** This is deliberate, not a gap: `manage` is the admin surface (create/delete/transfer brains, mint keys, …) and a sandboxed tool must not be able to call it. If you reached for `manage` inside a tool to touch data, you wanted `env.dataset` (structured rows) or `env.datastore` (brain-scoped). If you genuinely need an admin mutation from automation, that's a routine/agent calling `manage` over MCP — not a V8 tool.

## env.* surfaces in detail

### env.mcp — third-party MCP relay

```js
async (args, env) => {
  // Send an email via the Instantly MCP relay
  const r = await env.mcp.instantly.send_email({
    campaign_id: args.campaign_id,
    to: args.to,
    subject: args.subject,
    body: args.body,
  });
  return { sent: true, message_id: r.id };
}
```

- The slug is whatever `list_connectors` shows (e.g. `instantly_byi4ym`). You can also use the canonical name (`instantly` — slug minus the trailing `_<6 alnum>` suffix). Canonical matching makes tools portable across tenants.
- Credentials are resolved server-side per call. The sandbox never sees the upstream API key.
- Declare every slug your tool reaches in `mcp_dependencies`. Forget one and the runner throws on the first access.

### env.tool — sibling serverless composition

```js
async (args, env) => {
  // research_company composing two siblings
  const org = await env.tool.causeiq_org({ ein: args.ein });
  const people = await env.tool.causeiq_personnel({ org_id: org.id });
  return { org, people };
}
```

- No declaration needed. The server resolves the named tool against the caller's grant set on every call.
- Permission revocation propagates instantly — no agent-restart required.
- Hard depth cap of 5 nested calls. `research_company → causeiq_org → ...` counts as one hop.
- Returns the raw value the sibling tool returned. No envelope.

### env.zombie — platform-native tools

The current v1 allowlist (tool-catalog entries with `surfaces: ['v8-sandbox']`):

```
search_memory, add_memory, brain_overview, read_document,
list_entities, timeline, explore_graph, summarize_brain, compare_entities
```

(Run-time list available as `env.zombie` Proxy keys — but treat the above as the practical surface.)

```js
async (args, env) => {
  // Deep-research worker that searches its own brain before answering
  const hits = await env.zombie.search_memory({
    query: args.question,
    limit: 8,
  });
  // …feed hits into an LLM call, return synthesis…
}
```

- Permission gated per-call against the agent's `tool_permissions`. `search_memory: true` lets the tool call it; `add_memory: false` makes `env.zombie.add_memory(...)` throw a 403.
- These are NOT `env.tool.*`. `env.tool.search_memory(...)` will look for a *serverless tool* named `search_memory` and fail.

### env.dataset and env.datastore — structured data

Both surfaces expose CRUD + analytics ops. `env.dataset` covers the Phase-2 workspace-scoped surface (preferred for new work); `env.datastore` is the Phase-1 brain-scoped surface (still works during the transition, but new datastore_types should be created as datasets instead).

Ops supported on `env.dataset.<slug>.<table>`:

```
CRUD       — query, count, get, insert, upsert, update, delete
Analytics  — aggregate, compare, describe, export_aggregate
```

The analytics ops (`aggregate` / `compare` / `describe` / `export_aggregate`) take a single structured-args object — same shape `manage(dataset_aggregate, ...)` uses. See `zombie-build-datasets` for the full request shape (where / group_by / metrics / calculated / having / order_by / joins / saved-views).

`env.datastore` exposes only the CRUD ops (`query`, `count`, `get`, `insert`, `upsert`, `update`, `delete`) — analytics is Phase-2-only. Migrate to a dataset if you need group_by / aggregations.

```js
async (args, env) => {
  // Phase 2: Airtable-style dataset on the workspace
  const contacts = await env.dataset.crm.contacts.query({
    where: [{ field: 'status', operator: 'eq', value: 'active' }],
    limit: 50,
  });
  return contacts;
}
```

Op shapes are positional → structured normalization:

```
.query({where, order_by, limit, offset})
.count({where})
.get(id)
.insert(records, { on_conflict? })
.upsert(records, { conflict_on })
.update(id, fields)
.delete(ids)             // also accepts a scalar; wrapped to [id]
```

For full analytics surface (aggregate, compare, joins, calculated fields, having, saved views), see the cross-reference at the bottom — this skill stops at "these ops exist; here's the shape."

### env.helpers — utility belt

```js
env.helpers.rfc2047('résumé attached')           // → '=?utf-8?B?csOpc3Vtw6kgYXR0YWNoZWQ=?='
env.helpers.base64utf8('hello')                  // → 'aGVsbG8='
env.helpers.base64url('{"raw":"..."}')           // URL-safe, no padding (Gmail API, JWT)
await env.helpers.hmacSha256Hex(message, secret) // returns hex digest
env.helpers.escapeHtml('<b>x</b>')               // → '&lt;b&gt;x&lt;/b&gt;'
```

Use these instead of re-deriving the boilerplate. Subject lines with non-ASCII especially — wrap them in `rfc2047` or your email will render as mojibake in spec-strict clients.

## mcp_dependencies declaration

Declared at create_tool time (and mutable via update_tool). Each entry is either an exact connector slug or its canonical name (slug minus the `_<6 alnum>` suffix). Both forms work; prefer canonical for portability across tenants.

```json
{
  "action": "create_tool",
  "name": "send_outreach_email",
  "description": "WHAT: Sends a personalized outreach via Instantly.\nUSE WHEN: …",
  "code": "async (args, env) => { return await env.mcp.instantly.send_email(args); }",
  "input_schema": { "type": "object", "properties": { "to": {"type":"string"}, "subject":{"type":"string"}, "body":{"type":"string"} }, "required": ["to","subject","body"] },
  "mcp_dependencies": ["instantly"]
}
```

What happens when validation fails:

- **Unknown / disconnected / unowned slug** at create_tool time: `teachingError`, refusal to create. Use `list_connectors` to see your active slugs.
- **Slug not in the caller's grant set** at execute time: error from `resolveMcpBindings` with a hint. If a serverless sibling matches the missing token name, the error tells you to use `env.tool.<sibling>` instead.

Do NOT declare:

- `mcp_dependencies: ["causeiq"]` — there is no CauseIQ MCP relay; `causeiq_*` tools are themselves serverless. Use `env.tool.causeiq_org`.
- `mcp_dependencies: ["web"]` — there is no web-search MCP relay. Either inline a `fetch()` to Serper/Brave/etc., or wrap a sibling `web_search` serverless tool.

## Tool description — the USE WHEN contract

Tool descriptions are how the AI picks the right tool from a long list. A weak description = silent mis-routing. ZB enforces a minimum at create_tool / update_tool:

- **At least 80 characters.**
- **Must contain a `USE WHEN:` section** (case-insensitive, with `:` or `-` after). Without it, `validateToolDescription` rejects the call with a `teachingError`.
- **Recommended (warnings, not blocks):** `EXAMPLE:` and `CATEGORY:` sections.

Template:

```
WHAT: <one sentence — what this tool does>
USE WHEN: <trigger phrases / scenarios where this is the right tool, plus chain hints if it pairs with another tool>
EXAMPLE: <one realistic call showing args + outcome>
CATEGORY: <meta|search|read|write> · <optional connector tag>
```

Good example:

```
WHAT: Looks up a US nonprofit by EIN and returns its CauseIQ profile (revenue,
  programs, key personnel).
USE WHEN: The user mentions an EIN or asks "tell me about <nonprofit name>".
  Pair with causeiq_personnel to fetch directors/officers separately.
EXAMPLE: causeiq_org({ ein: "13-1644147" }) → { name: "ACLU Foundation",
  revenue_2024: 92340000, … }
CATEGORY: read · CauseIQ
```

The `USE WHEN` line is *load-bearing*. An agent with 30+ tools routes entirely from descriptions; if it doesn't see the trigger phrasing, it picks by keyword guesswork.

## timeout_ms

Default: 30,000 ms (30s). Ceiling: 21,600,000 ms (6h — platform-wide MAX_TIMEOUT, enforced by the runner).

Most tools complete in <3s and never need to think about this. Opt into a longer timeout only when the work genuinely takes longer:

- Multi-step LLM chains (chained Anthropic / OpenAI calls)
- Deep-research workers that pull dozens of documents
- Large extractions (Fathom transcripts, batch CauseIQ lookups)
- Multi-hop sibling-tool composition where each hop is itself slow

```json
{
  "action": "update_tool",
  "tool_id": "<uuid>",
  "timeout_ms": 600000
}
```

`null` clears the override (back to the platform default). When a tool times out, the dispatch layer surfaces the teaching hint: *"If this tool legitimately needs longer, declare timeout_ms…"* — that hint includes the manage-call template, so the AI can fix it in one round-trip.

Cost dimension that matters is concurrency (isolate slots), not duration — idle-await inside a sandbox costs ~$0. Don't preemptively shorten timeouts for fear of cost.

## fetch() quirks

The workerd outbound `fetch` does NOT send a User-Agent header by default. Some upstream WAFs / nginx configs return HTTP 400 specifically on empty UA (Internet Archive's Wayback CDX is the canonical case). The runner now injects a default UA automatically:

```
Mozilla/5.0 (compatible; ZombieBrains/1.0; +https://mcp.zombie.codes)
```

You can override per-call:

```js
const r = await fetch('https://api.example.com/...', {
  headers: { 'User-Agent': 'AcmeCorpBot/2.1 (+contact@acme.example)' },
});
```

The wrapper only injects when no UA is set, so explicit overrides always win.

Other workerd-specific notes:

- `Headers` constructor, `Request` constructor, `crypto.subtle` all work normally.
- `setTimeout` works inside the isolate, but doesn't extend the dispatch deadline — your function still has `timeout_ms` total.
- No filesystem. No child processes. No long-lived sockets (HTTP only, no raw TCP).

## fetch() timeouts and deadlines

The runner injects an `AbortSignal.timeout` that fires 1s before your outer `timeout_ms` expires. Every `fetch()` inside the isolate — direct calls AND `env.mcp.*` / `env.zombie.*` / `env.dataset.*` callbacks — gets aborted automatically before the dispose hammer falls. You get a clean `TimeoutError` to catch instead of being killed mid-call.

**The anti-pattern to NEVER use:**

```js
// ⚠️ DON'T — Promise.race never calls abort. The race resolves the
// JS await, but the underlying socket keeps consuming wall-clock
// against your outer timeout_ms.
const result = await Promise.race([
  fetch(url, init),
  new Promise((_, rej) => setTimeout(() => rej(new Error('timeout')), 30_000)),
]);
```

**For per-call deadlines shorter than your outer `timeout_ms`** (e.g. a 30s planner deadline inside a 600s tool), use the helper:

```js
try {
  const res = await env.helpers.fetchWithDeadline(
    'https://api.openai.com/v1/chat/completions',
    { method: 'POST', headers, body },
    30_000  // 30s deadline
  );
  return await res.json();
} catch (e) {
  if (e.name === 'DeadlineExceededError') {
    // planner timed out — fall back to heuristic planner
    return runHeuristicPlanner();
  }
  if (e.name === 'AbortError') {
    // upstream cancel — propagate
    throw e;
  }
  throw e;
}
```

Or pass `AbortSignal.timeout(ms)` directly if you don't need the disambiguated error type:

```js
const res = await fetch(url, {
  ...init,
  signal: AbortSignal.timeout(30_000),
});
// throws TimeoutError on deadline, AbortError on caller cancel
```

Both `AbortSignal.timeout(ms)` and `AbortSignal.any([sig1, sig2])` are supported.

## Observability: fetch_trace

For diagnosing hung-fetch wall-clock attribution, pass `fetch_trace: true` in your test_tool / execute call. The response will include:

```json
{
  "fetch_stats": {
    "started": 4, "completed": 3, "failed": 1, "in_flight": 0,
    "slowest_ms": 28_412, "total_ms": 41_900
  },
  "logs": [
    { "ts": ..., "level": "debug", "message": "[zb-fetch] start https://api.openai.com/v1/chat/completions" },
    { "ts": ..., "level": "debug", "message": "[zb-fetch] done 412ms https://api.openai.com/... status=200" },
    { "ts": ..., "level": "warn",  "message": "[zb-fetch] fail 28412ms https://flaky-api.example.com/... err=TimeoutError" }
  ]
}
```

`in_flight > 0` at exit means the runner hard-killed mid-fetch — you needed a longer outer `timeout_ms` or a tighter per-call deadline. Leave `fetch_trace` off in production for zero overhead.

## Logging

`console.log` / `console.info` / `console.warn` / `console.error` / `console.debug` are intercepted by the runner. Each call appends an entry to a `logs[]` array on the execution row:

```json
{"ts": 1716845000123, "level": "info", "message": "Fetched 14 contacts"}
```

Serialized lazily: strings pass through, numbers/booleans toString, objects JSON-stringify (best-effort). The cap is 10,000 entries per execution — further calls are silently dropped.

Where logs surface:

- `list_routine_invocations` includes them for tool calls fired by a routine.
- `get_execution` (REST) returns them keyed by `execution_id`.
- The admin dashboard renders the array on the execution detail page.

`console.log` your *decisions*, not your data: log "fetched 14 contacts, 3 had no email", not the full contact array. The cap is generous but a runaway loop will hit it.

## Tool authoring lifecycle

The four manage actions for a serverless tool:

```js
// 1. Create
manage({
  action: 'create_tool',
  name: 'research_company',
  description: 'WHAT: …\nUSE WHEN: …\nEXAMPLE: …\nCATEGORY: …',
  document_content: 'async (args, env) => { … }',
  input_schema: {
    type: 'object',
    properties: { company_name: { type: 'string' } },
    required: ['company_name'],
  },
  mcp_dependencies: ['instantly'],  // omit if no MCP calls
  timeout_ms: 120000,               // omit for default 30s
})

// 2. Test (in caller's context).
//    For slow tools (>60s worst case), use test_tool_async + poll instead —
//    see "test_tool_async" below.
manage({
  action: 'test_tool',
  tool_id: '<uuid>',
  tool_args: { company_name: 'Acme Inc.' },
})

// 3. Test in act-as-agent mode (essential when mcp_dependencies live on
//    agent-only connectors — e.g. an Instantly relay that the human caller
//    doesn't have direct access to, only via an agent's permission set)
manage({
  action: 'test_tool',
  tool_id: '<uuid>',
  agent_id: '<agent-that-owns-the-connector>',
  tool_args: { company_name: 'Acme Inc.' },
})

// 4. Iterate — two paths for shipping new source:

// 4a. Inline path (small tools, <5KB source):
manage({
  action: 'update_tool',
  tool_id: '<uuid>',
  document_content: 'async (args, env) => { /* new code */ }',
  // Other mutable fields: name, description (re-validated), input_schema,
  // mcp_dependencies, timeout_ms (pass null to reset).
})

// 4b. Blob-staged path (recommended >5KB — see "Source blobs" below):
const { blob_sha } = await manage({
  action: 'create_source_blob',
  blob_content: 'async (args, env) => { /* big JS */ }',
  blob_description: 'research_company v3',
})
// → { blob_sha: "sha256:abc…", byte_size: 14200, deduped: false, expires_at: "…" }
manage({ action: 'update_tool', tool_id: '<uuid>', source_blob_sha: blob_sha })

// 5. Delete
manage({ action: 'delete_tool', tool_id: '<uuid>' })
```

What's mutable on `update_tool`: `name`, `description`, `document_content` (the code), `input_schema`, `mcp_dependencies`, `timeout_ms`. Existing assignments to agents/permission sets are unchanged — re-runs see the new code on the next agent session init.

### Source blobs — staging multi-KB tool bodies

When `document_content` would be more than a few KB, stage it as a content-addressable blob first and pass the SHA. Keeps the MCP call payload small and keeps the AI's reasoning context from getting clobbered by source it just emitted.

```js
// 1. Stage
const { blob_sha, byte_size, deduped } = await manage({
  action: 'create_source_blob',
  blob_content: '<long JS source>',
  blob_description: 'research_company v3',  // optional label
})
// → { blob_sha: "sha256:abc…", byte_size: 12340, deduped: false,
//     expires_at: "2026-06-12T…" }

// 2. Reference by SHA — works on both create_tool and update_tool
manage({ action: 'update_tool', tool_id: '<uuid>', source_blob_sha: blob_sha })
```

Rules:

- `source_blob_sha` and inline `document_content` are mutually exclusive on the same call. Pick one.
- Dedup is automatic: identical content → identical SHA → no re-store (`deduped: true` in the response).
- Blobs auto-expire 14 days from last reference. Re-staging an active blob extends the clock.
- `create_tool` / `update_tool` responses now include a `source_blob_tip` field when inline `document_content` exceeds ~5,000 chars — nudge toward the blob path on the next iteration.

Related actions: `get_source_blob`, `list_source_blobs`, `delete_source_blob` (manual purge; rare — let expiry handle it).

### Deploying a tool you edited as a local file (no API key, no repo deploy)

If you edited a tool's source in a local file (a Codex/Claude shell, a checked-out repo, wherever), **there is no "deploy" step in the platform/repo sense.** A V8 tool is *Zombie content*, not platform code — `update_tool` IS the deploy. The moment it returns, the new code is live; re-runs pick it up on the next agent session init. Do **not** push it through the Zombie repo / Railway — that's the wrong layer and it'll drift.

Two common confusions, both wrong:

- *"The fix is local but not live — I need to deploy."* No. Call `update_tool` (below); that's the deploy.
- *"I don't have a `ZOMBIE_API_KEY` / no file-to-MCP bridge."* If you're calling Zombie over MCP, **your connection already authenticates you** — you don't need a separate key. And `create_source_blob` *is* the file→Zombie bridge.

**MCP-native (recommended — no key needed):**

```js
// 1. read the local file into a string (your shell: cat / read)
// 2. stage it in Zombie (avoids clobbering your context with the body):
const { blob_sha } = await manage({ action: 'create_source_blob',
  blob_content: '<file contents>', blob_description: 'full_stack v3' })
// 3. point the live tool at it:
manage({ action: 'update_tool', tool_id: '<id from list_tools>', source_blob_sha: blob_sha })
```

**REST alternative (if you'd rather curl):** your personal API key (admin portal → API Keys) works as a Bearer against the REST surface, which accepts `document_content` directly:

```bash
curl -X PUT https://mcp.zombie.codes/v1/tools/<tool_id> \
  -H "Authorization: Bearer $YOUR_PERSONAL_KEY" -H "Content-Type: application/json" \
  -d "$(jq -Rs '{document_content: .}' < your_tool.js)"
```

Both are "through Zombie itself" — neither touches Railway or GitHub. The cleaner long-term habit: edit tools *in place* (`get_tool` → edit → `update_tool`/blob) rather than keeping a local file that has to be re-synced.

### test_tool — caller mode vs. act-as-agent mode

- **Caller mode (default):** runs with *your* variable chain and connector grants. Useful when the tool's `mcp_dependencies` are in your direct grant set.
- **Act-as-agent mode (`agent_id` set):** runs with the *agent's* resolved variables + `allowedConnectorIds`. The same context the agent sees in chat-runtime. Essential for tools whose connectors live on a permission set granted only to the agent (e.g. Oliver's Instantly/HubSpot relays).

If `test_tool` fails with "declares mcp_dependencies the caller cannot access" and a `hint` field appears in the response naming an agent — retry with that `agent_id`. The hint generation walks your grant set looking for an agent that has the tool granted and likely the connectors too.

### test_tool_async — when your tool can outlast the MCP host timeout

`test_tool` is synchronous: the MCP call blocks until the tool returns. Most MCP hosts (Codex, Claude Desktop, rmcp clients) timeout the underlying request around 120s. If your tool's worst-case latency might exceed that — deep research, multi-page scrapes, LLM planners, anything with chained Anthropic calls plus tool roundtrips — the sync path will *look* like it failed even when the tool succeeded server-side. The execution row finishes in `sandbox_executions` but the visible MCP response is gone.

Use the async path instead:

```js
// 1. Kick off — returns an execution_id immediately, doesn't wait for the run.
const { execution_id, status, _next } = await manage({
  action: 'test_tool_async',
  tool_id: '<uuid>',
  tool_args: { ... },
  // agent_id: '<uuid>',   // optional — same act-as-agent semantics as test_tool
})
// → { ok: true, tool_id, tool_name, execution_id: "…", status: "queued",
//     executed_as: { ... }, _next: "Poll manage(get_execution, execution_id: …)" }

// 2. Poll until terminal. Sleep ~2-5s between polls — the worker tick is 1s.
const { execution } = await manage({
  action: 'get_execution',
  execution_id,
})
// execution → {
//   id, tool_id, tool_name, caller_user_id, caller_agent_id,
//   status: "queued" | "running" | "succeeded" | "failed" | "cancelled" | "expired",
//   queued_at, started_at, completed_at, expires_at,
//   cancellation_requested, cancelled_at,
//   args, result,                   // result is the tool's return value (jsonb) on succeeded
//   error,                          // failure message on failed / cancelled / expired
//   logs: [{ts, level, message}],   // full timeline — same console.log calls captured by the runner
//   mcp_dependencies, routine_invocation_id,
// }
```

Terminal states are `succeeded`, `failed`, `cancelled`, `expired`. `running` is non-terminal — keep polling.

Companion actions:

| Action | What it does |
|---|---|
| `manage(get_execution, {execution_id})` | Full row including `logs[]`, `result`, `error`, timing. Returns `{ execution: <row>, _note }`. |
| `manage(list_executions, {tool_id?, agent_id?, status?, limit?})` | Recent rows, newest first. Each row has `last_log` + `log_count` but **not** the full `logs[]` / `result` — call `get_execution` for those. `status` filter accepts any of the six lifecycle states. `limit` defaults to 25, max 100. Use to find orphans (rows in `running` past their `expires_at`, or stale `queued`). |
| `manage(cancel_execution, {execution_id})` | Abort early. Idempotent — terminal rows return `{cancelled: false, status, reason: 'already_terminal'}`. Otherwise: `queued` rows transition straight to `cancelled`; `running` rows get an abort signal sent to the runner; if the runner doesn't have it (race or stuck dispatch), the row is terminated locally. |

**When to reach for it:**

- Tool's `timeout_ms` is >60s. Even with headroom under the MCP timeout, the host can drop the connection on a slow LLM stream.
- You're iterating on a tool whose runs cost real money or take noticeable wall-time — kick off, do something else, poll back.
- You need to test from a routine context where the caller might disappear mid-run.

**Gotchas:**

- **Authenticated callers only.** The async queue worker keys dispatch on `caller_user_id`. Calling `test_tool_async` without an authenticated user throws fast (same error surface as any other manage action that needs auth). The sync `test_tool` has the same requirement — this is just called out because the failure mode here is "the call works, the row sits queued forever" if the guard ever regresses.
- **`mcp_relay` tools have no async surface.** Relay tools are stateless single-shot HTTP — `test_tool_async` rejects them. Use sync `test_tool` for relays; they're not long-running enough to need the async path.
- **Act-as-agent works identically.** Pass `agent_id` on `test_tool_async` the same way as on `test_tool`. The execution row records both the human caller (for audit) and the executing agent (for variable resolution).
- **First poll might still be `queued`.** The worker tick is ~1s. Don't read `queued` on the first poll as broken — wait another tick.

## Three worked examples

### Example 1 — simple env.mcp call

A tool that sends a follow-up email via the Instantly MCP relay.

```js
// document_content for create_tool:
async (args, env) => {
  if (!args.lead_email || !args.message) {
    throw new Error('lead_email and message are required');
  }
  const result = await env.mcp.instantly.send_email({
    campaign_id: env.INSTANTLY_FOLLOWUP_CAMPAIGN_ID,
    to: args.lead_email,
    subject: args.subject || 'Following up',
    body: args.message,
  });
  console.log(`Sent follow-up to ${args.lead_email}, message_id=${result.id}`);
  return { sent: true, message_id: result.id, recipient: args.lead_email };
}
```

create_tool call:

```js
manage({
  action: 'create_tool',
  name: 'send_followup',
  description: `WHAT: Sends a one-off follow-up email via the existing Instantly campaign.
USE WHEN: A lead has replied positively or asked for more info and the agent needs to send a short, personalized follow-up.
EXAMPLE: send_followup({ lead_email: "ada@example.com", message: "Thanks for the reply — happy to demo Thursday." })
CATEGORY: write · Instantly`,
  document_content: '<the code above>',
  input_schema: {
    type: 'object',
    properties: {
      lead_email: { type: 'string', description: "Recipient email" },
      message: { type: 'string', description: "Plaintext message body" },
      subject: { type: 'string', description: "Optional override subject" },
    },
    required: ['lead_email', 'message'],
  },
  mcp_dependencies: ['instantly'],
})
```

### Example 2 — sibling env.tool composition

A `research_company` tool that composes two existing serverless siblings (`causeiq_org`, `causeiq_personnel`) instead of inlining their HTTP calls.

```js
async (args, env) => {
  const { ein, company_name } = args;
  if (!ein && !company_name) {
    throw new Error('Pass at least one of: ein, company_name');
  }
  // Sibling 1: look up the org
  const org = await env.tool.causeiq_org(ein ? { ein } : { name: company_name });
  if (!org || !org.id) {
    return { found: false, hint: 'No matching org in CauseIQ' };
  }
  // Sibling 2: pull personnel
  let people = [];
  try {
    people = await env.tool.causeiq_personnel({ org_id: org.id });
  } catch (e) {
    console.warn(`personnel lookup failed: ${e.message}`);
  }
  return {
    found: true,
    org,
    key_people: people.slice(0, 10),
  };
}
```

No `mcp_dependencies` needed — `env.tool` is permission-gated per-call against the caller's grant set. If the caller has `causeiq_org` granted but not `causeiq_personnel`, the second call throws a clear error and the outer tool's `try/catch` degrades gracefully.

### Example 3 — env.zombie inside a deep-research worker

A research tool that searches the agent's brain before going to an LLM, with `timeout_ms` bumped because the LLM chain takes ~45s.

```js
async (args, env) => {
  const { question, brain_id } = args;
  if (!question) throw new Error('question is required');

  // Step 1: hit our own memory first — saves an LLM round-trip when we
  // already know the answer.
  const hits = await env.zombie.search_memory({
    query: question,
    limit: 8,
    target_brain_id: brain_id || undefined,
  });
  console.log(`search_memory returned ${hits.results?.length || 0} hits`);

  // Step 2: if we have strong hits, synthesize from memory only.
  const strong = (hits.results || []).filter(r => r.score >= 0.78);
  if (strong.length >= 3) {
    const context = strong.map(r => `- ${r.content}`).join('\n');
    return {
      answer: await synthesize(env, question, context),
      source: 'memory_only',
      hit_count: strong.length,
    };
  }

  // Step 3: fall back to a web fetch + LLM combine. (Helper omitted for brevity.)
  const websearch = await env.tool.web_search({ query: question, limit: 5 });
  const context = [
    ...strong.map(r => `[mem] ${r.content}`),
    ...websearch.results.map(r => `[web] ${r.snippet}`),
  ].join('\n');
  return {
    answer: await synthesize(env, question, context),
    source: 'memory_plus_web',
    hit_count: strong.length + websearch.results.length,
  };
}

async function synthesize(env, question, context) {
  const r = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'x-api-key': env.ANTHROPIC_API_KEY,
      'anthropic-version': '2023-06-01',
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      model: 'claude-opus-4-7',
      max_tokens: 1024,
      messages: [{
        role: 'user',
        content: `Answer the question using only the provided context.\n\nContext:\n${context}\n\nQuestion: ${question}`,
      }],
    }),
  });
  const data = await r.json();
  return data.content?.[0]?.text || '(no answer)';
}
```

create_tool call sets `timeout_ms: 120000` because LLM synthesis can take 30-60s; `mcp_dependencies: []` because we only use `env.zombie` (platform-native) and `env.tool` (sibling) — no third-party MCP relay involved.

## Runtime workspace boundary

Tools are strictly workspace-bound at runtime: an agent executing in workspace A can only see and call tools whose `owner_user_id` matches workspace A. Workspace nesting (consultant ↔ child) is for **management only** — humans calling `manage(list_tools)` etc. tree-walk across descendants; agents do not.

If a tool needs to be reachable from a sibling/child workspace's agent, transfer it — don't try to grant cross-workspace access:

```js
manage({
  action: 'transfer',
  resource_type: 'tool',
  resource_id: '<tool-uuid>',
  to_workspace_user_id: '<target-workspace-user-uuid>',
})
```

Symptom that means you forgot this: an agent fails to find a sibling tool by name even though `list_tools` (from the consultant workspace) clearly shows it. The agent is looking inside its own workspace; the tool lives one workspace over. Transfer it.

## Common gotchas

1. **`env.tool.search_memory` is wrong — use `env.zombie.search_memory`.** Today's most-hit confusion. `env.tool` is for *your own* serverless tools. Platform-native tools (`search_memory`, `add_memory`, `brain_overview`, `read_document`, etc.) live on `env.zombie`.

2. **`mcp_dependencies: ["causeiq"]` / `["web"]` will fail.** Those are serverless siblings (or don't exist as MCP relays at all), not relay slugs. Use `env.tool.causeiq_org(...)` directly.

3. **Canonical name vs. slug.** Both `"fathom"` and `"fathom_nt5pyn"` work in `mcp_dependencies`. The canonical strip removes the trailing `_<6 alnum>` suffix that `generateSlug()` appends. Prefer canonical so the tool stays portable across tenants.

4. **`test_tool` failing on agent-only MCPs.** If your tool needs `mcp_dependencies: ["instantly"]` but only an agent's permission set has the Instantly connector, `test_tool` in caller mode fails the dependency gate. Run with `agent_id: <agent-uuid>` — the failure response includes a hint with the right agent ID and the exact retry call.

5. **Don't cache credentials.** `env.X` is resolved on every execution from the live chain. Caching in a module-level variable defeats credential rotation.

6. **`env.helpers.rfc2047` for any non-ASCII header value.** Subject lines, To/Cc display names, X-* headers carrying user content. Without it, Apple Mail / Outlook / spec-strict proxies render mojibake.

7. **Execution rows are in `sandbox_executions`** (renamed from `agent_tool_executions`). If you're poking the DB directly, that's the table. `logs` is `jsonb`, `result` is `jsonb`.

8. **`input_schema` is what the AI sees as your tool's API.** Skip it and the calling agent can't pass any args — zod strips unknown fields. Every tool that takes arguments needs an input_schema. The create_tool response surfaces a `schema_hint` warning when you forget.

9. **`User-Agent` injection is automatic but overridable.** If you're calling an API that rejects the generic UA (some IP-reputation services flag "ZombieBrains/1.0"), override per-call.

10. **6-hour timeout ceiling is real.** Tools running >6h get aborted by the runner regardless of `timeout_ms`. If you legitimately need longer, break the work into multiple invocations (a routine that calls itself, or a queue).

11. **`source_blob_sha` and inline `document_content` are mutually exclusive** on `create_tool` / `update_tool`. Pass one or the other, not both — the call fails fast if you do. When the create/update response carries a `source_blob_tip` field, you're past ~5,000 chars of inline source: stage via `create_source_blob` next time.

12. **An agent can't see a tool that lives in a different workspace** — even a child or sibling workspace under the same consultant. Workspace nesting walks for *management* (`list_tools` etc.), not for *runtime resolution*. If the agent needs the tool, `manage({ action: "transfer", resource_type: "tool", … })` it into the agent's own workspace.

13. **To touch dataset rows from inside a tool, use `env.dataset` — `manage` is not reachable in V8.** A very common false start: trying `env.tool.dataset_aggregate(...)`, then `env.tool.manage({action:'dataset_query'})`, then `env.zombie.manage(...)` — all fail, because dataset ops aren't siblings or native tools, and `manage` is intentionally excluded from the sandbox (it's the admin surface). The working path is the direct binding: `env.dataset['<slug>'].<table>.aggregate|query|count|get|insert|upsert|update|delete({ where: [...] })`. The binding is present only when the running caller has access to that dataset — so if it's missing in `test_tool` caller mode, retry with `agent_id: <the owner/agent that owns the dataset>` (same act-as-agent pattern as MCP-dependency tools). Server-side rollups (aggregate → write back) are exactly what this is for; you don't need `manage` and shouldn't push the workaround into another tool.

## Cross-references

- **`zombie-build-datasets`** — full env.dataset / env.datastore surface: schema design, dataset_aggregate (group_by + metrics + calculated + having + joins), dataset_compare, saved views, export, multi-hop joins.
- **`zombie-build-routines`** — when a V8 tool is fired by a cron routine: `routine_invocation_id` threading, `tool_call_count`, the routine-runtime caller context.
- **`zombie-build-translators`** — when a webhook translator (or inbound-events translator) *is* a V8 tool: same env.* surface, plus `args.body` / `args.raw_body` / `args.headers` / `args.query`, returns `{ documents: [...] }` or `{ drop: true }`.
- **`zombie-create-agent`** — the wizard pattern for novices who want to build an agent without thinking in primitives. Bundles brain + tools + variables + permission set in one create_agent call.
