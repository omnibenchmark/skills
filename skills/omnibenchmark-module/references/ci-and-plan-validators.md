# CI for a module, and running a plan's validators locally

**What is core `ob`:** `ob validate module`, `ob validate plan`, `ob validate outputs`, `ob run`.
Output validators declared in the plan and `ob validate outputs` are core
from api 0.8.0. Everything else on this page — the `validate-module` GitHub
Action, the `validators/` directory convention, the boilerplate sync — is
**omni-scrna house style**: conventions of the `omni-scrna` organisation,
useful as a worked pattern, not part of the tool.

## GitHub CI for a module (house style)

One file in the module, `.github/workflows/validate-module.yml`, deliberately
tiny so upstream fixes land without re-installing anything:

```yaml
name: Validate module

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  validate-module:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: omni-scrna/boilerplate/actions/validate-module@main
```

That is the whole file. The composite action (`omni-scrna/boilerplate` →
`actions/validate-module/action.yml`) brings its own pixi manifest with
omnibenchmark in it and runs `ob validate module`, so **the module does not have
to be pixi-based and takes on no omnibenchmark dependency of its own**.

Inputs:

| input | default | meaning |
| --- | --- | --- |
| `path` | `.` | module directory to validate |
| `strict` | `"false"` | pass `--strict` (warnings become failures) |

```yaml
      - uses: omni-scrna/boilerplate/actions/validate-module@main
        with:
          strict: "true"
```

Two things to tell the author:

- The action installs omnibenchmark from `main` (unlocked), so it runs the
  0.8.3 validator: named entrypoints without a `default:` key pass
  `strict: "true"` (verified locally on 0.8.3). A missing entrypoint script
  fails even non-strict.
- `@main` means upstream fixes arrive automatically, and so would a breaking
  change. Pin a tag if the module needs stability.

The boilerplate also ships `actions/install.sh <action> <module-path>`, a POSIX
installer that copies the same caller workflow in and never overwrites an
existing one. Hand-writing the six lines above is equally fine.

### What this CI does and does not prove

It runs metadata validation only: CITATION.cff, LICENSE consistency,
`omnibenchmark.yaml` (entrypoints present, their scripts in the repository). It does not execute your entrypoint, does not look
at outputs, and passes on an empty scaffold. Output correctness is the
validators' job, below.

## Output validators

### Core, api ≥ 0.8.0 (004 §3.14)

A plan declares validators on a stage output; they apply to that output for
every module of the stage:

```yaml
validators:
  env: validation             # a software_environments id
stages:
  - id: PCA
    outputs:
      - id: pcas_tsv
        path: pcas.tsv
        validators:
          - script: checks/pcas.R   # relative to the plan
```

Each script gets the produced file's path as its only argument and **exits 0 to
pass, anything else to fail** (126/127 = could not run, recorded as `error`).
`.py` runs with `python3`, `.R` with `Rscript`, anything else with `bash`.

```bash
ob run plan.yaml -m <your_module> --dirty --cores 4
ob validate outputs plan.yaml          # exits 1 if any verdict is not a pass
```

Verdicts go under `out/.validation/` and show in the status report. `ob run`
never runs them.

### House style: `validators/<STAGE>/<OUTPUT_FILE>/validate.{R,py}`

The reference plan `omni-scrna/split-stages-plan` (api 0.4.0) predates the core
feature and keeps validators routed by directory, run by `validators/all.sh`
over `../out`. They print `OK\t<path>` or `FAIL\t<path>\t<reason>` and **exit
0 either way** — so declared as core validators they would always pass. Grep
their output, or make them exit non-zero before declaring them.

```bash
find ../out -name "*pcas.tsv" | xargs Rscript validators/five-pca/pcas.tsv/validate.R
```

The directory names are mid-rename there (`five-pca`, `NORM`, `one-data`
coexist), and subdirectories are named for the *file*, not the output id:
`ls validators/` before constructing a path.

What a good check asserts, from the PCA one: first column named `PC1`,
non-empty, at least 10 columns, no NAs in the first data row. The data-stage
one rejects categorical-encoded `obs` columns in an `.h5ad` because the
downstream R modules read them with `rhdf5::h5read`, which mangles that
encoding. Each check exists because something broke once.

## Ordering: local first, CI second

1. `pixi run check` — the environment imports.
2. Run the entrypoint directly on one small input; look at the output file.
3. The contract assertions (SKILL.md §6) fire during that run.
4. `ob run <plan> -m <module-id> --dirty --cores 4` — the module under the plan.
5. The plan's validators over `out/` (`ob validate outputs`, or the house scripts).
6. `ob validate module` — cheap, last, and only tells you the metadata is sane.
7. Push; CI repeats step 6 on a clean checkout.

CI is a regression net, not the feedback loop. Anything you can check in step 2
should not be discovered in step 7.

## The boilerplate sync (lab-specific)

Modules in this organisation vendor shared CLI helpers and the benchmark's stage
schemas into `src/common/`, driven by two keys in `omnibenchmark.yaml` that
**core `ob` ignores**:

```yaml
templates:                       # where the shared cli.py / cli.R comes from
  repo: https://github.com/omni-scrna/boilerplate
  ref: main
  lang: python

benchmarks:                      # whose schema/ dir to vendor
  - name: split-stages
    repo: https://github.com/omni-scrna/split-stages-plan
    plan: benchmark_conda.yaml
    ref: main
```

`pixi run -e dev sync` fetches both and writes `src/common/` plus
`src/common/.origin.json` (the resolved commits). Outside this organisation,
skip all of it: the generated input flags plus the canonical parser (SKILL.md §2).
The boilerplate's `cli.py`/`cli.R` on `main` still speak `--output_dir`/`--name`;
its `--output` port is on the unmerged `api-0.8.0` branch (as of 2026-12-14), so
`ref: main` vendors the pre-0.8 contract.

Two known drifts, so you do not trust the wrong source: the boilerplate's
`AGENTS.md` documents the first key as `boilerplate:` while its own
`scripts/pull.py` reads `templates:` (the script and the real modules win), and
one exemplar module declares `templates:` twice, so YAML silently keeps the
second block.
