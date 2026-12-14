---
name: omnibenchmark-validate
description: "What `ob validate plan`, `ob validate module` and `ob validate outputs` actually check — and, more usefully, what they do not. Use when a validation command passes or fails and you need to know what that means, when reading a finding from a benchmark plan or a module's omnibenchmark.yaml (unknown key, invalid id, unknown input, undeclared software environment, `requires-api-version`, removed `metric_collectors`), when wiring `--format gcc|json`, `--ignore`/`--select` or `--strict` into an editor or CI, or when someone offers a green `ob validate` as evidence that a module or plan is correct. Also use to order local checks before pushing to CI."
---

# `ob validate` — a structure gate, not a correctness gate

`plan` and `module` answer one question: *is this file shaped like a plan / is
this directory shaped like a module?* Neither runs your code, and neither looks
at a single output file. Say that out loud whenever a green validate is offered
as evidence of anything else. `outputs` is the exception: it runs the plan's
output validators over files already produced.

```bash
ob validate plan benchmark.yaml [--format text|gcc|json] [--strict] \
    [--ignore CODE,...] [--select CODE,...] [--stdin-filename PATH]
ob validate module [PATH] [--format text|gcc|json] [--strict] [--stdin-filename PATH]
ob validate outputs benchmark.yaml [--out-dir out]
```

Verified on ob 0.8.3.

## Findings, codes and formats

Both `plan` and `module` report **every** finding, not just the first, each
with a severity, a code, a YAML path and a line and column. `--format gcc`
prints one `file:line:col: severity: message` line per finding, the form
editors and CI annotators parse; `--format json` prints
`{"version": 1, "diagnostics": [{severity, code, message, path, file, range, suggestion, fix}]}`.
Text is the default. Exit 1 on any error; with `--strict`, on any warning too.

`ob validate plan` also filters by code: `--ignore unknown-key,invalid-id`
drops those findings, `--select unknown-key` keeps only those; a dropped
finding counts for neither the exit code nor `--strict`. An unknown code is a
usage error that lists the known ones (also in `ob validate plan --help`).
`--ignore missing-file` skips the file-system checks. `--stdin-filename PATH`
reads the file from stdin and reports it as `PATH`, for an unsaved editor
buffer.

## `ob validate plan`

Loads the YAML into the `Benchmark` model and checks it against the directory
the plan lives in. It reports:

1. **YAML syntax** (`yaml-syntax`) and **structure** (`missing-field`,
   `invalid-type`, `invalid-value`).
2. **Unknown keys** (`unknown-key`): a typo such as `inptus:` is an **error**
   here, with a "perhaps you meant" hint. Keys starting `x-` are exempt.
   `ob run` only warns about the same key and carries on, so a typo that
   silently drops a stage's inputs is caught by validate, not by run.
3. **Model consistency**: `duplicate-id`; `invalid-id` (stage or module id
   outside `[A-Za-z_][A-Za-z0-9_]*`, an error from api 0.8.0, a warning below);
   `invalid-path` (empty or absolute output path); `unknown-input` (no upstream
   stage produces it); `unknown-environment`; `unsatisfiable-exclude`; and the
   lineage and gather checks (`reserved-label`, `duplicate-label`,
   `unknown-label`, `unknown-stage`, `unknown-output`, `unknown-capture`).
4. **api_version gates**: `requires-api-version` for a feature newer than the
   plan declares (`provides`/`gather` below 0.7.0; `validators`, `foreach`,
   `over`, `inputs:` on a gather below 0.8.0; list `group_by` below 0.9.0);
   `removed` for `metric_collectors` at 0.8.0 and later.
5. **Files** (`missing-file`): for every non-`host` backend the environment
   file must exist relative to the plan's directory, and every declared
   validator script must exist.

Warnings, which fail only under `--strict`: `deprecated` forms (`{dataset}` in
an output path, an unquoted version-like scalar, `entries:` inside `inputs`,
the old `values:` parameter format), `inconsistent-parameters`, `large-range`,
and `unknown-module` in an `exclude`.

It does **not**:

- fetch or inspect any module repository (`url: https://github.com/CHANGEME/…`
  passes; so does an `entrypoint:` that exists in no module);
- resolve or solve the conda environments whose paths it confirmed;
- execute, dry-run, or generate a Snakefile (that is `ob run --dry`);
- look at outputs.

**The silent one:** a plan with no `api_version:` key still parses as `0.4.0`,
the legacy contract, and validates with no finding at all. `ob create
benchmark` now writes `api_version: "0.9.0"`, but hand-written and old plans
may lack the key; grep for it.

## `ob validate module`

Two sources of findings:

- **`omnibenchmark.yaml`**, located to line and column. Every problem here is
  an **error**, because `ob run` would stop on it: the file missing, empty or
  not a mapping; no `entrypoints:` (a misspelled `entrypoint:` gets a "perhaps
  you meant" hint); `entrypoints` empty or not a mapping; an entrypoint that is
  not a non-empty string; and **an entrypoint whose script is not in the
  repository** (`missing-file`). A launcher is allowed: `launch: denet run.sh`
  checks for `run.sh`. A misspelled key next to a real `entrypoints:` is a
  warning; any other top-level key is left alone.
- **`CITATION.cff` and `LICENSE`**, reported per file without a line. All are
  **warnings**: CITATION.cff missing, unparseable, or missing `cff-version`,
  `message`, `title` or `authors`; no licence file *and* no `license:` in
  CITATION.cff; a licence that disagrees with CITATION.cff.

`--strict` fails on any warning. `✅ Module validation passed` appears only
when there are no findings at all.

In practice:

- **A fresh `ob create module` scaffold passes, plain and `--strict`**, with no
  LICENSE file, because its CITATION.cff carries `license: MIT`.
- **Named entrypoints without a `default:` key pass `--strict`.** The old
  missing-`default` warning is gone; no `default:` alias is needed for CI. A
  plan module that names no `entrypoint:` still runs `default`.
- The script must exist, but nothing checks that it is executable or accepts
  the stage's flags.

## `ob validate outputs`

Runs the output validators the plan declares (`outputs[].validators`, api 0.8.0
and later, spec 004 §3.14) against every produced file under `--out-dir`,
through a generated Snakefile in `out/.validation/`. A validator script gets
the file path as its only argument and exits 0 to pass; 126 and 127 are
recorded as `error`. Exit 1 if any verdict is not a pass, or if the plan
declares no validators. Verdicts show in the status report.

## Local, then CI

Run the cheap-and-informative checks before the cheap-and-uninformative ones:

1. the entrypoint on one small input: does it write each `--output id=PATH`?
2. the contract assertions in the module (`omnibenchmark-module` §6);
3. `ob run <plan> -m <module-id> --dirty`: the module under the real plan;
4. `ob validate outputs <plan>` over `out/`;
5. `ob validate plan --strict` and `ob validate module --strict`: seconds,
   and the only steps CI repeats;
6. push. CI (the `validate-module` action, omni-scrna house style) re-runs
   step 5 on a clean checkout, nothing more.

`--strict` is safe in CI for both: a module then fails only on missing or
inconsistent citation and licence metadata, a plan only on deprecated forms
worth migrating anyway. Add `--format gcc` so CI can point at the line. A plan
repository's own CI runs `ob validate plan` the same way on push and pull
request.

## Reporting a validation result

Say which command ran, what it covers, and what remains unchecked. "Metadata
validation passes; the module has not been executed against the stage" is an
honest sentence. "The module is valid" is not.

## References

- `references/checks-in-detail.md`: the code list, call paths, exact messages,
  licence-detection quirks.
- `omnibenchmark-cli` for flags; `omnibenchmark-module` for the module side;
  `omnibenchmark-plan` for fixing plan errors; `omnibenchmark-migrate` for
  `requires-api-version`, `removed` and `deprecated` findings.
