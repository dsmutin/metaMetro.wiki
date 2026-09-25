# Benchmarks

`metametro benchbuild` builds a benchmark and writes three graphs: CFA, CDBG, and CGT. The default directory is `data/bench/{name}/{assembler}/{properties}/` and is not committed.

Every colouring registered in MetaMetro that can run on that build is applied, including a colouring added after the benchmark was introduced. Evaluation targets stay in `ground_truth/`. A graph that carries `truth_taxon_id`, `expected_action`, or a `truth` colour namespace is rejected.

Strong100 and the other prebuilt ONT and Illumina bundles are not built here.

## In-process

| Name | Contents |
| --- | --- |
| `bubble_strain_2` | Two taxa, one bubble |
| `bubble_error_1` | One taxon, one error bubble |
| `bubble_nested_2` | Outer and inner bubbles |
| `bubble_shared_2` | Shared node, no bubble |
| `bubble_strain_3_n50` | Three strains, 50 bubbles, seed 42 |
| `bubble_reads_2` | Two strains, k=5, read length 12 |
| `mock_bubble`, `mock_chain`, `synthetic_reads_2` | Existing MetaMetro fixtures and the two-genome read simulation |

## Pinned communities

Accession tables and the lognormal read draw (seed 42, sigma 1.5) are the contract. `--contract-only` writes that contract and stops. A full build needs `datasets`, Samovar, and MEGAHIT on `PATH`.

| Name | Former name |
| --- | --- |
| `4domain_family_100` | high100 |
| `4domain_family_100_half` | half100half |
| `4domain_family_100_x10` | high100_enriched |
| `4domain_family_100_half_x10` | half100half_enriched |
| `3domain_genus_75` | low75 |
| `3domain_genus_75_half` | low75half |
| `3domain_genus_75_x10` | low75_enriched |
| `3domain_genus_75_half_x10` | low75half_enriched |
| `bacteria_species_20_heldout` | heldout_genera |
| `bacteria_strain_10` | half_strains |
| `phage_species_5` | five T-phages, 400 reads |
| `phage_species_5_x10` | phage_x10 (4000 reads, not ten species) |
| `roxel` | sfnetworks roxel |
| `spb_ground_transit` | ORGP GTFS |

Scoring types are assembly, assembly binning (contig F1), and profiling (L1, Bray–Curtis, presence F1).
