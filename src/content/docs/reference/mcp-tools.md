---
title: MCP Tools
description: Reference for the tools exposed by Reflex's MCP server (rfx mcp).
---

Reflex's MCP server (`rfx mcp`) lists five tools by default: `search_code`, `list_locations`, `find_references`, `get_dependencies` and `analyze`. Four more are [listed on request](#optional-tools), and nine [older names](#deprecated-names) still work. This page describes version 2.8.4.

The server speaks MCP protocol version `2025-11-25` over stdio and uses its working directory as the project root. On `initialize` it also returns an `instructions` string telling the agent to prefer Reflex tools over grep and listing the exact argument names.

## Setup

### Claude Code

```bash
# Current project only (default "local" scope)
claude mcp add reflex -- rfx mcp

# Share with your team via a checked-in .mcp.json
claude mcp add --scope project reflex -- rfx mcp
```

Or add it to `.mcp.json` in your project root yourself:

```json
{
  "mcpServers": {
    "reflex": {
      "type": "stdio",
      "command": "rfx",
      "args": ["mcp"]
    }
  }
}
```

Other MCP clients use the same `command` / `args`. Launch the server from your project directory (the one containing `.reflex/`).

### Optional tools

`search_ast`, `gather_context`, `index_project` and `check_index_status` are not listed by default, because every listed tool costs tokens on every agent turn. Name the ones you want in `~/.reflex/config.toml`:

```toml
[mcp]
extra_tools = ["search_ast", "gather_context"]
```

`rfx mcp --no-update` lists `index_project` and `check_index_status`. To hide `analyze`, set `enable_structural_tools = false` under `[mcp]`.

## Argument handling

- The search argument is always `pattern`, the language filter is `lang`, and the result cap is `limit`.
- Common wrong names are accepted and mapped, with a `warnings` entry in the response: `query`, `symbol`, `text`, `search` → `pattern`; `max_results` → `limit`; `path` → `file` (only on tools that have no real `path` parameter).
- Any other unknown argument is rejected with a JSON-RPC `-32602` error that lists the valid names.
- Numeric strings (`"40"`) are accepted for integer parameters.

## Freshness

Every tool updates a stale index before it answers (`rfx mcp --no-update` turns that off). Every search response carries `status` (`"fresh"` or `"stale"`) and `can_trust_results`. A stale response still contains real matches, but it may be incomplete. It includes a `warning` with the changed paths (`files_modified`, `files_added`, `files_deleted`) and `action_required: "index_project"`. Freshness is judged by file content, not by commit, so an uncommitted edit makes the index stale and committing already-indexed content does not.

## Search tools

### Common filters

All search tools accept these filters. `search_ast` and `find_references` take only some of them, as noted below.

| Parameter | Type | Description |
|-----------|------|-------------|
| `lang` | string | `rust`, `typescript`, `javascript`, `go`, `java`, `php`, `kotlin`, `python`, `c`, `cpp`, `csharp`, `ruby`, `vue`, `svelte`, `zig`, or `text` / `lock` / `generated` for the non-code tiers |
| `file` | string | Filter by file path substring |
| `glob` | string[] | Include files matching patterns (gitignore rules: a pattern containing `/` is anchored at the index root, a bare name matches at any depth, `*` does not cross `/`) |
| `exclude` | string[] | Exclude files matching patterns (same rules) |
| `force` | bool | Bypass broad-query detection |
| `dependencies` | bool | Include static imports in results |
| `ignore_case` | bool | Match regardless of case, like `rg -i` |
| `include_locks` | bool | Also search lock files (`Cargo.lock`, `package-lock.json`, `*.lock`, `go.sum`) |
| `include_generated` | bool | Also search generated files (`*.pb.go`, `*.min.js`, `*.min.css`, `*.map`, `*_generated.*`) |

Coverage matches ripgrep's defaults: every non-binary file that isn't gitignored and isn't under a dot-directory. Lock and generated files are indexed, but left out unless you ask for them. A zero-result response carries `excluded_reason` (`hidden`, `not_indexed`, `lock_or_generated`, or `whole_identifier`) and a `hint` naming the cause.

### `search_code`

Full-text search. Matches **whole identifiers** by default (`verify_csrf` does not match `verify_csrf_form_field`). Pass `contains: true` for substring matching. A pattern containing brackets (`()`, `[]`, `<>`) is escaped and run as a regex, with a note in `warnings`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pattern` | string | yes | Text to find |
| `contains` | bool | no | Substring matching, like `grep -F` |
| `regex` | bool | no | Treat the pattern as a regular expression |
| `symbols` | bool | no | Symbol definitions only |
| `kind` | string | no | Symbol kind filter (`function`, `class`, `struct`, …) |
| `exact` | bool | no | Case-sensitive exact-identifier match |
| `expand` | bool | no | Show full symbol body |
| `mode` | `list` \| `count` | no | `count` returns only `{count, pattern}` |
| `limit` | int | no | Results per page (default: 200, max: 500) |
| `offset` | int | no | Pagination offset |
| `paths` | bool | no | Return only unique file paths |
| `preview_length` | int | no | Max characters per preview line (default: 180) |

Plus the [common filters](#common-filters).

Results are **columnar**: each row lines up with `columns`.

```json
{
  "status": "fresh",
  "can_trust_results": true,
  "columns": ["path", "language", "start_line", "end_line", "preview", "kind", "symbol"],
  "rows": [
    ["src/cli/ask.rs", "rust", 9, 426, "pub(super) fn handle_ask(\n    question: Option<String>,\n   …", "Function", "handle_ask"]
  ],
  "pagination": { "count": 1, "has_more": false, "limit": 2, "offset": 0, "total": 1, "total_is_exact": true },
  "returned_count": 1,
  "total_count": 1,
  "total_is_exact": true,
  "has_more": false,
  "ai_instruction": "Found 1 precise result. Respond concisely: '[symbol] at [path]:[line]'."
}
```

With `paths: true` the response is `{status, can_trust_results, paths, total_files}` instead. Set the environment variable `REFLEX_MCP_COLUMNAR=0` to get the file-grouped `results[]` shape used by `rfx query --json`, or `REFLEX_MCP_TIMING=1` to add per-phase `timings`.

A list-mode search stops verifying once the page is full, so `total` is a number only when `total_is_exact` is true. Otherwise it's `null` and `approx_total` holds an estimate. Use `mode: "count"` for an exact number.

With `regex: true`, patterns containing a literal of 3+ characters (including `(?i)` patterns) still use the trigram index.

### `search_ast`

*Optional tool.* Structure-aware search with Tree-sitter S-expression patterns. It's slow, because it bypasses the trigram index and parses every candidate file, so pass `glob` to limit scope.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pattern` | string | yes | Tree-sitter S-expression, e.g. `(function_item) @fn` |
| `lang` | string | yes | `rust`, `typescript`, `javascript`, `python`, `go`, `java`, `c`, `cpp`, `csharp`, `php`, `ruby`, `kotlin`, `zig` |
| `glob` | string[] | no | Include patterns (strongly recommended) |
| `exclude` | string[] | no | Exclude patterns |
| `file` | string | no | File path substring |
| `limit` | int | no | Max results |
| `offset` | int | no | Pagination offset |
| `paths` | bool | no | Return only unique file paths |
| `force` | bool | no | Bypass broad-query detection |
| `dependencies` | bool | no | Include static imports |

### `find_references`

A symbol's definition plus every usage, in one call. By default it skips matches inside string literals and comments, and it only searches code files (not docs or config).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pattern` | string | yes | Symbol name, e.g. `CacheManager` |
| `at` | string | no | `path:line` of one definition: keep only its uses |
| `tests` | bool | no | Only uses inside tests. With `at`, walk the callers up to the tests that reach it |
| `contains` | bool | no | Substring matching |
| `ignore_case` | bool | no | Case-insensitive matching |
| `include_strings` | bool | no | Include matches in strings and comments (default: false) |
| `kind` | string | no | Filter the definition lookup by kind |
| `lang` | string | no | Filter by language |
| `glob` | string[] | no | Include patterns |
| `exclude` | string[] | no | Exclude patterns |
| `mode` | `list` \| `count` | no | `count` returns only `{count, pattern}` |
| `limit` | int | no | References per page (default: 200, max: 500) |
| `offset` | int | no | Pagination offset |
| `force` | bool | no | Bypass broad-query detection |

```json
{
  "status": "fresh",
  "definition": {
    "kind": "Function", "path": "src/cli/ask.rs", "symbol": "handle_ask",
    "span": { "start_line": 9, "end_line": 426 },
    "preview": "pub(super) fn handle_ask(\n    question: Option<String>,\n   …"
  },
  "references": [
    { "line": 9, "path": "src/cli/ask.rs", "preview": "pub(super) fn handle_ask(" },
    { "line": 1258, "path": "src/cli/mod.rs", "preview": "            }) => ask::handle_ask(" }
  ],
  "total_references": 2,
  "returned_count": 2,
  "filtered_out": 0,
  "pagination": { "count": 2, "has_more": false, "limit": 3, "offset": 0, "total": 2, "total_is_exact": true }
}
```

`total_references` and `pagination.total` are raw totals before string/comment filtering. `filtered_out` is how many of them were dropped.

### `list_locations`

Every matching line, grouped by file, with no limit. `preview: true` adds the line text. It's the cheapest way to enumerate hits.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pattern` | string | yes | Text to find |
| `contains` | bool | no | Substring matching |
| `preview` | bool | no | Return `[line, text]` pairs |

Plus the [common filters](#common-filters).

```json
{"can_trust_results":true,"locations":{"src/cli/ask.rs":[9],"src/cli/mod.rs":[1258]},"status":"fresh","total_locations":2}
```

## Index tools

Both are [optional tools](#optional-tools).

### `index_project`

Build or update the index. Incremental by default. Returns index statistics (`total_files`, `files_by_language`, `lines_by_language`, `index_size_bytes`, `corpus_bytes`, `trigram_index_bytes`, `last_updated`, plus changed-file counts).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `force` | bool | no | Force a full rebuild |
| `languages` | string[] | no | Languages to include (empty = all) |

:::caution
`force: true` deletes **everything** in `.reflex/` before rebuilding, including the project `config.toml` and any Pulse snapshots. The rebuilt index uses default settings. The default incremental run already applies config changes, so use `force` only when the index is corrupted.
:::

### `check_index_status`

Check whether the index is fresh, stale, or missing, without running a search. Call it at session start, after git operations, and after editing files. No parameters.

```json
{
  "status": "fresh",
  "can_trust_results": true,
  "details": {
    "checked_by": "git",
    "current_branch": "HEAD",
    "current_commit": "436f836…",
    "indexed_branch": "HEAD",
    "indexed_commit": "436f836…",
    "indexed_at": 1790189114
  }
}
```

When stale, the response adds `reason`, `action_required` (`"index_project"`), `files_modified`, `files_added`, `files_deleted` (capped at 100 each, with `truncated` set if cut short), and `changed_count`.

## Dependency tools

Path matching is fuzzy: exact paths, fragments, or bare filenames all work. Only static imports are considered.

### `get_dependencies`

What a file imports, or what imports it.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | yes | File path |
| `reverse` | bool | no | Return the files that import this one |
| `depth` | int | no | Follow imports this many levels |

```json
{"status":"fresh","can_trust_results":true,"dependencies":[{"line":5,"path":"crate::escape","import_type":"internal","resolved_paths":["crates/cli/src/escape.rs"],"symbols":["escape","escape_os"]}]}
```

With `reverse: true` the list is `dependents`.

## Analysis tools

### `analyze`

Questions about the whole import graph.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `kind` | string | yes | `summary`, `hotspots`, `circular`, `unused` or `islands` |
| `min_dependents` | int | no | `summary`, `hotspots`: threshold (default: 2) |
| `min_island_size` | int | no | `islands`: minimum files |
| `max_island_size` | int | no | `islands`: maximum files |
| `sort` | `asc` \| `desc` | no | Sort order |
| `limit` | int | no | Page size |
| `offset` | int | no | Pagination offset |

```json
{"status":"fresh","can_trust_results":true,"circular_dependencies":26,"hotspots":53,"islands":4,"min_dependents":2,"unused_files":3}
```

## Deprecated names

These still work, are not listed, and return a deprecation warning.

| Old name | Use instead |
|----------|-------------|
| `search_regex` | `search_code` with `regex: true` |
| `count_occurrences` | `search_code` with `mode: "count"` |
| `get_dependents` | `get_dependencies` with `reverse: true` |
| `get_transitive_deps` | `get_dependencies` with `depth` |
| `find_hotspots` | `analyze` with `kind: "hotspots"` |
| `find_circular` | `analyze` with `kind: "circular"` |
| `find_unused` | `analyze` with `kind: "unused"` |
| `find_islands` | `analyze` with `kind: "islands"` |
| `analyze_summary` | `analyze` with `kind: "summary"` |

## Context tools

### `gather_context`

*Optional tool.* Collect codebase orientation: project structure, frameworks, entry points, and file statistics. With no parameters it returns the project type and entry points. Returns prose, not JSON.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `structure` | bool | no | Show directory structure |
| `file_types` | bool | no | Show file type distribution |
| `project_type` | bool | no | Detect project type (CLI, library, webapp, monorepo) |
| `framework` | bool | no | Detect frameworks and conventions |
| `entry_points` | bool | no | Show entry point files |
| `test_layout` | bool | no | Show test organization pattern |
| `config_files` | bool | no | List important configuration files |
| `depth` | int | no | Tree depth for structure (default: 2) |
| `path` | string | no | Focus on a specific directory path |

## Next steps

- [AI Integration](/guides/ai-integration/) — integration patterns and best practices
- [Dependency Analysis](/guides/dependency-analysis/) — understanding the dependency graph
- [CLI Commands](/reference/cli-commands/) — `rfx mcp` reference
