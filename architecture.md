# Architecture

This document describes the internal architecture of `dsh-plugin-knowledge-graph`.

## Overview

The plugin follows DeepSeek Harness's "everything is a plugin" model: a single tool (`read_graph`) is registered on `ctx.tools` via `defineTool`. The plugin builds an in-memory knowledge graph from a workspace root and answers structural/dependency queries against it.

```text
┌──────────────┐   build   ┌──────────────────┐   query   ┌───────────────┐
│ filesystem    │ ───────► │ KnowledgeGraph     │ ────────► │ runGraphQuery  │
│ (workspace)   │          │ nodes + edges      │           │ (query.ts)     │
└──────────────┘          └──────────────────┘           └───────┬───────┘
                                 (knowledgeGraph.ts)             │
                                                                 ▼
                                                          result string
```

## Components

### `src/index.ts` — plugin entry

- Exports `name` (`knowledge-graph`), `inject` (`['tools']`), and `apply`.
- `apply(ctx)` registers the `read_graph` tool.
- Maintains a per-root `graphCache` (`Map<string, KnowledgeGraph>`) so each workspace root is built once per plugin lifetime.
- The tool's `execute` resolves the root, builds/retrieves the graph, runs the query, and returns a string. It checks `exec.signal.aborted` before and after work.

### `src/knowledgeGraph.ts` — builder

Builds the graph from the filesystem:

1. **Walk** (`walkDir`) the workspace recursively, creating `dir` and `file` nodes and `CONTAINS` edges. Applies ignore rules for dependency directories, build output, secrets, and non-code files.
2. **Parse imports** (`parseImports`, `extractImports`, `resolveImportTarget`) for importable source files, producing `IMPORTS` edges.
3. **Parse exports** (`parseExports`) for TS/JS files using the TypeScript compiler API, creating `symbol` nodes and `EXPORTS` edges.
4. **Match symbol imports** (`extractNamedImports`) — when an import name matches a target file's exported symbol, emit a precise `IMPORTS_SYMBOL` edge.

Also provides:

- `serializeGraph` — emits the compact `.kg` format (edge-list derivative).
- `visualizeGraph` — renders a human-readable nested tree with per-file export/import annotations.

### `src/query.ts` — query engine

`runGraphQuery(graph, query)`:

1. Builds a lightweight `IndexedNode` map from the graph.
2. Builds O(1) indexes: forward/backward edge indexes, a cached path resolver, a lowercased file-path index, and a symbol-name index.
3. Parses the query into `query_type` and `target`.
4. Dispatches to the appropriate handler (`structure`, `exports`, `imports_of`, `exporters_of`, `dependents`) and returns a human-readable string.

## Data model

```ts
type NodeType = 'dir' | 'file' | 'symbol'
type EdgeType = 'CONTAINS' | 'IMPORTS' | 'EXPORTS' | 'IMPORTS_SYMBOL'

interface KGNode {
  id: string
  type: NodeType
  parentId: string
  name: string
  ext: string   // file: extension; symbol: kind
  absPath: string
}

interface KGEdge {
  id: string
  fromId: string
  toId: string
  type: EdgeType
}

interface KnowledgeGraph {
  rootAbsPath: string
  nodes: Map<string, KGNode>
  edges: KGEdge[]
}
```

Node and edge IDs are assigned sequentially (`n0`, `n1`, … / `e0`, `e1`, …) via module-level sequences reset at the start of each build.

## Serialization format (`.kg`)

```text
# comment
n<id>|<type>|<parent_id>||<name>|<kind>
e<id>|<from_id>|<to_id>|<type>
```

- `type`: `dir` | `file` | `symbol`
- `kind`: for files the extension (`ts`, `py`, …); for symbols the kind (`function` | `class` | `const` | `type` | `interface` | `enum` | `default`)

## Caching and lifecycle

- The graph is cached per resolved root (`path.resolve(root)`) for the lifetime of the plugin.
- There is no invalidation — a workspace root is built once. Restart the plugin/harness to rebuild.

## Extension points

- Add a new query type in `query.ts` and document it in the tool's `description` in `index.ts`.
- Extend import/export parsing for additional languages in `knowledgeGraph.ts` (`IMPORTABLE_EXTS`, `extractImports`, `parseExports`).
- Adjust ignore rules via `IGNORE_DIR_NAMES`, `IGNORE_FILE_NAMES`, `IGNORE_FILE_SUFFIXES`, and the `ALLOWED_*` allowlists.
