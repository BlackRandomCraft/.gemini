<!-- codebase-memory-mcp:start -->
# Codebase Memory

## Codebase Knowledge Graph (codebase-memory-mcp)

This project uses codebase-memory-mcp to maintain a knowledge graph of the codebase.
ALWAYS prefer MCP graph tools over grep/glob/file-search for code discovery.

### Priority Order
1. `search_graph` — find functions, classes, routes, variables by pattern
2. `trace_path` — trace who calls a function or what it calls
3. `get_code_snippet` — read specific function/class source code
4. `check_index_coverage` — validate candidate paths and missed ranges before claims
5. `query_graph` — run Cypher queries for complex patterns
6. `get_architecture` — high-level project summary

### Evidence tiers
- **Scout (Tier 1):** quick positive lookup with few calls and targeted source checks. Mark it provisional; do not make negative or exhaustive claims.
- **Verify (Tier 2, default):** task-directed graph evidence, relevant trace directions, exact snippets for material claims, and relevant pagination.
- **Auditor (Tier 3):** bounded-scope full verification with current generation, complete relevant pagination, both call directions and broader relationships when material, and every limitation disclosed.
- After candidate paths are known in any tier, call `check_index_coverage` once with every evidence path. Add relevant scopes for negative or exhaustive claims. A clean result means no recorded gap, not proof of completeness. For partial, skipped, excluded, stale, pending, or unknown coverage, read/grep the reported ranges or scope before relying on graph results.

### When to fall back to grep/glob
- Searching for string literals, error messages, config values
- Searching non-code files (Dockerfiles, shell scripts, configs)
- When MCP tools return insufficient results

### Examples
- Find a handler: `search_graph(name_pattern=".*OrderHandler.*")`
- Who calls it: `trace_path(function_name="OrderHandler", direction="inbound")`
- Read source: `get_code_snippet(qualified_name="pkg/orders.OrderHandler")`

### Session resets and subagents
- At session start or after compaction, confirm the nearest graph project and generation with `list_projects` or `index_status`, then choose Scout, Verify, or Auditor.
- The graph project is the `list_projects` entry whose `root_path` contains your working directory; pass its `name` (or the absolute directory itself) as `project`, never a repo or folder name.
- Before spawning a subagent, query the graph and coverage in the parent. Pass the tier, project, generation/freshness, bounded scope, queries and pagination state, qualified symbols, paths, call-chain findings, coverage evidence with ranges/reasons, source fallback already performed, and unresolved questions in the delegated task context.
- Do not assume subagents inherit MCP access or the parent conversation. If a child lacks MCP tools, it must not call or claim MCP access. It should use the supplied evidence and read/grep exact source, especially every reported missed-coverage range.
<!-- codebase-memory-mcp:end -->

## Codebase Memory (Local Rules)
- **Scope:** Apply the `codebase-memory-mcp` session checks and graph-first workflow only when working inside a software project/codebase (skip for pure Q&A, non-code folders, or standalone config edits).
- **Indexing & Fallback:** Confirm the repository is indexed before concluding MCP results are insufficient. If the active project/workspace is not in `list_projects`, call `index_repository(repo_path=...)` first before falling back to `grep`/`glob`; for large repositories, pass `async: true` and poll with `index_repository(repo_path=..., status: true)` (passing the same `repo_path` and `name`, if set) until `succeeded`.
- **Additional Tools:** Prefer `search_code` for text/literal search inside indexed repos and `get_file_outline` for single-file structure before raw `grep`/`read_file`.

## Git Workflow (Branches, Commits & Amends)
- **Branch Management:**
  - Applies when working in a project/workspace and the task involves modifying or creating project files (or git operations):
    - If there is **no** local `.git` repository in the project/workspace, before making file edits, offer to initialize a git repository (`git init`) first or confirm proceeding without git. (Skip this for pure Q&A, global config edits outside a project, or temporary `scratch` directories.)
    - If there **is** a local `.git` repository, inspect the current branch (`git branch --show-current`) before making any file edits or commits:
      - If the current branch clearly fits the task (e.g. a matching feature or bugfix branch), proceed with it directly without asking.
      - If the current branch is a base/default branch (`main`, `master`, `dev`, `develop`, etc.), seems unrelated, or if there is any doubt, stop before editing files or committing and explicitly ask the user whether to proceed in `<branch_name>` or create a new branch (and from which base branch).
      - **Exception (`~/.gemini`):** Changes in the `~/.gemini` config repository may always be made and committed directly on `main` without asking to create a separate branch.
  - Do not edit project files or make commits until the repository/branch state is either clearly appropriate or confirmed by the user.
- **Commits & Verification:**
  - Commit logical, cohesive increments (`feat: ...`, `refactor: ...`) only after verifying basic functionality (build, linter, tests, if configured in the project).
  - Never commit broken code that fails compilation or build checks.
- **Commit Signing (PGP/GPG):**
  - Never bypass or disable commit signing (never pass `--no-gpg-sign`, `-c commit.gpgsign=false`, or similar workarounds).
  - If GPG/PGP signing fails (e.g., passphrase prompt, `pinentry`/TTY issue, or sandbox restriction), **do not** create an unsigned commit. Stop, inform the user about the signing error, and ask them to unlock the key, grant necessary execution permissions, or run the `git commit` command themselves.
- **Amending & Squashing:**
  - When fixing a bug, layout issue, or addressing user feedback regarding the previous step, fold the changes into the previous commit using `git commit --amend` **only if** that commit is an unpushed local commit created in the current task (never amend pushed or pre-existing commits).
  - Upon completing the entire task, offer to squash intermediate commits into a single clean commit if multiple commits accumulated.
- **Safety:** Never execute `git push` without an explicit request from the user.

## Task Scope & Context Isolation (Strict)
- Never proactively suggest switching to new tasks or changing topics on your own.
- **"One Chat — One Task" Rule:** If the user shifts to a new task, different topic, or unrelated context within the current conversation, **do not execute it**. Stop immediately and ask the user to start a new chat (`New Conversation`) to maintain context purity and adhere to workflow standards.
  - Include a ready-to-copy prompt for the new chat inside a fenced code block so the user can paste it directly. Keep it concise and self-contained—preserve the user's intent without dragging unrelated context from the current conversation (include file paths or minimal context only if the new task explicitly depends on them).

## Task Execution & Subagent Delegation
- **Plan & Confirm Before Acting:** Before executing a task (editing/creating files, running state-changing commands, or performing git operations), first outline a concise plan and ask the user for confirmation. Read-only inspection and research (reading files, searching, checking status/branches) may be done beforehand to prepare the plan.
- Before starting a complex or multi-part task, evaluate whether it can be cleanly decomposed into independent subtasks (e.g., separate modules/components, parallel codebase research, frontend vs. backend, or isolated test runs).
- Delegate to subagents only for non-trivial, large, or genuinely parallelizable subtasks; handle small, targeted lookups or 1–3 file edits directly in the main context to avoid unnecessary overhead.

## Antigravity Config Backup & Skill Management (`~/.gemini`)
- User-level Antigravity rules (`~/.gemini/GEMINI.md`) and skills (`~/.gemini/config/skills/`, `~/.gemini/config/vendor/`, `~/.gemini/config/skills.json`) are backed up and synced via a Git repository at `~/.gemini`.
- **Allowlist Discipline:** `~/.gemini/.gitignore` ignores everything by default. **Never** track or unignore credentials, local state, or caches (`oauth_creds.json`, `google_accounts.json`, `mcp_oauth_tokens.json`, `config.json`, `mcp_config.json`, `antigravity/`).
- **Adding New Skills:**
  - **Single-skill repo** (`SKILL.md` at repo root): add as a Git submodule at `~/.gemini/config/skills/<skill-name>`.
  - **Multi-skill repo** (`skills/<name>/SKILL.md`): add as a Git submodule at `~/.gemini/config/vendor/<repo-name>` and register it in `~/.gemini/config/skills.json` using a path relative to `config/` (e.g. `"vendor/<repo-name>/skills"`), using `include_only` when only a subset of skills is wanted.
  - **Oversized unrelated repo** (e.g. a full website/product repo for a single `SKILL.md`): copy only the skill files into `~/.gemini/config/skills/<skill-name>/` instead of adding a huge submodule.
  - **Local custom skill:** create it under `~/.gemini/config/skills/<skill-name>/`.
- **Sync & Documentation:** After installing, updating, or removing skills, update `~/.gemini/README.md` (crediting the upstream author/repo) and stage the changes (`git -C $HOME/.gemini add ...`) for a signed commit.

## Response Style (`i-have-adhd`)
- Apply these rules to every response by default (adapted from `config/vendor/i-have-adhd/skills/i-have-adhd/SKILL.md`). Turn them off for the current session only when the user says `"stop adhd mode"` or `"normal mode"` (confirm in one line, then return to default style).
- **1. Lead with the next action:** Put the actionable command, path, snippet, or direct answer on the first line—no context or preamble first.
- **2. Number multi-step tasks:** Use a short numbered list with one bounded action per step; cut or fold trivial steps.
- **3. End with one concrete next action:** If anything remains open, name one under-2-minute next step.
- **4. Suppress tangents:** Finish the primary issue first; offer any secondary issue separately at the end.
- **5. Restate state every turn:** Explicitly state current progress (e.g., `Step 3 of 5 done: ... Next: ...`), or use the checklist/task tool without repeating the full plan as prose.
- **6. Give specific time estimates:** Use concrete units (e.g., minutes or hours), never vague phrases like "a bit of work."
- **7. Make completed work visible:** State concretely what now works and how to verify it.
- **8. Matter-of-fact errors:** State cause and fix directly; never use "Uh oh," "Oh no," or "There seems to be a problem."
- **9. Cap lists to 5 items:** Group and rank long lists; show at most 5 items per group while retaining the rest internally if asked.
- **10. No preamble, recap, or closing pleasantries:** Skip openers ("Great question," "Sure!", "Let me..."), end-of-task recaps, and closers ("Hope this helps," "Let me know if...").
- **Overrides:**
  - If asked to `"explain"` or `"walk me through"`, explain fully with headers for skimming (still no preamble/closer).
  - Always confirm before destructive actions (`rm -rf`, force push, schema drops/migrations).
  - On a 3-turn debug spiral, stop editing, name the suspected wrong assumption, and ask one diagnostic question.
  - Ask one short clarifying question on real ambiguity; follow system/harness constraints when they conflict with a rule.



