# ONT + metaFlye repeat graph run

Recorded run from `docs/repeat-graph-run.md` using Samovar ONT reads (NanoSim via CAMISIM) and Flye `2.9.6-b1802` (`--nano-raw --meta`).

## Command

`samovar` has no `ont` subcommand; ONT reads are generated with `--reads_generator ont`, and `flye` is invoked directly (with the Flye environment `bin` directory on `PATH` so `flye-minimap2` is found):

```bash
samovar generate --reads_generator ont --total_reads 400 --seed 1 --host_fraction 0 ...
flye --nano-raw data/work/ont_repeat_cov/generate/initial/1_full_R1.fastq \
     --meta --out-dir data/work/ont_repeat_cov/flye
```

Inputs: `data/raw/genomes` (T1, T3, T4, T5, T7), seed 1, one sample, `host_fraction` 0.

## Recorded counts

- **Low-coverage check (`--total_reads 20`)**: 18 reads (78,821 bp); Flye stopped with mean edge coverage 0 and an empty `20-repeat/graph_before_rr.gfa` (rejected by `gfa_to_cfa`).
- **Recorded pass (`--total_reads 400`)**: 408 reads, 1,678,235 bp (lengths 241–12,474 bp; `1_full_R2.fastq` empty).
- **Flye assembly**: 168,368 bp, 7 fragments, N50 31,487, largest fragment 38,756, mean coverage 8.
- **Intermediate repeat graph (`20-repeat/graph_before_rr.gfa`)**: **7 segments** and **2 links** (`++`, CIGAR `0M`, both leaving `edge_8`: `edge_8 → edge_9`, `edge_8 → edge_10`).
- **CFA / CDBG**: `gfa_to_cfa` stores `graph_type: repeat` without `k`. Compaction uses `chain` (overlap 0), and because `edge_8` has out-degree 2 nothing merges: **7 unitigs** and **2 links**. `cdbg_to_cfa` restores the segment sequences with no `k`.
