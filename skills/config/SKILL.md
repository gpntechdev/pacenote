---
name: config
description: >
  Invoke whenever the user asks to change, set, show or check a pacenote setting (gate
  granularity, TDD, retention, PR host, ticket key, model roles, project commands, the
  ticket-source MCP server, specialist review passes, skill discovery, the skills
  allowlist and layers, a personal override for one teammate) or runs `/pacenote:config
  [--local] [key=value ...] [--add|--remove key=item]`. It reads `pacenote.yml` (and the
  personal `pacenote.local.yml`), shows the current value of the keys named (or the whole file
  when none), asks for the new values, patches them in place with `config-set` and shows
  `old -> new`. Not for creating the workspace; that is `/pacenote:init`.
---

# Skill: config

Changes settings in `pacenote.yml` (team) or `pacenote.local.yml` (personal, gitignored) after
`init`, one or more keys per run. The only writer is the `config-set` script, so comments, order and unknown keys survive and values land in their
documented form.

## Inputs

- `../../scripts/resolve-paths` output: the config path.
- [`../_shared/pacenote-yml.md`](../_shared/pacenote-yml.md): every key, its values and who reads it.
- The arguments, if any: `key=value` pairs or bare key names, and `--local`.
- `<workspace_root>/pacenote.local.yml`: the personal keys (`pacenote-yml.md`, "pacenote.local.yml").

## Outputs

- The patched `<workspace_root>/pacenote.yml`, or with `--local` the personal
  `<workspace_root>/pacenote.local.yml` (never committed).
- No commit; the change rides with the next step's commit, or the user commits it.

## Protocol

1. **Resolve.** Run `resolve-paths`. No config: say `run /pacenote:init first` and stop.
2. **Show.** With bare key names or no arguments, print the current line for each key named
   (all keys when none), taken from the file as it is. Unknown key: name the closest keys
   from `pacenote-yml.md` and stop. Show a personal key's value from `resolve-paths`
   (`models`, `settings`) and say which file it came from.
3. **Ask.** For each key without a value, ask for one, listing the documented values from the
   `Key semantics` table. Refuse a value outside that list before touching the file.
   List keys (`skills.allowlist`, `layers.<name>`) take `--add` or `--remove` with one
   item each, as `key=item`; a new layer name opens a new key. A documented key the file
   lacks (`git.wrapper_pr`, `flow.runtime_verify`, `commands.serve` on a file from before
   M7) is inserted by `config-set`. `sources.mcp` on a file from before M5 (`sources: []`):
   show the by-hand edit from `pacenote-yml.md` and stop. A personal key (`assistant`,
   `models.*`, `flow.gate_granularity`, `git.worktrees`) without `--local`: ask "for you only
   (`pacenote.local.yml`) or for the team (`pacenote.yml`)?". `assistant` is personal only.
4. **Patch.** Run `../../scripts/config-set --file <config>` with every
   `key=value` in one call, adding `--local` for the personal file (list items: a second
   call with `--add` or `--remove`). A team-policy key with `--local` is refused by the
   script; show its line, which names `pacenote.yml`. Show its
   `old -> new` list verbatim. On refusal, show the
   script's message and stop; never repair the file by hand. `sources.mcp=atlassian`: ask
   whether to install the server into `.mcp.json`; on yes run
   `../../scripts/init-workspace --root <root> --add-mcp atlassian`
   (root: `wrapper_root` from `resolve-paths`, or the repo holding `.pacenote/`) and show its
   report; say that `/mcp` authorises it once, interactively.
5. **Say when it applies.** `flow.gate_granularity`, `flow.critic`, `flow.specialists`,
   `flow.tdd`, `models.*` and `layers.*` take effect at the next step that reads them; a step
   already running keeps its values. `git.*` and `commands.*` apply immediately.
6. **Handoff** per [`../_shared/handoff.md`](../_shared/handoff.md): `Produced` is the config
   path, `Next` is whatever the user was doing.

## Anti-patterns

- Editing `pacenote.yml` with a text tool; `config-set` is the only writer.
- Regenerating the file from the reference; unknown keys and comments would be lost.
- Changing a key the user did not name because it "looked wrong".
- Persuading the user to change a model role; roles are theirs to set.
