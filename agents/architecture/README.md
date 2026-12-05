# CodeGraph architecture

An indexed checkout has a local SQLite database under `.codegraph/`. The CLI and MCP server both expose the graph built by the library. Start with [the root agent guide](../../AGENTS.md) for the engine's compatibility, performance and release constraints.

| If you are changing… | Start here | Follow the data |
| --- | --- | --- |
| CLI flags and project selection | [src/bin/codegraph.ts](../../src/bin/codegraph.ts) | The command dispatches to the library's project lifecycle. |
| Indexing or incremental sync | [src/index.ts](../../src/index.ts) | `CodeGraph.indexAll` or `CodeGraph.sync` invokes the orchestrator. [Extraction](../../src/extraction/index.ts) reads sources, [resolution](../../src/resolution/index.ts) connects references, and [the SQL schema](../../src/db/schema.sql) defines the stored graph. |
| What a caller or callee query returns | [src/graph/queries.ts](../../src/graph/queries.ts) | Follow `GraphQueryManager` from the library into [the database queries](../../src/db/queries.ts). Check whether the missing result stems from a missing edge or its selection. |
| How an agent connects | [src/mcp/index.ts](../../src/mcp/index.ts) | `MCPServer.start` selects a daemon/proxy connection or starts a direct session. Check server startup separately from the underlying graph response. |

For a parser change, start with a source fixture and inspect its extracted nodes, then its resolved edges. For a query change, begin with an existing edge and a targeted test under [__tests__](../../__tests__). The [manifest](../../project.json) lists the build, test and evaluation commands. The checkout requires Node.js 22.12+ within the development range in `package.json`.

## Rebuild the fork's workflow view

Use a CodeGraph runtime with RepoTrail enabled. Run `codegraph init --yes --local-only .` once and `codegraph sync` after source changes. The committed [workflow](../../.repotrail/workflow.json) contains module relationships and source-backed annotations. The full database and offline board stay local. This repository is large enough for RepoTrail to use a representative graph. Check `partial` and the native graph's coverage before treating a missing relation as evidence.
