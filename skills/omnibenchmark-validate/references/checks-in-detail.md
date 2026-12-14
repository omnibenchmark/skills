# The validation layer in detail

Read from `omnibenchmark/cli/validate.py`, `omnibenchmark/core/lint.py`,
`omnibenchmark/core/module_config.py`, `omnibenchmark/model/module_config.py`,
`omnibenchmark/model/diagnostics.py`, `omnibenchmark/core/metadata.py` and
`omnibenchmark/model/benchmark.py` in `omnibenchmark/omnibenchmark` (release
0.8.3), and confirmed by running the commands. Omnibenchmark is alpha; re-read
the source if behaviour here disagrees with what you observe.

## `ob validate plan`: the call path

```
lint_plan(path, content)                 # core/lint.py
  Benchmark.from_yaml_with_source_map()  # YAML + model, every finding located
  model.plan_errors(plan_dir)            # environment files exist
  missing_scripts(declared validators)   # validator scripts exist
  unknown keys from the source map       # x- prefixed keys exempt
  warnings caught during parsing         # deprecations, FutureWarnings
```

Each finding is a `Diagnostic`: severity, code, message, a YAML path such as
`stages[2].modules[0].id` (zero-based), file, and a 1-based line/column range.
Text output prints `Error: <file>:<line>: <message>` per error and
`[WARN] line N: <message>` per warning, then `✅ Benchmark YAML plan
validation passed.` when nothing failed.

### The codes

From `model/diagnostics.py` (`CODES`), the values `--ignore`/`--select` take:

| code | meaning |
| --- | --- |
| `yaml-syntax`, `io` | not valid YAML; file unreadable |
| `missing-field`, `invalid-type`, `invalid-value` | structure |
| `invalid-id` | stage/module id outside `[A-Za-z_][A-Za-z0-9_]*`; output id with `=` or whitespace |
| `invalid-path` | output path empty or absolute |
| `invalid-environment` | an environment lacks a definition for the backend |
| `duplicate-id`, `duplicate-label` | stage id twice, module id twice in a stage; two stages provide one label |
| `reserved-label` | a `provides` label is `name`, `dataset`, or a stage id |
| `unknown-input`, `unknown-output`, `unknown-environment`, `unknown-stage`, `unknown-label`, `unknown-capture` | a reference to nothing |
| `unknown-module` | an `exclude` names no module (warning) |
| `unknown-key` | a key no field reads (error in validate, warning in `ob run`) |
| `unsatisfiable-exclude` | an exclude removes every combination |
| `requires-api-version`, `removed` | api_version gates |
| `missing-file` | environment file or validator script missing |
| `deprecated`, `inconsistent-parameters`, `large-range`, `warning` | warnings |
| `internal` | an unexpected error in ob itself |

### Messages you will meet

```
Unknown key 'inptus' (perhaps you meant 'inputs'?); it is ignored.
Module id 'strict.metric' may only contain letters, digits and underscores.
  (below api 0.8.0, a warning ending "This becomes an error at api_version 0.8.0.")
Software environment with id '<id>' is not declared. It should be listed as part of
  the stanza software_environments within the benchmarking YAML header.
Software environment path for 'conda' does not exist: '<absolute path>'.
`metric_collectors` (<ids>) were removed in api_version 0.8.0; use a stage with
  `gather:` instead (design 010 §3.6).
Stage '<id>' uses `gather`, which requires api_version ≥ 0.7.0 (this benchmark declares 0.4.0).
Stage '<id>' declares reserved label '<name>' in `provides`. …
Output path '{dataset}.data.gz' uses the deprecated '{dataset}' template variable. …
  Prefer '{module.id}' (this module's own id), or '{params.KEY}' …
```

`unknown-input` means no upstream stage declares an output with that id: check
the producing stage's `outputs:` ids, not the file paths. A misspelled
`inputs:` key produces `unknown-key`, not `unknown-input`, because the stage
then has no inputs at all.

### api_version

The comparison is numeric. `APIVersion.latest()` is `0.9.0` in ob 0.8.3; 0.9.0
adds list-form `gather.group_by` and `{a..b}` parameter ranges. An absent `api_version:` key defaults
to `0.4.0` with no finding. Below 0.7.0, fan-in (diamond) input joins are
rejected as `requires-api-version`; from 0.7.0 they are legal. Below 0.8.0,
`metric_collectors` still validate and invalid ids are warnings.

## `ob validate module`: the check inventory

`omnibenchmark.yaml` is checked by `lint_module_config` (the same rules
`ob run` applies, so every finding is an error), then the citation and licence
files by `validate_module_files` in warn mode (every finding a warning except a
missing `omnibenchmark.yaml`). The second group carries the internal issue type
with `_` turned into `-` as its code.

| code | severity | trigger |
| --- | --- | --- |
| `io` | error | `omnibenchmark.yaml` unreadable or not UTF-8 |
| `missing-field` | error | file empty, or no `entrypoints:` key |
| `invalid-type`, `invalid-value` | error | not a mapping; `entrypoints` not a mapping or empty; entrypoint not a string, empty, or with an unclosed quote |
| `missing-file` | error | an entrypoint's script (after any launcher word) is not in the module directory |
| `unknown-key` | warning | a misspelling of `entrypoints` beside the real key |
| `omnibenchmark-yaml-missing` | error | no `omnibenchmark.yaml`; a `config.cfg` is named in the message as no longer read |
| `citation-missing`, `citation-invalid-yaml`, `citation-not-object` | warning | absent / unparseable / not a mapping |
| `citation-missing-required-field` | warning | one of `cff-version`, `message`, `title`, `authors` |
| `citation-unsupported-version` | warning | `cff-version` not 1.0.3 / 1.1.0 / 1.2.0 |
| `no-license-file` | warning | no licence file **and** no `license:` in CITATION.cff |
| `license-file-empty`, `license-file-no-license-language` | warning | `LICENSE` blank, or none of *license, copyright, permission, warranty, liability* in it |
| `license-content-mismatch` | warning | detected licence ≠ the CITATION's SPDX id |

`license:` in CITATION.cff with no LICENSE file is deliberately not warned
about. This is why a scaffold passes.

### Two detection quirks

- The structure check accepts `LICENCE`, `LICENCE.txt`, `LICENCE.md`, but the
  presence map never records those names: a module whose only licence file is
  `LICENCE` counts as having none (silent if CITATION.cff has `license:`).
  `COPYING` is recorded and never consulted.
- Content checks (empty file, licence language, consistency with the CITATION
  SPDX id) read the path `LICENSE` only.

Neither is worth working around: ship a plain `LICENSE`.

### Strict mode

`--strict` makes the CLI exit 1 on any finding. Measured on ob 0.8.3:

| target | plain | `--strict` |
| --- | --- | --- |
| fresh `ob create module` scaffold (no LICENSE) | exit 0, `✅ Module validation passed` | exit 0 |
| named entrypoints, no `default:` | exit 0, no finding | exit 0 |
| CITATION.cff without `title` | exit 0, one warning | exit 1 |
| entrypoint script missing | exit 1 | exit 1 |

## `ob validate outputs`

`backend/validators.py:run_validators` writes a Snakefile under
`out/.validation/`, runs each declared validator on each produced file of its
output in `validators.env`, and records one verdict per (file, validator) with
the script's sha256, so editing a script reruns it. The Snakemake log is
`out/.validation/snakemake.log`. Spec: 004 §3.14.
