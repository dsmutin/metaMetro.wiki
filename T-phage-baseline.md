# T-phage baseline

The external run of all seven contracts on five RefSeq T-phages. It is not part of pytest: it needs the genomes, Samovar, and MEGAHIT.

```bash
PYTHONPATH=src python3 scripts/phage_baseline.py \
  --genomes data/raw/genomes \
  --work data/work/phage_x10 \
  --k 21 --total-reads 4000 --epochs 20 \
  --samovar /path/to/samovar \
  --megahit /path/to/megahit
```

Recorded on 2026-09-22. MEGAHIT was 1.2.9 from the Samovar cache. The full command and the summary JSON are in [docs/baseline-run.md](https://github.com/dsmutin/MetaMetro/blob/main/docs/baseline-run.md) and `data/work/phage_x10/summary.json`.

## Reads

`samovar generate` writes `.generate/generate.sh`. The Snakemake job in that script is what calls InSilicoSeq. `total_reads` 4000 is the pair budget; InSilicoSeq logged `Generating 16000 reads` because its count file counts mates. The metadata table has 16,000 rows and 0 ambiguous reads: 3,200 per genome (T1, T3, T4, T5, T7), split 8,000 / 8,000 across `sample_1` and `sample_2`. Abundances are equal because no abundance table was passed.

An earlier run with `total_reads` 400 produced 1,600 mates. Its `final.contigs.fa` compacted to 41 unitigs and 0 links between contigs, which is why the graph below is not taken from the final contigs.

## The graph

MEGAHIT at k=21, min count 2, 4 threads, `--keep-tmp-files` reported the final file as:

```text
434 contigs, total 292995 bp, min 200 bp, max 15945 bp, avg 675 bp, N50 861 bp
```

The CFA is built from `intermediate_contigs/k21.contigs.fa` through `megahit_toolkit contig2fastg 21`. That FASTG still has the branches the final contigs have lost.

| Object | Count |
| --- | --- |
| CFA nodes (one per contig, forward sequence) | 983 |
| CFA edges (both directions) | 1270 |
| Same-strand branch nodes | 226 |
| Same-strand join nodes | 226 |
| Bubble sources (two same-strand paths meet within 4 edges) | 191 |
| Coloured nodes / edges | 934 / 1144 |

A linear contig stored on both strands looks like a branch if both directions are counted. A branch here means two edges that leave on the same strand; a join means two that arrive on the same strand. A bubble is a branch whose paths meet again. Two edges into the same node, with no further meeting, are not a bubble.

FASTG neighbours overlap by the assembly k-mer (21), so the CFA publishes `k = 22` and compaction checks that same overlap. Each adjacency is stored twice, once in each direction. Those reciprocal links keep 18 simple `++` chains from compacting. The rest of the intermediate graph is already branched, so the CDBG has 983 unitigs and 1270 links.

## Labels and the two GCNs

A node label is the genome that contains a strict majority of that node's 21-mers, on either strand of the derived genome. Otherwise the label is 0. A unitig keeps the label only when every member agrees.

| Label | Meaning | Unitigs |
| --- | --- | --- |
| 0 | unclassified or mixed | 80 |
| 1 | T1 | 18 |
| 2 | T3 | 156 |
| 3 | T4 | 389 |
| 4 | T5 | 177 |
| 5 | T7 | 163 |

The NumPy GCN and the PyTorch Geometric GCN (`torch-geometric` 2.8.0) each returned 983 predictions, one per dense id. That checks that every unitig is still addressable. It is not a classification accuracy.

T4's RefSeq record has three IUPAC bases (M, S, R). The derived `data/raw/genomes/T4.fna` replaces them with N and says so in the download manifest. The NCBI file is left unchanged. Labels use the derived genomes.
