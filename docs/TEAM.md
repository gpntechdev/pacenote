# pacenote for a team

How several people share one pacenote workspace: what goes in git, how teammates get the
plugin, how parallel features merge, and what each person sets for themselves.

Commands marked **unverified** come from the Codex or Cursor docs (re-read 2026-11-20). They
have not been run live yet and are to be confirmed in the live run. The scripts behind the
Claude Code sections were run in a scratch repo with two clones (DECISIONS 2026-12-23 M8). The
`claude plugin` commands, the trust prompt and the draft PRs were not (same entry).

## 1. Choosing a setup

| Setup | Who sees the specs | Pick it when |
|---|---|---|
| **Embedded, committed**: `/pacenote:init` in the code repo | everyone; specs, design and the feature record are reviewed in the code PR | the team agrees to keep `.pacenote/` in the repo |
| **Embedded, private**: `/pacenote:init`, private mode **yes** | only you; `.pacenote/` sits in `.git/info/exclude` | you try pacenote alone in a repo whose team doesn't use it. Nothing below applies: there is nothing to share |
| **Wrapper with a remote**: `/pacenote:init --wrapper <code folder or URL>`, then `/pacenote:config git.wrapper_pr=true` | whoever has the wrapper repo; the code repo gets no pacenote files | the code repo must stay clean (client work, open source), and the team shares specs in their own repo |

In a wrapper with `git.wrapper_pr: true`, `deliver` opens a draft PR for the wrapper branch
next to the code PR, and `close` leaves that merge to the PR.

## 2. What is committed and what stays local

Committed (the team's):
- the workspace config: `pacenote.yml`; `.pacenote/` (embedded) or the wrapper root, with
  `docs/` and the open features under `spec/`;
- `skills.lock` and the project skills it lists (`.claude/skills/`, or `.agents/skills/` for
  Codex and Cursor);
- `.claude/settings.json`: attribution off, plus the team-install keys (section 3);
- the memory pointer block in `CLAUDE.md` or `AGENTS.md`;
- MCP config without secrets: `.mcp.json`, `.codex/config.toml`, `.cursor/mcp.json`;
- `.gitattributes` (the `merge=union` lines, section 4);
- for Codex: `.agents/plugins/marketplace.json`.

Local, never committed:
- `pacenote.local.yml`, gitignored by the workspace `.gitignore` (section 6);
- `.claude/settings.local.json` and `CLAUDE.local.md`;
- `.runtime/`, `.quarantine/`, `.drafts/` and `.worktrees/`;
- `.env` and anything else holding a secret (section 9).

## 3. Installing pacenote for everyone

`/pacenote:init` asks "team install" in a committed workspace. Its answer writes the files
below, which you commit with the rest of init. The keys can also be added by hand.

### Claude Code

What init writes into `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "pacenote": { "source": { "source": "github", "repo": "gpntechdev/pacenote" } }
  },
  "enabledPlugins": { "pacenote@pacenote": true }
}
```

The same keys by hand, from the repo root, followed by a commit of `.claude/settings.json`:

```
claude plugin marketplace add gpntechdev/pacenote --scope project
claude plugin install pacenote@pacenote --scope project
```

Each teammate, after cloning:
1. Start an interactive session in the repo (`claude`) and accept the workspace trust
   dialog. Trust is what registers the marketplace. A `claude -p` run never shows the dialog
   and ignores the entry in a folder that was never trusted.
2. Install the plugin once. A committed `enabledPlugins` does not install it; until the
   install runs, `/plugin` shows "isn't installed here".

   ```
   claude plugin install pacenote@pacenote --scope project
   ```

3. Check it:

   ```
   claude plugin list
   ```

   The list shows `pacenote@pacenote`, enabled. In a session, `/pacenote:status` answers.

A private marketplace repo needs git credentials that work without a prompt (an SSH key in
the agent, or `gh auth login` then `gh auth setup-git`).

### Codex (unverified)

What init writes for a Codex team: `.agents/plugins/marketplace.json`, with a `url` source
for `https://github.com/gpntechdev/pacenote.git`, and this table in `.codex/config.toml`:

```toml
[plugins."pacenote@pacenote"]
enabled = true
```

Codex reads project `.codex/config.toml` only in a trusted project. The repo marketplace is
documented for the ChatGPT desktop app; for the CLI it is only implied. Each teammate (all
**unverified**):

```
codex plugin marketplace add gpntechdev/pacenote
codex plugin add pacenote@pacenote
```

Then trust the plugin's hooks once in an interactive `codex` session. Without that, the
secrets guard does not run.

### Cursor (unverified)

There is nothing to write in the repo: a team marketplace is a dashboard action, on the
Teams and Enterprise plans only. An admin:
1. opens Dashboard → Plugins & MCPs → Team Marketplaces → Add Marketplace → Import from Repo;
2. pastes `https://github.com/gpntechdev/pacenote`;
3. sets pacenote to Default On or Required.

Teammates find it in Customize. Without a Teams plan, each person loads it from a checkout
(**unverified**):

```
cursor-agent --plugin-dir /path/to/pacenote
```

### Pinning a version

- **Claude Code.** Add `"ref": "<branch or tag>"` to the `source` object above, or pin while
  adding:

  ```
  claude plugin marketplace add gpntechdev/pacenote#<ref> --scope project
  ```

  `init-workspace --ref <ref>` writes the same `ref`. Teammates get a new copy only when
  the plugin's `version` changes.
- **Codex (unverified).** `codex plugin marketplace add gpntechdev/pacenote --ref <ref>`, or
  `"ref"` in the `source` of `.agents/plugins/marketplace.json`.
- **Cursor.** No pinning is documented. Auto Refresh follows the default branch and needs
  the Cursor GitHub App.

## 4. Parallel work

One spec folder and one branch per feature (`/pacenote:start <feature>`), so `state.yml`
never conflicts: each feature's file lives only on its own branch. Wrapper teams with
`git.worktrees: true` get a worktree per feature (`.worktrees/<feature>/`, local only).

### Merging the shared files

Only these files take lines from more than one feature:

| File | How it merges |
|---|---|
| `<docs_root>/lessons.md` | `merge=union` in `.gitattributes`: both features' lines are kept, no conflict. Run `/pacenote:lessons-prune` when `/pacenote:status` says it is over its cap |
| `<docs_root>/features/README.md`, `<docs_root>/decisions/README.md` | `merge=union`: both rows are kept, also when both branches created the file. `/pacenote:docs-clean` restores row order and finds rows that are missing or stale |
| decision files `<docs_root>/decisions/NNNN-*.md` | two branches can each take the next free number. After both merge, `/pacenote:docs-clean` reports `duplicate_number` with the next free one. Rename the later file, then fix its H1, its README row and links to it |
| `skills.lock` | no union. Two installs of different skills: keep both sections. One skill updated on both sides: keep the newer `commit`. Then run `/pacenote:toolsmith --update` to verify the hashes |

Git's built-in union driver applies to local merges and rebases. **Unverified**: whether a
host's merge button (GitHub, GitLab) honours it. If the host reports a conflict in one of
these files, merge locally:

```
git switch <feature branch>
git merge origin/main
git push
```

`.gitattributes` names the docs path init used. If you later move `paths.docs_root`,
update the three lines. When the wrapper's docs live in the code repo, init writes no
`.gitattributes` (the code repo gets no pacenote files); add the lines there only if that
team agrees.

### Picking up a teammate's feature

Embedded:

```
git fetch
git switch <feature branch>
```

Then, in a session:

```
/pacenote:status
```

`status` finds the feature by the branch and names the next step (for example
`/pacenote:implement <feature>`). Every step resumes from `state.yml`, nothing from the
conversation, so the next command works in your session the same as in theirs.

Wrapper: fetch and switch both repos to the same branch:

```
git fetch
git switch <feature branch>
git -C <code folder> fetch
git -C <code folder> switch <feature branch>
```

When the feature was started in a worktree, `/pacenote:status` names the
`scripts/worktree add` command that opens it on your side. That command checks out
`origin/<branch>` in both repos.

## 5. Reviewing spec artifacts

In the PR of a committed workspace, reviewers read:
- `spec/<feature>/spec.md`: the acceptance criteria are the contract;
- `design.md` (full tier): the approach and the decisions it records;
- `tasks.md`: the coverage matrix, AC → task → test;
- on `close` with `distill`, the spec folder goes. What stays is the record in
  `<docs_root>/features/<feature>.md`, a row in `features/README.md` and any decision file.
  That record is the artifact to review in the closing commit.

Wrapper: the code PR has no specs. With `git.wrapper_pr: true`, `deliver` opens the
wrapper's draft PR on the same branch name and links the two. Review the specs there and
merge both together.

## 6. Shared vs personal settings

`pacenote.yml` is team policy. A personal value goes in `pacenote.local.yml`, through
`config`:

```
/pacenote:config --local flow.gate_granularity=task
/pacenote:config --local models.judgment=<model>
/pacenote:config --local git.worktrees=true
```

| Personal (`--local` allowed) | Team policy (refused in the local file) |
|---|---|
| `assistant` (set by `init`), `models.judgment`, `models.execution`, `models.cheap`, `flow.gate_granularity`, `git.worktrees` | gates (`flow.critic`, `flow.specialists`, `flow.runtime_verify`), `flow.retention`, `flow.keep_days`, `flow.tdd`, `git.authority`, `git.pr_host`, `git.ticket_key`, `git.wrapper_pr`, `commands.*`, `docs.*`, `sources.*`, `skills.*`, `layers.*`, `mode`, `project`, `paths.*` |

A team-policy key in `pacenote.local.yml` is refused by `config-set --local` and ignored by
every reader. `state check` also stops every step until you remove it, which catches a hand
edit.

## 7. Mixed assistants

One workspace serves Claude Code, Codex and Cursor users together. What differs per person:

| | Claude Code | Codex (unverified) | Cursor (unverified) |
|---|---|---|---|
| install | section 3, Claude Code | section 3, Codex | section 3, Cursor |
| `assistant` in your `pacenote.local.yml` | `claude` | `codex` | `cursor` |
| commands | `/pacenote:<step>` | `$pacenote:<step>` | `/<step>` |
| project memory | `CLAUDE.md` | `AGENTS.md` | `AGENTS.md` |
| MCP file | `.mcp.json` | `.codex/config.toml` | `.cursor/mcp.json` |
| project skills | `.claude/skills/` | `.agents/skills/` | `.agents/skills/` |
| URL / ticket fetch, third-party skills | yes | off (fail closed); paste or generate instead | off (fail closed) |

Each person runs `/pacenote:init` once in their clone. The workspace already exists, so init
asks only which assistant you use and writes your `pacenote.local.yml`: `assistant` plus
that assistant's model defaults. It commits nothing. The same by hand:

```
/pacenote:config --local assistant=codex
```

Claude Code users can skip this: a missing `assistant` reads as `claude` inside Claude Code.

Specs, state and docs are plain files and the same for everyone. A step started in one
assistant continues in another.

## 8. Updating

pacenote:
- **Claude Code:**

  ```
  claude plugin marketplace update pacenote
  claude plugin update pacenote@pacenote --scope project
  ```

  A pin (`ref`) is moved by editing `.claude/settings.json` in a PR, so the team updates
  together.
- **Codex (unverified):**

  ```
  codex plugin marketplace upgrade pacenote
  ```

- **Cursor (unverified):** Refresh in the dashboard, or Auto Refresh.

Project skills:

```
/pacenote:toolsmith --update
```

It re-checks every installed skill against `skills.lock`. A skill that moved upstream is
re-audited before it replaces the old one. Review the `skills.lock` diff in the PR: each
section names the repo, the commit and the audit verdict.

## 9. Secrets and MCP auth

Per person, never in committed config:
- **OAuth servers** (Atlassian): each person authorises once with `/mcp` in an interactive
  Claude Code session.
- **Env-var servers** (dbhub reads `DATABASE_URL`): each person sets the variable in their
  shell. On Codex, register such a server yourself with the `codex mcp add` line init
  prints (**unverified**). Cursor reads `${env:VAR}` in `.cursor/mcp.json`.
- `.env` stays untracked. The secrets guard blocks reading it in every assistant whose
  hooks run (Codex: after you trust the plugin hooks).
- Tokens for a private marketplace live in your git credential helper, not in settings
  files.
