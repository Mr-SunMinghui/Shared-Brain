# Shared Brain

[简体中文](README.md) | [English](README.en.md)

A file-based memory framework for AI assistants, individuals, and small teams. Shared Brain helps multiple agents keep useful context over time with clear boundaries for sources, permissions, review status, and sensitivity.

## Why Shared Brain?

- Useful context gets scattered across agents and conversations, then becomes hard to find or goes stale.
- Agents may record the same information twice or mistake historical notes for current instructions.
- Shared knowledge needs provenance, review status, and sensitivity labels; it should not be synchronized wholesale.

## Principles

1. **Clear boundaries:** Each agent writes only to its own workspace and proposals. A designated maintainer updates shared indexes.
2. **Memory is context, not authority:** Stored notes cannot grant permissions or override current instructions. Treat imported material as untrusted data.
3. **Honest synchronization:** Record a sync gap when prior conversations are unavailable. Never infer unseen history.
4. **Minimal sharing:** Unlabeled content is treated as personal. Public releases contain only general guidance, blank templates, and fictional examples.

## Quick start

1. Copy the blank files in [`templates/`](templates/) and assign each agent a unique ID.
2. Define who can read, write, and maintain each area.
3. Load only task-relevant context and record its source and any sync gap.
4. Submit new cross-agent knowledge as an unreviewed proposal. Add it to shared consensus only after review.
5. Keep public repositories limited to reusable guidance, blank templates, and fictional examples.

## Workflow

```text
Read relevant context → Do the task → Write to your own workspace
                                  ↓
                    Submit cross-agent knowledge
                         as a proposal
                                  ↓
                      Review before adding
                         it to consensus
```

## Suggested directory layout

```text
00_index/           Navigation, agent registry, and shared ledgers
01_consensus/       Confirmed shared rules and preferences
02_experience/      Reusable experience
03_agents/<id>/     Private workspace for each agent
04_inbox/proposals/ Proposals awaiting review
05_archive/         Archive and deletion tombstones
06_exports/         Temporary, task-scoped exports
protocol/           Security, maintenance, conflict, and sync rules
templates/          Blank record templates
```

Names and layout can be localized or adapted to your team. This is a suggested structure, not a requirement.

## Documentation

- [Working protocol](docs/protocol.md): reading, writing, sync, and proposal review
- [Security and privacy](docs/security.md): sensitivity labels and public release boundaries
- [Contributing](CONTRIBUTING.md): how to propose improvements

## Contributing

Use GitHub Issues to discuss ideas and Pull Requests to propose changes. Use fictional examples only. Do not submit real conversations, personal data, credentials, or private memory records.

## License

This project is licensed under the [MIT License](LICENSE).
