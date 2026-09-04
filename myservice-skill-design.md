# Claude Code Skill Design: REST API Workflow with a Local API Key

Design and flow for a Claude Code skill whose steps include calling a REST API that requires an API key. The key never enters the skill files, the transcript, or Claude's context.

Runtime: Claude Code. The skill folder is the unit; a plugin wrapper is an optional later step.

---

## 1. Layout

```
myservice-workflow/
├── SKILL.md
└── scripts/
    ├── _cred.py          # shared: where the token lives, how to read it (never prints it)
    ├── check_token.py    # preflight: "present" / "missing", exit 0/1
    ├── setup_token.py    # run by the user in a separate terminal; prompts and saves
    └── call_api.py       # the actual REST call; takes args/JSON in, prints result out
```

---

## 2. Credential storage

- **Location:** `~/.config/myservice/credentials` (JSON, one key), created with `0600` permissions.
  Alternative: the OS keychain via the `keyring` library (macOS Keychain, Windows Credential Manager, Secret Service on Linux). Same interface from the scripts' point of view.
- **Never** in the skill folder, in a project directory, or in environment variables (env vars require a Claude Code restart to be picked up; a file is read fresh on every call).
- **Deny rule** in `~/.claude/settings.json` so Claude cannot read the file even while debugging:

  ```json
  {
    "permissions": {
      "deny": ["Read(~/.config/myservice/**)"]
    }
  }
  ```

---

## 3. Script contracts

### `_cred.py`
- Exposes `load_token()` → returns the token or raises `TokenMissing`.
- Defines the credential path in one place.
- Never prints anything. All other scripts import it.

### `check_token.py`
- Prints exactly one of:
  - `TOKEN_OK`
  - `TOKEN_MISSING: run 'python scripts/setup_token.py' in a separate terminal, then retry`
- Exit code 0 (present) or 1 (missing).
- No length, no masked value, no partial value.

### `setup_token.py` (humans only)
- Refuses to run if stdin is not a TTY — prevents Claude from running it via bash and pulling a token into the transcript.
- Prompts with `getpass` (no echo).
- Optionally validates the token with a lightweight API call (e.g. `/me` or `/ping`).
- Writes the credential file with `0600` permissions and prints `Saved.`
- Overwrites on re-run, so rotation is the same flow as first setup.

### `call_api.py` (the only script that talks to the API)
- **Input:** CLI args or a JSON blob on stdin, e.g. `call_api.py list-widgets --since 2026-09-01`.
- Loads the token via `_cred.py`. On `TokenMissing`, prints the same `TOKEN_MISSING` line as `check_token.py` and exits 1.
- Sends the token in an `Authorization` header — never in a query string.
- **Output:** clean JSON or a readable summary on stdout. This is what Claude sees.
- **Errors:** catch everything and print your own message.
  - `401` → `TOKEN_REJECTED: re-run setup_token.py`
  - Other errors → status code plus a scrubbed response body (replace the token string if it ever appears).
  - No stack traces, no header dumps, no verbose/debug request logging.

---

## 4. SKILL.md outline

```markdown
---
name: myservice-workflow
description: <what the workflow does; include "pushy" trigger phrases, e.g. "myservice", "sync widgets", ...>
---

## Prerequisite
Run `python scripts/check_token.py`. If it prints TOKEN_MISSING, tell the user to
run `python scripts/setup_token.py` in a separate terminal and stop until they confirm.
Never run setup_token.py yourself. Never ask the user to paste a token into chat.
Never read ~/.config/myservice or print environment variables.

## Steps
1. <task step>
2. Call the API: `python scripts/call_api.py <op> <args>` — parse its JSON output.
3. <remaining steps>

## Errors
TOKEN_REJECTED → ask the user to re-run setup_token.py.
Other errors → report and stop.
```

---

## 5. Runtime flow

1. User asks for the task; the skill triggers.
2. Claude runs `check_token.py`.
   - **Missing** → Claude relays the setup instruction and waits. The user runs `setup_token.py` in another terminal, says "done", and Claude re-runs the check.
   - **OK** → continue.
3. Claude runs `call_api.py` with inputs derived from the task, reads the JSON output, and carries on with the remaining steps.
4. On `TOKEN_REJECTED`, repeat the loop from step 2.

The token touches exactly two processes: `setup_token.py` (writes) and `call_api.py` (reads and sends). It never appears in stdout, in Claude's context, or in the skill files.

---

## 6. Leak-prevention checklist

- [ ] Credential file outside the skill and project folders, `0600` permissions.
- [ ] `Read(~/.config/myservice/**)` deny rule in `~/.claude/settings.json`.
- [ ] `setup_token.py` refuses non-TTY stdin and uses `getpass`.
- [ ] `check_token.py` outputs only `TOKEN_OK` / `TOKEN_MISSING`.
- [ ] `call_api.py` sends the token in a header, never a query string.
- [ ] `call_api.py` catches all exceptions and scrubs the token from any error text.
- [ ] No `curl -v`, no request-header logging, no debug dumps.
- [ ] SKILL.md tells Claude never to read the credential file, print env vars, run `setup_token.py`, or ask for the token in chat.
- [ ] `401` and "missing" produce distinct messages, both pointing at `setup_token.py`.

---

## 7. Later, if wanted: plugin wrapper

Plugins are a container format; the skill stays unchanged inside one.

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── myservice-workflow/     # the folder above, moved as-is
└── hooks/
    └── hooks.json              # SessionStart hook running check_token.py
```

Reasons to wrap:
- A `SessionStart` hook makes the token check deterministic rather than instructed.
- You want to ship an MCP server config (`.mcp.json`) alongside it.
- You want team distribution, versioning, and `/plugin install` from a git repo, with namespaced skill names (`/my-plugin:myservice-workflow`).

Nothing in the scripts changes.

---

## References

- Claude Code MCP config and `${VAR}` expansion: https://code.claude.com/docs/en/mcp
- Claude Code settings and permissions: https://code.claude.com/docs/en/settings
- Claude Code plugins: https://code.claude.com/docs/en/plugins
