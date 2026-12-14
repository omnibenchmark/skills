# Lineage labels, joins and `gather` (api ≥ 0.7.0; 0.8.0 changes)

Three mechanisms, three different questions:

| Question | Mechanism |
|---|---|
| *Which lineages should this module run on?* | `provides` / `requires` (§3.9) |
| *Which machines can run it?* | `requires_capabilities` (§3.10) |
| *How does one node see many upstream nodes at once?* | joins and `gather` (§3.12) |

Specs: `docs/design/004-yaml-specification.md` §3.9–3.12 (the YAML surface),
`008-filtering.md` (gating rationale and diagnostics), `010-gather.md` (the
gather model; §3.2.1, §3.5 for the 0.8.0 changes), `007-output-layout.md`
§3.1.6 (gather directories), all in `omnibenchmark/omnibenchmark`.

## Lineage labels

A **stage** declares label names; its **modules** bind values; **downstream
modules** gate on them.

```yaml
stages:
  - id: DATA
    provides: [dataset_size, species]
    modules:
      - id: small_human
        provides: {dataset_size: sm, species: human}
      - id: big_mouse
        provides: {dataset_size: lg, species: mouse}
    outputs: [{id: rawdata_h5ad, path: data.h5ad}]

  - id: METHODS
    inputs: [rawdata_h5ad]
    modules:
      - id: cheap
        requires: {dataset_size: sm}        # only on small lineages
      - id: mouse_only
        requires: {species: mouse}
```

Value resolution, most specific first: the module's `provides` binding,
otherwise **the module id**. That default is the zero-config "label = module
identity" pattern — a data stage where each module *is* a dataset needs no
bindings at all, only the stage-level `provides:` list.

Matching is exact string equality and multiple keys are AND-ed. Non-matching
paths are pruned at DAG-construction time, and the run reports what it pruned
(an empty-stage warning, plus a one-line summary of combinations pruned by
`requires` / `exclude` / capability).

### Rules, all enforced at parse time

- **One owner per label.** Two stages declaring the same label is an error: the
  value would depend on where in the lineage you stand.
- **A label may not be named after a stage.** A gather binds a label named
  after its `group_by` stage, so the two namespaces are kept disjoint.
- **`name` and `dataset` are reserved.** The runtime populates them on every
  node — `dataset` = root identity, inherited; `name` = the current module's
  own id, never inherited.
- **A module may only bind labels its stage declares.** An unknown key is an
  error, not a silent fall-through to the module-id default.
- **No `requires` on an initial stage** (no `inputs:` ⇒ no upstream lineage),
  and none on a gather module.

### `requires` vs `exclude`

Both prune. Use `requires` when the axis belongs to **one stage** and you can
name it (`dataset_size`, `species`, `collection`): the intent is written down
once and reads as a scientific statement. Use `exclude` for a **pairwise
incompatibility between two module ids** that no single stage owns — it is
symmetric, transitive across non-adjacent stages, and OR-ed over the list. An
`exclude` entry that is not a module id is silently ignored, so a typo there
prunes nothing and says nothing; a mistyped `requires` value prunes everything
and warns.

Conventional label vocabularies (suggestions, not enforced): `dataset_size`
with `xs|sm|md|lg|xl`; `species: human|mouse`; `treatment: ctrl|drug`.

## Capability gating

```yaml
      - id: pc_rcppml_gpu
        requires_capabilities: [gpu]
```

```bash
ob run benchmark.yaml --with-capability gpu
```

A module is pruned unless every listed capability is declared at run time.
Capabilities describe the **host**, not the data: they do not propagate
downstream and cannot be gated on with `requires`. `ob run -m <module>`
bypasses the gate. Splitting a GPU arm into its own module id (rather than a
parameter) is what lets the same plan run on GPU-less machines — that is the
pattern in the public `omni-scrna/split-stages-plan` plan variants.

There is no negative form (`!gpu`); express "CPU arm" as a separate module.

## Joins: divergent branches meeting again

A stage whose declared inputs come from branches where neither producer is
upstream of the other resolves to **one node with several parents**, one per
compatible combination.

```yaml
  - id: COMPARE
    inputs:
      - method_a_result          # branch A
      - method_b_result          # branch B
```

- Branches pair only when their lineages agree at every stage they share, so a
  join never crosses datasets.
- The join's labels are the **union** over its parents; a downstream
  `requires:` may name a label from any branch.
- Its output directory extends its **deepest** input's and carries a digest of
  the parent set, so two joins sharing a branch cannot collide.
- Below api 0.7.0 the same plan is **rejected at validation time** — the older
  resolver linearises each stage onto one lineage and a branch would silently
  fall out.

No keyword: declaring the inputs is the whole thing.

## Shared output ids

Two stages may declare the same output `id`. That is a contract: for any
consumer of that id, the files are interchangeable.

- Producers **on parallel branches** are alternatives — the consumer expands
  once per producer.
- A producer **downstream of another** shadows it; the upstream file is still
  written, consumers bind to the nearer producer.
- A `gather` ignores shadowing and collects every producer.

Duplicate output ids across stages are therefore *not* a validation error;
duplicate stage ids are (and duplicate module ids should be, but are not
caught — `plan-reference.md`).

## `gather`

```yaml
  - id: SUMMARY
    inputs: [rawdata_h5ad]              # optional, grouped gather only (0.8.0)
    gather:
      group_by: DATA                    # stage id; one gather per DATA node
      from: [clusters_tsv]              # output id(s); every producer is a member
    modules:
      - id: summarizer
        repository: {url: "...", commit: "..."}
    outputs:
      - id: summary_tsv
        path: summary.tsv
```

The mapping is short for the list form `[{from: clusters_tsv, group_by:
DATA}]`, which stays valid. All entries on a stage share one `group_by` and one
`path`; "no `group_by`" counts as one value.

**Grouping (api ≥ 0.8.0) is by node.** `group_by: S` gives one gather per
ancestor **node** of S — module *and* parameters — and the gather is that
node's child: it keeps S's lineage and labels, binds `{S}` to the S module id,
and its directory nests under the S node's. Below 0.8.0 grouping was by
ancestor **module** id and the gather cut the chain (rooted at
`<STAGE>/<group>/…`, one label left). At 0.9.0 `group_by: [S, T]` keys by the
node of the shallowest listed stage plus module and parameters at the others
(010 §3.2.2); in a 0.8.0 plan a list is a `requires-api-version` error.

**Omit `group_by`** for the global form: every producer in one node at the top
of `out/`. That is what a `metric_collector` was; collectors are rejected from
0.8.0.

**Own inputs.** A grouped gather has one lineage, so from 0.8.0 it may declare
`inputs:`, resolved from the group node or its ancestors and passed as ordinary
`--<id> <path>` flags. A global gather may not (`… declares `inputs:` on a
global gather …`).

**Rules:** `from` must name a produced id (a typo gets a suggestion); with
several `from` ids, only nodes producing **all** of them are members (ob warns
with the count); `requires` on a gather module is rejected — move it to the
producers, where it decides which members are collected; `group_by` may not
name a stage called `name` or `dataset`.

**Membership is computed after pruning**, in this order:

```
exclude → requires → capability gates → gather membership → group_by partition
```

An empty group produces a warning and no node. An `exclude` pairing the gather
module with a member's lineage drops that member only. With `ob run -k`, failed
members are left out and listed under `failed` in the manifest (design 014).

### What the gather module is invoked with (api ≥ 0.8.0)

One manifest path instead of member paths (verified on a dry run):

```
./<entrypoint> --output_dir <dir> --name summarizer \
    --output summary_tsv=/abs/…/summary.tsv \
    --from-files /abs/<node dir>/lineage.json \
    --rawdata_h5ad /abs/…/data.h5ad \
    [param flags]
```

The manifest is `lineage.json` version 2: `members[]`, each with `node_id`,
`commit`, `dir`, `files` (`{output_id: abs path}`) and `lineage` (root first:
`{node_id, stage, module, params, parameters}`; the member itself is the last
entry). Look entries up by stage, not position; member order carries no
meaning. A gather module runs from its own checkout, and gathers are timed
(`ob collect performance` has rows for them).

Below 0.8.0 the module instead got `--<id> p1 p2 …` (one `nargs='+'` flag per
entry) and could read `lineage.json` from `--output_dir`.

### Where it lands (007 §3.1.6)

```
out/<S node dir>/<stage>.<module>[.<hash>][-<digest>]/   # group_by: S
out/<stage>.<module>[.<hash>][-<digest>]/                # global
out/<S node dir>/<path>/        out/<path>/              # with `path:`
```

`-<digest>` is the member-set digest of a gather with more than one member, so
a pruned run (`--filter`, capabilities) gets its own directory. A `path:` has
no digest: a pruned run overwrites it. `path:` may not reuse another node's
directory, be absolute, use `.`/`..`, start with a reserved name (`by-params`,
dot-dirs) or read as a node segment. Downstream stages chain off a gather
normally (scatter after gather).

## Choosing between them

- Every arm needs its own score → an ordinary stage, `inputs:`.
- One node needs *all* arms of an upstream stage at once (a ranking, a summary
  table, a report) → `gather`, grouped by whatever the summary is "per"
  (usually the dataset stage).
- One node needs *one* result from each of two branches → a join: just declare
  both inputs.
- An arm should only run on part of the grid → `requires` (or `exclude`).
- An arm needs hardware not every machine has → `requires_capabilities`.
