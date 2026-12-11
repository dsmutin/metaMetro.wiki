# Examples

Every directory under [`examples/`](https://github.com/dsmutin/MetaMetro/tree/main/examples) is runnable from a repository checkout inside the `metametro` conda environment.

| Directory | Command | Requirements | What it shows |
| --- | --- | --- | --- |
| `examples/toy` | `python examples/toy/run.py` | `metametro` env only | Minimal end-to-end check on the current baseline implementation |
| `examples/mock_pipeline` | `python examples/mock_pipeline/run.py` | `metametro` env only | Runs the NumPy Contract 7 model (`run_ds`) on `mock_cgt()` and writes `data/result.json` |
| `examples/cdbg_annotation` | `python examples/cdbg_annotation/run.py` | `metametro` env only | Stores measurements in a CDBG annotation sidecar and copies selected columns into a CGT |
| `examples/cgt_ml` | `python examples/cgt_ml/run.py` | `metametro` env only | Keeps features, labels, and colours separate in CGT, wraps `run_ds` predictions, resolves unitig sequences, derives CSC |
| `examples/edit_proposal` | `python examples/edit_proposal/run.py` | `metametro` env only | Splits a chain unitig at a CFA member boundary without modifying the input CDBG |
| `examples/graph_states` | `python examples/graph_states/build.py --cfa <cfa_dir> --out <out_dir> --node-namespace <ns> --edge-namespaces <ns1,ns2>` | `metametro` env (`matplotlib-base`) | Compacts a CFA into a ToCUMG (CDBG) and CGT with geographic features and renders the three-state figure |
| `examples/roxel` | `python examples/roxel/build_cfa.py` (raw CFA) or `metametro benchbuild roxel` (benchmark) | `Rscript` with `sf`, `tidygraph`, `sfnetworks` | Builds a directed street-network CFA from the `sf`, `tidygraph`, `sfnetworks` Roxel graph; as a benchmark, `type`/`name` evaluation targets live in `ground_truth/` (`load_bench_gold`), not in graph colours |
| `examples/spb_transit` | `python examples/spb_transit/build_cfa.py --gtfs <feed.zip> --out <dir>` / `plot_colouring.py` (raw CFA) or `metametro benchbuild spb_ground_transit --gtfs <feed.zip>` (benchmark) | Local ORGP GTFS `feed.zip` | Builds a Saint Petersburg ground-transit CFA; as a benchmark, `transport_type`/`route` evaluation targets live in `ground_truth/` (`load_bench_gold`), not in graph colours |
