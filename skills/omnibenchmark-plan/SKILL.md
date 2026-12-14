---
name: omnibenchmark-plan
description: "Read, write and validate an Omnibenchmark benchmark plan (the benchmark YAML) at api_version 0.8.0 (ob 0.8.x). Load this when you open or edit a benchmark.yaml, when `ob create benchmark` has just scaffolded one, when deciding what is a stage versus a parameter, when wiring stage inputs/outputs or output path templates, when adding `provides`/`requires` lineage labels, `requires_capabilities`, a `gather` fan-in, `foreach` outputs or output validators, when `ob validate plan` fails, when a plan declares an api_version below 0.8.0 (or none at all) and has to be migrated, or when an author needs to stay on a legacy contract deliberately. Migrating an older plan to 0.8.0 is the `omnibenchmark-migrate` skill's job; this one spots the need and hands over. Covers the document structure, software environments, module repository pinning, parameter grids, the wildcard vocabulary, and the stage contract a module must satisfy."
---

# The benchmark plan

The plan is one YAML file. It declares *what* the benchmark computes — stages,
the modules that implement them, the files they exchange — and nothing about
*how* any module works. `ob` compiles it into a Snakemake workflow.

Authority for everything here is the spec, `docs/design/004-yaml-specification.md`
in `omnibenchmark/omnibenchmark` (Accepted, v14), and the Pydantic model that
enforces it, `omnibenchmark/model/benchmark.py`. Where this skill says
"verified", it was checked against that model. Do not invent a key: if it is not
in 004 and not a field on the model, it does not exist.

## First move on any plan: check `api_version`

```bash
grep -n '^api_version' benchmark.yaml
```

The convention for this pack is **api 0.8.0 minimum, on ob 0.8.x**. ob 0.8.3
also knows `0.9.0`, which adds list-form `gather.group_by` and `{a..b}`
parameter ranges; `ob create benchmark` writes `api_version: "0.9.0"`
(`APIVersion.latest()`; verified). A 0.9.0 plan is fine — do not downgrade it.

1. Key present and `>= "0.8.0"`: carry on.
2. Key missing or below `"0.8.0"`: say so and offer the migration. **A plan with
   no `api_version` key still parses as `0.4.0`** (the model's field default;
   verified), though the scaffold no longer produces one. Migrating is the
   `omnibenchmark-migrate` skill's job (`references/to-0.8.md` there): every
   output path, module CLI and fan-in changes at 0.8.0, so do not bump the key
   on its own.
3. Write the full, quoted value: `api_version: "0.8.0"`. `"0.8"` fails with
   `Invalid API version: 0.8`; unquoted `0.8` is a float and fails with the
   list of accepted values (both verified).

### Legacy pins (below 0.8.0) — opt-in, never the default

Sometimes staying on an older contract is the right call: collaborators pinned
to an older `ob`, a plan mid-review, or a fleet of modules that still build
filenames from `--output_dir`/`--name` and cannot all be fixed in one change.
That is a decision for the benchmark author, so **offer it, never assume it**.

Default: propose 0.8.0 on every plan you touch. On request: keep the pin —
written explicitly, never left absent — and say in one line why it is pinned
and what unpins it. An absent key and a deliberate `"0.4.0"` parse identically
but read very differently.

Working under a pin below 0.8.0 means (verified):

- The **nested** output layout (`stage/module/.hash/…`); `ob run` warns that it
  is deprecated and removed at api 0.10.0.
- Modules get no `--output`; they build filenames from `--output_dir` (and
  `--name`). `metric_collectors:` still loads; `validators`, `foreach`, `over`
  and `inputs:` on a gather are rejected. Hyphenated stage/module ids only warn.
- At `0.4.0` and below, `--name` carries the **dataset** id, so
  `{dataset}`-shaped templates and `<name>_<suffix>` modules agree. From 0.5.0
  it is the module's own id. That is why a 0.4.0 pin is coherent, not just old.
- At `0.4.0` `provides` and `gather` are rejected outright; do not suggest
  designs that need them. `requires_capabilities` and `Module.requires` parse
  (the model does not gate them), but they are 0.7.0 features on paper.
- Record the unpin condition (collaborators upgraded, modules' output contract
  settled) where the author will see it — a comment above the key is enough.

Never migrate a pinned plan without asking, and never leave a plan on 0.4.0 by
omission and call it a decision.

## Ask before you write

These are the author's decisions, not yours. Ask them as either/or questions,
and ask before generating YAML — a wrong guess baked into a plan propagates
into every module written against it.

- **Is this axis a stage or a parameter?** A *stage* is a step with its own
  file contract that different tools can implement (normalisation, clustering).
  A *parameter* is a knob on one implementation (`n_components`, `random_seed`).
  Two tools that read and write the same files are two modules in one stage,
  not two stages. If the candidate would have identical `inputs`/`outputs` to an
  existing stage, it is a module or a parameter.
- **Does this value belong in the plan or in the module?** In the plan if the
  benchmark varies it or a reader must see it to interpret results; in the
  module if it is an implementation detail with one right value. Anything in
  `parameters:` becomes part of the output path hash and a column in the
  results — so plan-level parameters are the axes of the study, not the tool's
  defaults.
- **What exactly is each declared output file?** Name, format, and the
  invariant that makes it comparable across modules (same row order? cell ids
  as row names? one row per sample?). That answer is the stage contract; write
  it down (`references/stage-contract.md`) before any module is written.
- **One output id or two?** Two stages may deliberately share an output id —
  that is a contract saying the files are interchangeable for any consumer
  (§3.11). Ask whether the author means "interchangeable" or "two different
  things that happen to look alike".
- **Does this arm need every dataset?** If not, the answer is `exclude:` or a
  `requires:` lineage gate, not a second plan.

## Document structure

```yaml
id: my_benchmark                    # required; identifier, must not start with a digit
name: My Benchmark                  # optional, human-readable
description: One line about it      # optional
benchmarker: "Name <email>"         # required
version: "0.1.0"                    # required; strict semver x.y or x.y.z, quoted
api_version: "0.8.0"                # optional but ALWAYS write it (default is 0.4.0)

provenance:                         # optional, informational only (§9)
  canonical_url: https://example.org/plan.yaml
  derived_from: upstream-benchmark-id
  subset_of: <summary_hash of parent>

storage:                            # optional; only needed for --use-remote-storage
  api: S3                           # MINIO is accepted but deprecated
  endpoint: https://storage.example.org
  bucket_name: my-benchmark

software_backend: "conda"           # required: apptainer | conda | docker | envmodules | host
software_environments: {...}        # required in practice (see below)
stages: [...]                       # required, >= 1
validators: {env: r_env}            # optional (api >= 0.8.0, §3.14)
```

`metric_collectors:` is rejected from 0.8.0 (`` `metric_collectors` (…) were
removed in api_version 0.8.0; use a stage with `gather:` instead``; verified).
`ob validate plan` fails on any unknown key, with a suggestion (`Unknown key
'inptus' (perhaps you meant 'inputs'?)`); keys starting `x-` are exempt, so put
editor or tool metadata there. `ob run` only warns.

Field-by-field types, every validator and its exact error text:
`references/plan-reference.md`.

## Software environments

A mapping from environment id to a backend definition. The id is what modules
reference.

```yaml
software_backend: "conda"

software_environments:
  scanpy:
    name: scanpy multi-module        # free text
    conda: envs/scanpy.yml           # path relative to the plan file
  gpu_stack:
    description: RAPIDS image
    apptainer: docker://nvcr.io/nvidia/rapidsai:24.10
```

- The key that matters is the one matching `software_backend`: `conda:`,
  `apptainer:`, `docker:`, `envmodule:`, or nothing for `host`.
- For any backend other than `host`, `ob validate plan` **checks the file
  exists** relative to the plan directory and fails if it does not (verified).
- If the plan declares **exactly one** environment, modules may omit
  `software_environment:` and it is filled in automatically (verified). With
  two or more, an omitted or unknown reference is a validation error.
- `host` means no isolation. Use it for a smoke test, not for a published
  benchmark.

## Stages and modules

```yaml
stages:
  - id: PCA
    inputs:
      - normalized_selected_h5          # output ids produced upstream
    outputs:
      - id: pcas_tsv
        path: pcas.tsv                  # constant filename; the node dir is the identity
    resources:                          # optional (§7): cores, mem_mb, disk_mb, runtime, gpu
      cores: 8
    modules:
      - id: pc_scanpy
        name: "scanpy PCA"              # optional, human-readable
        software_environment: scanpy
        repository:
          url: https://github.com/<org>/<module-repo>
          commit: 53eb292               # pin: commit sha, tag, or branch
          entrypoint: pca               # optional: a key from the module's omnibenchmark.yaml
        parameters:
          - n_components: 50
            random_seed: 42
            solver: arpack
```

- **Stage ordering is topological, not positional** (§3.3): dependencies come
  from `inputs`/`outputs`, so a stage may be declared before its producer.
  Declaration order only breaks ties, and the sort is stable.
- **A stage may consume any upstream stage's output**, not just its immediate
  predecessor.
- `repository.commit` should be an immutable sha for anything published. A
  branch name works only with `ob run --unpinned`, which resolves it to HEAD at
  run time — development only.
- `repository.entrypoint` names one entrypoint key from the module's own
  `omnibenchmark.yaml`; omitted, it is `default`. This is how one module repo
  serves several stages. It goes **under `repository:`**; on the module itself
  it is ignored at run time, and `ob validate plan` reports `Unknown key
  'entrypoint'` (verified on ob 0.8.3).
- Before adding a module, look for a reusable one in the obcommons registry
  (`https://omnibenchmark.github.io/obcommons/modules.json`); its entries give
  `repository.url` and `commit` ready to paste. How to query it and what an
  entry does not guarantee: `omnibenchmark-module` skill, §0.
- Stage and module ids match `[A-Za-z_][A-Za-z0-9_]*` from 0.8.0 (§3.13): no
  `-` or `.`, which join ids into node ids. `pc-scanpy` fails with `Module id
  'pc-scanpy' may only contain letters, digits and underscores.` (verified;
  below 0.8.0 it only warns). Output ids stay free-form except `=` and
  whitespace, but write them as identifiers too: a dotted id becomes a dotted
  input flag.

## Parameters and grid expansion

Each list item is a dict of flags. **Any list-valued entry expands
combinatorially**:

```yaml
parameters:
  - solver: [arpack, randomized]     # 2
    n_components: [10, 50]           # x 2
    random_seed: 42                  # = 4 runs
```

Resolves to `--solver arpack --n_components 10 --random_seed 42`, and so on.
Every item in the list should carry the **same key set** — mixed key sets are a
common typo and `ob` prints a WARN naming the offending keys (verified).

Each combination gets an 8-character SHA-256 hash of its sorted `key=value`
string, which becomes the last field of the node directory
(`methods.pc_scanpy.7b88004a`); from 0.8.0 a module with no parameters has no
hash field at all (no `.default`). `--name`, `--output_dir` and `--output` are
supplied by the runtime and must never appear in `parameters:`.

- `"{module.id}"` inside a string value expands to the module's id before
  hashing (ob 0.8.0, #426): one data module per source, same code, no
  duplicated id. Verified: `name_tag: "{module.id}"` reaches module `D1` as
  `--name_tag D1`.
- `"s{1..3}"` expands to `[s1, s2, s3]` (ob 0.8.3, api >= 0.9.0, §3.5). Below
  0.9.0 the string stays literal, silently. Quote it.

## Inputs, outputs and the path vocabulary

A stage declares `outputs:` as `{id, path}`. `path` is a **filename template,
not a path** — a `/` in it triggers a deprecation warning (verified; a
`foreach` output's leading `{capture}/` is the exception). Downstream stages
name the *id* in their `inputs:`; `ob` resolves it to the producer's file and
passes it as `--<output_id> <absolute path>`. From 0.8.0 each module also gets
`--output <id>=<absolute path>` per declared output and writes exactly there.

Prefer a **constant filename** (`scores.tsv`): at 0.8.0 the node directory
already carries module, parameters and lineage. Placeholders, when you do need
them (verified against the template engine):

| Placeholder | Resolves to |
|---|---|
| `{module.id}` | this module's own id — **prefer this** over `{name}` |
| `{module.stage}`, `{module.name}` | this node's stage id; the module's `name` (or id) |
| `{module.parent.id}`, `{module.parent.stage}` | the anchor parent |
| `{params.<key>}` | one of this node's parameter values |
| `{<label>}` | any `provides` label in the lineage; a gather's group key |
| `{name}` | the current module's own id (older spelling of `{module.id}`) |
| `{dataset}` | **deprecated** (warns from api 0.5.0): the root module id, a constant when one data module dispatches datasets by parameter |

An unresolved placeholder is an error that lists the names that *were*
available — read that list rather than guessing.

Where the files land, and what the module is actually invoked with, is the
stage contract: **`references/stage-contract.md`**. Read it before writing a
plan that other people will implement modules against.

## Features by api version

Each raises a `requires-api-version` error naming the stage or module when the
plan's `api_version` is too low (verified), except where noted. Spec sections
are in `docs/design/004-yaml-specification.md`.

| api | Feature | Spec / design |
|---|---|---|
| 0.7.0 | `provides` / `requires` lineage labels | §3.9, 008 |
| 0.7.0 | `requires_capabilities` host gating (not enforced by the model) | §3.10 |
| 0.7.0 | joins (divergent inputs) and `gather` | §3.11–3.12, 010 |
| 0.8.0 | identifier ids, flat layout, `--output id=path` | §3.13, 007, 009 |
| 0.8.0 | gather by node, `--from-files` manifest, `inputs:` on a grouped gather, `path:` | 010 §3.2.1, §3.5 |
| 0.8.0 | `foreach` outputs, closed by `over:` | §3.15, 013 |
| 0.8.0 | output validators, `ob validate outputs` | §3.14 |
| 0.9.0 | `group_by: [S, T]`; `{a..b}` ranges (silently literal below) | §3.12, 010 §3.2.2; §3.5 |

### `provides` / `requires` — lineage labels (§3.9)

A stage declares label *names*; its modules bind *values*; downstream modules
gate on them.

```yaml
  - id: DATA
    provides: [dataset_size]              # stage owns the axis
    modules:
      - id: small_set
        provides: {dataset_size: sm}      # this module's value
  - id: METHODS
    inputs: [rawdata_h5ad]
    modules:
      - id: cheap_method
        requires: {dataset_size: sm}      # runs only on sm lineages
```

Rules that bite, all parse-time errors: a label is owned by exactly one stage;
a label may not be named after a stage id (a gather binds a label named after
the stage it groups by); a module may only bind labels its stage declares;
`requires` on a module in an initial stage is rejected. Unbound labels default
to the module id. `name` and `dataset` are reserved builtins and may not be
declared in `provides`. `Module.requires` is not api-gated in the model, but it
is meaningless without `provides`.

### `requires_capabilities` — host gating (§3.10)

`requires_capabilities: [gpu]` on a module prunes it unless every capability is
passed at run time (`ob run --with-capability gpu`). Host facts only: they do
not propagate and cannot be gated on with `requires`; `ob run -m` bypasses them.

### `gather` — fan-in (§3.12, 010)

```yaml
  - id: SUMMARY
    gather: {group_by: DATA, from: [clusters_tsv]}   # short form of the list form
    modules: [...]
    outputs:
      - id: summary_tsv
        path: summary.tsv
```

A gather collects **every** node producing the `from` id(s). At 0.8.0:

- `group_by: S` gives one gather node per **node** of S (module + parameters),
  nested under that node's directory; it keeps S's lineage, so it may declare
  `inputs:` resolved from that node. Without `group_by`, one global node.
- The module gets one `--from-files <lineage.json>` manifest (members, each
  with its `files` by output id and its `lineage`), not member paths.
- Several `from` ids: only nodes producing all of them are members.
- `path:` names the gather's directory (`gather: {from: table, path: report}`).
- `requires` on a gather module is rejected — put it on the producers.

The other change needs no keyword: a stage whose inputs come from **divergent
branches** is a join, one node with several parents (rejected below 0.7.0).
Full semantics, layouts and the manifest: `references/lineage-and-gather.md`.

### `foreach` outputs and validators (0.8.0)

An output whose file count the module decides at run time declares
`foreach: <capture>` with a path starting `{capture}/`; each file feeds its own
downstream node, and a stage with `over: <capture>` closes the fan-out
(§3.15, 013). Validators are scripts declared per output
(`outputs[].validators: [{script: checks/pcas.R}]`) and run in
`validators.env` by `ob validate outputs`, after the run (§3.14). Read the spec
section before writing either; both are new.

## Validate — run the real command

```bash
ob validate plan benchmark.yaml
```

It checks YAML syntax, required fields and types, unknown keys (an error; `x-`
keys are exempt), that every `inputs:`/`gather.from` id is produced by some
stage, that every `software_environment:` reference resolves and its file
exists on disk, id charset, api-version gates, that `exclude:` rules leave at
least one viable lineage, and that declared validator scripts exist. Flags
(ob 0.8.1+, see `omnibenchmark-cli` for the current list):

- `--format text|gcc|json` — `gcc` is one `file:line:col: severity: message`
  per finding, for editors and CI; `json` carries codes and ranges.
- `--strict` — exit 1 on warnings too (deprecations, inconsistent parameters).
- `--ignore CODE` / `--select CODE` — by diagnostic code (`invalid-id`,
  `unknown-key`, `deprecated`, …); `--ignore missing-file` skips file checks.
- `--stdin-filename PATH` — check an unsaved buffer as if saved at PATH.

What it does **not** check: that any repository URL or commit exists, that a
module implements the stage contract, or that an output file will be produced.
Passing `ob validate plan` means the document is well formed, not that the
benchmark runs. `omnibenchmark-validate` has the details.

For editors, `ob schema -o plan.schema.json` writes a JSON schema; name it in
the plan's first line (`# yaml-language-server: $schema=plan.schema.json`) for
completion and typo marks. `ob describe plan [--json]` prints id, version,
api_version and the `summary_hash` that run records carry.

Then look at what you built, before running anything:

```bash
ob describe topology benchmark.yaml --show-params --compact-params   # mermaid
ob run benchmark.yaml --dry                                          # generate out/Snakefile only
ob run benchmark.yaml --dry --until PCA                              # stop at a stage
```

`--dry` writes the fully materialised `out/Snakefile` with every wildcard
resolved. Reading one rule in it answers "what will my module actually be
called with" definitively — see `references/stage-contract.md`.

## Edit plans in place, in small increments

A plan is reviewed by biologists. Change one thing at a time, keep the diff
small enough to read in one sitting, and validate after each change:

1. Migrate an older plan to 0.8.0 first, as its own change
   (`omnibenchmark-migrate`), and validate.
2. Add one stage — with its outputs and one module — and validate.
3. Add the second module to that stage once the first runs.
4. Widen a parameter grid last, when the arm is known to work.

Say what the next increment will be rather than doing it in the same change.
Preserve the author's comments and ordering; a plan's comments are usually the
only record of why an arm exists.

## References

- `references/plan-reference.md` — every top-level and nested field, its type,
  its validator, and the exact error text when it fails.
- `references/stage-contract.md` — how a stage's declared outputs bind to the
  module CLI: the invocation, the output tree, the JSON stage schemas and the
  `validators/<stage>/<output>/validate.{R,py}` layout.
- `references/lineage-and-gather.md` — `provides`/`requires`, joins and
  `gather` in depth, with the path layout each produces.
- `references/migration-0.4-to-0.7.md` — history: the 0.4 → 0.7 step. For a
  migration today use `omnibenchmark-migrate` (`references/to-0.8.md`).

Companion skills: `omnibenchmark-cli` (resolve any `ob` flag against the
installed binary — do that rather than trusting a flag quoted here),
`omnibenchmark-module` (writing the module that satisfies a stage),
`omnibenchmark-migrate` (moving a plan below 0.8.0 and its modules to 0.8.0).
