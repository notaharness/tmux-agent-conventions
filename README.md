# Shared tmux agent-session metadata

**First draft — 2026-09-30, revised 2026-11-07. Proposed schema: `1`. Namespace: `@session-*`.**
This is a proposal, not a cross-vendor standard. n10 and Orchestra implement it; see
[Implementations](#implementations).

> This draft predates OSC 7501, the Program Status Protocol announced on 2026-10-06.
> Released tmux does not support it yet. [OSC 7501 and tmux program status](#osc-7501-and-tmux-program-status)
> describes how status in this convention changes once tmux does; the rest of the
> record is unaffected.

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
`-A`/`-g` for authoritative discovery. A reader MAY instead list every session in
one call with `#{@session-…}` formats, provided it validates the required fields;
it then accepts that a value set globally appears on every session. Hooks can supply lifecycle events but no global
hook installation is required. See the [tmux manual](https://man.openbsd.org/tmux#OPTIONS).

The **entire `@session-` prefix** belongs to this convention, including extensions.
Users should treat every option under it as convention metadata, not a personal
option name. This convention claims no names outside that prefix: every other user
option name remains available to users and other tools under their own agreements.
This is a naming agreement, not a reservation enforced by tmux.

Shared keys use `@session-<name>`. Vendor extensions MUST use
`@session-x-<vendor>-<name>`, for example `@session-x-orchestra-last-report`;
`@<vendor>-*` is not an extension namespace for this convention. Extensions use the
same session scope, encoding, size limits and ownership rules as core keys, and count
toward the record's total size. Only their registered vendor defines their semantics;
readers without that extension's contract ignore them. Owners MUST preserve unknown
extensions and MUST NOT clear the whole prefix indiscriminately.

Vendor identifiers MUST be registered in this document before publishing extensions.
Use a unique lowercase token matching `[a-z][a-z0-9]{0,63}`; no reverse-DNS spelling
is required. The single-token vendor component makes prefix boundaries unambiguous.
Registration records a project/owner and resolves collisions before use; identifiers
are never reassigned. Local experiments use the developer's registered project token.

| Vendor token | Project/owner |
| --- | --- |
| `orchestra` | notaharness/plugins — Orchestra |
| `n10` | notaharness/n10 |

Both projects publish records; their extensions are listed under
[Implementations](#implementations).
Agent/launcher values are a separate vocabulary: initially `claude`, `codex`, `gemini`,
`copilot`, `opencode`, `n10`, `orchestra`. Other distinctive agent/launcher tokens
remain readable without registering an extension namespace.

Propose shared additions in this repository with semantics, scope, encoding, owner,
lifecycle and examples, plus use cases from two independent implementations. Merge
into this document before calling a key shared. Experiments remain vendor extensions
until reviewed; the `x-` component identifies vendor ownership, not instability.

### Rationale and extension promotion

[RFC 6648](https://www.rfc-editor.org/rfc/rfc6648.html) deprecates the historical
`X-` convention in application protocols, including HTTP: deployed extensions often
become standards, and renaming them creates compatibility costs and persistent aliases.
Vendor qualification addresses collisions, but does not eliminate that promotion
cost. This draft deliberately keeps `x-` to make vendor ownership visible within one
reserved namespace; it does not claim to follow the RFC's recommendation against
such prefixes. The following versioned transition bounds the cost:

1. Approve a shared key with its own explicit semantics and translation from the
   extension; do not merely strip `x-<vendor>-`.
2. Add the shared key alongside the extension within the current major. An upgraded
   writer may publish both from one source of truth for older vendor readers.
   Shared readers read **only the shared key**; vendor readers read their documented
   key. Readers MUST NOT dual-read, fall back between, or merge the two values. A missing shared
   value stays unknown, even when the extension exists.
3. Declare the retirement major in the promotion entry. At that schema major bump,
   writers MUST drop the promoted extension and readers MUST ignore it. Readers
   supporting older majors may still use the older version's explicit vendor
   contract, without dual-reading. Unrelated vendor extensions remain valid.

For example, a hypothetical `@session-x-orchestra-task-label` could coexist with an
approved `@session-task-label` in major 1, then be removed from major-2 records.
These example keys are not allocated by this draft. No central migration rewrites
sessions: owners opt into the new major by withdrawing and republishing their records.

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
| `@session-status` | One of the states below | Reporter; observed state transition or reconfirmation | `working` |
| `@session-status-kind` | With `blocked` only: `permission`, `question` or `auth`; omit when unknown | Reporter; with each status publication, unset for other states | `permission` |
| `@session-status-at` | UTC RFC 3339 profile `YYYY-MM-DDTHH:MM:SSZ`; observation time of status | Reporter; every status publication, including refresh | `2026-09-30T12:00:00Z` |
| `@session-label` | Human-readable text; no machine identity semantics | Owner or user through owner; rename/task relabel | `Review login flow` |
| `@session-parent` | Native session ID, `$` followed by decimal digits, on this same server; logical supervising session | Owner; assignment/reassignment, unset on detachment | `$3` |

Tokens match `[a-z][a-z0-9-]{0,63}`. Readers preserve unknown tokens as opaque values.
Repo/worktree paths identify local context, not globally unique repositories; two
clones are distinct. For bare repositories, omit worktree and repo in this draft.
A branch value is a best-effort observation, never a lookup key. A disappeared path
stays a dangling binding until the owner explicitly changes it; readers must not
reassociate it by branch or basename.

States are mutually exclusive and match OSC 7501's states and meanings:

| State | Meaning |
| --- | --- |
| `idle` | At rest and ready for new work; nothing awaits the user. |
| `working` | Processing a task, including tool execution and automatic waits or retries. |
| `done` | Finished a task; the result has not been reviewed yet. |
| `blocked` | Cannot continue until a human or supervisor acts. |
| `error` | Failed and stopped. |

`@session-status-kind` says what a `blocked` agent needs: `permission` to approve an
action, `question` for a typed answer, `auth` for a login, token or credential.
Readers treat an unrecognized kind as absent. OSC 7501's `clear` is not a state:
to withdraw status, unset the status keys.

Prefer `blocked` when the agent cannot continue without someone acting; otherwise
`error` or `done` while a result awaits review, then `working` or `idle`. Never
equate a completed turn with process exit. Unknown, missing or unrecognized status
displays as unknown, never idle.
Where tmux exposes OSC 7501 program status, it takes precedence over these keys; see
[OSC 7501 and tmux program status](#osc-7501-and-tmux-program-status).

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
4,096 per value, 256 for labels, 64 for tokens, 32,768 total for the convention record
(counting core and extension values). Writers MUST reject/omit oversized values,
never silently truncate identity fields. Readers MUST tolerate invalid/oversized fields by ignoring them.
Unset means absent; empty is treated as absent by readers. Do not write `null`, `none`
or other sentinels. Timestamps use UTC seconds as above, not epoch or local time.

## Ownership, lifecycle and stale data

1. The owner creates the session, writes known metadata and publishes version last.
   Initialize before starting the agent when feasible; do not invent an initial
   status. Required fields must be present before registration is valid.
2. Exactly one coordinated writer owns each field. The owner may delegate workspace
   fields and the status keys. Readers MUST NOT repair or overwrite foreign tags.
   Handoff stops the old writer before starting the replacement; the protocol
   provides no locking, compare-and-swap or ownership authentication.
3. Publish status, kind and timestamp in one tmux command queue, unsetting kind for
   states other than `blocked`. This is not a
   transaction: readers tolerate partial records and mixed snapshots, retrying or
   showing unknown when needed. Status without a valid timestamp is unknown.
4. `status-at` is the last observation, not necessarily the last transition and not
   a lease. Refresh is optional; there is no mandatory heartbeat or universal TTL.
   Readers show age and may mark stale using a disclosed local policy. Old timestamps
   do not prove death; future timestamps indicate clock skew, not extra freshness.
5. On known agent exit, clear status, kind and timestamp, retaining descriptive context
   for a retained pane. Inspect the declared pane's native `pane_dead`/exit data when
   available. A live shell/pane alone does not prove an agent is alive. Unexpected
   termination may leave stale tags; never automatically kill or adopt from them.
6. Before replacing the agent, stop its reporter and clear runtime fields. Before
   repurposing the session, remove version first, then owned core and extension
   fields. Session destruction discards options. A restore tool must revalidate before republishing.
7. Vendor extensions may appear on a session without `@session-version`; they do not
   make it participate. A vendor may write its own extensions on a session whose
   record another owner manages. That owner preserves them, and withdrawal removes
   only the owner's own fields.

Readers MUST tolerate disappearing sessions, absent fields, unknown keys/states,
invalid values and dangling parent/pane references. Validate pane membership. Parent
links are descriptive, may be cyclic or dangling, and MUST NOT trigger actions.
Cache native IDs only within the current server lifetime; they are not durable IDs.

## OSC 7501 and tmux program status

This draft was written before the [Program Status Protocol](https://www.superlogical.com/rex/docs/build/program-status)
(OSC 7501, [announced 2026-10-06](https://mitchellh.com/writing/program-status-osc7501),
revision 0.4 at the time of writing). A program sends `OSC 7501 ; state=… ST` to its
terminal to report `idle`, `working`, `done`, `blocked` or `error`, or `clear` to
remove its record. `blocked` may carry a `kind` of `permission`, `question` or `auth`;
any report may carry `app`, `title`, a one-line `msg` and, while working or blocked,
`progress`. Records belong to one pty and need no heartbeat. The terminal drops
`working` and `blocked` when the attached process exits or a new shell prompt begins
(OSC 133 `A`); `done` and `error` stay until the terminal decides they have been seen.
Programs detect support with `OSC 7501 ; ? ST` and cannot read records back.

The two cover different things. OSC 7501 says what the program in a pane is doing.
This convention says what the session is: which agent, launched by what, bound to
which workspace and supervised by whom. OSC 7501 carries no cwd, repository,
worktree, branch, launcher or parent, so it replaces only the status keys. This
convention uses OSC 7501's state vocabulary so the two read the same.

### State of tmux support

As of 2026-11-07:

- Released tmux ignores OSC 7501: it drops reports as an unknown OSC and does not
  answer the probe. Claude Code reports only after a positive probe, so it stays
  silent inside tmux. Codex reports without probing, and tmux drops those reports.
- In [tmux#5713](https://github.com/tmux/tmux/issues/5713) the maintainer agreed to
  a reduced form: one root record per pane, exposed as `program_state`,
  `program_name` and `program_message` formats, ignoring `kind` and possibly
  `title`, and clearing on OSC 133 `A` instead of on process exit, which tmux
  cannot observe.
- [tmux#5830](https://github.com/tmux/tmux/pull/5830), open and not yet reviewed,
  implements that form as `#{pane_program_state}`, `#{pane_program_name}` and
  `#{pane_program_message}`. It answers the probe, ignores reports that carry an
  `id`, clears on OSC 133 `A`, RIS and respawn, and keeps `done`/`error` until the
  pane is selected.

Agent behavior above comes from those threads and adopters' reports; this repository
has not tested it.

### What changes once tmux exposes program status

None of this applies until a tmux release ships the formats. Until then the status
pair stands as specified above.

1. **Readers prefer tmux's state.** For the pane named by `@session-pane`, a
   non-empty `#{pane_program_state}` is the session's status, and the status keys
   are ignored. An empty value means no report or an older tmux; the reader falls
   back to `@session-status`, or shows unknown. Readers MUST NOT merge the two
   sources into one value.
2. **Writers stop duplicating it.** An adapter whose agent reports OSC 7501 to a
   supporting tmux SHOULD NOT publish the status keys. They remain for
   agents that do not report, for older tmux, and for states an adapter observes
   that the agent cannot report itself.
3. **Same vocabulary.** `#{pane_program_state}` uses the states above, so readers
   take it verbatim; an unrecognized value is unknown. tmux drops `kind`, so a
   `blocked` state read from tmux has no kind, and readers MUST NOT fill it from
   `@session-status-kind`. `#{pane_program_message}` carries the program's own text
   for display; it has no machine meaning.
4. **No observation timestamp.** tmux keeps no time for program status, so
   `@session-status-at` has no counterpart. OSC 7501's lifetime rules take the
   place of reader-defined staleness for that source.
5. **Per-pane scope.** Status is read from the primary pane only. Helper panes'
   states are not aggregated, consistent with one primary agent per session.
6. **Separate identities.** `#{pane_program_name}` is the program's own `app`
   token, such as `claude-code`; `@session-agent` is the launcher's token, such as
   `claude`. Readers MUST NOT derive one from the other.

Discovery, workspace binding, ownership, supervision and vendor extensions do not
change: OSC 7501 has no equivalent for them.

## Versioning

A single `@session-version` contains the major version. Additive optional keys or
new token/state values retain `1`; readers ignore what they do not understand.
Never change the meaning or encoding of an existing key within a major version.
Incompatible changes require a new major. Readers encountering an unsupported major
may show an unsupported record but MUST NOT interpret it using version-1 semantics.
No central migration is required: old and new sessions coexist, and each owner
republishes its own record when ready. Extension promotion follows the explicit
coexistence and major-version retirement rules above. Missing version means not
participating in this convention.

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
tmux -u -S "$sock" set-option -t "$sid" @session-status working \; \
  set-option -u -t "$sid" @session-status-kind \; \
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
  set-option -u -t "$sid" @session-status-kind \; \
  set-option -u -t "$sid" @session-status-at
# Cleanup this demonstration session only:
tmux -u -S "$sock" kill-session -t "$sid"
```

The examples, local-scope lookup (including a global-only version tag), and literal
UTF-8 round-trip were exercised on tmux 3.4 using a private scratch socket. No other
tmux versions or agent integrations were tested.

## Implementations

n10 (from 1.0.0-beta.6, [notaharness/n10#396](https://github.com/notaharness/n10/pull/396))
and Orchestra 2.0.0 ([notaharness/plugins#24](https://github.com/notaharness/plugins/pull/24))
write and read only this convention. Both replaced their earlier private
`@orchestra-*` tags outright: a session carrying only those is not recognised, and
neither tool migrates one. Each reads records only from launchers `n10` and
`orchestra`, so neither lists, attaches, adopts or kills another launcher's sessions.

### Records each tool publishes

`@session-version` is written last, in the same tmux command queue as the rest of
the record and before the agent starts. Neither tool publishes the status keys,
`@session-branch`, `@session-label` or `@session-parent` yet.

| Session | Core keys | Extensions |
| --- | --- | --- |
| n10 worktree session | version, agent, launcher `n10`, pane, cwd (= worktree), worktree, repo | `x-n10-session-type` `worktree`, `x-n10-branch` |
| n10 agent tab | version, agent, launcher `n10`, pane, cwd (local machine only) | `x-n10-session-type` `agent`, `x-n10-dir` |
| n10 shell tab | none: no agent, so it does not participate | `x-n10-session-type` `shell`, `x-n10-dir` |
| Orchestra worktree player | version, agent, launcher `orchestra`, pane, cwd (= worktree), worktree, repo | `x-orchestra-session-type` `worktree`, `x-orchestra-branch`, `-orchestrator`, `-orchestrator-config`, `-last-report`, `-launching` while starting, `-agent-provisional` while the agent is a guess |
| Orchestra `dir` player | version, agent, launcher `orchestra`, pane, cwd; never worktree or repo | `x-orchestra-session-type` `dir`, `-orchestrator`, `-orchestrator-config`, `-last-report`, `-launching` while starting, `-agent-provisional` while the agent is a guess, `-claude-session` |
| Orchestrator's own session | its owner's record, if any | `x-orchestra-target`; never makes the session participate |

A session is a worktree session when both `@session-worktree` and `@session-repo` are
set. Each tool publishes `@session-version` only on its own record, and only when
the record is complete and valid.

### Vendor extensions

Extension semantics belong to the vendor; the other tool reads them under this
contract.

| Key | Value | Read by |
| --- | --- | --- |
| `@session-x-n10-session-type` | `worktree`, `agent` or `shell` | n10 |
| `@session-x-n10-dir` | Absolute directory an n10 terminal tab was opened in | n10 |
| `@session-x-n10-branch` | Branch the session was created for, unsanitized; a detached checkout's directory name. Task context, never a lookup key | n10, Orchestra |
| `@session-x-orchestra-session-type` | `worktree` or `dir` | Orchestra |
| `@session-x-orchestra-branch` | As `x-n10-branch`, for Orchestra's worktree players | Orchestra, n10 |
| `@session-x-orchestra-orchestrator` | Reporting target: `claude:<id>`, `codex:<id>` or `tmux:<session>`, optionally prefixed `beam:<peer>/` | Orchestra, n10 |
| `@session-x-orchestra-orchestrator-config` | Absolute Claude config directory for a local `claude:` target | Orchestra |
| `@session-x-orchestra-last-report` | `<KIND> <YYYY-MM-DDTHH:MM:SSZ> <outcome>` of the last delivered report. Not agent status | Orchestra, n10 |
| `@session-x-orchestra-launching` | `1` while the placeholder pane exists | Orchestra |
| `@session-x-orchestra-agent-provisional` | `1` while `@session-agent` is only Orchestra's guess for a resume whose harness is unknown; cleared by whichever tool records the harness that actually ran | Orchestra, n10 |
| `@session-x-orchestra-claude-session` | Claude conversation ID of a `dir` player | Orchestra |
| `@session-x-orchestra-target` | On an orchestrator's own session, the `claude:`/`codex:` target its players carry | Orchestra, n10 |

When n10 replaces an agent with a fresh conversation, it unsets
`@session-x-orchestra-orchestrator`, `-orchestrator-config`, `-last-report` and
`-target`, as Orchestra's contract allows. Orchestra reads its routing extensions
even on a session without a valid record, so a player can still report.

### Known gaps

- Both list sessions with `#{@…}` formats, so a value set globally appears on every
  session.
- Neither enforces the 32,768-byte record limit.
- n10 respawns and checks the session's active pane, not `@session-pane`; a user's
  split with another pane focused can diverge from the record.
- Orchestra's `@session-pane` checks fall back to the active pane when the recorded
  pane no longer belongs to the session.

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
| [OSC 7501 Program Status Protocol](https://www.superlogical.com/rex/docs/build/program-status), read 2026-11-07 | Per-pty program state reported by the program itself. It covers status only, and reaches tmux tools only once tmux supports it. See [OSC 7501 and tmux program status](#osc-7501-and-tmux-program-status). |

No claim is made that Claude Code, Codex, iTerm2 or the indicator implement this draft.
Hook-to-state mappings require integration-specific judgment. Titles and terminal
notifications are not substitutes for an authoritative session-local record; OSC 7501
status, once tmux exposes it, is the one exception, and only for status.

## Open questions

1. Is one primary agent per session enough for v1? Default: yes; defer multi-agent
   pane records and aggregation rather than overload session keys.
2. Should `repo` remain a main-checkout path compatible with n10, or identify Git's
   common directory to support bare/linked layouts better? Default: main checkout.
3. Is an observation timestamp without a heartbeat sufficient? Default: optional
   refresh and reader-defined stale display; defer leases and an `exited` state.
   OSC 7501 makes the same choice.
4. Do we need portable external parent/conversation IDs immediately? Default:
   same-server parent only; retain Orchestra routing and resume IDs privately.
