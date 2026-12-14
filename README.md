# Omnibenchmark agent skills

Agent skills that help a coding agent (Claude Code and compatible clients) work with
[Omnibenchmark](https://omnibenchmark.org) — the `ob` CLI for declarative, reproducible
benchmarks. They cover authoring benchmark plans, scaffolding and packaging modules,
wrapping upstream tools to satisfy a plan stage, and validating the result.

## Install (Claude Code)

```
/plugin marketplace add omnibenchmark/skills
/plugin install omnibenchmark@omnibenchmark
```

## Install (any agent)

Copy a skill directory into your agent's skills path:

```
cp -r skills/omnibenchmark-module ~/.claude/skills/
```

## Skills

| Skill | What it does |
| --- | --- |
| `omnibenchmark-cli` | Resolves `ob` commands against the installed binary rather than from memory |
| `omnibenchmark-plan` | Authors and migrates benchmark plans at `api_version` 0.8.0 |
| `omnibenchmark-migrate` | Migrates a benchmark (plan, modules, collectors → gathers) to a newer `api_version`, currently 0.8.0, and checks the outputs did not change |
| `omnibenchmark-module` | Takes `ob create module` output to a module that runs under a plan |
| `omnibenchmark-packaging` | pixi environments, dependency bumps, conda export |
| `omnibenchmark-wrapping` | Wraps an upstream Python/R package or repo to satisfy a stage |
| `omnibenchmark-validate` | Plan and module validation, output validators, CI |
| `omnibenchmark-reproducibility` | Audits a module for uncontrolled randomness, runs a seed/replicate plan, assigns a tier A–D |
| `omnibenchmark-data-extraction` | DOI → datasets (accessions) + methods (code links) in BEAD, with a method/benchmark/resource classification |

## Versions

These skills target `ob` 0.8.x and `api_version: "0.8.0"` (ob 0.8.3 also accepts
0.9.0, which `ob create benchmark` writes; the skills leave such plans at 0.9.0). The CLI reference in
`skills/omnibenchmark-cli/references/cli.md` is generated from a real binary and
version-stamped; regenerate it with
`python skills/omnibenchmark-cli/scripts/refresh_cli_reference.py`.

## Development

```
python scripts/validate.py
```

See [CONTRIBUTING.md](CONTRIBUTING.md) and [docs/ROADMAP.md](docs/ROADMAP.md).
