# AI Layer for FastAPI Todo Application — Requirements (v2)

Build an **AI layer on top of an existing FastAPI Todo CRUD application**.

**Scope:** single-user, self-hosted. There is no multi-tenancy, no `user_id`, and no
per-user authorization. This assumption is load-bearing — several simplifications below
depend on it and must be revisited if the app ever serves more than one person.

---

## 1. Existing application

The existing FastAPI Todo app supports:

- Add Todo
- Update Todo
- Delete Todo
- Get/list Todos

The AI layer **sits on top of this existing functionality**, it does not replace it.
All database writes continue to go through the existing `TodoService`.

---

## 2. Natural-language Todo creation

The user should be able to say:

> "Add an item to merge PR #11 by tomorrow."

Instead of requiring structured JSON, the AI understands the natural-language request
and extracts:

- Action: `CREATE_TODO`
- Title
- Description
- Due date
- Other Todo fields as the application supports

---

## 3. The AI must NOT immediately modify the database

This is the key requirement.

```text
User request
    ↓
LLM (with read-only tools)
    ↓
Structured Todo action
    ↓
PendingAction (persisted, status=PENDING)
    ↓
User confirmation
    ↓
Actual Todo CRUD operation
```

When the LLM produces:

```json
{
  "action_type": "CREATE_TODO",
  "payload": {
    "title": "Merge PR #11",
    "description": "Merge PR #11",
    "due_date": "2026-08-26"
  }
}
```

**the Todo is NOT created yet.** The frontend shows a proposal:

```text
┌──────────────────────────────────────┐
│ Create Todo                          │
│                                      │
│ Title:       Merge PR #11            │
│ Description: Merge PR #11            │
│ Due date:    Aug 26, 2026            │
│                                      │
│ [Edit] [Cancel] [Confirm]            │
└──────────────────────────────────────┘
```

At this point: **Todo database = unchanged.**

---

## 4. The LLM sees todos through read-only tools

The LLM has no database access. It reads existing todos only through a **fixed,
whitelisted set of read-only tools**. It has no mutating tools, cannot construct URLs,
and cannot emit SQL.

### 4.1 Tool definitions

```python
TOOLS = [
    {
        "name": "search_todos",
        "description": "Search existing todos to identify which one the user is "
                       "referring to. Use before UPDATE_TODO, DELETE_TODO, COMPLETE_TODO.",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {"type": "string"},
                "status": {"enum": ["open", "done", "any"]},
                "due_before": {"type": "string", "format": "date"},
                "limit": {"type": "integer", "default": 10},
            },
            "required": ["query"],
        },
    },
    {
        "name": "find_similar_todos",
        "description": "Check whether a todo with a similar title already exists. "
                       "Call this before proposing CREATE_TODO.",
        "input_schema": {
            "type": "object",
            "properties": {
                "title": {"type": "string"},
                "limit": {"type": "integer", "default": 5},
            },
            "required": ["title"],
        },
    },
]
```

Two tools rather than one general search: the tool name carries intent, and separating
them makes "did the model check for duplicates" observable in logs.

### 4.2 Tool constraints

- **Read-only only.** No mutating tool may ever be added to this list. The moment the
  model can call `create_todo`, the propose/approve invariant is gone.
- **Loop cap:** at most 4 tool rounds per request, then the model must produce a final
  structured answer or `NOT_SUPPORTED`. This is a cost guard.
- **Input length cap** on the user message (suggested 2000 chars) to bound token spend.
- Tool results may be returned with real todo ids. In a single-user deployment there is
  no tenant boundary to protect, so opaque id mapping is unnecessary.
- The server still **re-validates the target todo id** at confirm time (see §7.3) — the
  model's view may be stale by then.

---

## 5. Duplicate detection on create

### 5.1 Two layers

The model is prompted to call `find_similar_todos` before proposing a create. That call
is *probabilistic* — it will sometimes be skipped. So the server also runs the check
**unconditionally** after the intent comes back:

```python
intent = await llm.interpret(user_message, tools=TOOLS)   # may call find_similar_todos

warnings = []
if intent.action_type == "CREATE_TODO":
    dupes = todo_repo.find_similar(intent.payload.title, limit=5)   # always runs
    if dupes:
        warnings.append(Warning(
            code="POSSIBLE_DUPLICATE",
            message=f"You already have {len(dupes)} similar task(s).",
            related_todo_ids=[t.id for t in dupes],
        ))

action = pending_repo.create(intent, warnings=warnings)
```

The server check is the guaranteed floor. The tool is the upside: seeing an existing
todo lets the model do something the backstop cannot, namely **change its mind about the
action type** — "add a task to merge PR #11" when `#10 Merge PR #11` already exists is
plausibly an `UPDATE_TODO`.

### 5.2 Matching

Normalize before comparing:

```python
def norm(s: str) -> str:
    return re.sub(r"[^\w\s]", "", s.lower()).strip()
```

Then similarity over a coarse prefilter. `difflib.SequenceMatcher` at a threshold around
`0.8` is sufficient at single-user scale; on Postgres, `pg_trgm`'s `similarity()` with a
GIN index pushes the same logic into SQL.

Log every `find_similar` result together with whether the user confirmed anyway. The
threshold should be tuned from that data, not guessed.

### 5.3 Duplicates are a warning, not a block

A near-duplicate is not an error — sometimes two similar tasks are correct. The
confirmation screen already *is* the duplicate-handling mechanism. So a duplicate never
blocks proposal creation and never routes to `NEEDS_CLARIFICATION`. It decorates the
proposal:

```text
┌────────────────────────────────────────────────┐
│ Create Todo                                    │
│                                                │
│ Title:       Merge PR #11                      │
│ Due date:    Aug 26, 2026                      │
│                                                │
│ ⚠ Similar task exists:                         │
│   #10  Merge PR #11        (due Aug 24)        │
│                                                │
│ [Update #10 instead] [Edit] [Cancel] [Confirm] │
└────────────────────────────────────────────────┘
```

`[Update #10 instead]` **creates a new `PendingAction`** of type `UPDATE_TODO` and
cancels the current one. It does not mutate the existing action in place — `action_type`
is immutable for the life of an action (§6.2).

---

## 6. Modifying a proposal

The interface supports `Edit / Confirm / Cancel`, and Edit works two ways.

### 6.1 Natural-language edit (goes through the LLM)

> "Actually change the description to Merge PR #11 after completing code review."

**The LLM returns a sparse patch, not a full object.** Asking for a complete replacement
makes the "untouched fields are preserved" guarantee depend on the model not drifting.
Returning only what changed makes preservation structural:

```python
class TodoFieldsPatch(BaseModel):
    title: str | None = None
    description: str | None = None
    due_date: date | None = None
    clear_fields: list[str] = []      # explicit "set this to null" sentinel
```

The server merges the patch into the stored payload. Fields absent from the patch are
untouched by construction.

### 6.2 Patch constraints

The modify schema **cannot** change:

- `action_type` — a new intent starts a new `PendingAction`. Letting an LLM promote a
  CREATE into a DELETE in place is exactly what this architecture exists to prevent.
- the resolved `target_todo_id`
- `status`, `id`, timestamps

### 6.3 Direct form editing (does not go through the LLM)

```text
Title:       [Merge PR #11                   ]
Description: [Merge PR #11 after code review ]
Due date:    [08/28/2026                     ]
```

The LLM should not be used for something as simple as changing a text field. Form edits
go to the same `/modify` endpoint with a `patch` body instead of an `instruction` body,
and are subject to the same Pydantic validation and the same §6.2 constraints.

### 6.4 Concurrency

Form editing and natural-language editing will race. `PendingAction` carries a `version`
integer; every modify must supply the version it read and is rejected with `409` if it
no longer matches.

### 6.5 Multiple modifications

Modification is repeatable — `PENDING → modify → PENDING`. Each modify call receives only
the **current payload** plus the user's instruction, not the full chat transcript. This
keeps context bounded and makes each modify independently testable.

```text
User:  "Add a task to merge PR #11 by tomorrow."
AI:    [proposal]
User:  "Change the description to merge it after code review."
AI:    [updated proposal]
User:  "Actually make the due date Friday."
AI:    [updated proposal]
User:  "Confirm."      ← only now is the Todo created
```

---

## 7. PendingAction

### 7.1 Model

```text
PendingAction
-------------------------
id                 str
action_type        enum      immutable after creation
payload            json
target_todo_id     int|null  server-resolved; null for CREATE_TODO
status             enum
version            int       optimistic concurrency (§6.4)
warnings           json      e.g. POSSIBLE_DUPLICATE (§5.3)
clarification      json|null question + candidates (§8)
result_todo_id     int|null  set on successful execution
error              str|null  set on FAILED
created_at         datetime
updated_at         datetime
expires_at         datetime
executed_at        datetime|null
```

```json
{
  "id": "act_123",
  "action_type": "CREATE_TODO",
  "status": "PENDING",
  "version": 3,
  "payload": {
    "title": "Merge PR #11",
    "description": "Merge PR #11 after code review",
    "due_date": "2026-08-28"
  },
  "warnings": [
    {"code": "POSSIBLE_DUPLICATE",
     "message": "You already have 1 similar task.",
     "related_todo_ids": [10]}
  ]
}
```

> "This is what the AI wants to do, but the user hasn't approved it yet."

### 7.2 States

```text
NEEDS_CLARIFICATION ──answer──→ PENDING | NEEDS_CLARIFICATION
        └──cancel/expire──→ CANCELLED | EXPIRED

PENDING ──modify───→ PENDING
   ├────confirm───→ CONFIRMED ──execute──→ (result_todo_id)
   │                    └──execution error──→ FAILED
   ├────cancel────→ CANCELLED
   └────expire────→ EXPIRED
```

`CONFIRMED`, `CANCELLED`, `EXPIRED` and `FAILED` are terminal. Only `PENDING` can be
confirmed.

### 7.3 Confirmation semantics

The confirm endpoint **does not call the LLM**. But it is *not* free of validation — the
world may have changed since the proposal was made, and §6.3 allows arbitrary user data
into the payload. Confirm must:

1. Re-run Pydantic validation on the payload.
2. Re-check that `target_todo_id` still exists (for UPDATE/DELETE/COMPLETE). If it was
   deleted in the meantime, return `409` and mark the action `FAILED`.
3. Perform an **atomic** status transition, so a double-click cannot execute twice:

```sql
UPDATE pending_actions SET status='CONFIRMED', version = version + 1
 WHERE id = ? AND status = 'PENDING'
```

Execute only if `rowcount == 1`.

4. Run the status flip and the `TodoService` write **in the same transaction**.
   Otherwise a crash between them leaves a created todo with a still-`PENDING` action,
   or a `CONFIRMED` action with no todo.
5. On success, record `result_todo_id` and `executed_at`, and return the resulting Todo
   in the response body.
6. On `TodoService` error, roll back and mark the action `FAILED` with `error` set.

### 7.4 Expiry

`expires_at` is set at creation (suggested TTL: 30 minutes). Expiry is **lazy**: every
read, modify and confirm treats a `PENDING` action whose `expires_at` has passed as
`EXPIRED` and persists that transition. An optional background sweeper may tidy old rows,
but correctness must not depend on it — a sweeper-only design fails silently when the job
does.

---

## 8. Ambiguity must not result in guessing

### 8.1 Resolution flow

For `UPDATE_TODO`, `DELETE_TODO` and `COMPLETE_TODO` the model calls `search_todos` and
returns a `target_todo_id`. The server then decides:

| Search outcome                | Result                                      |
|-------------------------------|---------------------------------------------|
| 0 matches                     | `NEEDS_CLARIFICATION` — "I couldn't find a task matching that." |
| exactly 1, **strong** match    | resolve, create `PendingAction` (`PENDING`) |
| exactly 1, **weak** match      | `NEEDS_CLARIFICATION` with that candidate   |
| 2 or more matches             | `NEEDS_CLARIFICATION` with the candidate list |

The weak-single-match case matters: a single low-confidence match is *more* dangerous
than several, because nothing prompts the user and the wrong todo is silently targeted.
Threshold on match score, do not merely count rows.

### 8.2 Clarification shape

> "Delete the PR task."

```text
#10 Merge PR #11
#25 Review PR #11
#31 Merge PR #15
```

→

```json
{
  "id": "act_124",
  "status": "NEEDS_CLARIFICATION",
  "action_type": "DELETE_TODO",
  "clarification": {
    "question": "Which task do you mean?",
    "candidates": [
      {"todo_id": 10, "title": "Merge PR #11"},
      {"todo_id": 25, "title": "Review PR #11"},
      {"todo_id": 31, "title": "Merge PR #15"}
    ]
  }
}
```

The user answers via `POST /ai/actions/{id}/modify` (natural language, or a direct
`{"target_todo_id": 10}` patch from clicking a candidate), moving the action to `PENDING`.

It must never randomly choose one.

---

## 9. Date handling

The model does not reliably know today's date or the user's timezone. Both are injected
into the system prompt on every call.

Ambiguity rules are fixed by the spec, not left to the model:

- `"tomorrow"` = the next calendar day in the user's local timezone
- a bare weekday (`"Friday"`) = the **next strictly-future** occurrence
- times are stored as dates unless the Todo model supports a time component

Preferred implementation: the model emits a relative expression (`{"due": "next friday"}`)
and the server resolves it deterministically, so date arithmetic is unit-testable without
the model in the loop.

---

## 10. Supported actions

```text
CREATE_TODO
UPDATE_TODO
DELETE_TODO
COMPLETE_TODO
NOT_SUPPORTED    ← the model's legal way to decline
```

`NOT_SUPPORTED` matters: without it, an unparseable or out-of-scope request forces the
model to pick one of the four mutating actions. It returns a message for the user and
creates no `PendingAction`.

**All mutating actions require confirmation.**

Out of scope for v1 (see open points):

- Read-only queries ("what's due tomorrow?")
- Batch operations ("delete all my PR tasks") — one action targets exactly one todo

---

## 11. API design

```text
POST   /ai/actions                        interpret a request, create a PendingAction
GET    /ai/actions?status=PENDING         list actions (frontend recovery after refresh)
GET    /ai/actions/{action_id}            current proposal
POST   /ai/actions/{action_id}/modify     natural-language instruction OR direct patch
POST   /ai/actions/{action_id}/confirm    execute; does NOT call the LLM
POST   /ai/actions/{action_id}/cancel     mark cancelled
```

`POST /ai/actions` replaces the earlier `POST /ai/todo`, which was misleading — it does
not create a todo, and it handles delete and complete as well.

`GET /ai/actions` is required by the UI: without it, a browser refresh orphans any
in-flight proposal.

### `POST /ai/actions/{action_id}/modify`

Accepts either form, distinguished by body:

```json
{"instruction": "make the due date Friday", "version": 3}   // LLM path
{"patch": {"title": "Merge PR #11"},        "version": 3}   // direct form edit, no LLM
```

Returns the complete updated proposal with an incremented `version`.

---

## 12. Architecture

```text
                 ┌───────┐
                 │  LLM  │◀──── read-only tools (search_todos, find_similar_todos)
                 └───┬───┘
                     │ structured action (Pydantic-validated)
                     ▼
              ┌───────────────┐
              │ PendingAction │
              └───────┬───────┘
                      │ confirmation
                      ▼
               ┌─────────────┐
               │ TodoService │
               └──────┬──────┘
                      ▼
                   Database
```

Not:

```text
LLM → SQL → Database
```

The LLM is a **planner/interpreter**, never the executor.

---

## 13. Safety requirements

Multi-tenancy is out of scope, so the remaining constraints are about containment and
cost, not authorization:

- No arbitrary SQL from the LLM.
- **No arbitrary tools.** The LLM may call only the fixed, read-only, whitelisted tools
  in §4.1. It may never call a mutating tool or construct a URL.
- No direct DB access by the LLM.
- All LLM output validated with Pydantic before it reaches a `PendingAction`.
- Tool-use loop capped (§4.2); user input length capped.
- Every mutation passes through `TodoService`, never through AI code.
- Todo titles and descriptions returned by tools are user-authored text re-entering the
  prompt. This is the prompt-injection surface, and the constraints above are what
  contain it: even a fully-steered model can only propose, and every proposal is shown
  to a human before it executes.

> **If the app ever becomes multi-user**, restore: `user_id` on `PendingAction`, ownership
> checks on every endpoint, `user_id` bound server-side into tool implementations (never a
> tool parameter), `404`-not-`403` on foreign ids, and opaque candidate ids in tool results.

---

## 14. Testability

The design is testable only if the LLM boundary is an interface. Define the client as a
`Protocol` with a deterministic fake for tests:

```python
class LlmClient(Protocol):
    async def interpret(self, message: str, *, tools: list, today: date) -> AiIntent: ...
    async def modify(self, payload: dict, instruction: str) -> TodoFieldsPatch: ...
```

Layers that must be testable with no model in the loop: date resolution (§9), duplicate
matching (§5.2), candidate resolution (§8.1), patch merging (§6.1), and the whole
confirm path (§7.3). Keep a small golden-file suite of utterance → expected intent for
the parse step itself.

---

## 15. Core principle

```text
AI world:                    Application world:

User                         TodoService
 ↓                            ↓
LLM  (read-only tools)       Database
 ↓
Proposal
 ↓
Modify / clarify
 ↓
User confirms  ─────────────→ (the only connection)
```

> **The AI proposes. The user approves. The existing application executes.**
