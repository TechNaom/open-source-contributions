<a href="https://github.com/TechNaom"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TechNaom/TechNaom/main/assets/brand/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/TechNaom/TechNaom/main/assets/brand/logo-light.svg" alt="TechNaom AI R&amp;D Lab" height="44">
</picture></a>

# Open Source Contributions

By **Manohar Papasani** ([@TechNaom](https://github.com/TechNaom)), GenAI Solution Architect.

My log of contributions to open-source AI infrastructure: what I picked, why, what I
learned about the system, and where each change ended up.

The code lives in forks and upstream pull requests. This repo holds the story: user
stories, architecture notes, learning logs, and the status of every PR.

## How to use this repo

- **See what I worked on:** start with the [Contributions](#contributions) table. Each row links to the issue and its user story.
- **Learn how a project is built:** read the [Langfuse architecture notes](langfuse/notes/architecture.md) and the [setup notes](langfuse/notes/codespace-setup.md).
- **Start contributing yourself:** follow the steps in [How I work](#how-i-work), and copy the [user story template](langfuse/user-stories/TEMPLATE.md) for your own issue.

## Projects

| Project | What it is | Fork | Notes |
|---|---|---|---|
| [Langfuse](https://github.com/langfuse/langfuse) | Open-source LLM observability, evals and prompt management | [TechNaom/langfuse](https://github.com/TechNaom/langfuse), [TechNaom/langfuse-python](https://github.com/TechNaom/langfuse-python) | [langfuse/](langfuse/) |

## Contributions

| Date | Project | Issue | User story | PR | Status |
|---|---|---|---|---|---|
| 2026-10-15 | Langfuse | [#18832](https://github.com/langfuse/langfuse/issues/18832) devcontainer: Corepack prompt hang + missing Rust | [US-001](langfuse/user-stories/US-001-devcontainer.md) | | Issue opened |

## How I work

1. **Pick:** an open issue with no assignee and no linked PR (the [issue radar](.github/workflows/langfuse-radar.yml) posts new ones to the "Langfuse issue radar" issue every 3 hours), or a bug found while using the tool.
2. **Claim:** comment on the issue, describe the planned fix, and wait for a maintainer.
3. **Story:** write a user story here with the problem, acceptance criteria and test plan.
4. **Build:** branch in the fork, write the failing test first, then fix it.
5. **Ship:** small PR, conventional commit, proof attached (test or before/after).
6. **Log:** record what I learned about the system in the project's `notes/`.

## License

[Apache 2.0](LICENSE) for the notes in this repo. Each upstream project keeps its own license.
