# Worked examples

End-to-end patterns the agent should follow when invoking Ditto from openclaw.

## Pattern 1 — "what did I say about X"

The user asks a recall question. Search memories, then fetch full bodies for the top hits.

```bash
# 1. broad semantic search
heyditto search "X"

# 2. fetch full text for the top hit(s)
heyditto fetch <pairId from step 1>
```

Then summarize the fetched text for the user.

## Pattern 2 — "what do I think about X"

User wants opinions / preferences. Hit the subject graph first, then expand into memories on the matching subject.

```bash
# 1. find subjects matching the topic
heyditto subjects "X" --top-k 5

# 2. expand the strongest subject(s) into memories
heyditto memories <subjectId from step 1>

# 3. optionally fetch full text for the most relevant memory
heyditto fetch <pairId>
```

## Pattern 3 — "remember this"

Explicit save request, or you spotted a durable fact worth keeping.

```bash
heyditto save "<the durable fact in plain text, 1-3 sentences>" \
  --source openclaw \
  --source-context "<optional: project, file, channel>"
```

Then confirm to the user: "Saved."

## Pattern 4 — correct an existing memory

Fetch an outline to get stable block IDs. For precise edits, use the current revision from a prior `save` or `update` response; otherwise use full replacement.

```bash
# targeted edit
heyditto fetch <pairId> --memory-format outline
heyditto update <pairId> \
  --edits-json '[{"op":"replace_text","blockId":"2","find":"old","replace":"new","expectedCount":1}]' \
  --base-revision <revision>

# full replacement when the revision is unknown
heyditto update <pairId> --content-file revised.md
```

## Pattern 5 — publish only on explicit request

```bash
heyditto publish <pairId> --title "<optional title>" --privacy-mode scan_and_block
heyditto unpublish --share-id <shareId>
```

## Pattern 6 — create and work inside a dedicated Space

```bash
# 1. create a standalone Space (or pass --parent <alias> for a sub-space)
heyditto spaces create "Project Atlas" --description "Isolated project memory" --output json

# 2. list readable Spaces and their aliases
heyditto spaces available --output json

# 3. save and search memories scoped to that Space
heyditto save "Key decision for Project Atlas." --space <alias> --source openclaw --output json
heyditto search "key decision" --space <alias> --output json
```

Always relay the `url` returned by `heyditto spaces create` to the user so they can open the Space in Ditto.

## Pattern 7 — "show me everything related to X"

Graph traversal — start from one memory, expand outward via shared subjects.

```bash
# 1. find the seed memory
heyditto search "X"

# 2. traverse its network
heyditto network <pairId from step 1> --limit 30
```

## Common args reference

| Command | Required | Optional |
|---|---|---|
| `heyditto save <content>` | content | `--source <s>`, `--source-context <c>`, `--space <alias>` |
| `heyditto search <q>...` | one or more queries | `--include-public`, `--filter-username <u>`, `--space <alias>` |
| `heyditto fetch <id>...` | one or more pair/share ids | `--memory-format full\|outline\|blocks`, `--space <alias>` |
| `heyditto list` | — | `--username <u>`, `--limit <n>`, `--offset <n>`, `--source <s>`, `--space <alias>` |
| `heyditto update <id>` | memory id plus content or edits | `--content`, `--content-file`, `--edits-json`, `--edits-file`, `--base-revision`, `--title`, `--space <alias>` |
| `heyditto publish <id>` | memory id | `--title <t>`, `--privacy-mode <mode>` |
| `heyditto unpublish` | one id | `--memory-id <id>`, `--share-id <id>` |
| `heyditto spaces create <name...>` | space name | `--description <text>`, `--parent <alias>`, `--app <appId>` |
| `heyditto spaces available` | — | lists readable Spaces and their aliases |
| `heyditto subjects <q>` | query | `--top-k <n>` (default 10, max 100), `--space <alias>` |
| `heyditto memories <id>...` | one or more subject ids | `--query <q>`, `--space <alias>` |
| `heyditto network <id>` | pair id | `--limit <n>` (default 20, max 50), `--space <alias>` |

## Pattern 8 — first-run, no key configured

If `heyditto status` reports `MISSING (source: none)` or any command exits with `error: no Ditto API key configured`:

1. Create a temporary claimable agent account:
   ```bash
   heyditto init --agent --agent-caller openclaw --json
   ```
   This returns a working API key plus a short `claimURL` for later human ownership. Share the `claimURL`, not the `ditto_mcp_...` API key. The claim token is carried in the query string (`?t=...`). Do not ask the user for email, OTP, dashboard setup, or browser login.
2. If the user already has a `ditto_mcp_…` key and wants to use it, run:
   ```bash
   heyditto login <key>
   ```
3. Confirm with `heyditto status` (should show `source: config`), then retry the original command.

Do **not** ask the user to edit `~/.zshrc` or set env vars. `heyditto login` persists across shells without that step.

## When something fails

- **`error: no Ditto API key configured`** → see Pattern 8 above. Prefer `heyditto init --agent --agent-caller openclaw --json`.
- **Connection failed** → check `heyditto status`; rotate via `heyditto logout && heyditto login <new-key>`.
- **Empty results** → user may not have memories matching the query. Suggest they save the fact with `heyditto save`.
- **`Unknown command: spaces` or `Unknown option '--space'`** → update the CLI with `npm install -g @heyditto/cli@latest` (3.64.0+).
- **`only a first-party user key can create a space`** → the key is scoped to one Space or external app; sign in with an account key (`heyditto login`) or claimed agent account (`heyditto init`).
- **Unknown `--memory-format` or `update`/`publish` command** → update the CLI with `npm install -g @heyditto/cli@latest`.
- **Schema mismatch** → run `heyditto status` to see live tool names; consult `heyditto help` for current flags.
- **Anything else** → support@heyditto.ai
