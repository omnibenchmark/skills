# The stage contract

A stage in the plan is a promise to the people who write modules for it: *these
flags will arrive, these files must be written*. This page says exactly how the
plan's declarations turn into that promise, so a module author knows what she
has to produce and how it will be checked.

Two layers, and it is worth keeping them apart:

| Layer | Who defines it | Where it lives |
|---|---|---|
| The invocation and the output filenames | core `ob`, from the plan | compiled into `out/Snakefile` |
| The *named, typed* CLI contract and its validators | the benchmark author, by convention | the plan repo's `schema/` and `validators/` |

The first is mandatory and mechanical. The second is house style — used by
`omni-scrna/split-stages-plan` and the `omni-scrna/boilerplate` helpers — and
is what makes several modules in two languages expose the same flags.

## 1. What the runtime hands a module (core `ob`, api ≥ 0.8.0)

Every module is invoked from **inside its own checked-out source tree**, with
absolute paths:

```sh
cd .modules/<repo>/<commit>
./<entrypoint> \
  --output_dir /abs/<node dir> \
  --name <module id> \
  --output <output_id>=/abs/<node dir>/<file>    # once per declared output
  --<input_id> /abs/<producer file> \
  --<param_key> <value> ...
```

Read off a compiled rule (`ob run <plan> --dry` writes `out/Snakefile`; a toy
plan on ob 0.8.3, shell trimmed):

```
    input:
        counts="data.D1.dbdf727b/counts.tsv",
    output:
        "data.D1.dbdf727b/methods.pc_scanpy.7b88004a/scores.tsv",
    params:
        module_dir=".modules/m/97800be",
        entrypoint="run.py",
        cli_args="--k 5",
    shell:
        ...
        cd {params.module_dir}
        ... ./{params.entrypoint} \
        --output_dir $OUTPUT_DIR \
        --name pc_scanpy \
        --output scores=$OUTPUT_FILE_0 \
        --counts $INPUT_counts \
        {params.cli_args}
```

Consequences, each of which has bitten someone:

- **One `--output id=path` per declared output**, a single-output stage
  included. Split on the first `=`; write each file to exactly that path. The
  directory exists already.
- **`--output_dir` and `--name` are still passed** (until api 0.10, 009 §3.2).
  Parse with `parse_known_args` so they do not break the parser, and do not
  build filenames from them. A strict parser wrapped in `try: … except:
  sys.exit(0)` exits 0 having written nothing.
- **One flag per declared stage input, named after the output *id*.** An id
  with a dot keeps it in the flag (`--rawdata.clusters_truth`), which forces
  `getattr(args, …)` in Python; use identifier output ids.
- **One flag per parameter**, GNU style, in sorted-key order.
- The entrypoint runs with the **module root as cwd**, so relative paths inside
  the module (`src/common/…`) work, and nothing may be written relative to cwd.
- The entrypoint is run as `./<entrypoint>`: it needs a shebang and the
  executable bit (without a shebang `ob` falls back to an interpreter guess).
  An entrypoint may also carry a launcher (`denet pca.py`), run verbatim
  (ob 0.8.1).
- A gather module gets `--from-files <lineage.json>` instead of member paths
  (`lineage-and-gather.md`); a `foreach` output gets a path pattern with
  `{capture}` left for the module to fill (§3.15).

### Below 0.8.0

No `--output`: the module must construct its filenames from `--output_dir`
plus the template the plan declares. `--name` is the **dataset** id at
`api_version <= 0.4.0` (a deliberate workaround in
`omnibenchmark/backend/snakemake.py`, so `{dataset}_x.tsv` templates and
`{name}_x.tsv` modules agree) and the module's own id from 0.5.0. Moving such
a module to 0.8.0 is covered by `omnibenchmark-migrate`.

## 2. What the module must write

Exactly the files the stage declares, at the `--output` paths. Nothing else is
collected.

```yaml
  - id: PCA
    outputs:
      - id: pcas_tsv
        path: pcas.tsv
      - id: loadings_tsv
        path: loadings.tsv
```

Every module in the `PCA` stage must write both files for every node. A missing
declared output fails the rule; an extra file is ignored by `ob` (it stays in
the directory but no downstream stage can reference it). Prefer constant
filenames: the node directory already names module, parameters and lineage.
Placeholders (`{module.id}`, `{params.<key>}`, `{<label>}`) resolve per node;
see the skill's path-vocabulary table.

### Where the files land

Output tree at api ≥ 0.8.0 (007 §3.1; default `out/`, `--out-dir` to change):

```
out/
├── Snakefile                  # fully resolved, runnable standalone
├── .metadata/                 # manifest.json, runs.jsonl, a copy of the plan
├── .logs/<rule>.log           # stdout+stderr of each module invocation
├── .modules/<repo>/<commit>/  # checked-out module trees (the cwd above)
├── by-params/                 # readable view: parameter names instead of hashes
└── <stage>.<module>[.<hash>]/<stage2>.<module2>[.<hash2>]/…
```

- **One directory per node**, nested under its deepest input's:
  `data.D1.dbdf727b/methods.pc_scanpy.7b88004a/scores.tsv`.
- `<hash>` is the 8-char parameter hash; a node without parameters has none
  (no `.default`). Joins and multi-member gathers append `-<digest>`.
- Each node directory also holds `parameters.json` and `performance.txt`,
  written by `ob`; after a failure, `failure.json` (design 014).
- Below 0.8.0 the tree is the deprecated nested
  `<STAGE>/<module>/.<hash>/<STAGE2>/…`, three levels per stage.

## 3. The typed CLI contract — `schema/<stage-id>.json`

> House style: `omni-scrna/split-stages-plan` + `omni-scrna/boilerplate`. Core
> `ob` knows nothing about these files. Adopt the pattern or don't, but if your
> benchmark has Python and R implementations of the same stage, this is what
> keeps their flags identical.

One JSON file per stage, named for the stage `id`, owned by the benchmark
author and copied into each module (overwrite-on-update) by the boilerplate's
`scripts/pull.py`:

```json
{
  "stage": "PCA",
  "version": "0.1.1",
  "benchmark": "omni-scrna/split-stages-plan",
  "args": [
    { "flag": "--normalized_selected_h5", "type": "path",
      "help": "Normalized, gene-selected matrix H5" }
  ]
}
```

| field | required | meaning |
|---|---|---|
| `flag` | yes | the option string, matching the plan's output id |
| `type` | yes | `path` \| `string` \| `integer` \| `number` |
| `help` | no | help text |
| `dest` | no | attribute name; defaults to the flag with `.`/`-` → `_` |
| `choices` | no | an enum, as in `argparse` |

Plus `schema/_base.json`, the args every module gets (`--output_dir`,
`--name`; at 0.8.0 add `--output`). Every schema-declared arg is **required** — a run must be
reproducible from its invocation line, with no defaults. Each schema carries
its own `version`; bump it when the stage's contract changes.

Three kinds of argument, by owner:

| source | holds | owner | on `pull` |
|---|---|---|---|
| `_base.json` | `--output_dir`, `--name`, `--output` | the benchmark | overwritten |
| `<stage-id>.json` | that stage's I/O contract | the benchmark | overwritten |
| the module's entrypoint | its method parameters (`--solver`, …) | the module author | never touched |

Method parameters are deliberately *not* schema-driven: they are written by
hand in plain `argparse` / `argparser`, so the whole CLI stays visible in the
entrypoint file.

The schema files are data the plan repo owns; keep `schema/<stage-id>.json` in
step with the stage's `inputs:` whenever you edit the plan. A stage input added
in the plan and not in the schema is a flag the module never learns to accept.

## 4. Checking that a module honours the contract

### Benchmark-side validators

From api 0.8.0 core `ob` runs validators itself: declare them per output
(`outputs[].validators: [{script: checks/pcas.R}]`), one file path in, exit 0
to pass, run by `ob validate outputs` in `validators.env` (004 §3.14). Prefer
that for new plans; the older house style below predates it.

> House style: `omni-scrna/split-stages-plan` ships
> `validators/<stage-id>/<output-file>/validate.{R,py}`, each taking one or
> more file paths as arguments and printing `OK\t<path>` or
> `FAIL\t<path>\t<reason>` per file, plus a `validators/all.sh` that globs the
> output tree and runs them. `ob` does not run these; CI and the author do.

They are short and they check exactly what the contract promises. From the
plan's `validators/`:

- a PCA `pcas.tsv`: first column is `PC1`, non-empty, at least 10 columns,
  first data row numeric;
- a normalised `.h5`: `matrix/genes` length matches `matrix/shape[1]`, and no
  gene is all-zero (a zero-variance gene surfaces far downstream as a confusing
  number rather than an error);
- a dataset `.h5ad`: no `obs` column is categorical-encoded, because the
  downstream R modules read `obs` with `rhdf5::h5read`, which mangles the
  categorical group encoding that `anndata` writes.

Note the shape of those three: each encodes a **cross-language or cross-stage
invariant that a human cannot see by eye**, and each was written after
something went wrong. That is the bar. A validator asserting that a TSV is a
TSV is noise.

One of them carries a `--selftest` branch that writes a tiny fixture and
asserts the validator catches it — one check, not a suite. That is a good
pattern when the validator's own logic is non-obvious.

### Module-side invariants

The same invariants belong in the module too, where they fail fast and name the
line that broke them. The exemplar modules wire a `check` task in `pixi.toml`
(`check = "python check.py"` / `Rscript check.R`) — that is where this lives in
practice. What earns its place:

- the declared output file exists and is non-empty;
- row/column counts match the input (identifiers survive the transform, in the
  same order);
- dimensions equal the requested number of components;
- the degenerate cases the author named when the stage was designed.

Plain `assert` / `stopifnot` next to the code they guard is enough; a test that
asserts a function returns what it just returned is not documentation.

### End to end

```bash
ob validate plan benchmark.yaml            # the plan is well formed
ob run benchmark.yaml --dry                # inspect out/Snakefile: is the invocation what you expect?
ob run benchmark.yaml -m <module-id>       # run only this module's sub-graph, first input x param combo
ob validate outputs benchmark.yaml         # declared output validators (api >= 0.8.0)
```

`ob run -m` is the module author's inner loop: it prunes every stage after the
target's and keeps one upstream expansion, so it produces one real invocation
with real inputs. Land one entrypoint that passes this loop before adding the
second.

## Sources

- `omnibenchmark/omnibenchmark` — `docs/design/004-yaml-specification.md` §3.5
  (reserved parameters), §3.6 (inputs/outputs), §3.14 (validators), §3.15
  (`foreach`); `007-output-layout.md` §3.1 (flat layout); `009-named-outputs.md`
  §3.2 (`--output`); `omnibenchmark/backend/snakemake.py` (the invocation, and
  the `--name` workaround).
- `omni-scrna/split-stages-plan` — `docs/stage-schemas.md`, `schema/*.json`,
  `validators/`. Public and worth reading for module structure; its plan files
  still declare `api_version: "0.4.0"` and predate `provides`/`requires`/
  `gather` and named outputs, so do not copy their plan-facing metadata.
- `omni-scrna/boilerplate` — `docs/cli.md` (the shared `add_base_args` /
  `add_stage_args` helpers), `scripts/pull.py`, `actions/validate-module`.
