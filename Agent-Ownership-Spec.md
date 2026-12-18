# Agents4DevOps: Agent Ownership, Feature Specification

| | |
|---|---|
| **Module** | Agents4DevOps, Agent Management (Copilot4DevOps server and client) |
| **Status** | As built (written from the code on branch `Haris_CP_EntraIdToken`, 2026-12-10) |
| **Origin** | Per-person MCP credentials design §5.7 and §6 (`docs/superpowers/specs/2026-10-20-mcp-per-person-credentials-design.md`), and later review rounds (B-2, B-3, B-5, D-3, D-10, I-1, M-1, MR-03, PP-R1, PP-R21, Analysis G2, G9, G10) |
| **Targets** | Azure DevOps Services (cloud) and Azure DevOps Server 2022.1+ (on-premises) |

---

## 1. Summary

Every custom agent can have **one owner**: a single, verified Azure DevOps person. The owner matters because:

1. **Unattended runs use the owner's own accounts.** Scheduled and event-triggered runs of an AI agent use the owner's personal connections to **Per-person** MCP servers.
2. **The owner approves risky changes made by others.** If someone else changes the instructions, MCP links, tool scope or run mode of an agent that runs unattended on the owner's accounts, unattended runs stop until the owner (or a Project Collection Administrator) approves.
3. **The owner always has full rights on a restricted agent**, whatever its access list says.

### The key rule: owner vs PCA

> **The owner is exactly one person, never a role.** A Project Collection Administrator (PCA) does **not** become the owner and is never written into the owner fields.

What a PCA *can* do:

| Capability | Owner | PCA (not owner) | User with `editAgent` |
|---|---|---|---|
| Full rights on a **restricted** agent | ✅ | ✅ (as administrator) | Only what the access list grants |
| **Approve** pending changes (`owner-approval/confirm`) | ✅ | ✅ | ❌ |
| **Nominate** a new owner | Only with `editAgent` | Only with `editAgent` | ✅ |
| **Withdraw** a nomination | ✅ (always) | Only with `editAgent` | ✅ |
| **Claim** an unowned agent | Only with `editAgent` | Only with `editAgent` | ✅ |
| **Accept** ownership | Only the nominee | Only if they are the nominee | Only if they are the nominee |
| Their personal MCP accounts are used by unattended runs | ✅ | ❌ | ❌ |
| Is skipped by the "someone else changed your agent" notice and approval hold | ✅ | ❌ (a PCA's edit still holds runs) | ❌ |

---

## 2. Goals and non-goals

### Goals
- The owner identity is **always verified server-side** from the caller's own ADO token. It never comes from a request header or body.
- Nobody can make another person's personal credentials run an agent **without that person's consent** (hence two-step transfer).
- An owner who leaves or loses rights **cannot keep powering** unattended runs.
- A change by someone other than the owner **cannot run unattended on the owner's accounts** until approved.
- Existing (legacy) agents get an owner with **zero data migration**.

### Non-goals
- Ownership by group, team or role.
- Changing who can view, edit or run an agent. That is still Agent Rights and per-agent access. Ownership only adds the owner's full rights on restricted agents.
- Manual (interactive) runs. These always use the person at the keyboard, never the owner.

---

## 3. Concepts and glossary

| Term | Meaning |
|---|---|
| **Owner** | The verified person stored in `OwnerIdentityId` / `OwnerAccount`. |
| **Creator** | `Agent.CreatedBy`, the request's user header at create time. It is kept for display only and never proves identity, except for the legacy backfill (§5.2). |
| **Verified identity** | `VerifiedIdentity`: the ADO identity id, account, alternate account, display name and organization, resolved from the caller's ADO token by the caller-identity service. |
| **Nominee** | The person a nomination names (`PendingOwner*`). They become owner only by accepting. |
| **Unowned** | `OwnerIdentityId` is blank. |
| **Backfill closed** | `OwnerBackfillClosed = true` on agents this build created. The creator backfill can never apply to them. |
| **Per-person server** | An MCP server where each person connects their own account (as opposed to Shared). |
| **Unattended run** | A run whose source is `Schedule` or `Event`. |
| **Run hold** | `Agent.UnattendedRunsHold`: unattended runs are refused because the owner is no longer in good standing. |
| **Owner approval pending** | `Agent.OwnerApprovalPending`: unattended runs wait for the owner's approval of a change made by someone else. |

### Identity matching (ruling PP-R1)
Two identities match when the **ADO identity id** is equal or, failing that, the **unique account** (email/UPN, or `DOMAIN\user` on-prem) is equal. Comparison is trimmed and case-insensitive. Blank values never match. See `AgentOwnership.Matches`.

---

## 4. Data model

All fields are on `Agent` (Mongo/Cosmos collection of agents). **No new collection** is used.

| Field | Type | Written by | Notes |
|---|---|---|---|
| `OwnerIdentityId` | string? | Server only | Verified ADO identity id. Blank means unowned. |
| `OwnerDisplayName` | string? | Server only | Verified display name. |
| `OwnerAccount` | string? | Server only | Verified account. Used for group-based rights checks (MR-03). |
| `PendingOwnerIdentityId` | string? | Nominate | Nominee id (optional if account given). |
| `PendingOwnerDisplayName` | string? | Nominate | Optional, from the nominator. |
| `PendingOwnerAccount` | string? | Nominate | Nominee account. |
| `PendingOwnerNominatedAtUtc` | DateTime? | Nominate | Drives expiry. Null means the nomination never expires (legacy). |
| `OwnerBackfillClosed` | bool | Create paths | True on every agent this build creates. |
| `CanClaimOwnership` | bool (computed) | Never stored | `OwnerBackfillClosed && OwnerIdentityId is blank`. Sent to the client only; never read from a request and never stored in BSON. |
| `UnattendedRunsHold` | object? | Run gate, sweep | Owner standing hold (§8). |
| `OwnerApprovalPending` | object? | Save path | `ChangedByIdentityId`, `ChangedByName`, `ChangedAtUtc` (ms precision), `ChangedAreas`, `TaskId` (§9). |

`CreatedBy` is unchanged and still shown for display.

### Write rules (`AgentOwnershipWrite`)
- **Targeted:** an ownership write changes only the seven owner and nomination fields (`$set` / `$unset`). A content save in flight is never overwritten.
- **Guarded:** the update filter also requires the owner and nomination values the rule was checked against (including `PendingOwnerNominatedAtUtc`, fix M-1). If any changed in between, nothing matches and nothing is written. The endpoint then returns 409.
- **Idempotent:** success is `MatchedCount > 0`, so writing the same nominee twice succeeds on both MongoDB and the Cosmos Mongo API.
- **Content saves never resurrect stale ownership (B-2):** a whole-document replace (update, toggle, dismiss, version restore) is guarded by the ownership it was read with. If an ownership write landed meanwhile, the stored ownership is re-read, copied onto the document, and the replace is retried (up to 3 attempts).
- A missing field and an explicit `null` are treated the same in filters (Cosmos compatibility).

---

## 5. How an agent gets an owner

Recording an owner is **best effort**: if it fails, the save still succeeds and the agent stays unowned. Owners are recorded only while `MCP:AgentAttachments:Enabled` is true (default true). With the switch off, new agents are still marked `OwnerBackfillClosed`.

### 5.1 Create or clone
The **verified person who saves** a new or cloned agent becomes owner (`CanClaimNew`: unowned and same organization).

- **Create path guard (`ClaimIfCreatedHere`):** the claim applies only to an agent this request created: `CreatedBy` equals the request's creator and `CreatedDate` is within 5 seconds before the request started. If the repository returns an existing Agent Library clone (created earlier, maybe by someone else), its owner does **not** change.
- **First edit or toggle of a persona/config default (`ClaimIfStoredByThisRequest`, I-1):** a default agent is materialized on its first edit or toggle. The verified caller owns it, but only if this build inserted it, the request's user created it, and it was created within 1 second of the request's write.

### 5.2 Legacy backfill (agents stored before ownership existed)
A legacy agent with no owner gets one **when its creator next saves it** (`CanBackfill`):
- `OwnerBackfillClosed` is false (the agent predates this build),
- it is unowned,
- same organization,
- the verified caller's id **or** account equals `CreatedBy`.

On agents this build created, backfill is **closed** (B-3/D-11): `CreatedBy` comes from a user header, so allowing it would let anyone pick the future owner.

Until the backfill happens, `AgentAccessRules.IsOwner` treats the **creator** as owner for access decisions on legacy agents.

### 5.3 Claim an unowned agent (I-1)
For an unowned agent that backfill can't cover (`CanClaimOwnership = true`), someone with `editAgent` can explicitly **take ownership**. See §6.4.

### 5.4 Two-step transfer
Ownership otherwise moves only by **nominate, then accept** (§6.1 to §6.3).

---

## 6. API

All routes are under `api/agentmanagement`, marked `[SkipTenantBinding]`, and called with the viewer's own ADO token. The caller is always the **verified identity**. When the user header is sent, it counts only if it names that same person. An unverifiable caller gets `403 identity_unverified` ("We couldn't confirm who you are; reload the page.").

`editAgent` is always checked **in the agent's own project** (SEC-1), not the project the request names.

### 6.1 Nominate: `POST {agentId}/owner/nominate`
**Body:** `{ organizationId, identityId?, account?, displayName? }`. At least one of `identityId` or `account` is required.

| Check | Failure |
|---|---|
| Agent id and org present | 400 |
| Nominee id or account present | 400 "The nominee's identity is required" |
| Caller verified for this org | 403 `identity_unverified` |
| Caller has `editAgent` in the agent's project | 403 |
| Guarded write matched | 404 "Agent not found, or its ownership changed at the same time." |

**Effect:** stores the nominee and `PendingOwnerNominatedAtUtc = now`. **The owner does not change.** A new nomination replaces an earlier one.

**Notification (B-5):** the current owner gets an owner notice ("{who} nominated {nominee} to take over agent {name}. Ownership moves only if they accept. You can withdraw the nomination from the agent's page."). It isn't sent when the owner nominated or the agent is unowned, and a notification failure never fails the nomination.

> Owner and PCA status are **not** checked here. Nominating requires `editAgent`.

### 6.2 Accept: `POST {agentId}/owner/accept`
**Body:** `{ organizationId }`

| Check | Failure |
|---|---|
| Caller verified | 403 `identity_unverified` |
| Agent exists | 404 |
| `CanAccept`: a nomination is pending, not expired, same org, and the caller matches the nominee | 403 `not_nominee` "Only the person nominated as owner can accept ownership of this agent." |
| Re-checked inside the guarded write | 409 "The ownership nomination changed." |

**Effect:** the caller becomes owner under **their own verified identity** (not the values the nominator typed). The nomination is cleared. Then:
- the **run hold is lifted** and pending *ownership transfer* tasks are completed (G2, best effort),
- the response carries `McpConnectionWarnings` for the new owner's missing Per-person connections,
- the client opens the **Connect** prompt for the agent's Per-person servers.

### 6.3 Withdraw: `DELETE {agentId}/owner/nomination?organizationId=`
Allowed for the **current owner**, or anyone with **`editAgent`**. Otherwise 403 "Only the agent's owner, or someone who can edit agents, can withdraw this nomination."

- Nothing pending: 200 with no write.
- Guarded write lost the race (for example, the owner lost ownership meanwhile): 409.
- The owner stays as stored.

### 6.4 Claim: `POST {agentId}/owner/claim`
**Body:** `{ organizationId }`. The caller needs `editAgent` in the agent's project.

| Conflict | Response |
|---|---|
| Agent already owned | 409 `already_owned` |
| A live nomination exists for **someone else** | 409 `nomination_pending` "Withdraw that nomination first." |
| Agent in another org | 404 |

**Effect:** the caller becomes owner; any expired or own nomination is cleared. As on accept, the run hold is released and connection warnings are returned. No owner notice is sent because there was no previous owner.

### 6.5 Approve changes: `POST {agentId}/owner-approval/confirm`
**Body:** `{ organizationId, changedAtUtc? }`. Allowed for the **owner** or a **Project Collection Administrator** (`CollectionAdminGate`). Otherwise 403 `not_owner` "Only the agent's owner, or a Project Collection Administrator, can approve these changes."

- `changedAtUtc` given and different from the pending change (≥ 1 ms): 409 `changed_again`, so a newer change is never approved unseen.
- Clear is guarded on `ChangedAtUtc`, so a race also gives 409 `changed_again`.
- No approval store on this server: 503.
- **Effect:** clears `OwnerApprovalPending` and completes the open *owner approval* tasks with the note "Changes approved by {name} (owner)" or "(Project Collection Administrator)". Idempotent.
- Nothing pending but a leftover task is open (bug 46594): the owner's confirm closes the task.

### 6.6 Read
`GET api/agentmanagement/{agentId}` returns the owner fields, the nomination, and `canClaimOwnership`. An **expired nomination is hidden** in the response (`HideExpiredNomination`). The stored document is not changed, because an expired nomination is inert.

---

## 7. Access rules (restricted agents)

`AgentAccessRules.Resolve(agent, caller, isAdministrator, groups)`:

1. `isAdministrator` **or** `IsOwner` → **all rights**.
2. Otherwise, the union of rights from access entries naming the caller directly or through a group.

`IsOwner`:
- Owned agent: the caller's verified id equals `OwnerIdentityId`, or any caller account (account, alternate account, user id) equals `OwnerAccount`.
- Unowned legacy agent (`OwnerBackfillClosed = false`): the caller matches `CreatedBy`.
- Unowned agent created by this build: **nobody** is owner.

Restrictions never apply to system agents or scheduled-task agents. Non-restricted agents follow project Agent Rights only.

---

## 8. Owner standing and the unattended-run hold (Analysis G2, G10)

### 8.1 Run gate (`McpOwnerRunAuthorization`)
This runs for **unattended** runs of AI agents only, before any credential is resolved.

1. **Would the run use the owner's credentials?** This is checked for each enabled link to a Per-person server: Owner links, schedules, and the UseOwner/automation-owner fallbacks of Triggerer links. A lookup failure counts as "yes" (fail closed).
2. If yes, or the agent is already held: **check the owner's standing** (`AgentOwnerStandingCheck`):
   - Identity API `isActive` with the organization's **service PAT** (by identity id),
   - then `executeAgent` and `attachMcp` in the run's project, checked strictly for the owner's **account** (group rules match accounts, not ids; MR-03). With no project, only `executeAgent` is checked.
   - Definite answers are cached for `MCP:Personal:OwnerStandingCacheMinutes` (default 5). "Unknown" is never cached.

| Standing | Result |
|---|---|
| **Good** | The run proceeds. A hold decided for this owner is lifted and its transfer task completed. |
| **NotMember** / **MissingRights** | The run fails before any credential is touched. The agent gets `UnattendedRunsHold`, and **one** "ownership transfer" open task is raised for a project administrator (never a second while one is pending). |
| **Unknown** (lookup failed) | The run does not start and does not use the owner's credentials. Its reason says it will retry. **No hold**: a transient error never pauses the agent. |

A run that wouldn't use the owner's credentials on an agent that isn't held does no lookup at all.

### 8.2 Early refusal (`AgentUnattendedRunHolds.SkipReason`)
Before a job is even created: a held agent whose transfer task already exists gets **no new job** per schedule tick or event. Manual runs, non-AI agents and agents without enabled MCP links are never refused here.

### 8.3 Deprovisioning sweep (`McpPersonalCredentialDeprovisioningService`, G10)
This is a periodic background service, one instance per deployment lane, using a Mongo lease. For each organization:
- It reads every person with personal MCP credentials **and every AI-agent owner** through the Identity API (batches of 50 ids, which keeps on-prem IIS query strings under 2,048 characters).
- For a person who is **definitely inactive**, it revokes OAuth sign-ins (RFC 7009) and deletes saved secrets.
- Their unattended AI agents get the hold (source Sweep). The next unattended run raises the transfer task.
- A hold whose owner is in good standing again is lifted.
- **Circuit breaker:** if too large a share of people read as inactive, nothing is revoked for that organization in that sweep.
- Off switch: `MCP:Personal:Deprovisioning:Enabled=false`.

### 8.4 Resolution
The hold ends when ownership moves (accept or claim release it immediately) or when the owner's standing is Good again.

---

## 9. Changes by someone other than the owner (Analysis G9, PP-R21)

### 9.1 When approval is required
On a content save, an approval is required when all of these hold:
- the agent is owned,
- the saver is **not** the owner (an unverified saver counts as someone else; **a PCA counts as someone else**),
- the agent runs unattended on the owner's Per-person credentials **before or after** the save,
- and the save changes the **instructions**, **MCP links**, **tool scope**, or the **run mode** (Manual to Schedule/Event; bug 46593).

### 9.2 Mechanics
1. **Before the save:** `OwnerApprovalPending` is written first, so a failure after the save can never let the change run unapproved.
2. **After the save:** the actual changed areas are computed (stored vs saved) and merged with any already pending. If nothing relevant changed, a mark written before the save is restored to its previous value. If the run-mode check can't run, the decision falls back to run mode alone (fail closed).
3. **The next unattended run** stops and raises one "Approve changes" task for the owner. Later unattended runs are refused early while the task exists.
4. The owner or a **PCA** approves (§6.5).
5. **Manual runs keep working** throughout.

### 9.3 Owner notice
Whenever someone other than the owner changes an agent whose unattended runs use the owner's Per-person accounts, the owner gets a notice: "{editor} changed agent {name}, whose scheduled and event runs use your {servers} account(s)." If approval is pending, the notice adds that runs are paused until they approve.
- The editor name comes from the verified identity only. An unverified editor is shown as "An unverified user" (D-10).
- Repeats are suppressed per window for the same owner, editor and account set. A different editor or a newly added server is still mailed.
- The notice never blocks or fails the save.

---

## 10. Owner's MCP connections at save time

During create, update and clone, for each enabled Per-person link, the server checks that **the owner** has a usable connection in the agent's run projects:

| Situation | Result |
|---|---|
| Saver **is** the owner (or becomes owner by this save: new or backfill) and is missing a connection | **409** `owner_connection_required` "Connect your '{server}' account before saving this agent." The client shows an inline **Connect** prompt. |
| Saver is **not** the owner and the owner is missing a connection | Save succeeds with a **warning**, for example "Alice hasn't connected Atlassian; scheduled and event jobs will pause until she does." |
| No owner recorded | Warning: owner not recorded, or identity unverified. |
| Check fails | Save goes ahead, and the failure is logged. |

Servers that are switched off for a project are not asked about (MCP servers per project).

---

## 11. Client UI: "Agent owner" card

Component `AgentOwnershipCard.tsx`, in the agent window's **MCP Servers** tab. API wrapper `agentOwnershipApi.ts`.

| State | Shown |
|---|---|
| Owned | "Owned by {name}" + "Edits by others hold scheduled runs until {name} approves." + info tip |
| Unowned, legacy | "No owner is recorded yet. The creator becomes the owner the next time they save this agent." |
| Unowned, claimable | "This agent has no owner. Someone who can edit agents can take ownership." + **Take ownership** (requires `editAgent`; hidden while someone else's nomination is pending) |
| Viewer has `editAgent` | **Transfer ownership** opens a form: *New owner's account* (required; email, or `DOMAIN\user` on ADO Server) and *Name to show* (optional), then **Nominate** |
| Nomination pending | "{name} was asked to take over this agent and hasn't accepted yet." + **Accept ownership** (the server refuses non-nominees) + **Withdraw nomination** (owner or `editAgent`) |
| After accept or claim | "You now own this agent. Its scheduled and event runs use your own accounts." + connection warnings + Connect prompt for Per-person servers |

Error mapping: `not_nominee`, `identity_unverified`, `already_owned`, `nomination_pending`, other 403 ("You don't have permission to edit agents."). All strings are localized under `agentOwnership.*`.

The card starts from the owner fields the page already loaded (`initialInfo`, no extra GET) and reports changes back through `onInfoChange`.

> The card's `viewerIsOwner` / `viewerIsNominee` checks compare the viewer's ADO user id with the stored **account**. They only decide which buttons to show; the server makes the real decision.

---

## 12. Configuration

| Key | Default | Effect |
|---|---|---|
| `MCP:AgentAttachments:Enabled` | `true` | Kill switch. When off, no owner is recorded or backfilled. Read per call, so no restart is needed. |
| `MCP:AgentAttachments:NominationExpiryDays` | `14` (min 1) | How long a nomination can be accepted. |
| `MCP:Personal:OwnerStandingCacheMinutes` | `5` | Cache time for definite owner-standing answers. |
| `MCP:Personal:Deprovisioning:Enabled` | `true` | Off switch for the sweep. |

---

## 13. Cloud and on-premises

- Membership is read through the **Identity API** on both targets. Graph is not registered on ADO Server.
- Service PAT reads use the agent's collection URL through the organization's pinned target (VAPT V-26). A refused URL draws no PAT.
- On-prem accounts look like `DOMAIN\user`. Matching is case-insensitive.
- Identity reads are batched at 50 ids to stay under IIS's default 2,048-character query limit.

---

## 14. Security properties

1. Owner and nominee acceptance always come from the caller's **own verified token**. Body values from a nominator are display hints only.
2. Nominating never moves ownership. Only the nominee's own accept does.
3. Expired nominations can't be accepted and are hidden in reads.
4. `CreatedBy` (a header value) can name an owner only for legacy agents, and only when the verified caller matches it.
5. Every ownership write is guarded and atomic. Races return 409, never a silent overwrite.
6. Unattended runs never use the credentials of an owner who is inactive, missing rights, or unknown.
7. A change by anyone other than the owner, **PCA included**, can't run unattended on the owner's accounts until it is approved.
8. Notifications and owner recording are best effort and never fail the user's action.
9. Logs carry IDs and right names only. ADO response text is never logged.

---

## 15. Edge cases

| Case | Behavior |
|---|---|
| Owner left the organization | The sweep or run gate holds unattended runs and raises a transfer task for a project admin. Someone with `editAgent` nominates; the nominee accepts, and the hold lifts. |
| Owner removed from `executeAgent`/`attachMcp` in the project | Same as above (MissingRights). |
| ADO unreachable during standing check | The run doesn't start; there is no hold and it retries next time. |
| Nominee never accepts | The old owner stays. After 14 days the nomination is inert and hidden. |
| Someone re-nominates the same person | A new timestamp is stored. A content save that read the old timestamp can't overwrite it (M-1). |
| Content save races an accept | The save retries with the new ownership copied in (B-2). |
| PCA edits instructions of an owner-credential agent | Approval is pending and unattended runs stop. The PCA (or the owner) can then approve it. |
| Library clone returned instead of created | The existing owner is kept (no claim). |
| Unowned agent created by this build | Claimable by anyone with `editAgent`, unless someone else's nomination is live. |
| Legacy agent, creator never saves again | The creator is treated as owner for access. Unattended Per-person runs follow the fallback and pause with an "open and save" task. |
| Helper agents inside a run | Use the parent run's identity, never the helper's own owner. |

---

## 16. Code map

| Area | File |
|---|---|
| Ownership rules (pure) | `MR.CoPilot.Server/Security/CallerIdentity/AgentOwnership.cs` |
| Guarded writes | `MR.CoPilot.Server/Repository/AgentOwnershipWrite.cs` |
| Endpoints, save hooks, approval | `MR.CoPilot.Server/Controllers/AgentManagementController.cs` (nominate / accept / withdraw / claim / owner-approval/confirm, `TryRecordOwnerAsync`, `CheckOwnerMcpConnectionsAsync`, `NotifyOwnerOfChangeAsync`, `MarkOwnerApprovalBeforeSaveAsync`) |
| Restricted-agent access | `MR.CoPilot.Server/Security/Access/AgentAccessRules.cs` |
| Owner standing | `MR.CoPilot.Server/Services/MCP/Personal/AgentOwnerStanding.cs` |
| Run gate | `MR.CoPilot.Server/Services/MCP/Runtime/McpOwnerRunAuthorization.cs`, `McpRunGate.cs`, `AgentUnattendedRunHolds.cs`, `AgentRunHoldStore.cs` |
| Deprovisioning sweep | `MR.CoPilot.Server/Services/MCP/Personal/McpPersonalCredentialDeprovisioningService.cs` |
| Options | `MR.CoPilot.Server/Services/MCP/Runtime/McpAgentAttachmentsOptions.cs` |
| Model | `MR.CoPilot.API.Models/Agent.cs` |
| Client card + API | `mr.copilot.client/src/components/AgentTools/AgentOwnershipCard.tsx`, `agentOwnershipApi.ts` |
| Tests | `MR.CoPilot.Server.Tests/Controllers/AgentOwnerIdentityTests.cs`, `mr.copilot.client/src/__tests__/components/agentOwnershipCard.test.tsx` |
| Original design | `docs/superpowers/specs/2026-10-20-mcp-per-person-credentials-design.md` §5.7, §6 |

---

## 17. Test checklist (QA)

1. Create an agent → the saver is shown as owner.
2. Clone an agent → the person cloning is the owner of the clone; the source's owner is unchanged.
3. Legacy agent saved by its creator → owner is backfilled. Saved by someone else → stays unowned.
4. Nominate as a user **without** `editAgent` → 403.
5. Nominate B → the owner gets a notice; the owner is unchanged; B sees **Accept**.
6. C tries to accept B's nomination → 403 `not_nominee`.
7. B accepts → B is owner, the nomination is cleared, the Connect prompt appears for Per-person servers.
8. Accept after 14 days → refused; the nomination is hidden in reads.
9. Withdraw as the owner without `editAgent` → allowed. As a user with neither → 403.
10. Claim an unowned agent → OK. Claim when owned → 409 `already_owned`. Claim with someone else's live nomination → 409 `nomination_pending`.
11. A PCA opens a restricted agent not on its access list → full rights. The owner field is unchanged.
12. A non-owner (including a PCA) edits instructions of a scheduled agent on a Per-person server → the next scheduled run stops and the owner gets an "Approve changes" task. A manual run still works.
13. A PCA approves → runs resume; the task note says "(Project Collection Administrator)".
14. Approve with a stale `changedAtUtc` → 409 `changed_again`.
15. Disable the owner in ADO → the next unattended run fails, a hold is set, and one transfer task is raised. Transfer → the hold lifts.
16. Simulate an Identity API outage → the run doesn't start, and there is no hold.
17. Repeat 1–16 on **ADO Server 2022.1 on-prem** (`DOMAIN\user` accounts).
