# ATLAS bundle content

This repository is the **content of the ATLAS bundle**, not a project to clone and use directly.

It is consumed through `atlasctl`:

```bash
atlasctl create                 # new project
atlasctl adopt                  # existing project
atlasctl configure              # host, language, layout and bundles
atlasctl apply                  # materialize or update the content
atlasctl check                  # pending setup, drift and hooks
atlasctl doctor                 # host, hooks, spec adapter and versions
atlasctl migrate                # schema v1 -> v2
atlasctl profile detect         # write a stack profile as project data
```

## What this payload contains

- `AGENTS.md` — base project contract.
- `.atlas/agents/` — canonical agent roles.
- `.atlas/hosts/` — host configuration templates.
- `.atlas/docs/` and `docs/harness/` — harness guides.
- `.atlas/packs/` and `.atlas/profiles/` — optional procedures and stack data.
- `.atlas/PLACEHOLDERS.md` — closed placeholder contract.
- `.agents/skills/` — canonical skills.
- `LICENSE`, `SECURITY*` and `THIRD-PARTY-NOTICES*`.

## Core content

`AGENTS.md`, `.atlas/agents/`, `.atlas/hosts/`, `.atlas/docs/`, `docs/harness/`,
`.atlas/packs/`, `.atlas/profiles/`, `.atlas/PLACEHOLDERS.md`, `.agents/skills/`,
the legal files and this `README.md` are the shared `core` content. The split of `core` into its
own bundle is a 0.6.1 change; it does not change the engine contract.

## Verification

The content is validated by the engine's guarantee suite, not by Node scripts in this repository.
The repository does not ship generated state, manifests, host adapters, hooks or worktrees; the
engine creates them in the project that consumes the bundle.
