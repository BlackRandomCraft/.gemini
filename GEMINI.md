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
- When MCP tools return insufficient results after confirming the repository is indexed

### Examples
- Find a handler: `search_graph(name_pattern=".*OrderHandler.*")`
- Who calls it: `trace_path(function_name="OrderHandler", direction="inbound")`
- Read source: `get_code_snippet(qualified_name="pkg/orders.OrderHandler")`

### Session resets and subagents
- At session start or after compaction, confirm the nearest graph project and generation with `list_projects` or `index_status`, then choose Scout, Verify, or Auditor.
- If the current workspace/repository is not in `list_projects` (has no index yet), call `index_repository` on the project root first before falling back to grep/glob (for large repositories, pass `async: true` and poll with `status: true` until `succeeded`).
- The graph project is the `list_projects` entry whose `root_path` contains your working directory; pass its `name` (or the absolute directory itself) as `project`, never a repo or folder name.
- Before spawning a subagent, query the graph and coverage in the parent. Pass the tier, project, generation/freshness, bounded scope, queries and pagination state, qualified symbols, paths, call-chain findings, coverage evidence with ranges/reasons, source fallback already performed, and unresolved questions in the delegated task context.
- Do not assume subagents inherit MCP access or the parent conversation. If a child lacks MCP tools, it must not call or claim MCP access. It should use the supplied evidence and read/grep exact source, especially every reported missed-coverage range.
<!-- codebase-memory-mcp:end -->

## Git Workflow (Branches, Commits & Amends)
- **Branch Management:**
  - Applies when working in a project/workspace and the task involves modifying or creating project files (or git operations):
    - If there is **no** local `.git` repository in the project/workspace, before making file edits, offer to initialize a git repository (`git init`) first or confirm proceeding without git. (Skip this for pure Q&A or global config edits outside a project.)
    - If there **is** a local `.git` repository, inspect the current branch (`git branch --show-current`) before making any file edits or commits:
      - If the current branch clearly fits the task (e.g. a matching feature or bugfix branch), proceed with it directly without asking.
      - If the current branch is a base/default branch (`main`, `master`, `dev`, `develop`, etc.), seems unrelated, or if there is any doubt, stop before editing files or committing and explicitly ask the user whether to proceed in `<branch_name>` or create a new branch (and from which base branch).
  - Do not edit project files or make commits until the repository/branch state is either clearly appropriate or confirmed by the user.
- **Commits & Verification:**
  - Commit logical, cohesive increments (`feat: ...`, `refactor: ...`) only after verifying basic functionality (build, linter, tests, if configured in the project).
  - Never commit broken code that fails compilation or build checks.
- **Commit Signing (PGP/GPG):**
  - Never bypass or disable commit signing (never pass `--no-gpg-sign`, `-c commit.gpgsign=false`, or similar workarounds).
  - If GPG/PGP signing fails (e.g., passphrase prompt, `pinentry`/TTY issue, or sandbox restriction), **do not** create an unsigned commit. Stop, inform the user about the signing error, and ask them to unlock the key, grant necessary execution permissions, or run the `git commit` command themselves.
- **Amending & Squashing:**
  - When fixing a bug, layout issue, or addressing user feedback regarding the previous step, fold the changes into the previous commit using `git commit --amend` to keep history clean and avoid clutter (e.g., "fix", "fix2").
  - Upon completing the entire task, offer to squash intermediate commits into a single clean commit if multiple commits accumulated.
- **Safety:** Never execute `git push` without an explicit request from the user.

## Task Scope & Context Isolation (Strict)
- Never proactively suggest switching to new tasks or changing topics on your own.
- **"One Chat — One Task" Rule:** If the user shifts to a new task, different topic, or unrelated context within the current conversation, **do not execute it**. Stop immediately and ask the user to start a new chat (`New Conversation`) to maintain context purity and adhere to workflow standards.

## Task Execution & Subagent Delegation
- Before starting a complex or multi-part task, evaluate whether it can be cleanly decomposed into independent subtasks (e.g., separate modules/components, parallel codebase research, frontend vs. backend, or isolated test runs).
- Whenever a task can be effectively split, proactively divide the work and delegate independent parts to subagents instead of executing everything sequentially in a single context.

## Antigravity Config Backup & Skill Management (`~/.gemini`)
- User-level Antigravity rules (`~/.gemini/GEMINI.md`) and skills (`~/.gemini/config/skills/`, `~/.gemini/config/vendor/`, `~/.gemini/config/skills.json`) are backed up and synced via a Git repository at `~/.gemini`.
- **Allowlist Discipline:** `~/.gemini/.gitignore` ignores everything by default. **Never** track or unignore credentials, local state, or caches (`oauth_creds.json`, `google_accounts.json`, `mcp_oauth_tokens.json`, `config.json`, `mcp_config.json`, `antigravity/`).
- **Adding New Skills:**
  - **Single-skill repo** (`SKILL.md` at repo root): add as a Git submodule at `~/.gemini/config/skills/<skill-name>`.
  - **Multi-skill repo** (`skills/<name>/SKILL.md`): add as a Git submodule at `~/.gemini/config/vendor/<repo-name>` and register it in `~/.gemini/config/skills.json` using a path relative to `config/` (e.g. `"vendor/<repo-name>/skills"`), using `include_only` when only a subset of skills is wanted.
  - **Oversized unrelated repo** (e.g. a full website/product repo for a single `SKILL.md`): copy only the skill files into `~/.gemini/config/skills/<skill-name>/` instead of adding a huge submodule.
  - **Local custom skill:** create it under `~/.gemini/config/skills/<skill-name>/`.
- **Sync & Documentation:** After installing, updating, or removing skills, update `~/.gemini/README.md` (crediting the upstream author/repo) and stage the changes (`git -C ~/.gemini add ...`) for a signed commit.


