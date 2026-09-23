# Contracts

A contract fixes what a stage must accept and what it must hand on. The implementation under it is replaceable. Contract versions are independent of the package `VERSION` and are pinned in `metametro.contracts.CONTRACTS`.

| Contract | Version | Responsibility | Entry points |
| --- | --- | --- | --- |
| 1 genome → metagenome | 1.0 | Read simulation | `simulate_metagenome`; external `samovar generate` |
| 2 metagenome → graph | 1.0 | Graph construction | `dbg_from_sequences`, `contigs_to_dbg`, `contig_overlap_graph`, `fastg_to_cfa` |
| 3 graph → CFA | 1.0 | Canonical representation | `formats/cfa` loader, dumper, validator |
| 4 CFA colouring | 1.0 | Sample annotation | `colour_by_reads`, `colour_cfa`, `combine_colors` |
| 5 CFA → CDBG | 1.0 | Compaction | `cfa_to_cdbg`, `cdbg_to_cfa` |
| 6 CDBG → CGT | 1.0 | Tensorisation | `cdbg_to_cgt` |
| 7 analysis on CGT | 1.0 | Graph learning | `run_ds` |

Annotation belongs to CFA. Compacted topology belongs to CDBG. Numeric arrays belong to CGT. Downstream analysis sees only the CGT API.

```text
genome → read → CFA node → CDBG unitig → CGT dense id → analysis result
```

## 1. Genome → metagenome

Input is a directory of nucleotide FASTA files; the record id is `genome_id` and must be unique.

```text
reads.fastq
metadata.tsv          # read_id, sample_id, genome_id, ambiguous
ground_truth/read_to_genome.tsv
```

`ambiguous=yes` is required when a read cannot be tied to one genome. The in-process mock slices each read from a single genome, so it never emits an ambiguous read. The external baseline is `samovar generate`, which writes a config and `.generate/generate.sh`; reads appear only after that script runs, because the Snakemake job inside it is what calls InSilicoSeq.

Breaking: dropping `genome_id`, or ground truth that cannot be recovered. Extra metadata columns are not breaking.

## 2. Metagenome → graph

Output is a directed graph whose nodes have `node_id` and a sequence and whose edges have `edge_id`, `source`, `target`. De Bruijn graphs publish `k`. Coverage is optional, and its unit must be stated when present.

| Builder | What it produces |
| --- | --- |
| `dbg_from_sequences` | One node per observed k-mer, one edge per successive pair inside a sequence. Node ids follow sorted k-mer order, so the same reads give the same ids. |
| `contigs_to_dbg` | The same expansion applied to `final.contigs.fa`. |
| `contig_overlap_graph` | One node per contig with the full sequence; an edge only when the `(k-1)` overlap is exact. |
| `fastg_to_cfa` | MEGAHIT's intermediate assembly graph, read from `megahit_toolkit contig2fastg` output. |

The T-phage baseline uses `fastg_to_cfa`. Final contigs are linear: the branches and bubbles have already been resolved away. The intermediate graph still has them. In that FASTG, each contig appears on both strands, a trailing `'` marks the reverse strand and becomes the edge orientation, and adjacent sequences overlap by the assembly `k`. The CFA therefore publishes `k + 1`, so the contract's `(k-1)` overlap is exactly that shared k-mer and compaction does not duplicate a base. Sequences that disagree with their own reverse complement, or edges that fail the overlap, stop the load.

Neither builder reads MEGAHIT's internal succinct graph.

Breaking: losing sequences, connectivity, or unique ids. Swapping the assembler while keeping those is not breaking.

## 3. Graph → CFA

Input is any graph that satisfies Contract 2. Output is the CFA directory described in [Formats](Formats). CFA ids are the semantic ids; a backend id that differs must be stored next to it. The de Bruijn builders use the CFA id as the only id, so they write no extra map.

Breaking: changing what `node_id` means, dropping a sequence, or making topology unrecoverable.

## 4. Colouring

Colouring is an operation on a CFA, not a new graph type. Node ids, edge ids, sequences, and endpoints do not change. Details and the read rule are on [Colouring](Colouring).

Breaking: changing colour-set semantics, or a colouring pass that edits topology.

## 5. CFA → CDBG

Input is CFA sequences, topology, and colours when they exist; an uncoloured CFA may give an uncoloured CDBG. `graph_type` may be `de_bruijn`, `repeat`, `lca`, or any other declared type. Output is a ToCUMG stored as CDBG: unitigs, links, colours, and the `cfa_node_id → unitig_id` mapping with path order. Compaction does not change `graph_type` and does not add `k` unless the CFA already had it. The rule and the chain case (6 nodes, 7 edges, 3 unitigs, 4 links) are in [Formats](Formats).

Preserved: nucleotide content under the overlap rule, connectivity as either an internal edge or a link, colours (per node on the mapping, union on the unitig), and provenance through CFA ids. Changed: node count, unitig ids, and how topology is encoded.

Breaking: dropping the mapping, sequences, or colours, or changing the compaction rule without a schema bump.

## 6. CDBG → CGT

Input is a CDBG plus optional feature and label arrays. Node arrays follow unitig-id order, edge arrays follow `cdbg.links` order, and the conversion then permutes edges into CSR order. A dict keyed by unitig id or link id also works. `F_v = 0` and `F_e = 0` are valid. Labels are a separate integer layer and are never concatenated into `X_node`.

Construction is one pass over unitigs, links, and feature rows; it does not look up a graph object per assignment.

Breaking: changing dense-id order, CSR meaning, feature order, or dtypes. A different container (Arrow, memmap, torch) is fine if the logical arrays match.

## 7. Analysis on CGT

This implementation trains a minimal graph convolution whose target is the integer genome label per node, with `0` for unclassified or shared. The NumPy model aggregates each node with itself and its outgoing neighbours, then applies a linear classifier with softmax cross-entropy; the seed fixes the initial weights. `backend="pyg"` trains a two-layer `GCNConv` network when PyTorch Geometric is installed.

```text
result[]: dense_id, source_id, cfa_node_ids, predicted_label, probability
mapping
metadata: contract, backend, seed, epochs
```

`run_ds` copies arrays before training and raises if the input CGT changed. A model that produces embeddings must return a new CGT or a result table, not write into the caller's arrays.

The tested property is that the prediction count equals the node count and every prediction still carries its CFA ids. Accuracy on a four-node bubble is not a performance claim.

Breaking: results that cannot be joined back to `dense_id` or a CFA id. A different model is not breaking.

## Breaking-change rule

Optional metadata, optional features, new annotation namespaces, and new backends that honour the same contract version are additions.

A breaking change moves that contract's schema to `2.0` and ships a conversion. The package `VERSION` moves on its own rules (feature → minor, fix → patch, release → major) and does not substitute for `schema_version`.
