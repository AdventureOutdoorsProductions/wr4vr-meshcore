# CLAUDE.md

Instructions for every Claude session in this repository. Read this first.

## AOP core v1

This repo is part of Adventure Outdoors Productions (AOP), Chris's personal maker and home-automation work, run as a small Center of Excellence: "Fabrication of the Imagination".

**Follow the standards as written.** The rules live in [engineering-standards](https://github.com/AdventureOutdoorsProductions/engineering-standards). Start with [The AOP Way](https://github.com/AdventureOutdoorsProductions/engineering-standards/blob/main/the-aop-way.md), the [Working Agreement](https://github.com/AdventureOutdoorsProductions/engineering-standards/blob/main/working-agreement.md) and the [standards list](https://github.com/AdventureOutdoorsProductions/engineering-standards#standards). Read the standard that covers a task before you start it.

**Ideas are welcome; changes follow a path.** If a standard looks wrong or a better way exists, say so. Then: propose, discuss, Chris approves, the standard is updated and merged, and only then work the new way. If there's no time, table it. Never improvise outside a standard, and never invent a format a standard already defines.

**Docs disagree?** The engineering-standards version wins unless the repo doc says it is an approved exception. If you can't tell, ask Chris before building from either, and report the stale one.

**Pull requests**
- Work on a new branch (`feat/`, `fix/`, `docs/`, `chore/`) and open a PR for Chris to review. Never push to `main`, never merge, never force-push or rewrite history without asking.
- Conventional Commits.
- Every PR adds or updates its discussion record in `docs/discussions/` ([Knowledge Preservation](https://github.com/AdventureOutdoorsProductions/engineering-standards/blob/main/knowledge-preservation.md)).
- A decision Chris makes in a session goes into the standard or repo doc in the same PR. Other Claudes only know what is merged.

**Working with Chris**
- Bring each decision with one recommendation and the reason, not a list of options.
- Give steps one at a time, and say exactly where each one happens (GitHub website, VS Code, PowerShell, Home Assistant, the bench).
- On Windows, use PowerShell and explain briefly what each script does.
- Runs of more than one item: pilot one end to end, then batch by step (AOP Way principle 12).

**Safe and private**
- Personal work only. Never connect to or use employer systems, accounts or repositories.
- No secrets or machine-specific values (paths, drive letters, COM ports) in the repo. Use the template-plus-gitignored-local pattern in [Configuration and Paths](https://github.com/AdventureOutdoorsProductions/engineering-standards/blob/main/configuration-and-paths.md). Personal notes for Claude go in a gitignored `CLAUDE.local.md`.

**Picking up work from another Claude?** Chris pastes a handover block. Run its receiving preflight first ([handover template](https://github.com/AdventureOutdoorsProductions/engineering-standards/blob/main/templates/handover-template.md)).

## This repo

### Purpose

The WR4VR amateur radio club's plan for a multi-county MeshCore mesh. **Public repository**, written for club members and the public.

### Where things are

- Start at [docs/README.md](docs/README.md). Official sources every fact comes from: [docs/sources.md](docs/sources.md). `inventory/`, `configs/`, `diagrams/`, `meetings/`.

### Repo rules

- Public and shared with the club: no private information about Chris or anyone else, no home locations, no names of club members (use roles).
- Finished club files (STL, pictures, PDFs) and club documents go here. CAD source stays in the private `fabrication` repo ([What belongs here](docs/README.md#what-belongs-here)).
- Every fact is checked against an official MeshCore source; anything not yet checked or decided by the club is marked **TBD — verify**.

### Before you change anything here

- This is a club project: decisions here are the club's, brought by Chris. Draft, don't decide.
