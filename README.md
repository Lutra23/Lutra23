# Lutra23

I build tools for coding agents and work on computational chemistry. One question guides my work on large codebases: **How much of a change can an agent describe once and let the tools carry out and verify?**

## ProjectForge in [VCPChat](https://github.com/lioensky/VCPChat)

The repository owner designed the original ProjectForge architecture. I worked on the Rust migration and the evolution of the query and editing tools from V4 to V5. All five pull requests below were merged upstream.

| Area | My contributions | Pull requests |
| --- | --- | --- |
| Rust service | Completed the service migration, then consolidated work in a long-running Rust daemon with persistent trigram and symbol indexes. | [#323](https://github.com/lioensky/VCPChat/pull/323) · [#452](https://github.com/lioensky/VCPChat/pull/452) |
| Programmable queries and V4 | Added native Query and Bash commands, then expanded the toolset with reference lookup and atomic edits across files. | [#355](https://github.com/lioensky/VCPChat/pull/355) · [#428](https://github.com/lioensky/VCPChat/pull/428) |
| V5 | Extended Query to work with code structure, exposed why callers matched a query, and added support for multi-repository queries and staged edits. | [#524](https://github.com/lioensky/VCPChat/pull/524) |

## Projects I maintain

- [dsh-plugins](https://github.com/Lutra23/dsh-plugins) — DeepSeek Harness plugins for code search, editing and session management. The collection includes original work and adaptations, with licensing details in the repository.
- [dsh-forge-context](https://github.com/Lutra23/dsh-forge-context) — Reversible context compression and a project ledger for long-running coding sessions.

## Computational chemistry

I also explore how molecular structure relates to bond order and aromaticity in [π-bond order prediction](https://github.com/Lutra23/pi-bond-order-prediction) and [π-HOMA Calculator](https://github.com/Lutra23/pi-HOMA-Calculator).
