# CodeGraph follow-up

- [ ] Reproduce the pending redux-thunk validation on small and medium projects as specified in the [dispatch synthesizer backlog](docs/design/dispatch-synthesizer-backlog.md#immediate-next-actions). Keep findings with that evidence log.
- [ ] When modifying indexing or query behavior, run the focused regression for the affected path, then the broader checks listed in [AGENTS.md](AGENTS.md). Record what changed in the graph and which target was verified.

Use the [architecture guide](agents/architecture/README.md) to locate CLI, MCP and ingestion owners before changing code.
