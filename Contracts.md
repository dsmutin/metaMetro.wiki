# Contracts

A contract fixes what a stage must accept and what it must hand on. The implementation under it is replaceable. Contract versions are independent of the package `VERSION` and are pinned in `metametro.contracts.CONTRACTS`.

| Contract | Version | Responsibility | Entry points |
| --- | --- | --- | --- |
| 1 genome → metagenome | 1.0 | Read simulation | `simulate_metagenome`; external `samovar generate` |
| 2 metagenome → graph | 1.0 | Graph construction | `dbg_from_sequences`, `contigs_to_dbg`, `contig_overlap_graph`, `fastg_to_cfa`, `gfa_to_cfa` |
| 3 graph → CFA | 1.0 | Canonical representation | `formats/cfa` loader, dumper, validator |
| 4 CFA colouring | 1.0 | Colour layers on the CFA: `sample`, `composition`, `kraken2`, `kaiju`, `metax`, `decaying`, and other namespaces | `colour_by_reads`, `colour_cfa`, `paint_namespace`, `colour_by_composition`, `colour_decaying`; from `metametro.contracts` only (not exported from `metametro`): `combine_colors`, `colour_from_kraken2_file`, `colour_from_kaiju_file`, `colour_from_metax_file`, `colour_from_metax_file_weighted` |
| 5 CFA → CDBG | 1.0 | Compaction | `cfa_to_cdbg`, `cdbg_to_cfa` |
| 6 CDBG → CGT | 1.0 | Tensorisation | `cdbg_to_cgt` |
| 7 analysis on CGT | 1.0 | Graph learning | `run_ds` |

Colouring is a CFA operation. Other measurements may be copied onto the CDBG annotation sidecar after compaction. That copy is not part of Contract 5 and does not change topology. CDBG owns compacted topology. CGT owns the dense numeric arrays used at runtime. The sidecar is not a fourth graph format and it is not a CGT matrix. Downstream analysis still sees the CGT API. For downstream tools (#1360), the bench directory is the exchange unit: CDBG (ToCUMG) is the primary graph output (Contract 5), CGT is the primary ML/GNN output (Contracts 6–7), and CFA remains the semantic source of truth. Only non-gold colour layers (and their optional weights, classes, and relations) enter downstream solvers; `gold_namespaces` in `manifest.yaml` live in `ground_truth/` for scoring only.

```text
genome → read → CFA node → CDBG unitig → CGT dense id → analysis result
CFA edge → CDBG link or internal edge id → CGT CSR slot (links only)
```

## 1. Genome → metagenome

Input is a directory of nucleotide FASTA files; the record id is `genome_id` and must be unique.

```text
reads.fastq
metadata.tsv          # read_id, sample_id, library_id, technology, genome_id, ambiguous
ground_truth/read_to_genome.tsv
```

`sample_id` identifies the biological sample; `library_id` and `technology` distinguish sequencing libraries from the same sample (e.g. hybrid ONT + Illumina benches, #1361), and `load_read_metadata` remains backwards compatible with legacy 4-column `metadata.tsv` files. `ambiguous=yes` is required when a read cannot be tied to one genome. The in-process mock slices each read from a single genome, so it never emits an ambiguous read. The external baseline is `samovar generate`, which writes a config and `.generate/generate.sh`; reads appear only after that script runs, because the Snakemake job inside it is what calls InSilicoSeq.

Breaking: dropping `genome_id`, or ground truth that cannot be recovered. Extra metadata columns are not breaking.

## 2. Metagenome → graph

Output is a directed graph whose nodes have `node_id` and a sequence and whose edges have `edge_id`, `source`, `target`. De Bruijn graphs publish `k`. Coverage is optional, and its unit must be stated when present.

| Builder | What it produces |
| --- | --- |
| `dbg_from_sequences` | One node per observed k-mer, one edge per successive pair inside a sequence. Node ids follow sorted k-mer order, so the same reads give the same ids. |
| `contigs_to_dbg` | The same expansion applied to `final.contigs.fa`. |
| `contig_overlap_graph` | One node per contig with the full sequence; an edge only when the `(k-1)` overlap is exact. |
| `fastg_to_cfa` | MEGAHIT's intermediate assembly graph, read from `megahit_toolkit contig2fastg` output. |
| `gfa_to_cfa` | A Flye-style repeat graph (`S` segments and `L` links) with `graph_type: repeat` and the CIGAR overlap. It does not invent `k`. |

The T-phage baseline uses `fastg_to_cfa`. Final contigs are linear: the branches and bubbles have already been resolved away. The intermediate graph still has them. In that FASTG, each contig appears on both strands, a trailing `'` marks the reverse strand and becomes the edge orientation, and adjacent sequences overlap by the assembly `k`. The CFA therefore publishes `k + 1`, so the contract's `(k-1)` overlap is exactly that shared k-mer and compaction does not duplicate a base. Sequences that disagree with their own reverse complement, or edges that fail the overlap, stop the load.

Neither builder reads MEGAHIT's internal succinct graph.

Breaking: losing sequences, connectivity, or unique ids. Swapping the assembler while keeping those is not breaking.

## 3. Graph → CFA

Input is any graph that satisfies Contract 2. Output is the CFA directory described in [Formats](Formats). CFA ids are the semantic ids; a backend id that differs must be stored next to it. The de Bruijn builders use the CFA id as the only id, so they write no extra map.

Breaking: changing what `node_id` means, dropping a sequence, or making topology unrecoverable.

## 4. Colouring

Colouring is an operation on a CFA, not a new graph type. Node ids, edge ids, sequences, and endpoints do not change. Details and the read rule are on [Colouring](Colouring). Gold `taxon` is not a colour of a built graph: a bench build moves it to `ground_truth/` before any colouring runs, and the leakage guard rejects a built CFA that still has a `taxon` namespace.

Breaking: changing colour-set semantics, or a colouring pass that edits topology.

### Colouring policies (split and merge)

Each colouring namespace has a `ColouringPolicy(value_kind, split, merge_parallel, merge_adjacent)` (`metametro.contracts.colouring.namespace_policy`): categorical (`taxon`, `sample`, `kraken2`, `kaiju`, `metax`, `decaying`, `accession`, `edge_average`, `edge_decaying`) and discrete (`composition`, `coverage`, `entropy`) namespaces use `copy` on split and `union` on merge; `WEIGHTED_POLICY` (continuous numeric layers) uses `proportional` on split, `sum` on parallel merge, and `length_weighted_mean` on adjacent merge. Merge rules are pluggable via `register_merge_strategy` / `apply_merge` (built-in strategies cannot be overwritten or removed).

## 5. CFA → CDBG

Input is CFA sequences, topology, and colours when they exist; an uncoloured CFA may give an uncoloured CDBG. `graph_type` may be `de_bruijn`, `repeat`, `lca`, or any other declared type. Output is a ToCUMG stored as CDBG: unitigs, links, colours, and the `cfa_node_id → unitig_id` mapping with path order. Compaction does not change `graph_type` and does not add `k` unless the CFA already had it. The rule and the chain case (6 nodes, 7 edges, 3 unitigs, 4 links) are in [Formats](Formats).

Preserved: nucleotide content under the overlap rule, connectivity as either an internal edge or a link, colours (per node on the mapping, union on the unitig), and provenance through CFA ids. Changed: node count, unitig ids, and how topology is encoded.

Since #1359, `cfa_to_cdbg` carries declared numeric CFA columns into the sidecar under namespace `cfa`, without aggregation, and `cdbg_to_cfa` writes them back. After compaction, `transfer_annotations` may store selected columns on the optional sidecar. `aggregate_annotations` writes a unitig-level row only for an explicit policy. A missing value raises `ContractError` and is not imputed. Optional annotation files do not change schema 1.0 or this contract version.

Breaking: dropping the mapping, sequences, or colours, or changing the compaction rule without a schema bump.

## 6. CDBG → CGT

Input is a CDBG plus optional feature and label arrays. Node arrays follow unitig-id order, edge arrays follow `cdbg.links` order, and the conversion then permutes edges into CSR order. A dict keyed by unitig id or link id also works. `F_v = 0` and `F_e = 0` are valid. Labels are a separate integer layer and are never concatenated into `X_node` or `X_edge`.

`node_annotation` and `edge_annotation` append unitig-level and link-level numeric sidecar columns. An internal-edge layer is not written into `X_edge`. A per-CFA-node layer is not aggregated into `X_node`. The feature registry records each `X` column. A missing registry on an older directory is valid and does not change the arrays. `csc_from_cgt` may derive incoming adjacency. That index is not stored. `resolve_sequence` reads a unitig sequence from the source CDBG.

Construction is one pass over unitigs, links, and feature rows; it does not look up a graph object per assignment.

For models that already start from an external CSR adjacency (VAEGbin layout), `cgt_from_csr` builds a valid CGT directly: there is no compaction step, and colour arrays stay separate from `X_node`/`X_edge` (colours are never copied into `X`).

Breaking: changing dense-id order, CSR meaning, feature order, or dtypes. A different container (Arrow, memmap, torch) is fine if the logical arrays match.

## 7. Analysis on CGT

This implementation trains a minimal graph convolution whose target is the integer genome label per node, with `0` for unclassified or shared. The NumPy model aggregates each node with itself and its outgoing neighbours, then applies a linear classifier with softmax cross-entropy; the seed fixes the initial weights. `backend="pyg"` trains a two-layer `GCNConv` network when PyTorch Geometric is installed.

```text
result[]: dense_id, source_id, cfa_node_ids, predicted_label, probability,
          predicted_class, confidence, model_id, model_version
mapping
metadata: contract, contract_version, backend, model_id, model_version,
          confidence, seed, epochs, num_predictions, graph_id
```

`run_ds` writes `contract: ds_on_cgt` and `contract_version: "1.0"`. `num_predictions` is the number of result rows, which equals the node count. `graph_id` is copied from the CGT `source.graph_id` metadata and is `None` when the CGT has none.

`predicted_class` is the same integer as `predicted_label`. `confidence` is that class probability. The current models return only a softmax distribution, so confidence is not a separate uncertainty estimate and not an accuracy. `run_ds` does not emit edge predictions. `run_ds` copies arrays before training and raises if the input CGT changed. A model that produces embeddings must return a new CGT or a result table, not write into the caller's arrays.

Predictions can also be held as `GraphPrediction` objects (`metametro.formats.cgt.predictions`, exported from `metametro`). They are not features, labels, or colours, and they are never written into the CGT. Fields:

```text
GraphPrediction: dense_id, source_id, cfa_ids, predicted_class, probability,
                 confidence, model_id, model_version, target, csr_slot
```

- `predictions_from_ds(result)` wraps the `run_ds` rows as node predictions (`target="node"`, `csr_slot=None`). `source_id` is the CDBG unitig id, `cfa_ids` are its member CFA node ids, and `predicted_class` is the integer `predicted_label`. It does not take a CGT and does not create edge predictions.
- `edge_prediction(cgt, csr_slot, *, predicted_class, probability, confidence, model_id, model_version, cdbg)` builds one edge prediction (`target="edge"`) for an existing CSR slot. `dense_id` is the CSR source node, `source_id` and the single `cfa_ids` entry are the CFA edge id of that link, and `csr_slot` is the CSR position. The caller supplies the class and the numbers; the CGT arrays are not written.

`probability` and `confidence` must be finite numbers in [0, 1].

The tested property is that the prediction count equals the node count and every prediction still carries its CFA ids. Accuracy on a four-node bubble is not a performance claim.

Breaking: results that cannot be joined back to `dense_id` or a CFA id. A different model is not breaking.

## Colour filter

`filter_colours` is not a stage between formats. It applies to a CFA, a CDBG (ToCUMG), or a CGT and returns a new graph of that same kind. Sequences, topology, features, and labels stay. Colour ids that are not selected are removed. On a CDBG the unitig colour is rebuilt as the union of the remaining member colours, including internal-edge colours. On a CGT the `uint8` mask columns and the optional float32 colour weights for the dropped ids are removed together. Surviving columns follow increasing `color_id`. A requested namespace that has no rows in the colour dictionary raises `ContractError`. If that name is in `GOLD_NAMESPACES` (`taxon`), the message points to `load_bench_gold`. A raw CFA or CDBG that does carry `taxon` is filtered as usual. A CGT has no colour namespace, so it is filtered by `color_ids` only. The input object is not modified. Contract version `filter_colours` is 1.0.

Breaking: a filter that changes topology, feature columns, or which CSR slot a colour column belongs to. Selecting fewer colour ids is the operation itself, not a schema change. Schema versions stay 1.0.

## Edit proposals

An edit proposal is not one of the seven contracts and not a graph format. `apply_edit_proposal` returns a new CDBG when the proposal is valid. The input is not modified. New unitig ids record their parent unitig ids and are not biological names. Schema 1.0 stays 1.0 because `edit_provenance` is optional metadata.

## End-to-end CLI (`metametro` / `run_pipeline`)

`metametro` without a subcommand (and `metametro.baseline.run_pipeline`) runs Contracts 1–7 end-to-end on `--input` (a FASTA genome directory, reads directory, or FASTQ file) or the default two-genome mock, returning JSON with `status` (`"ok"`), `ok` (`true`), `input_path`, `contracts` (`CONTRACTS`), `stages` (`reads`, `cfa_nodes`, `cfa_edges`, `cfa_colors`, `cdbg_unitigs`, `cdbg_links`, `cgt_nodes`, `cgt_edges`, `ds_predictions`), and `ds_backend` (`"numpy"`).

## Breaking-change rule

Optional metadata, optional features, new annotation namespaces, and new backends that honour the same contract version are additions.

A breaking change moves that contract's schema to `2.0` and ships a conversion. The package `VERSION` moves on its own rules (feature → minor, fix → patch, release → major) and does not substitute for `schema_version`.

