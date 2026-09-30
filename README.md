# Shared tmux agent-session metadata

**First draft — 2026-09-30. Proposed schema: `1`. Working namespace: `@session-*`.**
This is a proposal, not an existing cross-vendor standard or a claim of vendor adoption.

A launcher or agent adapter publishes a small record on a tmux session. Another
launcher, dashboard or terminal tool can discover it without parsing session names,
scraping terminal output or understanding the publisher's private metadata.

## Goals and boundaries

- Discover agent sessions, their primary agent, workspace, launcher and reported state.
- Work with native tmux options; require no daemon, registry file or shared SDK.
- Allow incremental adoption and vendor extensions.

This is **not** an agent-control, messaging, authentication or authorization protocol.
Tags do not grant permission to attach, adopt, send input or kill. They are untrusted
metadata, not proof of process identity. Prompts, credentials, transcripts, transport
addresses and durable conversation recovery are outside the core.

Version 1 describes **one primary agent per session**, optionally alongside helper
panes. Multiple independent agents need separate sessions or vendor metadata; there
is no implicit aggregation or window/pane override of this record. Discovery covers
one selected tmux server. Cross-server and cross-machine discovery are out of scope.

## Namespace and tmux scope

All core keys below are **local session options**. Writers MUST NOT put them on the
server, global defaults, windows or panes. `@session-pane` identifies a pane but is
itself a session option. Session names are human labels, never identity.

Tmux accepts string user options beginning with `@`. `set-option` defaults to session
scope; `-s`, `-w`, `-p` select server, window and pane scope, and `-g` selects global
session/window defaults. Formats read options as `#{@name}`; global inheritance and
format lookup can obscure where a value was set. Use local `show-options` without
`-A`/`-g` for authoritative discovery. Hooks can supply lifecycle events but no global
hook installation is required. See the [tmux manual](https://man.openbsd.org/tmux#OPTIONS).

`@session-*` is reserved by this proposal for reviewed shared meanings. Private keys
use `@<vendor>-*` (for example `@orchestra-last-report`); projects should choose a
recognizable, collision-resistant prefix. This is social coordination, not a tmux
namespace reservation. Experimental keys MUST stay in a vendor namespace.

Propose additions in this repository with semantics, scope, encoding, owner,
lifecycle and examples, plus use cases from two independent implementations. Merge
into this document before calling a key shared. Maintain a small registry here of
agent/launcher tokens; initially `claude`, `codex`, `gemini`, `copilot`, `opencode`,
`n10`, `orchestra`. These are identifiers, not endorsements or implementation claims.
Other projects may use a distinctive token without blocking discovery.

## Core record

MUST and SHOULD express requirements and recommendations for this draft.
Only **version, agent and launcher** are required. Omit unknown or inapplicable optional
fields. Writers SHOULD supply pane and workspace information when known.

“Owner” means the launcher or explicitly appointed adapter managing this record.
“Reporter” means its one designated status producer (agent integration or monitor).
All rows have **session** scope.

| Key | Value format and meaning | Writer; when it changes | Example |
| --- | --- | --- | --- |
| `@session-version` | Positive decimal schema major; currently `1` | Owner; publish last at registration, remove first at withdrawal | `1` |
| `@session-agent` | Token identifying the agent harness, not model or vendor alone | Owner; actual harness launch/replacement | `claude` |
| `@session-launcher` | Token identifying the tool that registered the session | Initial owner; fixed until withdrawal and re-registration, not changed by handoff | `orchestra` |
| `@session-pane` | Native pane ID, `%` followed by decimal digits; must belong to this session | Owner; primary pane allocation/replacement | `%12` |
| `@session-cwd` | Canonical absolute primary working directory; assigned context, not every subprocess's cwd | Owner/appointed workspace adapter; intentional context change | `/home/alice/src/app-wt/src` |
| `@session-worktree` | Canonical absolute root of the assigned Git checkout, including a main checkout | Workspace adapter; binding change, never inferred from branch | `/home/alice/src/app-wt` |
| `@session-repo` | Canonical absolute main checkout root, grouping linked worktrees; omit if unavailable or not Git | Workspace adapter; repository binding change | `/home/alice/src/app` |
| `@session-branch` | Exact current local branch name of assigned checkout, without `refs/heads/`; omit for detached HEAD or unknown | Workspace adapter; registration and observed checkout changes | `feature/login` |
| `@session-status` | One of the states below | Reporter; observed state transition or reconfirmation | `busy` |
| `@session-status-at` | UTC RFC 3339 profile `YYYY-MM-DDTHH:MM:SSZ`; observation time of status | Reporter; every status publication, including refresh | `2026-09-30T12:00:00Z` |
| `@session-label` | Human-readable text; no machine identity semantics | Owner or user through owner; rename/task relabel | `Review login flow` |
| `@session-parent` | Native session ID, `$` followed by decimal digits, on this same server; logical supervising session | Owner; assignment/reassignment, unset on detachment | `$3` |

Tokens match `[a-z][a-z0-9-]{0,63}`. Readers preserve unknown tokens as opaque values.
Repo/worktree paths identify local context, not globally unique repositories; two
clones are distinct. For bare repositories, omit worktree and repo in this draft.
A branch value is a best-effort observation, never a lookup key. A disappeared path
stays a dangling binding until the owner explicitly changes it; readers must not
reassociate it by branch or basename.

States are mutually exclusive:

| State | Meaning |
| --- | --- |
| `busy` | Processing a task, including tool execution or automatic waits/retries. |
| `idle` | Ready for new work; no outstanding request for intervention. |
| `waiting` | Cannot proceed until a human/supervisor answers or grants permission. |
| `attention` | Review or intervention requested, including an error or finished result awaiting review; not necessarily blocked on a specific answer. |

Prefer `waiting` when an explicit answer is required; otherwise `attention` for an
outstanding review/incident, then `busy` or `idle`. Never equate a completed turn
with process exit. Unknown/missing status displays as unknown, never idle.

## Encoding

Values MUST be valid UTF-8, single-line strings, with no C0/C1 control characters
(including NUL, tab, CR, LF and ESC). No JSON, shell quoting, URL escaping or base64
layer is stored. Spaces, quotes and literal `#{...}` are ordinary data. Quote command
arguments; do not use `set-option -F`, shell `eval` or recursive format expansion on
metadata. Display renderers must escape their own markup/control syntax.

Paths MUST be absolute, symlink-resolved on the hosting machine, with no `.`/`..`
components or trailing slash except `/`. Do not expand another machine's path
locally. Preserve path case and Unicode bytes; no Unicode normalization is imposed.
If a path cannot be represented, omit the field rather than escaping or truncating it.

Limits are **UTF-8 bytes**, imposed by this convention, not claims about tmux:
4,096 per value, 256 for labels, 64 for tokens, 32,768 total for the shared record
(counting values). Writers MUST reject/omit oversized values, never silently truncate
identity fields. Readers MUST tolerate invalid/oversized fields by ignoring them.
Unset means absent; empty is treated as absent by readers. Do not write `null`, `none`
or other sentinels. Timestamps use UTC seconds as above, not epoch or local time.

## Ownership, lifecycle and stale data

1. The owner creates the session, writes known metadata and publishes version last.
   Initialize before starting the agent when feasible; do not invent an initial
   busy/idle state. Required fields must be present before registration is valid.
2. Exactly one coordinated writer owns each field. The owner may delegate workspace
   fields and the status pair. Readers MUST NOT repair or overwrite foreign tags.
   Handoff stops the old writer before starting the replacement; the protocol
   provides no locking, compare-and-swap or ownership authentication.
3. Publish status then its timestamp in one tmux command queue. This is not a
   transaction: readers tolerate partial records and mixed snapshots, retrying or
   showing unknown when needed. Status without a valid timestamp is unknown.
4. `status-at` is the last observation, not necessarily the last transition and not
   a lease. Refresh is optional; there is no mandatory heartbeat or universal TTL.
   Readers show age and may mark stale using a disclosed local policy. Old timestamps
   do not prove death; future timestamps indicate clock skew, not extra freshness.
5. On known agent exit, clear status and timestamp, retaining descriptive context
   for a retained pane. Inspect the declared pane's native `pane_dead`/exit data when
   available. A live shell/pane alone does not prove an agent is alive. Unexpected
   termination may leave stale tags; never automatically kill or adopt from them.
6. Before replacing the agent, stop its reporter and clear runtime fields. Before
   repurposing the session, remove version first, then owned shared fields. Session
   destruction discards options. A restore tool must revalidate before republishing.

Readers MUST tolerate disappearing sessions, absent fields, unknown keys/states,
invalid values and dangling parent/pane references. Validate pane membership. Parent
links are descriptive, may be cyclic or dangling, and MUST NOT trigger actions.
Cache native IDs only within the current server lifetime; they are not durable IDs.

## Versioning

A single `@session-version` contains the major version. Additive optional keys or
new token/state values retain `1`; readers ignore what they do not understand.
Never change the meaning or encoding of an existing key within a major version.
Incompatible changes require a new major. Readers encountering an unsupported major
may show an unsupported record but MUST NOT interpret it using version-1 semantics.
No migration is required: old and new sessions coexist, and each owner republishes
its own record when ready. Missing version means not participating in this convention.

## Worked examples

POSIX shell; `sock` selects a server the caller already knows and may access. For an
existing agent, use its actual session ID. This demonstration creates only a holding
shell: `claude` below illustrates metadata, not a launched agent.

```sh
sock=/tmp/session-spec-demo.sock
sid=$(tmux -u -S "$sock" -f /dev/null new-session -d -P -F '#{session_id}' \
  -s review -c /tmp 'sleep 600')
pane=$(tmux -u -S "$sock" list-panes -t "$sid" -F '#{pane_id}')
tmux -u -S "$sock" set-option -t "$sid" @session-agent claude
tmux -u -S "$sock" set-option -t "$sid" @session-launcher orchestra
tmux -u -S "$sock" set-option -t "$sid" @session-pane "$pane"
tmux -u -S "$sock" set-option -t "$sid" @session-cwd /tmp
tmux -u -S "$sock" set-option -t "$sid" @session-label 'Review login flow'
tmux -u -S "$sock" set-option -t "$sid" @session-version 1

# An adapter observing work begin:
tmux -u -S "$sock" set-option -t "$sid" @session-status busy \; \
  set-option -t "$sid" @session-status-at "$(date -u +%Y-%m-%dT%H:%M:%SZ)"

# Direct local read; no inherited options (-A), global (-g), or pane (-p) scope.
tmux -u -S "$sock" show-options -qv -t "$sid" @session-agent
# Convenient display, not authoritative scope validation:
tmux -u -S "$sock" display-message -p -t "$sid" \
  '#{session_id} #{@session-agent}: #{@session-status} (#{@session-label})'
```

A second tool, such as n10, discovers Orchestra's published agents using only shared
keys. This minimal reader accepts the required fields; production readers additionally
validate the encodings/limits above. Reading each key avoids delimiter ambiguity.

```sh
tmux -u -S "$sock" list-sessions -F '#{session_id}' |
while IFS= read -r id; do
  version=$(tmux -u -S "$sock" show-options -qv -t "$id" @session-version 2>/dev/null) || continue
  [ "$version" = 1 ] || continue
  agent=$(tmux -u -S "$sock" show-options -qv -t "$id" @session-agent 2>/dev/null) || continue
  launcher=$(tmux -u -S "$sock" show-options -qv -t "$id" @session-launcher 2>/dev/null) || continue
  [ -n "$agent" ] && [ -n "$launcher" ] || continue
  printf '%s agent=%s launcher=%s\n' "$id" "$agent" "$launcher"
done
# Example: $0 agent=claude launcher=orchestra

# Clear status when the primary agent exits:
tmux -u -S "$sock" set-option -u -t "$sid" @session-status \; \
  set-option -u -t "$sid" @session-status-at
# Cleanup this demonstration session only:
tmux -u -S "$sock" kill-session -t "$sid"
```

The examples, local-scope lookup (including a global-only version tag), and literal
UTF-8 round-trip were exercised on tmux 3.4 using a private scratch socket. No other
tmux versions or agent integrations were tested.

## Starting point and compatibility

Local sources checked on 2026-09-30 (targeted files, not whole-repository audits):

- `~/Documents/Code/Personal/kirby/libs/core/src/lib/session-identity.ts`: n10's
  `ORCHESTRA_TAG`, identity parsing, matching and tag generation.
- `~/Documents/Code/Personal/kirby/libs/terminal-tmux/AGENTS.md`: tag-before-launch
  policy, exact targets, native pane lifecycle and no global hooks.
- `~/.claude/plugins/cache/notaharness/orchestra/1.6.0/skills/orchestrator/scripts/`:
  tag references in `spawn.sh`, `sessions.sh`, `adopt.sh`, `kill.sh`, plus relevant
  `_lib.sh` and `_launch.sh` sections; constants in sibling
  `skills/player/scripts/_routing.sh`.
- Installed `~/.agents/skills/player/scripts/report.sh`: report delivery and outcome
  recording. Its three-field report agrees with the plugin routing constants; n10's
  comment describes only kind and timestamp. Readers should not assume identical
  semantics merely because names match.

| Existing `@orchestra-*` suffix | Proposed treatment |
| --- | --- |
| `agent`, `spawner` | Generalize to `agent`, `launcher`. Use the actual harness selected, not a fallback guess. |
| `worktree-path` | Generalize to `worktree`, retaining canonical checkout identity. |
| `repo` | Generalize for Git main-checkout paths; Orchestra `dir` players instead map this to `cwd` and omit `repo`. |
| `branch` | **Do not copy blindly:** existing value is launch/task context and may be a detached directory name. Shared branch requires a fresh checkout observation; retain launch context privately. |
| `session-type` | Keep private for now: n10 `worktree/shell/agent` and Orchestra `worktree/dir` classify different things. Shared version + agent identify participation. |
| `orchestrator` | Generalize only a resolvable same-server logical parent to `parent`. Keep `claude:`, `codex:`, `tmux:<name>` and `beam:` report routing private. |
| `orchestrator-config`, `claude-session` | Tool-specific config/resume identifiers; keep private. |
| `last-report` | Tool-specific kind, timestamp and transport outcome; **not agent status**. No automatic DONE → idle or QUESTION → waiting conversion. |
| `launching` | Tool-specific placeholder coordination; keep private. |

Adapters may dual-write shared and existing tags from one source of truth. Shared
readers prefer a supported shared record, never fill its missing fields from legacy
tags. Legacy-only support is an explicit vendor adapter, not generic discovery.

## Other prior art actually checked

These are bounded observations of the linked documentation/source as read on
2026-09-30, not claims about every release or exhaustive absence of other mechanisms.

| Source checked | Observation and relevance |
| --- | --- |
| [tmux manual: options, formats, hooks](https://man.openbsd.org/tmux) | Native string options and event hooks supply storage and lifecycle primitives. They do not define this agent schema. |
| [Claude Code hooks reference](https://code.claude.com/docs/en/hooks) | Hook payloads include `session_id` and `cwd`; events include SessionStart, UserPromptSubmit, PermissionRequest and Stop. An adapter can publish observations. This page does not establish automatic shared tmux tagging. |
| [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) | `notify` invokes a command with a JSON payload. This is an integration point, not evidence of built-in `@session-*` publication or enough coverage for every status transition. No Codex source audit was performed. |
| [tmux-agent-indicator README](https://github.com/accessd/tmux-agent-indicator) and [agent-state.sh](https://github.com/accessd/tmux-agent-indicator/blob/main/scripts/agent-state.sh) | Uses `@agent-indicator-*` for configuration and global environment entries `TMUX_AGENT_PANE_<id>_STATE` / `_AGENT` for runtime state. States include running, needs-input, done and off. Demonstrates existing pane-oriented state with different storage and semantics. |
| [iTerm2 escape-code reference](https://iterm2.com/documentation-escape-codes.html) | OSC 1337 SetUserVar sets terminal variables with base64 values. This is terminal metadata, not tmux session options; no automatic bridge is specified here. |

No claim is made that Claude Code, Codex, iTerm2 or the indicator implement this draft.
Hook-to-state mappings require integration-specific judgment; OSC, titles and terminal
notifications are not substitutes for an authoritative session-local record.

## Open questions for Hermann

1. Keep the broad `@session-*` prefix, or choose `@agent-session-*` before sharing?
   Default: keep the requested working name until other implementers weigh in.
2. Is one primary agent per session enough for v1? Default: yes; defer multi-agent
   pane records and aggregation rather than overload session keys.
3. Should `repo` remain a main-checkout path compatible with n10, or identify Git's
   common directory to support bare/linked layouts better? Default: main checkout.
4. Is an observation timestamp without a heartbeat sufficient? Default: optional
   refresh and reader-defined stale display; defer leases and an `exited` state.
5. Do we need portable external parent/conversation IDs immediately? Default:
   same-server parent only; retain Orchestra routing and resume IDs privately.
