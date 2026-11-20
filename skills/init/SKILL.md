---
name: init
description: >
  Invoke whenever the user asks to set up, initialise, install or configure pacenote (or "the
  workflow") in a repository or around one, or runs `/pacenote:init [--wrapper [<folder|url>]]`.
  It does the mechanical setup only: picks embedded (inside the repo) or wrapper (your own
  repo around a client repo that must get no files), detects greenfield or brownfield, git
  host, ticket convention and project commands with scripts, asks a short interview
  (assistant, retention, TDD, gate granularity, PR host, private mode, team install; wrapper:
  where docs land), then writes `pacenote.yml`, the personal `pacenote.local.yml`, the
  no-attribution setting, the team-install keys for a committed workspace, the MCP config with Context7 (and the Atlassian server when Jira is the ticket
  source) and a pointer block in `CLAUDE.md` or `AGENTS.md`, and commits. It writes no project knowledge; that is
  `/pacenote:onboard`, which it hands off to.
---

# Skill: init

Creates the pacenote workspace. Everything it writes is either a verbatim copy of a reference
file or the answer to a question; nothing is generated from a scan of the code. Two modes,
one script: embedded puts the workspace in `<repo>/.pacenote/`; wrapper puts it at the root of
the user's own repo around the code repo ([`./references/wrapper.md`](./references/wrapper.md)).

## Inputs

- The current directory (the repository, a folder inside it, or the wrapper folder) and the
  arguments: `--wrapper [<folder|url>]`.
- [`../_shared/pacenote-yml.md`](../_shared/pacenote-yml.md): the config file the script copies.
- [`../_shared/no-attribution.md`](../_shared/no-attribution.md): the setting the script merges.
- [`../_shared/paths.md`](../_shared/paths.md): what the roots mean.
- `./templates/CLAUDE.md`, `./templates/AGENTS.md` and `./templates/lessons.md`, rendered by
  the script; [`../_shared/runtime.md`](../_shared/runtime.md): what each assistant gets.
- [`./references/wrapper.md`](./references/wrapper.md): the wrapper-mode delta.

## Outputs

- Embedded: `<repo>/.pacenote/pacenote.yml`, `<repo>/.pacenote/docs/` (with `lessons.md`),
  `<repo>/.pacenote/spec/`, `<repo>/.pacenote/sources/`; `<repo>/.claude/settings.json`
  (attribution off), `<repo>/.mcp.json` (Context7), `<repo>/CLAUDE.md` pointer block between
  `<!-- pacenote:begin -->` and `<!-- pacenote:end -->`, `<repo>/.gitattributes` (`merge=union`
  for `lessons.md` and the `features/` and `decisions/` indexes).
- Team install, when chosen: `extraKnownMarketplaces` and `enabledPlugins` in
  `.claude/settings.json`; for Codex `.agents/plugins/marketplace.json` and a `[plugins]` table in
  `.codex/config.toml`.
- Every assistant: `pacenote.local.yml` next to `pacenote.yml` (`assistant`, and Codex or
  Cursor `models.*`), gitignored by `<workspace_root>/.gitignore`. Codex and Cursor instead
  of the Claude files: an `AGENTS.md` block, and `.codex/config.toml` or `.cursor/mcp.json`.
- Private mode instead: `CLAUDE.local.md`, `.claude/settings.local.json`, three lines in
  `.git/info/exclude`, no `.mcp.json`.
- Wrapper: the same files at the wrapper root, `docs/` where the user chose, `.gitignore`
  with the code folder and `.worktrees/`; nothing in the code repo.
- One commit `chore: initialise pacenote workspace` (none in private mode).

## Protocol

1. **Refuse a second init.** Run `../../scripts/resolve-paths`. If it finds
   a config, run `../../scripts/runtime --from <workspace_root>`. When its `local_config` is
   empty (a teammate's clone: `pacenote.local.yml` is never committed), ask only the
   assistant question from step 3 and run `../../scripts/config-set --file <config> --local
   assistant=<a>`, which also writes that assistant's model defaults; show its `old -> new`.
   Then say `already initialised at <config>; use /pacenote:config to change settings` and
   end with the handoff block. No commit.
2. **Detect and pick the mode.** Run `../../scripts/detect-repo`. Decide
   the mode per `wrapper.md` ("Deciding the mode"); wrapper: settle the code repo and run
   `detect-repo` and `detect-commands` again with `--from <code>`. Embedded: run
   `detect-commands`. If the workspace repo's `git` is false, ask whether to run `git init`;
   on no, stop. Keep the JSON results; they answer most of the interview.
3. **Interview**, one grouped question set with defaults prefilled, nothing that detection
   already answered:
   - assistant: Claude Code / Codex / Cursor, the recommended one from
     `../../scripts/runtime --suggest` (a guess; always asked, never assumed);
   - retention for full-tier features: `distill` (default) / `clean` / `keep`;
   - TDD: off (default) / on;
   - gate granularity for implementation: `phase` (default) / `task` / `end`;
   - PR host: prefilled from `remote_host`; ask only when it is `none`;
   - ticket key: ask only when `ticket_key` is empty ("none" is a valid answer);
   - embedded: private mode, no (default) / yes, for a repo whose team should not see pacenote
     files; wrapper: where `docs/` lands (`wrapper.md`, "Interview");
   - ticket source: none (default) / Jira + Confluence, which installs the Atlassian MCP
     server so `start --from PROJ-123` fetches the ticket ([`../_shared/sources.md`](../_shared/sources.md));
   - committed workspace only (not private mode): team install, which assistants teammates are
     set up for. Prefill the person's assistant; offer each `runtime.md` row whose
     `team_install` is `settings` or `repo_marketplace` (Codex: say "unverified live"), or
     none. Cursor: no option; say an admin adds the team marketplace (`docs/TEAM.md`).
4. **Create.** Run `../../scripts/init-workspace --root <root> --assistant <a> [--private]
   [--team-install <a>[,<b>]]`
   (wrapper: `--mode wrapper --code <name> [--docs <name>/docs]`); Jira + Confluence: then
   `init-workspace --root <root> --add-mcp atlassian`. Show the `created`, `merged`,
   `skipped` and `warnings` lists as they came back.
5. **Configure.** Run `../../scripts/config-set --file <config>` with the
   interview answers and the derived values: `project` (from `project_name`), `git.pr_host`,
   `git.ticket_key`, each non-empty `commands.*` from `detect-commands`, and in wrapper mode
   `mode`, `paths.code_root` and `paths.docs_root` (`wrapper.md`), and `sources.mcp=atlassian`
   when chosen. Show the `old -> new`
   list; mark derived values so the user can correct them with `/pacenote:config`.
6. **Commit** (skip in private mode): stage exactly the paths the script created or merged
   (never `pacenote.local.yml`), commit `chore: initialise pacenote workspace` on the current branch of the
   workspace repo, no attribution line; wrapper with docs in the code repo: the second
   commit `wrapper.md` names.
7. **Handoff** per [`../_shared/handoff.md`](../_shared/handoff.md). `Next`: `/pacenote:onboard`.
   Greenfield: add a second line "then `/pacenote:scaffold` once the architecture section is
   signed off". Wrapper: the two lines from `wrapper.md` ("Handoff additions"). Last line:
   "then `/pacenote:toolsmith` for project skills and MCP servers, once onboarding is done".
   Atlassian installed: one more line, "authorise it once with `/mcp` in an interactive
   session; until then a ticket key falls back to a paste".

## Anti-patterns

- Regenerating or hand-editing `pacenote.yml`; `config-set` is the only writer.
- Putting knowledge into the CLAUDE.md block; it points at `<docs_root>/`, nothing more.
- Reading source files to "get a feel" for the repo; `detect-repo` already counted them.
- Asking a question whose answer is in the detection output.
- Committing files the script did not touch, or anything in a wrapped code repo beyond the
  docs folder the user sent there.
- Describing the wrapper's own folder from its `detect-repo` output; the code repo's
  detection is the one that matters.
