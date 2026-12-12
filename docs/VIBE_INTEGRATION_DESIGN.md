# Mistral Vibe integration: alternatives and plan

Mistral Vibe ships three binaries: `vibe` (the TUI), `vibe-acp` (an Agent Client
Protocol server on stdio) and `vibe-app-server` (Vibe's own stdio protocol). This
document compares the ways to integrate it, says which Vibe features each one
loses, and records the plan that was chosen.

> Grounded in `mistral-vibe` 3.2.3. The ACP facts below were observed by driving
> `vibe-acp` end to end against a local OpenAI-compatible mock model, not read
> from documentation.

## What `vibe-acp` exposes

`session/new` returns three session config options, all settable with the
standard `session/set_config_option`:

| Option id | ACP category | Values | Observed behavior |
|---|---|---|---|
| `mode` | `mode` | `ask`, `accept-edits`, `auto-approve` | `ask` and `accept-edits` send `session/request_permission` for a shell command; `auto-approve` sends none and runs the tool |
| `model` | `model` | the user's configured model aliases | An unknown alias is rejected with an error; a switch resets `thinking` to the new model's default |
| `thinking` | `thought_level` | per model, e.g. `off`, `low`, `medium`, `high`, `max` | Reaches the provider as `reasoning_effort`. **Any word is accepted and sent as written**, so the client must validate |

Other facts that shape the design:

- ACP standardizes only the `thought_level` category, and only as a display hint: not the option id, the level names or their order. Vibe's levels are its own: `off`, `low`, `medium`, `high`, `xhigh`, `max`, plus any name a model's catalog entry defines, which is sent to the provider as written. The list is per model, in display order, and each `model` choice also carries it in a Vibe-only `_meta.thinking_levels` field.
- A permission request offers `allow_once`, two `allow_always` scopes (session,
  permanent) and `reject_once`.
- A `model` or `thinking` change is written to the user's `~/.vibe/config.toml`,
  so a pick made in Omnigent becomes the default of the user's own `vibe` too.
- `auto-approve` is only offered when Vibe's `enable_auto_approve` setting is
  true (the default). An administrator can turn it off.
- `smart-approve` is not offered over ACP unless a Vibe experiment enables it.
- A new workspace is `untrusted`: Vibe then ignores the project's own `.vibe/`
  config, hooks and `AGENTS.md`. Trust is a persistent decision the user makes in
  Vibe (`vibe --trust`, or the TUI prompt).
- Auth is `vibe-acp --setup` (browser sign-in or API key) or `MISTRAL_API_KEY`.
- Vibe's `ask_user_question` tool is disabled unless the client advertises the
  ACP `elicitation.form` capability.

## What Omnigent offers a non-native harness today

| Control | State on `main` |
|---|---|
| Model picker | Shown for `acp` and builtin ACP rows when the agent reports more than one model. The pick is applied warm, per turn, with `session/set_config_option` |
| Launch model, sub-agent `model` | Only for harnesses in `model_env_keys`. Builtin ACP rows are not, so a sub-agent dispatch with a model is refused |
| Effort dial | Static ladder per `EffortFamily`. `AcpExecutor` never reads the effort, so every ACP harness declares `NONE` |
| Permission mode | Agent YAML only (`executor.config.permission_mode`), read once at spawn. `bypassPermissions` makes Omnigent answer the agent's permission requests itself; policy still runs |
| Permission mode in the web UI | Native harnesses only. The picker, the session `PATCH` and the runner handler are hardcoded harness lists |

## Alternatives

### 1. User-configured generic ACP agent (`acp:vibe`)

Each user adds `vibe-acp` under `acp:` in `~/.omnigent/config.yaml`. No code.

- **Pros:** works today; streaming, reasoning, tool cards, approval cards with
  Vibe's own scopes, policy on permission requests, interrupt, images, Omnigent's
  MCP tools, warm model switching and the model picker.
- **Cons:** configured by hand on every host; no install, readiness or setup
  steps; shows up as a custom agent, not as Vibe; `MISTRAL_API_KEY` must be
  granted by hand; no effort; no control of Vibe's approval mode; bypass only
  from agent YAML.

### 2. Builtin ACP catalog row, as-is

One row in `omnigent/acp_cli_harnesses.py`, like `grok` and `jcode`.

- **Pros:** everything in 1, plus a first-class "Mistral Vibe" picker row,
  install hint, readiness gate, setup steps and the `MISTRAL_API_KEY` grant.
  About 20 lines; `tests/test_acp_cli_harnesses.py` checks the wiring per row.
- **Cons:** rows "own their model", so no launch model and no sub-agent model;
  no effort; no control of Vibe's approval mode.

### 3. The Goose pattern: a dedicated executor around `vibe-acp`

`omnigent/inner/vibe_executor.py` and `vibe_harness.py`, as `goose` has.

- **Pros:** complete freedom for Vibe-specific behavior.
- **Cons:** `GooseExecutor` is 1,300 lines that predate the generic executor and
  duplicate it; a new harness module needs about 25 registration points
  (registry sets, spawn-env dispatch, onboarding, CLI help, Factory rules, docs,
  a dozen enumerating tests). The repository's own guidance is to not do this
  for an ACP CLI. Nothing Vibe needs is Vibe-specific: its mode, model and
  thinking controls are standard ACP config options.

### 4. The goose-native pattern: wrap the `vibe` TUI

`omnigent vibe` launches the real TUI in tmux; a bridge injects web messages
and a forwarder mirrors Vibe's session log into the conversation.

- **Pros:** the only option that keeps the whole TUI: every slash command,
  voice, rewind, review, worktrees, Vibe's own pickers. Terminal-first users get
  exactly the product they know.
- **Cons:** by far the largest: goose-native is about 2,400 lines in its harness
  package plus the executor and edits to the runner, CLI and web hubs, none of
  which are pluggable. Web controls need key injection or a relaunch. Omnigent
  policy does not apply unless Vibe's `PRE_TOOL` hooks are also wired (goose-native
  has no policy enforcement at all). Approval cards mean mirroring TUI prompts.
  The session-log format is not a public contract.

### 5. Community harness plugin (`omnigent-vibe`)

A separate package with an `omnigent.community.harness` entry point whose
`create_app()` wraps the generic ACP app.

- **Pros:** no change to core; own release cadence; installable on demand.
- **Cons, all verified in code:**
  - The server accepts an executor's reported model list only for `acp` and
    builtin rows (`_is_acp_executor_harness`), so a plugin harness gets **no
    model picker**.
  - `EffortFamily` is a closed enum mirrored in the web bundle, and the executor
    is core, so effort means subclassing private `AcpExecutor` API from a
    package pinned to one `omnigent` version.
  - The sandbox policy variable is derived from the builtin row table, and the
    Factory permission allowlist is a core table.
  - Native TUI plugins are rejected at load time.
  - The web permission picker cannot be extended by a plugin.

### Builtin versus community, side by side

| | Builtin row | Community plugin |
|---|---|---|
| Ships with | `pip install omnigent` | `pip install omnigent-vibe` |
| Picker label, install hint, readiness, setup steps | Yes | Yes |
| Spec-derived spawn env | Shared builder | Own `spawn_env_builders` entry |
| Model picker from the agent's list | Yes | No |
| Launch model and sub-agent model | Yes, with this change | Yes (`model_env_keys`) |
| Effort dial | Yes, with this change | Only by reusing an existing family and private API |
| Vibe approval mode | Yes, with this change | Only through private API |
| Core review and release needed | Yes | No |

A plugin becomes viable once the seams this change adds are in core; the row is
then liftable into a package without a rewrite.

## Vibe features missing in each approach

"ACP" covers alternatives 1, 2, 3 and 5, which all speak to `vibe-acp`; where
they differ the cell says so. "Chosen" is the plan below.

| Vibe feature | 1 `acp:vibe` | 2 row as-is | Chosen | 4 native TUI |
|---|---|---|---|---|
| Approval modes `ask` / `accept-edits` | User's Vibe default only | User's Vibe default only | Selected from the agent spec | TUI only; no web control |
| `auto-approve` (YOLO) | Only via Vibe's own config | Only via Vibe's own config | Selected from the agent spec | `--auto-approve` at launch |
| `smart-approve` | Missing (not offered over ACP) | Missing | Missing | Available |
| Model selection | Picker, per turn | Picker, per turn | Picker, launch model, sub-agent model | TUI picker; web needs key injection |
| Thinking level | Missing | Missing | Effort dial, clamped to the model's levels | TUI only; `--thinking` at launch |
| Custom agents (`--agent`) | Missing | Missing | Missing (the `agent` option is not driven) | Available |
| Sub-agents | Tool cards only, not child sessions | Same | Same | In the TUI; not mirrored as sessions |
| Slash commands and skills | Typed as text from the second turn; no command list | Same | Same | Available |
| `ask_user_question` | Missing (tool disabled) | Missing | Missing | In the TUI; no web card |
| Todo / plan updates | Missing (not rendered) | Missing | Missing | In the TUI |
| Resume, continue, fork | Missing (cold text replay) | Missing | Missing | `--resume` / `-c`, if wired |
| Rewind, checkpoints, review | Missing | Missing | Missing | Available |
| Worktrees, `--add-dir` | Missing | Missing | Missing | Launch flags, if wired |
| Goals, loops, cron | Tools run; no management UI | Same | Same | Available |
| Voice, narrator | Missing | Missing | Missing | Available |
| Session cost | Tokens only; Vibe's cost figure is dropped | Same | Same | Needs log parsing |
| Limits (`--max-turns`, `--max-price`) | Missing | Missing | Missing | Launch flags, if wired |
| Workspace trust prompt | Missing: trust it in Vibe first | Same | Same | Shown in the TUI |
| Project `.vibe/`, hooks, `AGENTS.md` | Only in a trusted workspace | Same | Same | Available |
| User-level MCP servers, connectors, plugins | Work; no management UI | Same | Same | Available |
| Images | Supported | Supported | Supported | Path injection |
| Omnigent policy on tool calls | On every permission request | Same | Same, and on more calls under `default` | None without hook work |

A community plugin (5) matches column 2, minus the model picker. A dedicated
executor (3) starts at column 2 and can reach "Chosen" or beyond, at its cost.

## What "real" bypass takes

There are two different things called bypass, and Vibe needs both to be
reachable:

1. **Omnigent answers for the user.** `permission_mode: bypassPermissions` makes
   `AcpExecutor` allow each permission request no policy objected to. Nothing
   prompts, a DENY still blocks, an explicit ASK still asks. This exists and
   works with Vibe unchanged. Its limits are where it can be set: agent YAML
   only, fixed at spawn.
2. **Vibe stops asking.** Vibe's `auto-approve` mode. No permission request is
   sent, so Omnigent sees the tool cards but its tool-call policy never runs.
   Today this can only be set in the user's `~/.vibe/config.toml`
   (`default_approval_policy`). Driving it from Omnigent needs the executor to
   set the agent's `mode` option, which is new.

Three things are therefore needed, in order of cost:

- **Executor:** set the agent's session mode from the permission mode (this
  change). `permission_mode: auto-approve` selects Vibe's own bypass;
  `bypassPermissions` keeps meaning the policy-preserving one, and never
  enters an agent's own bypass mode even when the ids match.
- **Vibe:** `enable_auto_approve` must not be disabled by the user or their
  organization. If it is, Vibe does not offer the mode and the turn fails with a
  clear error rather than silently running in another mode.
- **Web and session API (follow-up):** a permission picker and a mid-session
  switch for ACP harnesses. The session `PATCH`, the runner's
  `permission_mode_change` handler and the web picker each list native harnesses
  by name, so this is a cross-stack change of its own.

Recommendation: use `bypassPermissions` unless the per-request round trip is a
problem. It runs just as unattended and keeps policy and audit logging.

## Chosen plan

Alternative 2 plus three generic `AcpExecutor` capabilities, each a standard ACP
feature that a catalog row opts into. This is the fastest route to permissions,
model and effort, and it improves every ACP harness rather than only Vibe.

1. **Row.** `vibe` in `ACP_CLI_HARNESSES`: binary `vibe-acp`, login
   `vibe-acp --setup`, `MISTRAL_API_KEY` and `VIBE_HOME` passthrough, aliases
   `mistral-vibe` and `vibe-acp`.
2. **Model.** A row flag forwards `executor.model` as the launch model and
   registers the row in `model_env_keys`, so `/model` and a sub-agent `model`
   are accepted. Per-turn picks keep switching warm.
3. **Effort.** A row flag declares a new `EffortFamily.VIBE` ladder
   (`none`, `low`, `medium`, `high`, `xhigh`, `max`). The executor finds the
   agent's `thought_level` option, maps `none` to Vibe's `off`, clamps to the
   nearest level the current model lists (ties go down), and restores the
   starting level when the pick is cleared. It never sends an unlisted value, and only `none` selects `off`. A model's own level names cannot be ranked against the dial, so they are not selectable from Omnigent; a model that lists only those keeps its current level.
4. **Permission mode.** A row maps permission modes to the agent's mode ids:
   `default` and `ask` → `ask`, `acceptEdits` → `accept-edits`, `auto-approve`
   → `auto-approve`. Only mapped values select a mode, so no other ACP agent
   changes behavior. Unset leaves the user's Vibe default alone. The mode is
   re-asserted before each prompt, and one the agent withholds or refuses fails
   the turn before the prompt is sent. `auto-approve` is classified as
   approval-skipping, so automations and Factory roles refuse it as an agent
   default, as they do every other bypass mode.

A model id Vibe refuses (for example a spec model from another vendor) is
skipped once and remembered, so later picks keep working.

### Verified

Driven through the real row and `AcpExecutor` against `vibe-acp` 3.2.3 and a
mock model: launch, a shell tool call, the approval request and its options,
warm model switching, effort clamping (`xhigh` → `high`, `none` → `off`) and
restore on clear, and each permission mode (`default` → one card;
`bypassPermissions` and `auto-approve` → none). Vibe connected to Omnigent's
MCP relay and discovered its tool; a model-initiated call to it was not
exercised, and no run used a real Mistral account.

Follow-ups, in priority order: the web permission picker and mid-session switch
for ACP harnesses; `elicitation.form` for `ask_user_question`; `plan` updates;
warm resume with `session/load`; Vibe's cost figure from `usage_update`.

The native TUI wrap (alternative 4) remains the right second step if
terminal-first Vibe users need the TUI itself; it shares nothing with this
change, so it can be added later as `vibe-native` without rework.
