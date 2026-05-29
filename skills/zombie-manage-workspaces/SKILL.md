---
name: zombie-manage-workspaces
description: How a consultant manages multiple customer workspaces in Zombie Brains. Workspace nesting (parent ↔ child via parent_account_owner_id), the two-mode authorization rule (management = tree walk; runtime = exact match per workspace), cross-workspace resource transfer, and the consent-gated set-free / adopt flows for handing off and reclaiming workspaces. Use whenever the user is building for an AI-consultant who needs to operate across multiple customers — including initial setup, ongoing management, transfers, hand-offs to standalone, and re-adoption.
---

# Zombie Manage Workspaces — Consultant ICP Guide

This skill is for the consultant ICP: one human running multiple customer workspaces from a single login. The customer workspaces are real Zombie Brains workspaces with their own owners, tiers, and resources — the consultant just sits *above* them in a parent/child relationship and gets a tree-walking view for management.

If you're building for a single-tenant customer who never touches another workspace, you don't need this skill. If you're building for someone with a portfolio of clients (agency, fractional ops, MSP, AI-implementation consultant), this is the right place.

## The shape

```
                consultant@firm.com              ← parent workspace (consultant's own)
                ├── client-a@acme.example        ← child workspace (acme)
                ├── client-b@globex.example      ← child workspace (globex)
                │   └── client-b-team@globex     ← grand-child (globex's own sub-team)
                └── client-c@initech.example     ← child workspace (initech)
```

- The consultant is just a normal user. Their workspace is `parent_account_owner_id IS NULL`.
- Each child workspace has its own primary owner (the customer), its own resources (brains/agents/tools/connectors/routines/datasets), its own tier and quota.
- Nesting is recorded on the child's primary owner row: `users.parent_account_owner_id = <consultant's user_id>`.
- A child can itself have grand-children — the tree walk is unbounded depth in *management* mode. Runtime mode is always single-workspace.
- Billing defaults follow the *billing root* (see `users.bill_to_account_owner_id` cross-ref at the bottom). Consultant typically eats the bill for managed workspaces; per-child override available.

## The two authorization modes — the core idea

Zombie Brains enforces workspace boundaries differently depending on who's calling and why:

```
HUMAN ➜ manage(*)                            AGENT ➜ tool / routine / brain access
  caller_mode: "human_management"               caller_mode: "agent_runtime"
  authorization: tree walk                      authorization: exact match
  (getAccessibleOwnerIds())                     (resource.owner_user_id === agent.owner_user_id)
```

**Management mode** = a human authenticated via an API key (or the dashboard) calls `manage(*)`. The server resolves the caller's user_id, walks `parent_account_owner_id` downward via `getAccessibleOwnerIds`, and exposes every resource owned by any user in that subtree. `list_agents`, `list_tools`, `list_brains`, `list_connectors`, `list_routines`, `list_datasets`, etc. all return the union. The consultant sees everything across all their managed customers.

**Runtime mode** = an agent dispatching a tool, a routine firing, a brain being read by an agent. The check is exact match against `owner_user_id`. **No tree walk EVER.** An agent in workspace A literally cannot see — nor address by ID — a tool, routine, brain, connector, or dataset in workspace B, even when B is a sibling child workspace under the same consultant.

This split is intentional. It keeps the customer's data plane isolated even when the management plane is shared. A consultant can audit and configure across the portfolio without exposing client A's data to client B's agents.

To confirm which mode you're in for any given call, run:

```js
manage({ action: 'describe_access' })
// → { caller_mode: "human_management" | "agent_runtime", ... }
```

## describe_access — the source of truth

First call to make when debugging "why doesn't X show up?" or "is this auth working the way I think?":

```js
manage({ action: 'describe_access' })
```

Returns (abbreviated):

```js
{
  caller_user_id: "<uuid>",
  caller_mode: "human_management",          // or "agent_runtime"
  caller_email: "consultant@firm.com",
  caller_api_key_id: "<uuid>",              // null when called from dashboard
  workspace_tree: {                          // null in agent_runtime mode
    user_id: "<consultant>",
    email: "consultant@firm.com",
    depth: 0,
    resource_counts: { agents: 4, tools: 22, brains: 3, routines: 1, connectors: 6 },
    children: [
      {
        user_id: "<client-a>",
        email: "client-a@acme.example",
        depth: 1,
        resource_counts: { agents: 2, tools: 8, brains: 1, routines: 0, connectors: 2 },
        children: []
      },
      // …
    ]
  },
  accessible_workspace_user_ids: ["<consultant>", "<client-a>", "<client-b>", "<client-b-team>", "<client-c>"],
  billing_root_user_id: "<consultant>",
  api_key_scope: {                          // null when not scope-restricted
    scoped_to_workspace_user_id: "<client-a>"
  },
  visible_object_totals: { agents: 7, tools: 36, brains: 5, routines: 1, connectors: 9, datasets: 2 }
}
```

What each piece tells you:

- `caller_mode` — which authorization rule is being applied to subsequent calls in this session.
- `workspace_tree` — the management view. `null` in agent_runtime mode (agents don't have a tree).
- `accessible_workspace_user_ids` — the flat list of owner_user_ids this caller can see. In agent_runtime, this is exactly `[caller_user_id]` (one element).
- `billing_root_user_id` — where invoices for this workspace get routed.
- `api_key_scope.scoped_to_workspace_user_id` — non-null when the API key has been narrowed via `scope_api_key` (a key only sees one workspace in the tree, not the whole subtree).
- `visible_object_totals` — quick sanity check that what you expect to see is actually visible.

Run `describe_access` from both your own session and from an agent's session (via `test_tool` or chat) to compare — that gap is where the misunderstanding usually lives.

## Setting up child workspaces

### create_child_workspace

```js
manage({
  action: 'create_child_workspace',
  child_email: 'ops@acme.example',
  child_name: 'Acme Inc.',
  child_tier: 'pro',                        // optional: "free" | "pro" | "business"; defaults to free
  parent_account_owner_id: '<existing-child-user-id>'  // optional: nest under an existing child
                                            //   instead of directly under the caller
})
// → {
//     workspace_user_id: "<new-child-uuid>",
//     api_key: "zb_live_…",          // shown once, never retrievable again
//     api_key_id: "<uuid>",
//     tier: "pro",
//     parent_account_owner_id: "<consultant-uuid>"
//   }
```

- Sets `users.parent_account_owner_id` to the caller (or to whatever `parent_account_owner_id` you pass).
- Issues a fresh API key for the child. **Capture it; you cannot retrieve it again.** Stash it in your secret manager for the eventual hand-off.
- The consultant keeps using their *own* parent key for management — they do not need the child's key day-to-day. The child's key exists for the day you `set_free_workspace` and hand the customer their independent setup.
- `child_tier` controls billable quota for the child. Default is `free`.
- `parent_account_owner_id` lets you build deeper hierarchies (consultant → division-of-customer → team-of-division). The default is the caller.

### list_child_workspaces

```js
manage({ action: 'list_child_workspaces' })
// → {
//     children: [
//       { user_id: "<client-a>", email: "…", name: "Acme Inc.", depth: 1,
//         tier: "pro", parent_account_owner_id: "<consultant>",
//         resource_counts: { agents: 2, tools: 8, brains: 1, routines: 0, connectors: 2 } },
//       { user_id: "<client-b>", email: "…", name: "Globex", depth: 1, … },
//       { user_id: "<client-b-team>", email: "…", name: "Globex / Sub-team", depth: 2,
//         parent_account_owner_id: "<client-b>", … },
//       { user_id: "<client-c>", email: "…", name: "Initech", depth: 1, … }
//     ]
//   }
```

Returns the whole tree with resource counts per node. Use this for portfolio dashboards or to pick a target before calling `transfer` / `set_free_workspace` / `scope_api_key`.

## Hand-offs and re-adoption

The hand-off lifecycle is intentionally consent-gated. A consultant cannot silently absorb a customer's workspace, and a consultant cutting a customer loose cannot silently re-claim them later.

### set_free_workspace — hand a workspace off

```js
manage({
  action: 'set_free_workspace',
  target_workspace_user_id: '<client-a>',
  confirm: true                             // required; the action refuses without it
})
// → { ok: true, target_workspace_user_id: "<client-a>",
//     parent_account_owner_id: null, billing_root_user_id: "<client-a>" }
```

What happens:

- Clears `users.parent_account_owner_id` on the target. The child becomes a top-level independent workspace.
- Clears any `users.bill_to_account_owner_id` override that pointed at the consultant.
- Consultant **loses tree access immediately** — the target drops out of `accessible_workspace_user_ids` on the next call. `list_agents` / `list_tools` / etc. from the consultant's key no longer return that workspace's resources.
- The child's pre-existing API key continues to work — that's why you stashed it at create-time.
- Irreversible without consent. To re-acquire, you must go through `adopt_workspace_request` + `adopt_workspace_accept` below.

Use this when ending an engagement (customer is graduating to managing their own ZB tenancy), or when transferring management between two consultants.

### adopt_workspace_request — propose re-adoption (or first adoption)

```js
manage({
  action: 'adopt_workspace_request',
  target_workspace_user_id: '<former-client-a>',
  message: 'Following up on our renewal — want me to take over ops again?'  // optional
})
// → { invitation_id: "<uuid>", expires_at: "2026-06-12T…", status: "pending" }
```

- Creates a `workspace_adoption_invitations` row. The target's primary owner gets a notification (email + in-dashboard banner).
- 14-day expiry on pending invitations.
- The caller does NOT immediately get access. Nothing on the target changes until `adopt_workspace_accept`.

### adopt_workspace_accept — target accepts (or declines)

```js
// Called by the TARGET workspace's primary owner, using their own API key:
manage({
  action: 'adopt_workspace_accept',
  invitation_id: '<uuid-from-the-request>',
  accept: true                              // default true; pass false to decline
})
// → { invitation_id: "<uuid>", status: "accepted",
//     parent_account_owner_id: "<consultant>",
//     billing_root_user_id: "<consultant>" }
```

- On accept, `users.parent_account_owner_id` on the target flips to the consultant. The target enters the consultant's accessible tree on the next call.
- On decline (`accept: false`), the invitation is marked declined and nothing changes. The consultant gets a notification of the declination.
- The accept call must come from the target's own session — the consultant cannot accept on their behalf.

### scope_api_key — restrict a key to one workspace

```js
manage({
  action: 'scope_api_key',
  api_key_id: '<uuid>',
  scope_to_workspace_user_id: '<client-a>'  // pass null to clear scoping
})
// → { api_key_id: "<uuid>", scoped_to_workspace_user_id: "<client-a>" }
```

Useful when:

- Handing a child's own API key back to the customer — restrict it so even if the customer cracked the key open, they can only see their own workspace (default behavior — a child's primary-owner key is already single-workspace).
- Issuing a *delegated* key to a team member of the consultant. The consultant can scope-restrict that key to just one client so the delegate can't see siblings.
- Granting an integration (e.g. an external monitoring tool) read access to just one workspace in the tree.

Scoping narrows but never widens. A key scoped to a child workspace cannot tree-walk back up to the parent. Pass `scope_to_workspace_user_id: null` to clear scoping (key reverts to the caller's full accessible tree).

## Cross-workspace resource transfer

A single generic action moves any owner-column resource between two workspaces in the caller's accessible tree:

```js
manage({
  action: 'transfer',
  resource_type: 'tool',                    // see list below
  resource_id: '<uuid>',
  to_workspace_user_id: '<destination-workspace-uuid>',
  transfer_note: 'Migrating shared CauseIQ tool to Acme so their agent can use it'  // optional
})
// → { ok: true, resource_type: "tool", resource_id: "<uuid>",
//     from_workspace_user_id: "<source>", to_workspace_user_id: "<dest>",
//     transfer_id: "<audit-row-uuid>" }
```

Supported `resource_type` values:

```
agent, routine, dataset, connector, tool, view,
permission_set, output_destination, inbound_event_source,
inbound_event_route, user
```

Note on `user`: only secondary owners / invitees move. The primary owner of a workspace is the workspace; you can't transfer the primary-owner row out of its own workspace.

Authorization rule for `transfer`:

```
canAccessWorkspace(source) AND canAccessWorkspace(destination)
```

i.e. both endpoints must be inside the caller's `accessible_workspace_user_ids`. You can't transfer a resource into a workspace you don't manage, and you can't pull a resource out of a workspace you don't manage. The accessible-tree check uses the same `getAccessibleOwnerIds` walk as `list_*`.

Every successful transfer writes an audit row to `resource_transfers` (see `list_resource_transfers` below).

### transfer_brain — separate action

Brain ownership doesn't live in a single `owner_user_id` column — it's a junction (`project_members`) plus a `parent_brain_id` chain for sub-brains. So brains get their own action:

```js
manage({
  action: 'transfer_brain',
  brain_id: '<uuid>',
  to_workspace_user_id: '<destination>',
  cascade_subtree: true,                    // default true: also move all descendant sub-brains
  dry_run: false,                           // default false; pass true to preview
  transfer_note: 'Acme brain moving to Acme workspace as part of hand-off prep'
})
// → {
//     ok: true,
//     transfer_id: "<uuid>",
//     moved: [
//       { brain_id: "<uuid>", name: "Acme", parent_brain_id: null },
//       { brain_id: "<uuid>", name: "Acme / Sales", parent_brain_id: "<acme>" },
//       { brain_id: "<uuid>", name: "Acme / Support", parent_brain_id: "<acme>" }
//     ],
//     project_members_rewritten: 7
//   }
```

- `cascade_subtree: true` (default) moves all descendant sub-brains in one transaction. Almost always what you want — moving a parent brain but leaving children orphaned in the source workspace causes runtime breakage on agents that depended on the cross-reference.
- `cascade_subtree: false` moves only the named brain; descendants stay where they are (their `parent_brain_id` then points across a workspace boundary, which is legal in storage but a footgun at runtime).
- **Always run with `dry_run: true` first.** The dry-run response lists every brain that *would* move and every `project_members` row that would be rewritten, without committing. Especially important when `cascade_subtree: true` because the cascade can be wider than you expect (every nested sub-brain of every sub-brain).

```js
// Preview first:
manage({ action: 'transfer_brain', brain_id: '<uuid>',
         to_workspace_user_id: '<dest>', dry_run: true })
// Review `moved[]`. If it looks right:
manage({ action: 'transfer_brain', brain_id: '<uuid>',
         to_workspace_user_id: '<dest>' })
```

## Resource transfer audit

Every `transfer` and `transfer_brain` call writes a `resource_transfers` row. Read it back:

```js
manage({
  action: 'list_resource_transfers',
  resource_id: '<uuid>',                    // optional: filter to one resource
  resource_type: 'tool',                    // optional: filter to a type
  limit: 100                                // default 100
})
// → {
//     transfers: [
//       {
//         transfer_id: "<uuid>",
//         resource_type: "tool",
//         resource_id: "<uuid>",
//         from_workspace_user_id: "<source>",
//         to_workspace_user_id: "<dest>",
//         transferred_by_user_id: "<consultant>",
//         transferred_by_api_key_id: "<uuid>",
//         transfer_note: "Migrating shared CauseIQ tool…",
//         created_at: "2026-05-29T…"
//       },
//       …
//     ]
//   }
```

Authorization: the listing is restricted to transfers where at least one endpoint (`from_workspace_user_id` or `to_workspace_user_id`) is in the caller's accessible tree. You can't read the audit log of a transfer between two workspaces you don't manage.

Use it to answer "did the transfer happen?" (the row's existence confirms it), or "who moved this resource last?" (the `transferred_by_*` fields).

## The runtime gotcha for consultants

The single most-misunderstood thing about workspace nesting:

> **Workspace nesting does not extend cross-references at runtime.**

A consultant CANNOT have an agent in workspace A call a tool in workspace B. The runtime workspace boundary is exact-match. Even if the consultant can see both workspaces in their management view, the agent cannot.

Concretely, scenarios that DO NOT work:

```js
// In the CONSULTANT's parent workspace:
const tool_id = await manage({ action: 'create_tool', name: 'shared_helper', … })

// In the child workspace's agent's permission set:
manage({ action: 'create_permission_set', tool_ids: [tool_id] })
// → ERROR. The tool is owned by the consultant's workspace; the permission
//   set's owner is the child workspace. Cross-workspace grant is refused
//   even when caller can see both workspaces.
```

```js
// Trying to grant a brain from one child to a sibling child:
manage({ action: 'add_brain_to_agent',
         agent_id: '<client-a-agent>',
         brain_id: '<client-b-brain>' })
// → ERROR. The brain is owned by client B; the agent is owned by client A.
//   No tree walk at runtime.
```

To make a resource reachable from another workspace's agent, you have to either:

- **Transfer the resource** into the target workspace (`manage({ action: 'transfer', … })`). The resource physically lives in the target workspace from then on; if the source workspace also needed it, you transferred too aggressively.
- **Duplicate the resource** in the target workspace. Create a fresh copy with the same code/config but owned by the target. Higher upkeep (changes don't propagate), but it preserves both workspaces having access.

Workspace nesting is for the consultant's *management view*. It is not a shared-namespace mechanism for runtime resource sharing across customers. If you wanted shared-namespace semantics, you wanted a single workspace with `permission_set` slicing, not a parent-and-children setup.

## Common diagnostic flows

### "Why doesn't my agent see X?"

1. From the agent's session (e.g. via `test_tool` with `agent_id` set, or live in chat):
   ```js
   manage({ action: 'describe_access' })
   ```
2. Verify: `caller_mode` should be `"agent_runtime"`. `accessible_workspace_user_ids` should be exactly `[agent's workspace]`.
3. Look up X's owner. If X is in another workspace, your options are:
   - `manage({ action: 'transfer', resource_type: …, resource_id: '<X>', to_workspace_user_id: '<agent's workspace>' })`
   - Move the agent: `manage({ action: 'transfer', resource_type: 'agent', resource_id: '<agent>', to_workspace_user_id: '<X's workspace>' })`
   - Duplicate X in the agent's workspace.

### "Why can't I list X from my parent key?"

1. From your human session:
   ```js
   manage({ action: 'describe_access' })
   ```
2. Verify: `caller_mode` should be `"human_management"`. `accessible_workspace_user_ids` should include the workspace you expect X to be in.
3. If the target workspace isn't in `accessible_workspace_user_ids`, check `users.parent_account_owner_id` on the target's primary owner. Common causes:
   - Workspace was `set_free_workspace`'d — you need `adopt_workspace_request` to re-acquire.
   - Workspace's `parent_account_owner_id` is a *different* consultant (you do not manage this customer).
   - Your API key was `scope_api_key`'d to a narrower workspace — check `api_key_scope` in the `describe_access` response.

### "Did the transfer happen?"

```js
manage({
  action: 'list_resource_transfers',
  resource_id: '<the-resource-uuid>'
})
```

If the row exists, the transfer committed. If not, the most recent `transfer` call either errored (check the error response) or never ran. There's no "in-flight" state — transfers are synchronous.

### "Why does this child have access to a tool I expect to be private?"

Almost always: the child workspace has its own copy of the tool (created independently or via a previous `transfer` you forgot). Run `list_tools` *from the child's session* (use a child-scoped API key or `test_tool` against a child agent) — the tool's `owner_user_id` will tell you which workspace owns it.

## Behavior NOT covered by this skill

These are out of scope here — defer to the linked surface:

- **Per-workspace billing override** — `users.bill_to_account_owner_id`. The consultant typically eats the bill for managed workspaces (default behavior when `parent_account_owner_id` is set, unless the child has a payment method on file). Currently no `manage(*)` primitive sets `users.bill_to_account_owner_id` — the column exists and `getBillingRoot()` reads it (surfacing as `billing_root_user_id` in `describe_access`), but overrides are handled out-of-band via dashboard or direct SQL until the consultant pricing flows are formalized. `set_free_workspace` does clear the override automatically as part of cutting a workspace loose.

- **Resolving an agent's owning workspace at runtime** — handled server-side by `resolveAccountOwnerId(agent_owner_user_id)`. Consultants don't normally need to think about it; it's the same `user_id` the agent was created under. Surfaces as `caller_user_id` / `accessible_workspace_user_ids[0]` in agent-runtime `describe_access`.

- **Permission sets within a single workspace** — slicing resources between agents inside *one* workspace is `zombie-build-permissions`. This skill is about *cross*-workspace boundaries.

- **MCP relay registration / OAuth across workspaces** — relays are per-workspace; OAuth credentials are per-workspace. There is no portfolio-wide MCP relay. If two child workspaces need the same upstream MCP, register it twice. See `register_mcp_relay` in the connectors surface.

## Cross-references

- **`zombie-build-tools`** — tools are owner-scoped at runtime; the "Runtime workspace boundary" section there mirrors the rule explained here. Cross-workspace tool reuse means `manage({ action: 'transfer', resource_type: 'tool', … })`.
- **`zombie-build-permissions`** — slicing access *within* a workspace. The two skills compose: nest workspaces with this skill, slice each workspace's interior with that one.
- **`zombie-create-agent`** — the wizard pattern for novices building a single agent. When a consultant uses the wizard for a child workspace, the bundled creates land in that child's workspace (not the consultant's parent workspace).
- **`zombie-bootstrap`** — first-time setup before there are any child workspaces. Consultants typically run bootstrap once for their own parent workspace, then start creating children.
