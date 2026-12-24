# Setup

**Time: ~1 minute, two commands.** This is what you run *once* after `clawhub install ditto`.

## 1. Install the Ditto CLI

OpenClaw's Skills UI surfaces a one-click "**Install Ditto CLI (npm)**" button when this skill loads. Click it.

Manual equivalent:

```bash
npm install -g @heyditto/cli
```

Verify the binary is on `PATH`:

```bash
heyditto --version
```

Use `@heyditto/cli` 3.64.0 or newer for `heyditto spaces create` / `heyditto spaces available`, `--space <alias>` across memory commands, `fetch --memory-format`, `update`, and `publish`.

## 2. Create a claimable agent account

No human setup is required. Run:

```bash
heyditto init --agent --agent-caller openclaw --json
```

That creates a free temporary agent account, writes the key to `~/.config/heyditto/cli/config.json` (mode 0600), and prints a short `claimURL` for later human ownership. Share the `claimURL`, not the `ditto_mcp_...` API key. The claim token is in the query string (`?t=...`), and claiming keeps the same key and memories intact.

> **Name the agent at init.** The `--agent-caller` value is set **once, at account creation** and cannot yet be changed afterward from the CLI. It labels every memory the agent saves: after the account is claimed, the agent's memories appear in the owner's graph as an *external agent thread* titled by this name. The example uses `openclaw`; if the user has already chosen a name for their agent, pass that instead (e.g. `--agent-caller "NAME_OF_AGENT"`). Decide the name before running `init` — don't omit `--agent-caller`, or it defaults to the generic `agent`.

Already have a key? You can still run:

```bash
heyditto login <paste-key>
```

> Prefer env vars? `export DITTO_API_KEY=ditto_mcp_…` works too — env always wins over the saved key.

## 3. Smoke test

```bash
heyditto status
```

Example output (the live tool list varies by enabled features and grants; trust `heyditto status`):

```
@heyditto/cli 3.64.0
endpoint:  https://api.heyditto.ai/mcp
api key:   set  (source: config)
tools:     create_space, fetch_memories, get_memory_network,
           list_memories, list_spaces, publish_memory, save_memory,
           search_memories, search_memories_in_subjects, search_subjects,
           unpublish_memory, update_memory
```

```bash
heyditto subjects "test"
```

Should return JSON results from your account.

## You're done

OpenClaw will now use Ditto memory automatically when the conversation calls for it. See `examples.md` (or `heyditto help`) for the full command reference.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `heyditto: command not found` | Reopen your shell or run `which npm` to confirm the npm prefix is on `PATH`. |
| `Unknown command: spaces` or `Unknown option '--space'` | Update the CLI with `npm install -g @heyditto/cli@latest` (3.64.0+). |
| `Unknown option '--memory-format'` or `Unknown command: update/publish` | Update the CLI with `npm install -g @heyditto/cli@latest`. |
| `error: no Ditto API key configured` | Run `heyditto init --agent --agent-caller openclaw --json` for no-human setup, or `heyditto login <key>` if you already have a key. |
| `heyditto status` shows `source: env` but you wanted `config` | The env var overrides. Run `unset DITTO_API_KEY` (and remove from `~/.zshrc` / `~/.bashrc` if persisted). |
| Connection failures | Verify the key with `heyditto status`; rotate via `heyditto logout && heyditto login <new-key>`. |

## Where to get help

- **Skill issues:** https://github.com/ditto-assistant/ditto-clawhub/issues
- **CLI issues:** https://github.com/ditto-assistant/ditto-cli/issues
- **Account / backend:** **support@heyditto.ai**
- **CLI on npm:** https://www.npmjs.com/package/@heyditto/cli
