# Diagram: requirements (draft)

> Draft written by `spec-from-code` on 2026-11-26; round-1 answers (3 Dec 2026, Syed Baqar and Saim Irshad) folded
> in on 2026-12-03. **Unreviewed: nothing is tested against it until the dev owner and the business owner sign it
> off** and it is renamed `requirements.md`.
> Format: `.claude/skills/test-plan-writer/references/spec-format.md`. Questions for the owners, each with a
> proposed answer: `questions.md` (row ids such as `DGM-Q07`; round-2 rows from DGM-Q59).

**Owners and bugs.** Dev owner Saim Irshad, business owner Syed Baqar (DGM-M1, answered 3 Dec 2026 (Saim Irshad)).
The area path or tag for Diagram bugs is still open (DGM-M2, carried to round 2). Diagram is tested on both stores
(Cosmos DB for MongoDB in the cloud, MongoDB on-premises) and both Azure DevOps deployments (Services, Server
2022.1+), P1 cases on each, ids with a backslash on Server (DGM-M3, agreed 3 Dec 2026 (Saim Irshad)).

**Boundaries (agreed 3 Dec 2026 (Saim Irshad)).** A shared module-history home (Platform) owns the generic
ModuleHistoryController actions and their access rules; Diagram covers its own branch (DGM-M4). The explanation and
sub-diagram list calls belong to Generate or a shared AI generation home; Diagram keeps what its user sees, DGM-011
and DGM-012 (DGM-M5). Attachments belong to a shared attachments home (Platform); Diagram keeps DGM-004 (DGM-M6). The
Artifacts4DevOps host, `diagram.json` versions, locks and comments belong to Designs and diagrams (DGM-M7). Open in
new tab belongs to a shared viewer home (Platform); Diagram keeps DGM-020 (DGM-M8). The module-history meta actions
are Elicit's and the version actions Document Generator's (DGM-M9). The agent harness owns the agent-mode endpoint;
DGM-001 and DGM-006 apply to both modes (DGM-M11).

**Sharing (DGM-Q15, DGM-Q16, DGM-Q26, DGM-Q33, answered 3 Dec 2026 (Syed Baqar)).** "The Shared Diagram tab is not
supported in Diagram yet." Team members therefore do not update, edit or restore another user's diagram from the
module. The server's team-sharing contract (DGM-014, DGM-015, DGM-018, D8) is kept as drafted until round-2 DGM-Q66
settles whether the Shared tab is hidden and whether the server keeps a team member's write (F15).

```yaml
baseline:
  status: draft                  # draft | signed-off | baselined
  signed_off:
    dev_owner: {name: "", date: ""}
    business_owner: {name: "", date: ""}
  commit: ""
  bugs_merged: []
  bugs_accepted: []
```

## Scope

The Diagram module is the Copilot4DevOps screen that turns a prompt (and optionally work items, attachments and the
organization's knowledge documents) into a Mermaid diagram, and lets the user change it, keep its versions, explain
it, break it into sub-diagrams, export it, open it in a new tab and publish it to a work item. Its server surface is:

- `POST api/GPT/{aiService}/Mermaid` (GPTController): Direct-mode generation, update and sub-diagram generation. The
  HTTP call returns at once; the diagram streams over SignalR (`notify`).
- The diagram branch of the module-history store (`api/ModuleHistory/diagram`, `.../diagram/{id}`,
  `.../diagram/entry?id=`): list, open, save, update and delete a diagram record (collection `DiagramHistory`: the main
  diagram, its sub-diagrams, each with its Mermaid versions, explanation, chat thread and published work item). The
  generic ModuleHistoryController actions are shared with Mockup, Document Generator, Elicit and Slides and are already
  listed in the mockup and document-generator inventories; this spec covers only their `moduleName = diagram`
  behaviour, sourced to the private per-type methods and the repository (DGM-M4).

The client is `src/modules/DiagramModule.tsx`, `src/components/DiagramModule/**`, `src/contexts/DiagramModule`,
`src/models/DiagramModule`, the `/diagram-viewer` and `/diagram-hub` routes (`DiagramViewer.tsx`, `DiagramRouting.tsx`).

Not in this module (each is owned elsewhere; the boundary questions are DGM-M4 to DGM-M9):

| Behaviour | Owner |
|---|---|
| Agent-mode generation (`api/agent/gpt/{aiService}/Mermaid`, AgentController#AskForMermaid) | Agent harness (HAR-020) |
| Explanation and sub-diagram list calls (`api/GPT/ai/{aiService}`, GPTController#AI) | Shared AI endpoint (DGM-M5) |
| Attachment upload, list, delete (`api/GPT/ai/CustomFiles*`) | Shared attachments (DGM-M6) |
| The Diagram side chat (`api/Chat/...`, `ChatThreadModule.DIAGRAM_PANEL`) | Chat |
| Word/PDF export and image upload (`api/ado/utility/ExportDocument`, `UploadBase64Image`); work-item search, create, update, area-path check | Work items integration |
| Diagrams as Artifacts4DevOps artifacts (`Artifacts/Api/DiagramController.cs`, `DesignController.cs`, the hosted module, ADR-023) | Designs and diagrams (DGM-M7) |
| Open-in-new-tab server copy (`api/OpenNewTab`) and `/content-viewer` | Shared viewer (DGM-M8) |
| Module-history meta (Elicit) and Document Generator version actions | Elicit, Document Generator (DGM-M9) |
| Model choice, BYOLLM, credits and licences themselves | LLM provider config; Licensing and credits |

Where this spec covers a shared action (the module-history store), it covers only `moduleName = diagram`.

## Roles

| Role | Who |
|---|---|
| `owner` | The signed-in user who created the diagram record |
| `team-member` | Another user in the same organization and the same team as the record |
| `other-team-member` | A user in the same organization but a different team |
| `other-org-user` | A signed-in user of a different Azure DevOps organization |
| `anonymous` | A request with no valid sign-in |

"Shared" means the owner has shared the record with the team. Generation has no record yet: there the allowed role is
any signed-in user of a licensed organization (`owner` below), and the denied ones are `anonymous` and a user with no
credits. Role names are confirmed, with no admin override on diagram records (DGM-M10, agreed 3 Dec 2026 (Saim
Irshad)). Module access is the admin "excluded functions" setting, applied in the client: the Diagram pane is hidden
and the server does not refuse diagram calls for a user without the right (DGM-Q41, answered 3 Dec 2026 (Syed
Baqar); the meaning of "hiding the Diagram pane" is confirmed in round-2 DGM-Q72).

How a denied role is refused, unless a requirement says otherwise. Isolation is certified in the shipped mode
(tenant binding Observe) and its P1 cases are also run in Enforce on staging (DGM-Q39, DGM-023):

| Denied role | Refusal |
|---|---|
| `other-org-user` | 404 "Diagram history entry with ID '<id>' not found." on reads; 404 on writes, nothing changed (DGM-023) |
| `other-team-member`, or a `team-member` on an unshared record | 404 on read, update and overwrite, nothing changed; not in their listing |
| `team-member` deleting or overwriting (POST isOverwrite) a shared record | 404 "History entry with ID '<id>' not found.", nothing changed |
| `anonymous` | 401 |

## Findings

Code behaviour that looks like a defect, or that differs from a decided requirement. Each is also a gap or a decided
change on its requirement; confirmed ones become bugs. "Code change needed": the owners decided behaviour the code does
not have yet; the cases asserting it are marked `not_implemented` in the test plan and are expected to fail until the
change ships. "To check": the owners reported it from reading the code without a test, or asked for it to be checked;
it is not a fact yet. Security findings are held as placeholders (S1-S6); details are with the Certify owner, not in
this file.

| # | Finding | Requirement | Bug |
|---|---|---|---|
| F1 | Code change needed (DGM-Q02, confirmed as a bug): generation with stream=false always fails with 500 "An unexpected error occurred."; a model listed as "no streaming" takes that path even when stream=true, so it can never generate a diagram. Decided: no-stream models run without streaming and the whole result is sent as one frame; stream=false is refused with 400 "Diagram generation needs streaming." | DGM-006 | |
| F2 | Code change needed (DGM-Q03, confirmed as a bug): a failure before the first chunk (knowledge search, model client, an unknown service name) happens after the HTTP 200 and is only logged: the user gets no error frame and no end of stream. The inner catch already sends an error frame for failures during the stream; the same is needed around the setup steps. Decided: an error frame with the reason ends the stream | DGM-001, DGM-004, DGM-006 | |
| F3 | Code change needed (DGM-Q04, confirmed as a bug): a model reply that is not the expected JSON is dropped silently: the diagram is left empty with no message. Decided: "The diagram could not be generated. Please try again.", a new diagram returns to the Prompt tab, nothing is saved | DGM-006 | |
| F4 | Code change needed (DGM-Q11): with the credit system on, Direct-mode diagram generation checks credits but never deducts them. Decided: deduct once per completed run, keyed on the generation id, on Services and Server alike (DGM-Q48) | DGM-005 | |
| F5 | Code change needed (DGM-Q14): after Stop, the server still sends the partial text with the normal end-of-stream marker, as if complete. Decided: after Stop nothing more is sent and nothing is saved; the tokens already used are charged (with F4) | DGM-007 | |
| F6 | Code change needed (DGM-Q18): no size guard on a diagram record: every version of every sub-diagram is kept in one document, the Mermaid source has no server cap, and versions are never pruned. Decided: ADR-023's caps (50,000 characters per source, 2 MB per record, the newest 50 versions per diagram; over a cap the save is refused with 400 naming it). The 100-diagrams-per-record cap conflicts with DGM-Q21 and is round-2 DGM-Q63 | DGM-009, DGM-010, DGM-014 | |
| F7 | Code change needed (DGM-Q22, confirmed as a bug): saving (POST, no overwrite) with an id that already exists answers 400 "Invalid history entry format for module: diagram". Decided: 409 "A diagram with this id already exists.", nothing written | DGM-013 | |
| F8 | Code change needed (DGM-Q23, DGM-Q25): a failed save answers 400 "Invalid history entry format" (corrected by Saim Irshad: the wrong code and the wrong message; the draft said 200 `false`); an update that changes nothing answers 200 `false`. Decided: a database failure answers 500 "The diagram could not be saved. Please try again.", a bad body 400, an unchanged update 200 `true`; a failed save or update never answers 200 `false`; the UI shows the message and keeps the unsaved state | DGM-013, DGM-014 | |
| F9 | Code change needed (DGM-Q25, confirmed as a bug): updating a record that does not exist answers 400 "Invalid history entry format for module: diagram". Decided: 404 "This diagram was not found." | DGM-008, DGM-009, DGM-010, DGM-014, DGM-017, DGM-018 | |
| F10 | Code change needed (DGM-Q27, confirmed as a typo): the update refusal reads "...properties areprovided with correct names and types." Decided: "Invalid diagram history entry format. Please ensure all required properties are provided with correct names and types."; the mockup copy is fixed too | DGM-014 | |
| F11 | Code change needed (DGM-Q30, confirmed as a bug): deleting a diagram queues its chat threads for deletion before the record is deleted; if the record delete fails the threads are already gone (Mockup and Presentation delete the record first). Decided: the record goes first; the threads are queued only when it is gone | DGM-017 | |
| F12 | Code change needed (DGM-Q35, confirmed as a bug): Open in new tab reports "Failed to store diagram data" when the browser refuses local storage, although the server copy was written. Decided: the new tab opens from the server copy | DGM-020 | |
| F13 | Code change needed (DGM-Q36): `/diagram-viewer` keeps the last diagram image in local storage with no expiry. Decided: the page is retired (nothing opens it any more) | DGM-020 | |
| F14 | Code change needed (DGM-Q28): the listing is capped at 1,000 records with no paging or message. Decided: paged, newest first, with "Load more" when more than 1,000 exist. The cross-project listing (all of the user's projects in the organization, own and team-shared) is by design | DGM-015 | |
| F15 | Open (round-2 DGM-Q66): the Shared tab is read-only in the UI, but the server lets a team member replace a shared record (D8). The business owner answered that the Shared Diagram tab is not supported in Diagram yet (DGM-Q15, DGM-Q16, DGM-Q26, DGM-Q33) | DGM-008, DGM-014, DGM-018 | |
| F16 | Code change needed (DGM-Q05): the Mermaid action has no refusal of its own for an empty prompt or an unknown service name (only the client disables Generate). Decided: 400 "Prompt is empty." and 400 "Unknown AI service.", before the credit check | DGM-001, DGM-008 | |
| F17 | Code change needed (DGM-Q43, confirmed as a bug): the client has no guard for stream frames of a run that is not generating (a stray end marker, a duplicate end marker, chunks or an error frame after a failure or after Stop). Decided: they are ignored; the canvas does not change, no message, nothing saved | DGM-001, DGM-006, DGM-008 | |
| F18 | Code change needed (DGM-Q44): a save or publish made after the Azure DevOps token expired (about an hour after the page was opened) fails with 401 and the user has to reload. Decided: on a 401 the client asks the SDK for a fresh token and retries the call once; if that fails too, the user is told to reload. A server-side renewal is not possible (only the client can renew the token) | DGM-001, DGM-003, DGM-004, DGM-005, DGM-006, DGM-008, DGM-012, DGM-021 | |
| F19 | Code change needed (DGM-Q49): a Stop is applied to the generation id it names with no check of who asks. Decided: the session manager records which connection started a run, and the hub ignores and logs a Stop from another caller | DGM-007 | |
| F20 | To check (DGM-Q49): that the cancel by generation id has no caller check was reported from reading the code, not verified | DGM-007 | |
| F21 | Code change needed (DGM-Q50, confirmed as a minor bug): an Update instruction of spaces only is sent. Decided: Send is disabled for an empty or whitespace-only instruction; the server answers 400 "Prompt is empty." | DGM-008 | |
| F22 | Code change needed (DGM-Q17): no 50,000-character cap on the Mermaid source in the client or the server. Decided: the cap on both, with a message naming it (text: round-2 DGM-Q71). A source that does not parse is already refused on Save (toast, nothing saved) | DGM-009, DGM-022 | |
| F23 | Code change needed (DGM-Q24): no limit on a diagram record's title, prompt or size. Decided: title 200 characters, prompt 100,000 characters, record 2 MB; over a limit 400 naming it | DGM-013, DGM-014 | |
| F24 | Code change needed (DGM-Q31): deleting an unknown id answers 200 `false`, and a failed background chat-thread deletion is only logged. Decided: 404, as for opening an unknown id; a failed thread deletion is retried once, then logged | DGM-017 | |
| F25 | Code change needed (DGM-Q56): no length check on a record id. Decided: an id over the cap (about 256 characters; the number is round-2 DGM-Q73) answers 400 "History entry ID is invalid.", nothing read or changed | DGM-016, DGM-017 | |
| F26 | Code change needed (DGM-Q58, confirmed as a bug): Publish is not disabled while publishing, so a double click can create two work items; nothing is retried on an Azure DevOps 429 or 5xx. Decided: Publish disabled while running; on a 429 or 5xx the client retries once after a short wait, then shows the error | DGM-021 | |
| F27 | To check (DGM-Q37): the diagram image is uploaded before the work-item write, so an orphan attachment can remain when Azure DevOps refuses the create or update (reported from reading the code) | DGM-021 | |
| F28 | Code change needed (DGM-Q42): on a 429 the client shows a generic error. Decided: "Too many requests. Please wait a minute and try again." | DGM-006, DGM-025 | |
| F29 | To check (DGM-Q46, DGM-Q47): the work-item context and attachment edge cases were agreed as target behaviour without saying whether the code does them today (empty fields left out, each item once, dates in ISO 8601 UTC; a malformed key treated as no attachments, unusable files named in a notice, each file's use recorded once). Certify confirms the date format in testing | DGM-003, DGM-004 | |
| F30 | To check (DGM-Q06): the business owner reports five more diagram types added; the code read on 26 Nov 2026 enables eight. Which five, and in which build, is round-2 DGM-Q59 | DGM-002 | |
| F31 | Code change needed (DGM-Q10): Diagram does not handle the "files are gone" answer (FilePartitionKeyNotExist) with a notice of its own. Decided: generation goes on without the files and the user sees "Your attached files have expired. Attach them again to use them." | DGM-004 | |
| S1-S6 | Held security findings (placeholders) | DGM-004, DGM-005, DGM-017, DGM-023 | |

## State machines

```yaml
state_machines:
  diagram-generation:
    states: [idle, generating, done, failed, stopped]
    transitions: ["idle->generating", "generating->done", "generating->failed", "generating->stopped", "done->generating", "failed->generating", "stopped->generating"]
  diagram-sharing:
    states: [private, shared]
    transitions: ["private->shared", "shared->private"]
```

## Requirements

### DGM-001 Generate a diagram from a prompt

The user picks a diagram type, writes a prompt (optionally with work-item context, attachments and knowledge
documents) and presses Generate. In Direct mode the client posts to `api/GPT/{aiService}/Mermaid?stream=true`; the
call answers 200 with `{success: true, conversationId, redisStreamId}` and the Mermaid code streams over SignalR
(`notify`, target `CreateDiagram`), ending with the full JSON envelope `{"title", "mermaidCode", "explanation"}` and
`$eos$`. The client renders the diagram, sets its title (breadcrumb, publish title) and saves a new record (DGM-013).
In agent mode the client calls the agent endpoint instead (agent harness).

- **Contract (DGM-Q01, agreed 3 Dec 2026 (Saim Irshad)).** The 200 means "accepted" only. Direct mode and agent mode
  return the same `{title, mermaidCode, explanation}` envelope. Frames are sent to the SignalR connection that made
  the call; they are not looked up by conversationId.
- **Empty prompt and unknown service (DGM-Q05, agreed).** The server answers 400 "Prompt is empty." for an empty
  query and 400 "Unknown AI service." for an unknown service name, before any credit check. The client already
  disables Generate for an empty prompt, except when work-item context is selected: then an empty user prompt is
  allowed by design, because the query carries the context. Code today: F16.
- **Failure before the first chunk (DGM-Q03, agreed, confirmed as a bug).** An error frame with the reason ends the
  stream; the user sees "The diagram could not be generated. Please try again." with the reason under See details.
  Code today: F2.
- **Stray frames (DGM-Q43, agreed).** Frames for a run that is not generating (an end marker for a run never started,
  a second end marker, chunks or an error frame after a failure or after Stop) are ignored: the canvas does not
  change, no message is shown, nothing is saved. Code today: F17.
- **Token expiry (DGM-Q44, answered 3 Dec 2026 (Saim Irshad)).** A generation already accepted by the server finishes
  and is shown. A save or publish that answers 401 because the Azure DevOps token expired is retried once with a
  fresh token from the SDK; if that fails too, the user is told to reload (the text is round-2 DGM-Q69). Nothing is
  half-saved: the save is a single write. Code today: F18.
- **Two runs, reload (DGM-Q45, answered 3 Dec 2026 (Saim Irshad)).** Two runs of one user (two tabs, or a second API
  call) go on independently; each stream reaches only the connection that started it. A reload ends the client side
  of the run: nothing from it is saved and the attachments list is reset (the uploaded files stay in the server cache
  until they expire). Tokens used are charged once the credit fix is in (DGM-005, F4).

```yaml
id: DGM-001
title: Generate a diagram from a prompt
priority: P1
type: functional
state_machine: diagram-generation
transitions: ["idle->generating", "generating->done"]
acceptance:
  - "Given a signed-in user with credits, when they choose a diagram type, enter a prompt and press Generate, then the request is accepted (200, success true: 'accepted' only) and the Mermaid code streams to the SignalR connection that made the call until the end-of-stream marker."
  - "Given the stream ended normally, then the diagram is drawn from the returned Mermaid code, its title is the title in the reply (or one derived from the prompt), and the explanation tab shows the returned explanation."
  - "Given the same prompt in Direct mode and in agent mode, then both return the envelope {title, mermaidCode, explanation}."
  - "Given a diagram is already on the canvas, when the user presses Generate again, then the user is asked to confirm that a new thread will be created, and nothing is sent until they confirm."
  - "Given a generation is already running for this user, when they press Generate again, then the button is disabled until the run ends (client)."
  - "Given the prompt is empty and work-item context is off, then Generate is disabled (client)."
  - "Given a run is not generating (never started, done, failed or stopped), when a chunk, an end marker or an error frame for it arrives, then it is ignored: the canvas does not change, no message is shown and nothing is saved (DGM-Q43)."
  - "Given a run was accepted and the Azure DevOps token then expires, then the run finishes and is shown; the automatic save that answers 401 is retried once with a fresh token; if that fails too, the user is told to reload and nothing is half-saved (DGM-Q44)."
  - "Given two runs of one user at once (two tabs, or a second API call), then both go on independently and each stream reaches only the connection that started it (DGM-Q45)."
  - "Given a run is streaming, when the user reloads or leaves the page, then nothing from the run is saved and the attachments list is empty after the reload (DGM-Q45)."
inputs:
  - name: prompt (Query)
    valid: "1 to 900,000 characters after the module adds its template, work-item context and type"
    invalid:
      - class: empty prompt
        expect: "400 'Prompt is empty.', before the credit check; nothing generated, no credit used (DGM-Q05; code today F16)."
      - class: over 900,000 characters
        expect: "400 validation problem from the framework, nothing generated, no credit used."
  - name: aiService (route)
    valid: "a service the organization may use (AzureAI, OpenAI, AmazonAI or the organization's own LLM service)"
    invalid:
      - class: unknown service name
        expect: "400 'Unknown AI service.', before the credit check; nothing generated, no credit used (DGM-Q05; code today F16)."
roles:
  allowed: [owner]
  denied: [anonymous]
failures:
  - key: provider-error
    when: the AI provider fails during the stream
    expect: "An error frame reaches the client; the user sees the localized 'The diagram could not be generated' message with the provider's reason under See details; a new diagram returns to the Prompt tab; nothing is saved."
  - key: pre-stream-failure
    when: the knowledge search or model client fails before the first chunk
    expect: "An error frame with the reason ends the stream; the user sees 'The diagram could not be generated. Please try again.' with the reason under See details; nothing is saved (DGM-Q03; code today F2)."
risks: [RC-EXT-429, RC-TOKEN-EXPIRY, RC-STORE-VARIANCE]
gaps:
  - "DGM-Q69: when the fresh-token retry after a 401 also fails (DGM-Q44), what exactly does the message telling the user to reload say?"
sources:
  code: ["MR.CoPilot.Server/Controllers/GPTController.cs#AskForMermaidCodeWithAssistant", "MR.CoPilot.Server/Repository/GptRepository.cs#AskForMermaidCodeWithAssistantStream", "MR.CoPilot.Server/Repository/GptRepository.cs#AskForMermaidCodeWithAssistantStreamCore", "mr.copilot.client/src/modules/DiagramModule.tsx#onCreateDiagram", "mr.copilot.client/src/modules/DiagramModule.tsx#createDiagram", "mr.copilot.client/src/modules/DiagramModule.tsx#mermaidPromptProcessing", "mr.copilot.client/src/modules/DiagramModule.tsx#updateMemrmaidResponse"]
  intent: ["DGM-Q01, agreed 3 Dec 2026 (Saim Irshad): 200 means accepted; one envelope in both modes; frames go to the calling connection", "DGM-Q03, agreed 3 Dec 2026 (Saim Irshad): an error frame ends the stream", "DGM-Q05, agreed 3 Dec 2026 (Saim Irshad): 400 Prompt is empty. / Unknown AI service.", "DGM-Q43, agreed 3 Dec 2026 (Saim Irshad): stray frames ignored", "DGM-Q44, answered 3 Dec 2026 (Saim Irshad): fresh token on 401, retry once, else reload", "DGM-Q45, answered 3 Dec 2026 (Saim Irshad): runs independent; reload saves nothing", "DGM-M11, agreed 3 Dec 2026 (Saim Irshad)", "docs/artifacts4devops/research/24-diagram-module-survey.md (section 2)", "en.json diagramModule.existingDiagramDialog.generateMessage", "PR 8220 (agent-mode routing)"]
  verified: 2026-12-03
```

### DGM-002 Choose a diagram type

Eight types are offered: Flowchart, Sequence, Entity Relationship, Class, State, Mindmap, Journey and C4 Context. Each
card has a description and a starting prompt with a `<System/Application Name>` placeholder; the chosen type goes into
the prompt sent to the model. Flowchart is the default.

**Types (DGM-Q06, answered 3 Dec 2026 (Syed Baqar)).** The eight types are intentional, and five more types have
been added since; when the user picks a type, only that type is generated. Which five, and in which build, is
round-2 DGM-Q59 (F30). What opens for a stored record whose type is not enabled is round-2 DGM-Q60.

```yaml
id: DGM-002
title: Choose a diagram type
priority: P2
type: functional
acceptance:
  - "Given the Prompt tab, when the user opens the type picker, then exactly the enabled types are offered, each with its description: the eight above, plus the five added since (DGM-Q06; named in round-2 DGM-Q59)."
  - "Given the user picks a type and presses Use this type, then the prompt box is filled with that type's starting prompt (unless the user already edited it) and the generated diagram is of that type."
  - "Given the user picked a type and the prompt asks for a different kind of diagram, when they generate, then the diagram is of the picked type (DGM-Q06)."
  - "Given no type was chosen, when the user generates, then a Flowchart is generated."
inputs:
  - name: diagramType
    valid: one of the enabled types
    invalid:
      - class: a disabled or unknown type (for example Gantt, from an old record)
        expect: "Not decided (round-2 DGM-Q60)."
roles:
  allowed: [owner]
  denied: [anonymous]
failures:
  - key: wrong-type-returned
    when: the model returns a different diagram type from the one chosen
    expect: "Only the selected type is generated: the diagram shown is of the picked type (DGM-Q06)."
risks: [RC-DISPLAY-STRING]
gaps:
  - "DGM-Q59: DGM-Q06 says five more diagram types were added to the eight: which five, in which build, and are they in the build being certified?"
  - "DGM-Q60: what opens for a stored record whose diagram type is no longer enabled or unknown (for example Gantt from an old record), and what does a request naming such a type generate?"
sources:
  code: ["mr.copilot.client/src/models/DiagramModule/DiagramTypes.ts#findDiagramType", "mr.copilot.client/src/modules/DiagramModule.tsx#getDefaultPromptTextForType", "mr.copilot.client/src/components/DiagramModule/DiagramPromptPanel.tsx"]
  intent: ["DGM-Q06, answered 3 Dec 2026 (Syed Baqar): the eight are intended, five more added, only the selected type is generated", "en.json diagramModule.types.*, diagramModule.prompts.*, diagramModule.cardDescriptions.*", "PR 8845 (diagram-type fidelity)"]
  verified: 2026-12-03
```

### DGM-003 Work-item context

The user may select work items and fields; their ID, title, type and the selected field values are added to the
prompt. The context can be switched off ("Turned off - prompt only"). Opening a work item that already has a diagram
offers to switch to that history thread or create one.

- **No fixed item limit (DGM-Q07, answered 3 Dec 2026 (Syed Baqar)).** There is no limit on the number of work items:
  what fits depends on the whole context (the user's prompt, the system prompt and the work-item data). The server's
  900,000-character limit on the query (DGM-001) still applies. What the user sees when an item cannot be read, or
  when the context is too large, is round-2 DGM-Q61.
- **Edge cases (DGM-Q46, agreed 3 Dec 2026 (Saim Irshad), as target behaviour).** Context on with no item selected
  generates from the prompt alone with that footnote; empty fields are left out; the values read at Generate time are
  sent; each item is sent once; dates are written in ISO 8601 (UTC). Certify confirms the date format in testing
  (F29).
- **Token expiry (DGM-Q44).** As DGM-001: the run finishes; a save that answers 401 is retried once with a fresh token
  (F18).

```yaml
id: DGM-003
title: Generate with work-item context
priority: P2
type: functional
acceptance:
  - "Given work items are selected and context is on, when the user generates, then the prompt sent carries each item's ID, Title, Work Item Type and the selected fields, and the footnote says how many items are read."
  - "Given context is switched off, when the user generates, then no work-item data is sent and the footnote says the diagram is generated from the prompt alone."
  - "Given context is on and no item is selected, when the user generates, then the diagram is generated from the prompt alone and the footnote says so (DGM-Q46)."
  - "Given a selected field is empty, then it is left out of the prompt; given an item changed in Azure DevOps after it was selected, then the values read at Generate time are sent; given the same item is selected twice, then it is sent once; date fields are written in ISO 8601 (UTC) (DGM-Q46)."
  - "Given more work items are selected than any fixed number, when the prompt with their context stays under the query limit, then the diagram is generated from all of them (no fixed item limit, DGM-Q07)."
  - "Given the opened work item already holds a diagram that is in the user's history, then the user is asked whether to switch to that thread; if not in history, whether to create a thread for it."
inputs:
  - name: selected work items
    valid: "work items the user can read in the current project"
    invalid:
      - class: a work item deleted or no longer readable
        expect: "Not decided (round-2 DGM-Q61)."
      - class: so many items or fields that the prompt passes the 900,000-character limit
        expect: "400 validation problem from the framework (the query limit of DGM-001), nothing generated, no credit used; there is no fixed item limit (DGM-Q07). The message the user sees is round-2 DGM-Q61."
roles:
  allowed: [owner]
  denied: [anonymous]
failures:
  - key: workitem-read-fails
    when: reading the work items from Azure DevOps fails
    expect: "Not decided (round-2 DGM-Q61)."
risks: [RC-LINK-LOOKUP, RC-WIT-ONPREM]
gaps:
  - "DGM-Q61: when a selected work item cannot be read (deleted, no permission, Azure DevOps 429 or 5xx), is it skipped and named, or does generation stop, and what does the user see when the prompt with the work-item context is too large?"
sources:
  code: ["mr.copilot.client/src/modules/DiagramModule.tsx#createDiagram", "mr.copilot.client/src/modules/DiagramModule.tsx#getSelectedHtmlFieldValues", "mr.copilot.client/src/components/DiagramModule/DiagramWorkItemContextPanel.tsx"]
  intent: ["DGM-Q07, answered 3 Dec 2026 (Syed Baqar): no fixed limit on work items; the context size decides", "DGM-Q46, agreed 3 Dec 2026 (Saim Irshad): as target behaviour; Certify confirms the date format", "DGM-Q44, answered 3 Dec 2026 (Saim Irshad)", "en.json diagramModule.workItemContext*, diagramModule.footNote*, diagramModule.existingDiagramDialog.*", "PR 7613, PR 7651 (work-item context)"]
  verified: 2026-12-03
```

### DGM-004 Attachments and organization knowledge in generation

Uploaded files (attachments key) and, when data retrieval is on, the organization's and team's knowledge documents
(BYOD) are searched and the best snippets added to the model context, plus the built-in Mermaid reference documents.

- **Expired files (DGM-Q10, agreed 3 Dec 2026 (Syed Baqar)).** Generation goes on without them, and the user sees
  "Your attached files have expired. Attach them again to use them." Code today: F31.
- **Edge cases (DGM-Q47, agreed 3 Dec 2026 (Saim Irshad), as target behaviour, with DGM-Q10 for an expired key).** A
  malformed or empty attachments key is treated as no attachments; the count and size limits are the shared upload
  limits (owned by the shared attachments home, DGM-M6); a file that cannot be used (fails to index, deleted during
  generation) is skipped and named in a notice (text: round-2 DGM-Q70); with data retrieval on and no knowledge
  documents, the diagram is generated without them; each file's use is recorded once in the record (F29).
- **Search down (DGM-Q03).** A knowledge-search failure before the first chunk ends the stream with an error frame, as
  DGM-001 (F2).
- **Reload (DGM-Q45).** A reload resets the attachments list; the uploaded files stay in the server cache until they
  expire.

```yaml
id: DGM-004
title: Use attachments and knowledge documents in generation
priority: P2
type: functional
acceptance:
  - "Given the user attached files to the prompt, when they generate, then content from those files is used and the footnote counts the attached files."
  - "Given data retrieval is enabled for the organization (and selected, where the checkbox is shown), when the user generates, then the organization's knowledge documents (and the project team's, where enabled) are searched."
  - "Given data retrieval is on and the organization has no knowledge documents, when the user generates, then the diagram is generated without them (DGM-Q47)."
  - "Given one of several attached files cannot be used (it fails to index or is deleted during generation), when the user generates, then the other files are used and the skipped file is named in a notice (DGM-Q47)."
  - "Given a malformed or empty attachments key, when the user generates, then generation runs as with no attachments (DGM-Q47)."
  - "Given the same files are used by a generation, then each file's use is recorded once in the record (DGM-Q47)."
  - "Given the user starts a New Diagram, or reloads the page, then files attached to the previous thread are not carried over (DGM-Q45)."
inputs:
  - name: customFilesKey
    valid: "the key of files the user uploaded for this prompt, still in the cache, within the shared upload limits (DGM-M6)"
    invalid:
      - class: expired key
        expect: "The client is told the files are gone (FilePartitionKeyNotExist); generation continues without them and the user sees 'Your attached files have expired. Attach them again to use them.' (DGM-Q10; code today F31)."
      - class: another user's key
        expect: "Not decided (DGM-Q09)."
roles:
  allowed: [owner]
  denied: [anonymous, other-org-user]
failures:
  - key: search-down
    when: the vector store or embedding service is unavailable
    expect: "An error frame with the reason ends the stream; the user sees 'The diagram could not be generated. Please try again.' with the reason under See details; nothing is saved (DGM-Q03; code today F2)."
risks: [RC-CHAT-ATTACH-LEAK]
gaps:
  - "DGM-Q08: held security question S1 (with the Certify owner)"
  - "DGM-Q09: held security question S2 (with the Certify owner)"
  - "DGM-Q70: what exactly does the notice say that names an attached file skipped because it could not be used (DGM-Q47)?"
sources:
  code: ["MR.CoPilot.Server/Repository/GptRepository.cs#AskForMermaidCodeWithAssistantStreamCore", "mr.copilot.client/src/modules/DiagramModule.tsx#shouldUseAssistant", "mr.copilot.client/src/modules/DiagramModule.tsx#getUploadedImagesInfo"]
  intent: ["DGM-Q10, agreed 3 Dec 2026 (Syed Baqar): generate without the files, with the notice", "DGM-Q47, agreed 3 Dec 2026 (Saim Irshad): as target behaviour; shared upload limits", "DGM-Q03, agreed 3 Dec 2026 (Saim Irshad)", "DGM-Q44, answered 3 Dec 2026 (Saim Irshad)", "DGM-Q45, answered 3 Dec 2026 (Saim Irshad): a reload resets the attachments list", "DGM-M6, agreed 3 Dec 2026 (Saim Irshad)", "en.json diagramModule.uploadFile.userInstructions, diagramModule.footNotePromptAndFiles*", "Bug 46358 (PR 9339), Bug 46336 (PR 9324)"]
  verified: 2026-12-03
```

### DGM-005 Credits for diagram generation

Before generating, the user's credits (credit system) or tokens (legacy) are checked. A refusal is pushed to the
client and the call answers 400 with the reason.

- **Charge (DGM-Q11, agreed 3 Dec 2026 (Syed Baqar)).** Direct-mode generation charges like the other modules: one
  deduction per completed run, keyed on the generation id, so a retry is not charged twice. Code today: no deduction
  (F4).
- **Both deployments (DGM-Q48, agreed 3 Dec 2026 (Saim Irshad)).** The same credit check and charge apply on Azure
  DevOps Services and on Azure DevOps Server.
- **After Stop (DGM-Q14, agreed 3 Dec 2026 (Syed Baqar)).** The tokens used before Stop are charged (DGM-007).
- **Token expiry (DGM-Q44).** A run accepted before the Azure DevOps token expired finishes and is charged once.
- The cross-module charging rule (whether a run is charged on Stop, on a failure, or for an empty answer) is being
  confirmed with Amar Gangwani, the business owner of Licensing and credits; this requirement follows that rule once
  it is confirmed.

```yaml
id: DGM-005
title: Check and charge credits for diagram generation
priority: P1
type: functional
acceptance:
  - "Given the credit system is on and the user has no credits left, when they generate, then the call answers 400 with the reason (default 'Insufficient credits to run this action.'), the reason is shown, nothing is generated."
  - "Given a generation completed, then the credits (or tokens) for it are charged once to the user's organization, keyed on the generation id (DGM-Q11; code today F4)."
  - "Given the same generation id is retried, then it is not charged a second time (DGM-Q11)."
  - "Given two runs of one user complete at once, then each is charged once (DGM-Q11, DGM-Q45)."
  - "Given Azure DevOps Server (on-premises), then the same credit check and charge apply as on Azure DevOps Services (DGM-Q48)."
roles:
  allowed: [owner]
  denied: [anonymous]
failures:
  - key: no-credits
    when: the credit check refuses
    expect: "400 with the reason; a notify frame carries it; nothing is generated or charged."
  - key: credit-service-down
    when: the credit service cannot be reached
    expect: "Not decided (DGM-Q12)."
risks: [RC-LIC-MISSED-DEDUCTION, RC-LIC-BILLING-IDENTITY]
gaps:
  - "DGM-Q12: held security question S5 (with the Certify owner)"
sources:
  code: ["MR.CoPilot.Server/Repository/GptRepository.cs#ValidateTokenUsage", "MR.CoPilot.Server/Repository/GptRepository.cs#AskForMermaidCodeWithAssistantStreamCore", "MR.CoPilot.Server/Controllers/GPTController.cs#AskForMermaidCodeWithAssistant"]
  intent: ["DGM-Q11, agreed 3 Dec 2026 (Syed Baqar): deduct once per completed run, keyed on the generation id", "DGM-Q48, agreed 3 Dec 2026 (Saim Irshad): the same check and charge on Services and Server", "DGM-Q14, agreed 3 Dec 2026 (Syed Baqar): tokens used before Stop are charged", "DGM-Q44, answered 3 Dec 2026 (Saim Irshad)", "Cross-module charging rule: being confirmed with Amar Gangwani (Licensing and credits)", "docs/knowledge/shared/C4D_A4D_12_credit_service.md"]
  verified: 2026-12-03
```

### DGM-006 Generation failures and how the stream ends

The stream ends with `$eos$` (normal), `$length$`, `$tool_calls$` or `$error$<reason>$`. The client shows a message for
each and resets the canvas.

- **No streaming (DGM-Q02, agreed 3 Dec 2026 (Saim Irshad), confirmed as a bug).** Models that cannot stream run
  without streaming and the whole result is sent as one frame; a request with stream=false is refused with 400
  "Diagram generation needs streaming." Code today: F1.
- **Bad reply (DGM-Q04, agreed, confirmed as a bug).** A reply that is not the expected JSON (or an empty reply) shows
  "The diagram could not be generated. Please try again."; a new diagram returns to the Prompt tab; nothing is saved.
  Code today: F3.
- **Output limit (DGM-Q13, answered 3 Dec 2026 (Syed Baqar)).** The general Copilot4DevOps output-length message is
  shown, the one every module uses ("Maximum length reached. Please try again later.", key
  `errors.maximumLengthReached`); round-2 DGM-Q62 confirms that this is the message meant.
- **429 (DGM-Q42).** The user sees "Too many requests. Please wait a minute and try again." Code today: F28.
- **Stray frames, token expiry, two runs (DGM-Q43, DGM-Q44, DGM-Q45).** As DGM-001: an error frame for a run that is
  not generating is ignored (F17).

```yaml
id: DGM-006
title: Report generation failures
priority: P1
type: functional
state_machine: diagram-generation
transitions: ["generating->failed", "failed->generating"]
acceptance:
  - "Given the provider stops because of the output limit, then the user sees the general Copilot4DevOps output-length message ('Maximum length reached. Please try again later.', DGM-Q13) and the partial diagram is not saved as complete."
  - "Given the selected model is not available, then the user sees 'The diagram was not generated: the AI model '<model>' isn't available.' and a new diagram returns to the Prompt tab."
  - "Given the reply is not valid Mermaid, then the canvas shows the render error and offers to regenerate (Regenerate on error)."
  - "Given the reply is not the expected JSON envelope, or is empty, then the user sees 'The diagram could not be generated. Please try again.', a new diagram returns to the Prompt tab and nothing is saved (DGM-Q04)."
  - "Given a model that cannot stream, when the user generates, then the whole result arrives as one frame followed by the end marker and the diagram is drawn (DGM-Q02)."
  - "Given a run is not generating (idle, done, failed or stopped), when an error frame for it arrives, then it is ignored: no message, the canvas does not change (DGM-Q43)."
  - "Given a 429 from the generation limit, then the user sees 'Too many requests. Please wait a minute and try again.' (DGM-Q42)."
  - "Given a failure, when the user presses Generate again, then a new run starts normally."
roles:
  allowed: [owner]
  denied: [anonymous]
failures:
  - key: no-stream
    when: the request asks for stream=false, or the model is one that cannot stream
    expect: "stream=false: 400 'Diagram generation needs streaming.', nothing generated. A model that cannot stream: it runs without streaming and the whole result is sent as one frame, then the end marker (DGM-Q02; code today F1)."
  - key: bad-reply
    when: the model reply is not the expected JSON envelope
    expect: "'The diagram could not be generated. Please try again.'; a new diagram returns to the Prompt tab; nothing is saved (DGM-Q04; code today F3)."
  - key: throttled
    when: more than 200 generation calls a minute from one organization and IP address
    expect: "429 'Too many requests. Please try again later.' and nothing generated; the user sees 'Too many requests. Please wait a minute and try again.' (DGM-Q42; code today F28)."
  - key: invalid-operation
    when: the server raises a refusal (credits)
    expect: "400 with the reason text."
risks: [RC-HAR-RAW-PROTOCOL-TEXT, RC-EXT-429]
gaps:
  - "DGM-Q62: DGM-Q13 says the general Copilot output-length message should be shown: is that 'Maximum length reached. Please try again later.' (errors.maximumLengthReached), localized, or another text?"
sources:
  code: ["MR.CoPilot.Server/Controllers/GPTController.cs#AskForMermaidCodeWithAssistant", "MR.CoPilot.Server/Repository/GptRepository.cs#AskForMermaidCodeWithAssistantCore", "MR.CoPilot.Server/Repository/GptRepository.cs#AskForMermaidCodeWithAssistantStreamCore", "mr.copilot.client/src/modules/DiagramModule.tsx#handleDiagramStreamFailure", "mr.copilot.client/src/components/DiagramModule/diagramFailureToast.ts", "mr.copilot.client/src/components/DiagramModule/diagramStreamFailure.ts"]
  intent: ["DGM-Q02, agreed 3 Dec 2026 (Saim Irshad): no-stream models in one frame; stream=false refused", "DGM-Q04, agreed 3 Dec 2026 (Saim Irshad)", "DGM-Q13, answered 3 Dec 2026 (Syed Baqar): the general Copilot output-length message", "DGM-Q42, answered 3 Dec 2026 (Saim Irshad)", "DGM-Q43, agreed 3 Dec 2026 (Saim Irshad)", "DGM-Q44, answered 3 Dec 2026 (Saim Irshad)", "DGM-Q45, answered 3 Dec 2026 (Saim Irshad)", "en.json diagramModule.error.*, errors.maximumLengthReached", "PR 8656, PR 7208 (strict Mermaid validity)", "Bug 46318 (PR 9316)"]
  verified: 2026-12-03
```

### DGM-007 Stop a generation

- **After Stop (DGM-Q14, agreed 3 Dec 2026 (Syed Baqar)).** Nothing more is sent and nothing is saved; the tokens
  already used are charged (with the credit fix, F4). Code today: the server still sends the partial text with the
  normal end marker (F5). The cross-module charging rule (whether a run is charged on Stop, on a failure, or for an
  empty answer) is being confirmed with Amar Gangwani, the business owner of Licensing and credits.
- **How Stop travels (DGM-Q49, answered 3 Dec 2026 (Saim Irshad)).** Stop is sent over the caller's own SignalR
  connection for its generation id. The hub requires sign-in, so a Stop without sign-in never reaches it. The session
  manager records which connection started a run, and the hub ignores and logs a Stop from another caller (code today
  F19; the missing check is to be verified, F20). If the Stop call fails (or the sign-in has expired) the client still
  stops drawing; the Stop itself is not retried.
- **Two tabs, reload (DGM-Q45).** A Stop in one tab stops only that tab's run; a reload ends the client side of the
  run and saves nothing.

```yaml
id: DGM-007
title: Stop a diagram generation
priority: P2
type: functional
state_machine: diagram-generation
transitions: ["generating->stopped", "stopped->generating"]
acceptance:
  - "Given a generation is streaming, when the user presses Stop, then streaming stops, a new diagram returns to the Prompt tab, an update leaves the previous diagram unchanged and a sub-diagram falls back to its parent."
  - "Given a stopped run, then nothing from it is saved as a version, the server sends nothing more for it (no partial text, no end marker), and the tokens used before Stop are charged once (DGM-Q14)."
  - "Given no generation is running, then Stop is not offered."
  - "Given a Stop for a run arrives from a connection that did not start it, then it is ignored and logged and the run goes on (DGM-Q49)."
  - "Given the Stop call fails or the sign-in has expired, when the user presses Stop, then the client still stops drawing and does not retry the Stop (DGM-Q49)."
  - "Given two tabs each run a generation, when the user presses Stop in one, then only that tab's run stops (DGM-Q45)."
roles:
  allowed: [owner]
  denied: [anonymous]
failures:
  - key: late-chunks
    when: chunks arrive after Stop
    expect: "They are ignored; the canvas does not change."
risks: [RC-HAR-STOP-NOT-CANCEL, RC-CHAT-STREAM]
sources:
  code: ["mr.copilot.client/src/modules/DiagramModule.tsx#handleStopGenerate", "MR.CoPilot.Server/Repository/GptRepository.cs#AskForMermaidCodeWithAssistantStreamCore", "MR.CoPilot.Server/Controllers/GPTController.cs#AskForMermaidCodeWithAssistant"]
  intent: ["DGM-Q14, agreed 3 Dec 2026 (Syed Baqar): nothing more sent or saved after Stop; tokens used are charged", "DGM-Q49, answered 3 Dec 2026 (Saim Irshad): Stop over the caller's own connection; a Stop from another caller ignored and logged; no retry of the Stop", "DGM-Q45, answered 3 Dec 2026 (Saim Irshad)", "Cross-module charging rule: being confirmed with Amar Gangwani (Licensing and credits)"]
  verified: 2026-12-03
```

### DGM-008 Update or regenerate a diagram

The user can ask for a change to the current diagram (Update, sends the current Mermaid code with the instruction) or
regenerate it from the original prompt. Each result is a new version of the same diagram (DGM-010).

- **Team members (DGM-Q15, answered 3 Dec 2026 (Syed Baqar)).** The Shared Diagram tab is not supported in Diagram
  yet, so a team member does not update another user's diagram from the module. The server's contract for a team
  member's write (DGM-014, F15) is round-2 DGM-Q66.
- **Empty instruction (DGM-Q50, agreed 3 Dec 2026 (Saim Irshad)).** Send is disabled for an empty or whitespace-only
  instruction; the server answers 400 "Prompt is empty." as in DGM-Q05. Code today: spaces only are sent (F21).
- **Record gone (DGM-Q25, DGM-Q23).** When the record was deleted in another tab, the save of the new version answers
  404 "This diagram was not found."; the UI shows the message and keeps the canvas (F9).
- **Two tabs (DGM-Q26).** With sharing unsupported, only the owner's own tabs can write one record; their updates are
  last write wins with no version check, as today (round-2 DGM-Q67 confirms this is accepted).
- **Stray frames, token expiry, two runs, reload (DGM-Q43, DGM-Q44, DGM-Q45).** As DGM-001 (F17, F18).

```yaml
id: DGM-008
title: Update or regenerate a diagram
priority: P2
type: functional
state_machine: diagram-generation
transitions: ["done->generating", "generating->done"]
acceptance:
  - "Given a diagram on the canvas, when the user sends an update instruction, then the current Mermaid code and the instruction are sent and the reply replaces the canvas as a new version; the previous version stays selectable."
  - "Given a diagram on the canvas, when the user regenerates, then a new version is generated from the original prompt and type."
  - "Given an update, then the explanation and the sub-diagram list are marked as out of date ('The diagram has been modified. Please regenerate to view the latest explanation.')."
  - "Given an empty or whitespace-only instruction, then Send is disabled; sent to the API directly, it is refused with 400 'Prompt is empty.' (DGM-Q50)."
  - "Given the record was deleted in another tab, when an update finishes, then its save answers 404 'This diagram was not found.', the message is shown and the canvas is kept (DGM-Q25)."
  - "Given an update is running, when a chunk, end marker or error frame arrives for a run that is not generating, then it is ignored (DGM-Q43); when the user reloads, nothing from the update is saved (DGM-Q45)."
  - "Given a diagram of another user shared with the team, then a team member has no way to update it from the module (DGM-Q15)."
roles:
  allowed: [owner]
  denied: [anonymous, other-team-member, team-member]
failures:
  - key: update-fails
    when: the update run fails
    expect: "The previous diagram is kept unchanged and Send is enabled again."
gaps:
  - "DGM-Q66: the Shared Diagram tab is 'not supported in Diagram yet' (DGM-Q15, DGM-Q16, DGM-Q26, DGM-Q33), yet the Shared tab exists read-only and the server lets a team member replace a shared record (F15): is the Shared tab hidden in the certified build, is sharing (DGM-018) in scope, and must the server refuse a team member's update?"
  - "DGM-Q67: with sharing unsupported, two tabs of the same owner can still write one record: is last write wins with no warning accepted for this release?"
sources:
  code: ["mr.copilot.client/src/modules/DiagramModule.tsx#onUpdateDiagram", "mr.copilot.client/src/modules/DiagramModule.tsx#updateDiagram", "mr.copilot.client/src/modules/DiagramModule.tsx#updateRegenerateFlags"]
  intent: ["DGM-Q15, answered 3 Dec 2026 (Syed Baqar): the Shared Diagram tab is not supported in Diagram yet", "DGM-Q50, agreed 3 Dec 2026 (Saim Irshad): Send disabled for whitespace; 400 Prompt is empty.", "DGM-Q25, agreed 3 Dec 2026 (Saim Irshad)", "DGM-Q26, answered 3 Dec 2026 (Syed Baqar)", "DGM-Q43, agreed 3 Dec 2026 (Saim Irshad)", "DGM-Q44, answered 3 Dec 2026 (Saim Irshad)", "DGM-Q45, answered 3 Dec 2026 (Saim Irshad)", "en.json diagramModule.validation.diagramModifiedExplanation, diagramModule.regenerateExplanationMessage", "Bug 46678 (PR 9594)"]
  verified: 2026-12-03
```

### DGM-009 Edit the Mermaid source

The side pane shows the Mermaid source in an editor. Each edit that parses redraws the canvas; Save writes a version;
Download saves a `.mmd` file.

- **Source that does not parse or is too long (DGM-Q17, answered 3 Dec 2026 (Saim Irshad)).** A source that does not
  parse is already refused on Save (a toast, nothing saved); Save stays enabled and shows the toast. The 50,000-
  character cap is added in the client and in the server, with a message naming it (the text is round-2 DGM-Q71).
  Code today: no cap (F22).
- **Save twice, unsaved edits (DGM-Q51, agreed 3 Dec 2026 (Syed Baqar)).** No version is added when the source equals
  the newest version; leaving or reloading with unsaved edits asks for confirmation.
- **Team members (DGM-Q16, answered 3 Dec 2026 (Syed Baqar)).** Sharing is not supported in Diagram yet; the editor
  offers no editing of another user's diagram.
- **Record gone, two tabs (DGM-Q25, DGM-Q26).** A save into a record deleted in another tab answers 404 "This diagram
  was not found." and the edits are kept on the page (F9); two tabs of the owner are last write wins (round-2
  DGM-Q67).

```yaml
id: DGM-009
title: Edit the Mermaid source
priority: P2
type: functional
acceptance:
  - "Given the Code pane, when the user edits the source and it parses, then the canvas is redrawn without writing a version."
  - "Given an edited source, when the user presses Save, then a new version is added to the record."
  - "Given the source does not parse, when the user presses Save, then a toast says so and nothing is saved; Save stays enabled (DGM-Q17)."
  - "Given the source equals the newest version, when the user presses Save (again), then no version is added (DGM-Q51)."
  - "Given unsaved edits, when the user leaves or reloads the page, then they are asked to confirm (DGM-Q51)."
  - "Given the Code pane, when the user chooses Download .mmd, then a .mmd file with the current source is downloaded."
inputs:
  - name: Mermaid source
    valid: "Mermaid text that parses, up to 50,000 characters (Mermaid's limit)"
    invalid:
      - class: does not parse
        expect: "Save shows a toast that the source does not parse and saves nothing; Save stays enabled (DGM-Q17)."
      - class: over 50,000 characters
        expect: "Save is refused in the client with a message naming the 50,000-character limit; a save sent to the API directly is refused with 400 naming it; nothing is saved (DGM-Q17, DGM-Q18; code today F22)."
roles:
  allowed: [owner]
  denied: [anonymous, other-team-member]
failures:
  - key: save-fails
    when: the record save fails
    expect: "The user sees 'Failed to save current version' and the version is not shown as saved."
risks: [RC-CLIENT-ONLY-RULE, RC-THROTTLE-SAVE]
gaps:
  - "DGM-Q71: what exactly do the refusals naming each cap say (source over 50,000 characters, record over 2 MB, title over 200 characters, prompt over 100,000 characters), in the client and in the 400 body?"
sources:
  code: ["mr.copilot.client/src/components/DiagramModule/DiagramSidePanel.tsx", "mr.copilot.client/src/components/DiagramModule/aceMermaidMode.ts", "mr.copilot.client/src/modules/DiagramModule.tsx#validateMermaidSyntax"]
  intent: ["DGM-Q17, answered 3 Dec 2026 (Saim Irshad): parse failure already refused on Save; add the 50,000 cap on client and server", "DGM-Q51, agreed 3 Dec 2026 (Syed Baqar)", "DGM-Q16, answered 3 Dec 2026 (Syed Baqar)", "DGM-Q25, agreed 3 Dec 2026 (Saim Irshad)", "DGM-Q26, answered 3 Dec 2026 (Syed Baqar)", "docs/artifacts4devops/research/24-diagram-module-survey.md (Editing)", "en.json diagramModule.downloadMmd"]
  verified: 2026-12-03
```

### DGM-010 Versions and restore

Each diagram and sub-diagram keeps its Mermaid versions. The user can view an older version and restore it after a
confirmation; restoring appends a copy as the newest version (nothing is lost).

- **Caps (DGM-Q18, agreed 3 Dec 2026 (Syed Baqar)).** ADR-023's caps are adopted: 50,000 characters per source, 2 MB
  per record, and the newest 50 versions are kept per diagram (older ones are pruned); over a cap the save is refused
  with 400 naming it (text: round-2 DGM-Q71). The proposal's 100 diagrams per record conflicts with DGM-Q21 (no limit
  on sub-diagrams) and is round-2 DGM-Q63. Code today: none of these caps (F6).
- **Single version, reload (DGM-Q52, answered 3 Dec 2026 (Saim Irshad)).** The version navigation stays visible with
  one version (kept as is); Restore is disabled on the newest version; a reload shows the newest version.
- **Record gone, two tabs (DGM-Q25, DGM-Q26).** A restore into a record deleted elsewhere answers 404 "This diagram was
  not found." and the list is unchanged (F9); two tabs of the owner are last write wins (round-2 DGM-Q67).

```yaml
id: DGM-010
title: View and restore diagram versions
priority: P2
type: functional
acceptance:
  - "Given a diagram with several versions, when the user selects an older version, then the canvas shows it without changing the record."
  - "Given an older version is shown, when the user restores it and confirms, then it is added as the newest version and the version list selects it; the versions after it are kept."
  - "Given the user cancels the confirmation, then nothing changes."
  - "Given a diagram with one version, then the version navigation is shown and Restore is disabled; Restore is disabled on the newest version of any diagram (DGM-Q52)."
  - "Given a diagram with several versions, when the user reloads the page and reopens it, then the newest version is shown (DGM-Q52)."
  - "Given a diagram with 50 versions, when a 51st is saved, then the oldest is pruned and the newest 50 are kept (DGM-Q18)."
limits:
  - name: versions per diagram and record size
    value: "the newest 50 versions per diagram; 50,000 characters per source; 2 MB per record (ADR-023, DGM-Q18)"
    on_exceed: "A 51st version prunes the oldest; a source over 50,000 characters or a record over 2 MB is refused with 400 naming the cap and nothing changes (DGM-Q18; code today F6)."
roles:
  allowed: [owner]
  denied: [anonymous, other-team-member]
failures:
  - key: restore-save-fails
    when: saving the restored version fails
    expect: "'Failed to restore version' is shown and the version list is unchanged."
risks: [RC-THROTTLE-SAVE]
gaps:
  - "DGM-Q63: DGM-Q18 adopted a cap of 100 diagrams per record, while DGM-Q21 says there is no limit on sub-diagrams: which holds, and what does the user see over the cap?"
sources:
  code: ["mr.copilot.client/src/components/DiagramModule/DiagramCustomVersionNavigation.tsx", "MR.CoPilot.Server/Models/ModuleHistory/DiagramMermaid.cs"]
  intent: ["DGM-Q18, agreed 3 Dec 2026 (Syed Baqar): ADR-023's caps", "DGM-Q52, answered 3 Dec 2026 (Saim Irshad): navigation kept with one version; Restore disabled on the newest; reload shows the newest", "DGM-Q25, agreed 3 Dec 2026 (Saim Irshad)", "DGM-Q26, answered 3 Dec 2026 (Syed Baqar)", "Task 43533 (PR 7096): confirm before restoring a version", "docs/artifacts4devops/research/24-diagram-module-survey.md (Size)"]
  verified: 2026-12-03
```

### DGM-011 Explanation

```yaml
id: DGM-011
title: Explain a diagram
priority: P3
type: functional
acceptance:
  - "Given a diagram, when the user opens the Explanation tab, then the explanation returned with the diagram is shown; Regenerate produces a new one, an instruction updates it, and Copy copies it."
  - "Given the diagram changed after the explanation was made, then the tab says the explanation is out of date."
  - "Given a diagram, then it has one explanation text; a new explanation replaces the previous one and is not kept as a version (DGM-Q19)."
roles:
  allowed: [owner]
  denied: [anonymous]
failures:
  - key: explanation-fails
    when: the explanation run fails
    expect: "An error is shown and the previous explanation is kept."
sources:
  code: ["mr.copilot.client/src/modules/DiagramModule.tsx#generateExplanation", "mr.copilot.client/src/modules/DiagramModule.tsx#updateExplanation", "mr.copilot.client/src/modules/DiagramModule.tsx#copyExplanation", "mr.copilot.client/src/components/DiagramModule/DiagramExplanationPanel.tsx"]
  intent: ["DGM-Q19, agreed 3 Dec 2026 (Syed Baqar): one explanation per diagram, not versioned", "DGM-M5, agreed 3 Dec 2026 (Saim Irshad)", "en.json diagramModule.progress.*Explanation, diagramModule.errorCopyingExplanation", "Bug 44645 (PR 8113)"]
  verified: 2026-12-03
```

### DGM-012 Sub-diagrams

From a diagram the user lists its sub-workflows and generates a sub-diagram for each; a breadcrumb moves between
levels. Sub-diagrams require the diagram to be published to a work item first.

- **Publish first (DGM-Q20, agreed 3 Dec 2026 (Syed Baqar)).** The rule stays: a sub-diagram is linked under the
  published work item. What happens when that work item is deleted afterwards is round-2 DGM-Q65.
- **No count limit (DGM-Q21, answered 3 Dec 2026 (Syed Baqar)).** There is no limit on sub-diagrams (or levels) as of
  now; this conflicts with the 100-diagrams-per-record cap agreed in DGM-Q18 (round-2 DGM-Q63). Whether an empty or
  over-long title is still dropped without a message was not answered (round-2 DGM-Q64).
- **Edge cases (DGM-Q53, agreed 3 Dec 2026 (Saim Irshad)).** Titles are shown as plain text; a failed sub-diagram
  (provider failure or 429) falls back to its parent with the generation error message and nothing is saved; picking
  the same workflow again opens the existing sub-diagram; a reload opens the main diagram.
- **Token expiry, two tabs (DGM-Q44, DGM-Q26).** As DGM-001 (F18); two tabs of the owner are last write wins (round-2
  DGM-Q67).

```yaml
id: DGM-012
title: Generate sub-diagrams
priority: P2
type: functional
acceptance:
  - "Given a published diagram, when the user asks for sub-diagrams, then a list of workflows found in the diagram is shown ('<n> workflows found in the current diagram')."
  - "Given the list, when the user picks one, then a sub-diagram is generated, linked to its parent, shown with a breadcrumb, and saved in the same record."
  - "Given a diagram that is not published, when the user asks for sub-diagrams, then the warning 'Please publish the work item to proceed with sub-diagrams.' is shown and nothing is generated."
  - "Given a diagram, then any number of sub-diagrams and levels can be made (no count limit, DGM-Q21)."
  - "Given a sub-diagram title with markup, then it is shown as plain text (DGM-Q53)."
  - "Given a sub-diagram generation fails (provider failure or 429), then the view falls back to its parent with the generation error message and nothing is saved; other sub-diagrams are unaffected (DGM-Q53)."
  - "Given a workflow that already has a sub-diagram, when the user picks it again, then the existing sub-diagram opens and nothing is generated (DGM-Q53)."
  - "Given a sub-diagram is open, when the user reloads the page and reopens the record, then the main diagram opens (DGM-Q53)."
inputs:
  - name: sub-diagram title
    valid: "1 to 200 characters"
    invalid:
      - class: empty or over 200 characters
        expect: "The entry is dropped from the list without a message (code today; round-2 DGM-Q64)."
roles:
  allowed: [owner]
  denied: [anonymous, other-team-member]
failures:
  - key: list-fails
    when: no sub-diagrams can be found
    expect: "'Sub diagrams not found!' is shown."
gaps:
  - "DGM-Q64: an empty or over-200-character sub-diagram title is dropped from the list without a message today (DGM-Q21 left it open): keep that, or shorten an over-long title and tell the user, and how are titles with characters the client removes shown?"
  - "DGM-Q65: when the work item a diagram was published to is deleted (or the link removed) afterwards, may sub-diagrams still be made, and what does the user see?"
sources:
  code: ["mr.copilot.client/src/modules/DiagramModule.tsx#onGenerateSubDiagrams", "mr.copilot.client/src/modules/DiagramModule.tsx#onSubDiagram", "mr.copilot.client/src/modules/DiagramModule.tsx#sanitizeSubDiagramTitle", "mr.copilot.client/src/modules/DiagramModule.tsx#generateSubDiagram", "mr.copilot.client/src/components/DiagramModule/DiagramBreadCrumbControl.tsx"]
  intent: ["DGM-Q20, agreed 3 Dec 2026 (Syed Baqar): keep the publish-first rule", "DGM-Q21, answered 3 Dec 2026 (Syed Baqar): no limit on sub-diagrams as of now", "DGM-Q53, agreed 3 Dec 2026 (Saim Irshad)", "DGM-Q44, answered 3 Dec 2026 (Saim Irshad)", "DGM-Q26, answered 3 Dec 2026 (Syed Baqar)", "en.json diagramModule.validation.publishRequired, diagramModule.subDiagrams*", "Bug 43320 (PR 6968)"]
  verified: 2026-12-03
```

### DGM-013 Save a new diagram record

A new diagram is saved as a record of the module history (POST `api/ModuleHistory/diagram`). The server sets the
creator, the team, the project and the organization from the caller, gives a `temp_` or empty id a new id, and
answers the saved record.

- **Existing id (DGM-Q22, agreed 3 Dec 2026 (Saim Irshad), confirmed as a bug).** 409 "A diagram with this id already
  exists."; nothing written. Code today: F7.
- **Failed save (DGM-Q23, answered 3 Dec 2026 (Saim Irshad)).** A failed save never answers 200 `false`: a database
  failure answers 500 "The diagram could not be saved. Please try again.", a bad body 400; the UI shows the message
  and keeps the unsaved state. Today a database failure answers 400 "Invalid history entry format", the wrong code and
  the wrong message (F8).
- **Limits (DGM-Q24, agreed 3 Dec 2026 (Syed Baqar)).** Title 200 characters, prompt 100,000 characters, record 2 MB;
  over a limit 400 naming it (text: round-2 DGM-Q71). Code today: no limit (F23).
- **Overwrite of a vanished id (DGM-Q54, answered 3 Dec 2026 (Saim Irshad)).** Today it is stored as a new record
  (upsert) with the caller as creator. Refusing it with 404 is a one-line change the dev owner will make only after
  confirming no client flow relies on the upsert; the decision is round-2 DGM-Q68.
- **Two tabs (DGM-Q26).** Two overwrites of one record by the owner's own tabs are last write wins (round-2 DGM-Q67).

```yaml
id: DGM-013
title: Save a new diagram record
priority: P1
type: functional
acceptance:
  - "Given a generated diagram, when the client saves it, then a record is stored with the caller as creator and the caller's team, project and organization, and the response is the saved record with its id."
  - "Given the body names another creator or team, when the record is saved new, then the stored creator and organization are the caller's."
  - "Given isOverwrite and an id the caller owns, when the record is saved, then the stored record is replaced and keeps its creation date and creator."
  - "Given an id that already exists and no isOverwrite, then 409 'A diagram with this id already exists.' and nothing is written (DGM-Q22)."
  - "Given the database write fails, then 500 'The diagram could not be saved. Please try again.'; the UI shows it and keeps the unsaved state; a failed save never answers 200 false (DGM-Q23)."
  - "Given a title of 200 characters, a prompt of 100,000 characters and a record of 2 MB, then the save is accepted; one character or byte more is refused with 400 naming the limit (DGM-Q24)."
inputs:
  - name: history entry body
    valid: "a diagram record (title, promptText, itemData, subDiagrams, attachmentsJson) within the limits below"
    invalid:
      - class: missing body
        expect: "400 'History entry cannot be null.', nothing stored."
      - class: body that is not a diagram record
        expect: "400 'Invalid diagram history entry format. Please ensure all required properties are provided with correct names and types.', nothing stored."
      - class: id that already exists, without isOverwrite
        expect: "409 'A diagram with this id already exists.', nothing written (DGM-Q22; code today F7)."
      - class: isOverwrite on an id owned by someone else
        expect: "404 'History entry with ID '<id>' not found.', nothing changed."
  - name: projectid and userid headers
    valid: present
    invalid:
      - class: missing
        expect: "400 'ProjectId, and UserId are required in request headers.', nothing stored."
limits:
  - name: title, prompt and record size
    value: "title 200 characters; prompt 100,000 characters; record 2 MB (DGM-Q24)"
    on_exceed: "400 naming the limit; nothing stored (DGM-Q24; code today F23)."
roles:
  allowed: [owner]
  denied: [anonymous, team-member, other-team-member, other-org-user]
failures:
  - key: store-error
    when: the database write fails
    expect: "500 'The diagram could not be saved. Please try again.'; the UI shows it and keeps the unsaved state (DGM-Q23; code today F8)."
risks: [RC-THROTTLE-SAVE, RC-STORE-VARIANCE]
gaps:
  - "DGM-Q68: DGM-Q54 left the choice open: is a save with isOverwrite and an id that no longer exists (deleted in another tab) stored as a new record, as today, or refused with 404?"
sources:
  code: ["MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#SaveModuleHistoryByType", "MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#SaveModuleHistory", "MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#KeepStoredOnReplace", "mr.copilot.client/src/models/ModuleHistory/ModuleHistoryServiceUtility.ts#saveModuleHistory"]
  intent: ["DGM-Q22, agreed 3 Dec 2026 (Saim Irshad): 409", "DGM-Q23, answered 3 Dec 2026 (Saim Irshad): 500 on a database failure, never 200 false", "DGM-Q24, agreed 3 Dec 2026 (Syed Baqar): title 200, prompt 100,000, record 2 MB", "DGM-Q54, answered 3 Dec 2026 (Saim Irshad): stored as a new record today", "DGM-Q26, answered 3 Dec 2026 (Syed Baqar)", "DGM-M4, agreed 3 Dec 2026 (Saim Irshad)", "docs/security/vapt-rollout-notes.md (V-06)", "docs/artifacts4devops/research/24-diagram-module-survey.md (section 3)"]
  verified: 2026-12-03
```

### DGM-014 Update a diagram record

Every new version, explanation, sub-diagram and chat thread is written with PUT `api/ModuleHistory/diagram`, which
replaces the whole record. The owner, and a team member on a record shared with the team, may update it; the stored
creator, team, organization and (for a team member) the sharing are kept.

- **Missing record, unchanged update (DGM-Q25, agreed 3 Dec 2026 (Saim Irshad), confirmed as a bug).** A missing
  record answers 404 "This diagram was not found."; an update that changes nothing answers 200 `true`. Code today:
  F8, F9.
- **Failed update (DGM-Q23).** As DGM-013: 500 "The diagram could not be saved. Please try again.", never 200
  `false` (F8).
- **Message (DGM-Q27, agreed, confirmed as a typo).** "Invalid diagram history entry format. Please ensure all
  required properties are provided with correct names and types." (F10).
- **Two writers (DGM-Q26, answered 3 Dec 2026 (Syed Baqar)).** The Shared Diagram tab is not supported in Diagram yet,
  so the concurrent writers are the owner's own tabs: last write wins with no version check, as today (round-2
  DGM-Q67). Whether the server keeps the team member's write below (D8) is round-2 DGM-Q66 (F15).
- **Limits (DGM-Q18, DGM-Q24).** The record caps of DGM-010 and DGM-013 apply to updates too (F6, F23).

```yaml
id: DGM-014
title: Update a diagram record
priority: P1
type: functional
acceptance:
  - "Given the owner's record, when the client sends the updated record, then it replaces the stored one, the modified date and modifier are set, and the response is true."
  - "Given the owner's record, when the client sends it unchanged, then the response is 200 true (DGM-Q25)."
  - "Given a record shared with the team, when a team member updates it, then the content is replaced but the creator, team, organization and sharing stay as stored (server contract, D8; round-2 DGM-Q66)."
  - "Given a record of another user that is not shared with the caller's team, when the caller updates it, then 404 and nothing changes."
  - "Given two tabs of the owner update one record, then the later write wins and no error is shown (DGM-Q26; round-2 DGM-Q67)."
inputs:
  - name: record id
    valid: id of a record the caller may write
    invalid:
      - class: missing id
        expect: "400 'History entry ID is required for updates.', nothing changed."
      - class: id that does not exist
        expect: "404 'This diagram was not found.', nothing created (DGM-Q25; code today F9)."
  - name: history entry body
    valid: a diagram record within the caps of DGM-010 and DGM-013
    invalid:
      - class: body that is not a diagram record
        expect: "400 'Invalid diagram history entry format. Please ensure all required properties are provided with correct names and types.', nothing changed (DGM-Q27; code today F10)."
roles:
  allowed: [owner, team-member]
  denied: [anonymous, other-team-member, other-org-user]
failures:
  - key: concurrent-update
    when: two tabs update the same record at once
    expect: "Last write wins, with no version check and no message (DGM-Q26; round-2 DGM-Q67)."
  - key: store-error
    when: the database write fails
    expect: "500 'The diagram could not be saved. Please try again.'; the UI shows it and keeps the unsaved state (DGM-Q23; code today F8)."
risks: [RC-THROTTLE-SAVE, RC-STORE-VARIANCE]
sources:
  code: ["MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#UpdateModuleHistoryByType", "MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#UpdateFailureResult", "MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#UpdateModuleHistory", "mr.copilot.client/src/models/ModuleHistory/ModuleHistoryServiceUtility.ts#updateModuleHistory"]
  intent: ["DGM-Q25, agreed 3 Dec 2026 (Saim Irshad): 404 This diagram was not found.; unchanged update 200 true", "DGM-Q23, answered 3 Dec 2026 (Saim Irshad)", "DGM-Q27, agreed 3 Dec 2026 (Saim Irshad): the corrected message", "DGM-Q26, answered 3 Dec 2026 (Syed Baqar): the Shared Diagram tab is not supported in Diagram yet", "DGM-Q18, agreed 3 Dec 2026 (Syed Baqar)", "DGM-Q24, agreed 3 Dec 2026 (Syed Baqar)", "docs/security/vapt-rollout-notes.md (V-06, D8: a teammate may edit a shared diagram)"]
  verified: 2026-12-03
```

### DGM-015 List diagram history

The history rail lists the user's own diagrams and, with includeShared, the ones shared within their team, newest
first, across all projects.

- **Paging (DGM-Q28, agreed 3 Dec 2026 (Saim Irshad)).** The cross-project listing is by design (a user's diagrams
  from all their projects in the organization, own and team-shared). The listing is paged, newest first, with "Load
  more" when more than 1,000 exist; today it stops silently at 1,000 (F14). The page size is round-2 DGM-Q74.
- **includeShared (DGM-Q55, agreed 3 Dec 2026 (Saim Irshad)).** A value that is not true or false answers 400 naming
  the parameter, and nothing is listed (already the behaviour).

```yaml
id: DGM-015
title: List diagram history
priority: P2
type: functional
acceptance:
  - "Given a user with diagrams, when they open the history rail, then their own diagrams from all their projects in the organization are listed newest first."
  - "Given includeShared and a known team, then diagrams shared within that team are listed too; diagrams of other teams and other organizations are never listed."
  - "Given no team header, then only the caller's own diagrams are listed."
  - "Given a user with no diagrams, then the list is empty."
  - "Given more than 1,000 records, then the newest are listed first and 'Load more' lists the next ones (DGM-Q28)."
  - "Given includeShared with a value that is not true or false, then 400 naming the parameter and nothing listed (DGM-Q55)."
limits:
  - name: records listed
    value: "1,000 before 'Load more' (DGM-Q28)"
    on_exceed: "The newest 1,000 are listed and 'Load more' is shown; it lists the next records, newest first (DGM-Q28; code today F14)."
roles:
  allowed: [owner, team-member]
  denied: [anonymous, other-team-member, other-org-user]
failures:
  - key: missing-headers
    when: projectid or userid header missing
    expect: "400 'ProjectId, and UserId are required in request headers.'"
  - key: store-error
    when: the database read fails
    expect: "500 'An unexpected error occurred.'"
risks: [RC-LIST-LIMIT, RC-SORT-ORDER, RC-STORE-VARIANCE]
gaps:
  - "DGM-Q74: with paging (DGM-Q28), how many records does each page (and each 'Load more') bring: 1,000, or fewer?"
sources:
  code: ["MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#GetModuleHistoryByType", "MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#GetModuleHistory", "MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#BuildListingFilter", "mr.copilot.client/src/models/ModuleHistory/ModuleHistoryServiceUtility.ts#getModuleHistory"]
  intent: ["DGM-Q28, agreed 3 Dec 2026 (Saim Irshad): cross-project by design; paged with Load more", "DGM-Q55, agreed 3 Dec 2026 (Saim Irshad): 400 naming the parameter", "docs/security/vapt-rollout-notes.md (V-06)"]
  verified: 2026-12-03
```

### DGM-016 Open a diagram record

A record is opened by id (GET `entry?id=`, the query form that keeps on-premises ids with a backslash intact; the
legacy `{id}` path route answers the same).

- **Path routes (DGM-Q29, agreed 3 Dec 2026 (Saim Irshad)).** The legacy path routes stay for one more release for
  cached clients, then they are retired.
- **Over-long id (DGM-Q56, agreed 3 Dec 2026 (Saim Irshad)).** An id over a sane cap (about 256 characters; the number
  is round-2 DGM-Q73) answers 400 "History entry ID is invalid."; nothing is read or changed. Code today: no cap (F25).
- **Size (DGM-Q18).** A record up to the 2 MB cap is opened whole.

```yaml
id: DGM-016
title: Open a diagram record
priority: P2
type: functional
acceptance:
  - "Given the caller's own record or one shared within their team, when it is opened by id, then the whole record (diagram, sub-diagrams, versions, explanation) is returned and restored on the canvas with its chat thread."
  - "Given an id with a backslash (Azure DevOps Server user ids), when it is opened with the query form, then it is found."
  - "Given the legacy path route (id in the path), then it answers the same as the query form for this release (DGM-Q29)."
  - "Given an id of 10,000 characters, then 400 'History entry ID is invalid.' and nothing is read (DGM-Q56)."
inputs:
  - name: id
    valid: id of a record the caller may read
    invalid:
      - class: missing
        expect: "400 'History entry ID is required.'"
      - class: unknown, another user's unshared record, or another organization's
        expect: "404 'Diagram history entry with ID '<id>' not found.'"
      - class: over the length cap
        expect: "400 'History entry ID is invalid.'; nothing read (DGM-Q56; code today F25)."
roles:
  allowed: [owner, team-member]
  denied: [anonymous, other-team-member, other-org-user]
failures:
  - key: store-error
    when: the database read fails
    expect: "500 'An unexpected error occurred.'"
risks: [RC-STORE-VARIANCE, RC-WIT-ONPREM]
gaps:
  - "DGM-Q73: DGM-Q56 gives the id length cap as 'e.g. 256 characters': what is the cap, and does it hold for Azure DevOps Server ids with a backslash?"
sources:
  code: ["MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#GetModuleHistoryByIdAndType", "MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#GetModuleHistoryById", "mr.copilot.client/src/models/ModuleHistory/ModuleHistoryServiceUtility.ts#getModuleHistoryById"]
  intent: ["DGM-Q29, agreed 3 Dec 2026 (Saim Irshad): keep the path routes one more release", "DGM-Q56, agreed 3 Dec 2026 (Saim Irshad): 400 History entry ID is invalid.", "DGM-Q18, agreed 3 Dec 2026 (Syed Baqar)", "Bug 46150 (ids with a backslash on Azure DevOps Server)"]
  verified: 2026-12-03
```

### DGM-017 Delete a diagram record

Only the owner may delete. The record is deleted, its chat threads (main and sub-diagrams) are queued for background
deletion, and the files it recorded a use of are released.

- **Order (DGM-Q30, agreed 3 Dec 2026 (Saim Irshad), confirmed as a bug).** The record is deleted first; its chat
  threads are queued for deletion only when it is gone, as Mockup does. Code today: F11.
- **Unknown id, failed thread deletion (DGM-Q31, agreed 3 Dec 2026 (Saim Irshad)).** An unknown id answers 404, as
  opening an unknown id does; a failed background thread deletion is retried once, then logged. Code today: 200
  `false`, and the failure is logged only (F24).
- **Over-long id (DGM-Q56).** As DGM-016: 400 "History entry ID is invalid.", nothing deleted (F25).
- **Deleted while another tab writes (DGM-Q25).** An update from another tab after the delete answers 404 "This
  diagram was not found." and the record is not created again (F9).

```yaml
id: DGM-017
title: Delete a diagram record
priority: P1
type: functional
acceptance:
  - "Given the owner's record, when they delete it, then the record is gone (response true), it leaves their and their team's listings, and its chat threads are deleted in the background."
  - "Given a record shared with the team, when a team member deletes it, then 404 and nothing is deleted or queued."
  - "Given an id that never existed (or a record already deleted), then 404 and nothing changes (DGM-Q31)."
  - "Given the record delete fails, then the record and its chat threads stay, nothing is queued and the response is an error status, not 200 (DGM-Q30)."
  - "Given a background chat-thread deletion fails, then it is retried once and then logged; the record stays deleted (DGM-Q31)."
  - "Given the owner deleted a record in one tab, when another tab then updates it, then 404 'This diagram was not found.' and the record is not created again (DGM-Q25)."
inputs:
  - name: id
    valid: id of the caller's own record
    invalid:
      - class: missing
        expect: "400 'History entry ID is required.'"
      - class: someone else's record
        expect: "404 'History entry with ID '<id>' not found.', nothing queued."
      - class: over the length cap
        expect: "400 'History entry ID is invalid.'; nothing deleted or queued (DGM-Q56; code today F25)."
roles:
  allowed: [owner]
  denied: [anonymous, team-member, other-team-member, other-org-user]
failures:
  - key: delete-fails
    when: the record delete fails (database throttling)
    expect: "The record and its chat threads stay; no thread is queued; the response is an error status (DGM-Q30; code today F11)."
  - key: thread-delete-fails
    when: a background chat-thread deletion fails
    expect: "It is retried once, then logged; the record stays deleted; the thread is not shown in any listing (DGM-Q31; code today logs only, F24)."
risks: [RC-THROTTLE-SAVE, RC-STORE-VARIANCE]
gaps:
  - "DGM-Q32: held security question S6 (with the Certify owner)"
sources:
  code: ["MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#DeleteModuleHistoryByType", "MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#DeleteMissResult", "MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#ExtractDiagramChatThreadIds", "MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#DeleteModuleHistory"]
  intent: ["DGM-Q30, agreed 3 Dec 2026 (Saim Irshad): the record first, then the threads", "DGM-Q31, agreed 3 Dec 2026 (Saim Irshad): 404; retry a failed thread deletion once, then log", "DGM-Q56, agreed 3 Dec 2026 (Saim Irshad)", "DGM-Q25, agreed 3 Dec 2026 (Saim Irshad)", "docs/security/vapt-rollout-notes.md (V-06)", "WCHAT2-04 (files released on delete)"]
  verified: 2026-12-03
```

### DGM-018 Share a diagram with the team

- **Sharing in Diagram (DGM-Q33, answered 3 Dec 2026 (Syed Baqar)).** "The Shared Diagram tab is not supported in
  Diagram yet." The sharing contract below is the server's, as the dev owner described it in DGM-Q57; whether sharing
  is in scope for this release, whether the Shared tab is hidden, and what happens to a team member's write (F15) is
  round-2 DGM-Q66.
- **Edge cases (DGM-Q57, answered 3 Dec 2026 (Saim Irshad)).** Unsharing a private record changes nothing (200). An
  isShared value that is not true or false answers 400. An update body without isShared: the client always sends the
  whole record, so an absent isShared means false and the owner's save unshares; this is kept as is and documented
  (it differs from the proposal). A team of one may share. An open Shared tab shows the change on its next load (no
  live push).
- **Record gone (DGM-Q25).** Sharing a record deleted elsewhere answers 404 "This diagram was not found." (F9).

```yaml
id: DGM-018
title: Share a diagram with the team
priority: P2
type: functional
state_machine: diagram-sharing
transitions: ["private->shared", "shared->private"]
acceptance:
  - "Given the owner's private record, when the owner shares it, then it appears in the Shared tab of every member of the owner's team (same organization) and nowhere else."
  - "Given a shared record, when the owner unshares it, then it leaves the team's Shared tab."
  - "Given a team member saves a shared record, then its sharing stays as the owner set it."
  - "Given a record is already shared, sharing it again changes nothing."
  - "Given a private record, when the owner unshares it, then 200 and nothing changes (DGM-Q57)."
  - "Given an update whose isShared is not true or false, then 400 and nothing changes; given the owner's update body without isShared, then the record is stored as not shared (DGM-Q57)."
  - "Given the owner's team has no other member, then the owner may still share (DGM-Q57)."
  - "Given a team member has the Shared tab open, when the owner shares or unshares, then the tab shows the change on its next load, not before (DGM-Q57)."
roles:
  allowed: [owner]
  denied: [team-member, other-team-member, other-org-user, anonymous]
failures:
  - key: share-save-fails
    when: the update fails
    expect: "The sharing state shown stays as stored and an error is shown."
risks: [RC-CLIENT-ONLY-RULE]
sources:
  code: ["MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#KeepStoredOnReplace", "mr.copilot.client/src/modules/DiagramModule.tsx"]
  intent: ["DGM-Q33, answered 3 Dec 2026 (Syed Baqar): the Shared Diagram tab is not supported in Diagram yet", "DGM-Q57, answered 3 Dec 2026 (Saim Irshad): server behaviour of the edge cases; an absent isShared means false", "DGM-Q25, agreed 3 Dec 2026 (Saim Irshad)", "docs/security/vapt-rollout-notes.md (D8)"]
  verified: 2026-12-03
```

### DGM-019 Export a diagram

```yaml
id: DGM-019
title: Export a diagram
priority: P3
type: functional
acceptance:
  - "Given a diagram, when the user chooses Save as image, then an SVG of the diagram is downloaded with readable text in light and dark theme, and long labels are not clipped (DGM-Q34)."
  - "Given a diagram, when the user chooses Copy image, then an image is placed on the clipboard that pastes into other applications."
  - "Given a diagram, when the user exports to Word or PDF, then a document with the diagram image and (when included) the explanation is downloaded."
roles:
  allowed: [owner, team-member]
  denied: [anonymous]
failures:
  - key: export-fails
    when: capturing or exporting fails
    expect: "'Failed to export diagram' is shown and nothing is downloaded."
gaps:
  - "DGM-Q75: DGM-Q34 confirmed the SVG download; are image copy (PNG), Word and PDF export still required, and must they also keep long labels unclipped?"
sources:
  code: ["mr.copilot.client/src/components/DiagramModule/DiagramMermaid.tsx", "mr.copilot.client/src/modules/DiagramModule.tsx#onExportDocument", "mr.copilot.client/src/modules/DiagramModule.tsx#generateDocument", "mr.copilot.client/src/components/DiagramModule/DiagramActionButtonsPanel.tsx"]
  intent: ["DGM-Q34, answered 3 Dec 2026 (Syed Baqar): SVG export is intended; labels must not be clipped with the new Mermaid versions", "PR 7291 (SVG download)", "Bug 43454 (copy image)", "Bug 44923 (text truncated)"]
  verified: 2026-12-03
```

### DGM-020 Open a diagram in a new tab

The Mermaid source is handed to `/content-viewer` through local storage (and a server copy); the legacy
`/diagram-viewer` page shows an image posted to it from the same origin.

- **Storage refused (DGM-Q35, agreed 3 Dec 2026 (Saim Irshad), confirmed as a bug).** When the browser refuses local
  storage, the new tab opens from the server copy. Code today: "Failed to store diagram data" (F12).
- **Legacy page (DGM-Q36, agreed 3 Dec 2026 (Saim Irshad)).** `/diagram-viewer` is retired: nothing opens it any
  more. Code today: it still exists and keeps the last image in local storage (F13).

```yaml
id: DGM-020
title: Open a diagram in a new tab
priority: P3
type: functional
acceptance:
  - "Given a diagram, when the user chooses Open in new tab, then a new tab shows the whole diagram, in light and dark theme, and survives a refresh of that tab."
  - "Given pop-ups are blocked, then the user sees 'Failed to open new window. Please allow popups for this site.'"
  - "Given the browser refuses local storage, when the user chooses Open in new tab, then the new tab shows the diagram from the server copy and no error is shown (DGM-Q35)."
  - "Given the legacy /diagram-viewer route, then it is retired: it shows no diagram and keeps no image in local storage (DGM-Q36)."
roles:
  allowed: [owner, team-member]
  denied: [anonymous]
failures:
  - key: storage-refused
    when: the browser refuses local storage
    expect: "The new tab opens from the server copy; no 'Failed to store diagram data' (DGM-Q35; code today F12)."
sources:
  code: ["mr.copilot.client/src/components/DiagramModule/DiagramMermaid.tsx", "mr.copilot.client/src/modules/DiagramViewer.tsx", "mr.copilot.client/src/components/DiagramRouting.tsx"]
  intent: ["DGM-Q35, agreed 3 Dec 2026 (Saim Irshad): use the server copy", "DGM-Q36, agreed 3 Dec 2026 (Saim Irshad): retire /diagram-viewer", "DGM-M8, agreed 3 Dec 2026 (Saim Irshad)", "Bugs 44265, 43638, 43470, 43309, 43298 (open in new tab)"]
  verified: 2026-12-03
```

### DGM-021 Publish a diagram to a work item

The diagram (as an image), and optionally its explanation and Mermaid markdown, are written to a new or existing
work item field with a chosen link type. The work-item calls belong to Work items integration; this requirement is
what the Diagram user sees.

- **Azure DevOps refuses (DGM-Q37, agreed 3 Dec 2026 (Saim Irshad)).** The user sees Azure DevOps's reason naming the
  field or permission (already so). Nothing is written when the create fails, and an existing item's field is
  unchanged. The diagram image is uploaded before the write, so an orphan attachment can remain (F27, to check).
- **Edge cases (DGM-Q58, agreed 3 Dec 2026 (Saim Irshad), with one change).** A new work item published from an open
  work item takes that item's Area and Iteration Path; an empty title disables Publish; markup in the title,
  explanation or markdown is published as text; Publish is disabled while running; closing the dialog does not cancel
  a started write. On an Azure DevOps 429 or 5xx the client retries once after a short wait and then shows the error
  (not a backoff loop). Code today: Publish is not disabled while running, so a double click can create two work
  items, and nothing is retried (F26).
- **Token expiry (DGM-Q44).** A publish that answers 401 is retried once with a fresh token; if that fails too, the
  user is told to reload and nothing is written (F18).

```yaml
id: DGM-021
title: Publish a diagram to a work item
priority: P2
type: integration
acceptance:
  - "Given a diagram, when the user publishes it to a new work item with a title, type and field, then the work item is created with the diagram image in that field (and the explanation and markdown when chosen) and the record remembers the published work item."
  - "Given an existing work item and field, when the user publishes with Replace existing field off, then the diagram is added to the field content; with it on, the field is replaced."
  - "Given the user may not create work items in the chosen area path, then publishing is refused with a message before anything is written."
  - "Given Azure DevOps refuses the create or update (a required field, a value, a length, a deleted item, a revision conflict), then its reason naming the field or permission is shown; no work item is created and an existing item's field is unchanged (DGM-Q37)."
  - "Given the diagram is published to a new work item from an open work item, then the new item takes the open item's Area Path and Iteration Path (DGM-Q58)."
  - "Given an empty title, then Publish is disabled; given markup in the title, explanation or markdown, then it is published as text (DGM-Q58)."
  - "Given Azure DevOps answers 429 or 5xx, then the client retries once after a short wait and then shows the error (DGM-Q58)."
  - "Given a publish is running, then Publish is disabled, so one press makes one work item; closing the dialog or reloading does not cancel a started write (DGM-Q58)."
roles:
  allowed: [owner]
  denied: [anonymous]
failures:
  - key: upload-fails
    when: the image upload fails
    expect: "'Failed to upload image!' is shown and no work item is written."
  - key: ado-refuses
    when: Azure DevOps refuses the create or update
    expect: "Azure DevOps's reason naming the field or permission is shown; no work item is created and an existing item's field is unchanged; the uploaded image can remain as an orphan attachment (DGM-Q37; F27)."
risks: [RC-WIT-WRITE-PERMISSION, RC-WIT-MANDATORY-FIELDS, RC-WIT-ONPREM, RC-WIT-PATH-INHERIT]
sources:
  code: ["mr.copilot.client/src/modules/DiagramModule.tsx#publishWorkItem", "mr.copilot.client/src/modules/DiagramModule.tsx#createWorkItems", "mr.copilot.client/src/modules/DiagramModule.tsx#updateWorkItem", "mr.copilot.client/src/modules/DiagramModule.tsx#uploadImage", "mr.copilot.client/src/components/DiagramModule/DiagramPublishWorkItemDialog.tsx"]
  intent: ["DGM-Q37, agreed 3 Dec 2026 (Saim Irshad): Azure DevOps's reason shown; nothing half-written", "DGM-Q58, agreed 3 Dec 2026 (Saim Irshad): one retry after a short wait on 429/5xx; Publish disabled while running", "DGM-Q44, answered 3 Dec 2026 (Saim Irshad)", "en.json diagramModule.success.workItemsCreatedCopilot, diagramModule.error.failedToUploadImage", "PR 8292 (explanation published)"]
  verified: 2026-12-03
```

### DGM-022 Render diagrams safely

Mermaid is bundled and draws SVG in the page at security level strict; `&` is encoded and class-diagram members
normalized before the source is kept.

```yaml
id: DGM-022
title: Render diagrams safely
priority: P2
type: security
acceptance:
  - "Given Mermaid source with HTML, script or click callbacks in labels, when it is drawn, then no script runs and no link or callback is active."
  - "Given labels with '&', when the diagram is drawn and saved, then the label shows '&' and the saved source holds '&amp;' once."
  - "Given source that does not parse, then a render error is shown in place of the diagram and the rest of the page keeps working."
  - "Given an empty source, or one over 50,000 characters, then nothing is saved and the page keeps working (DGM-Q17)."
roles:
  allowed: [owner, team-member]
  denied: [anonymous]
failures:
  - key: render-error
    when: Mermaid throws on the source
    expect: "The error is shown in the canvas with Regenerate on error; nothing else on the page breaks."
sources:
  code: ["mr.copilot.client/src/models/DiagramModule/DiagramUtility.ts", "mr.copilot.client/src/modules/DiagramModule.tsx#sanitizeMermaidCode", "mr.copilot.client/src/components/DiagramModule/mermaidClassMembers.ts"]
  intent: ["DGM-Q38, agreed 3 Dec 2026 (Saim Irshad): strict rendering is intended (security)", "DGM-Q17, answered 3 Dec 2026 (Saim Irshad)", "docs/artifacts4devops/research/24-diagram-module-survey.md (section 6)", "PR 6928 (diagram and hyperlink policies)"]
  verified: 2026-12-03
```

### DGM-023 Isolation of diagram records between users, teams and organizations

**Tenancy mode (DGM-Q39, answered 3 Dec 2026 (Saim Irshad)).** Isolation is certified in the shipped mode first
(tenant binding Observe), because that is what runs in production; the isolation P1 cases are also run in Enforce on
staging to prove the stricter path. Recorded: chat-thread tenancy is Enforce in the cloud and Observe on-premises;
tenant binding is Observe everywhere until the rollout completes.

```yaml
id: DGM-023
title: Isolate diagram records between users, teams and organizations
priority: P1
type: security
acceptance:
  - "Given a record of organization A, when a user of organization B lists, opens, updates, overwrites or deletes it, then they get 404 or an empty list and nothing changes."
  - "Given a verified caller, when the userid header names another user, then the request acts as the verified caller."
  - "Given a record not shared, then only its creator can list, open, update or delete it."
  - "Given the shipped mode (tenant binding Observe), when a caller who cannot be verified calls, then the request is served as today and the unverified call is logged; given Enforce (the staging run), then it is refused and nothing is read or changed (DGM-Q39)."
roles:
  allowed: [owner, team-member]
  denied: [other-team-member, other-org-user, anonymous]
failures:
  - key: unverified-caller
    when: the caller cannot be verified (no access token, verification timeout)
    expect: "Observe (shipped, certified first): served and logged. Enforce (the P1 isolation cases on staging): refused, nothing read or changed (DGM-Q39)."
risks: [RC-CHAT-TENANCY, RC-STORE-VARIANCE]
gaps:
  - "DGM-Q40: held security questions S3, S4 (with the Certify owner)"
sources:
  code: ["MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#ResolveRequestTenantAsync", "MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#GetCallerParameters", "MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#CallerOrganizationId", "MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#BuildVisibilityFilter", "MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#OrganizationClause", "MR.CoPilot.Server/Repository/ModuleHistoryRepository.cs#IsVisibleTo"]
  intent: ["DGM-Q39, answered 3 Dec 2026 (Saim Irshad): certify in Observe first, isolation P1 cases also in Enforce on staging", "docs/security/vapt-rollout-notes.md (V-01, V-06)", "docs/knowledge/shared/C4D_A4D_03_access_model.md"]
  verified: 2026-12-03
```

### DGM-024 Module access and required headers

```yaml
id: DGM-024
title: Module access and required headers
priority: P3
type: functional
acceptance:
  - "Every diagram-history request without the connection type, server URI, access token, project id or project name header is refused with 400 'Headers missing: ConnectionType, ServerUri, AccessToken, ProjectGuid or ProjectName' and changes nothing. A request with no valid sign-in is refused with 401 first."
  - "A module name other than diagram, mockup, presentation, elicit or documentgenerator is refused with 400 naming the supported values."
  - "A user without the Copilot4DevOps right to open Diagram (the admin 'excluded functions' setting) does not see the Diagram pane (client); the server does not refuse diagram calls for that user (DGM-Q41, DGM-M10)."
roles:
  allowed: [owner]
  denied: [anonymous]
failures:
  - key: header-missing
    when: a required header is missing
    expect: "400 with the headers-missing message; nothing changed."
gaps:
  - "DGM-Q72: DGM-Q41 says 'not needed, we are hiding the Diagram pane': does that mean the pane is hidden for a user without the right (as today), or that the Diagram module itself is being hidden from the product?"
sources:
  code: ["MR.CoPilot.Server/Controllers/ModuleHistoryController.cs#ExecuteAction", "MR.CoPilot.Server/Utility/Utility.cs#ValidateHeaders"]
  intent: ["DGM-Q41, answered 3 Dec 2026 (Syed Baqar): no server refusal; the Diagram pane is hidden", "DGM-M10, agreed 3 Dec 2026 (Saim Irshad): module access is the admin excluded-functions setting"]
  verified: 2026-12-03
```

### DGM-025 Request rate limits

**Platform limits (DGM-Q42, answered 3 Dec 2026 (Saim Irshad)).** The limits are the platform's, shared by all modules,
and stay as they are: generation 200 calls a minute, counted per organization and IP address and always enforced;
history 600 calls a minute in Observe mode (logged, not blocked). On a 429 the user sees "Too many requests. Please
wait a minute and try again." (today a generic error, F28). Per-user limits would be a platform change.

```yaml
id: DGM-025
title: Request rate limits
priority: P3
type: performance
acceptance:
  - "Generation calls are limited to 200 a minute per organization and IP address (always enforced); the 201st in the minute answers 429 'Too many requests. Please try again later.' and nothing is generated (DGM-Q42)."
  - "Diagram-history calls are counted at 600 a minute; in Observe mode (shipped) over-limit calls are logged and served, in Enforce mode they answer 429."
  - "On a 429 the user sees 'Too many requests. Please wait a minute and try again.' (DGM-Q42)."
  - "Two users of the same organization behind one IP address share the generation count; a user of another organization behind the same address does not (DGM-Q42)."
limits:
  - name: generation calls per caller per minute
    value: "200 per organization and IP address (DGM-Q42)"
    on_exceed: "429 'Too many requests. Please try again later.'; the user sees 'Too many requests. Please wait a minute and try again.' (code today F28)"
  - name: history calls per caller per minute
    value: 600
    on_exceed: "Observe - logged and served; Enforce - 429"
roles:
  allowed: [owner]
  denied: [anonymous]
failures:
  - key: throttled
    when: over the limit
    expect: "429 and nothing done; the user sees 'Too many requests. Please wait a minute and try again.' (DGM-Q42; code today a generic error, F28)."
risks: [RC-EXT-SHARED-LOCKOUT]
sources:
  code: ["MR.CoPilot.Server/Controllers/GPTController.cs#AskForMermaidCodeWithAssistant", "MR.CoPilot.Server/Program.cs", "MR.CoPilot.Server/appsettings.json"]
  intent: ["DGM-Q42, answered 3 Dec 2026 (Saim Irshad): platform limits kept; generation counted per organization and IP address; the 429 message", "docs/security/vapt-rollout-notes.md (V-19, V-20)"]
  verified: 2026-12-03
```

## Out of scope

The one inventory action (GPTController#AskForMermaidCodeWithAssistant) is covered above. The excluded actions of the
shared controllers are listed in `module.yaml` (`exclude_actions`) and in the Scope table; their boundaries are DGM-M4
to DGM-M9. The seven generic ModuleHistoryController actions are in the mockup and document-generator inventories;
DGM-013 to DGM-018 and DGM-023 specify their diagram branch only.

```yaml
out_of_scope: []
```
