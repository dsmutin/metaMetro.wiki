# Transit graph

`metametro.transit_cfa` builds a de Bruijn CFA from a stop graph. It is the same Contract 3 format as an assembly graph: nodes, sequences, oriented edges, coverage, and colours. The sequences are not DNA from a sequencer. They are filled from one base-4 counter tape so that every edge overlaps by `k - 1`, which is the overlap the compactor checks.

`examples/spb_transit/build_cfa.py` reads the public ORGP GTFS feed for Saint Petersburg ground transit:

```bash
python examples/spb_transit/build_cfa.py \
  --gtfs /path/to/feed.zip \
  --out data/work/spb_ground_transit/cfa
```

The feed is https://transport.orgp.spb.ru/Portal/transport/internalapi/gtfs/feed.zip. The script validates the CFA, checks every forward overlap, and compacts it once. A mismatch exits non-zero and writes nothing.

## What a node and an edge are

A node is a stop that appears in at least one trip. A directed edge is an ordered pair of stops that follow each other on a trip. Routes whose `transport_type` is not `bus`, `trolley`, or `tram` are skipped and counted on stderr. A trip that names a route id absent from `routes.txt` is an error.

Each node sequence has length `2 * (k - 1)` (40 bases at the default `k = 21`). Junctions that an edge forces to be equal share one block of the counter tape, so the source suffix equals the target prefix. The sequence is longer than `k` because a transit graph does not have the one-base shift that length-`k` de Bruijn nodes would need between a node's own prefix and suffix.

The same stops and trips always produce the same sequences: the tape is a counter, not a hash.

## Merging stops

A GTFS feed gives each mode, and often each side of a street, its own stop id. Before the graph is built, `examples/spb_transit/build_cfa.py` merges stop ids that have the same name and stand at most 60 m apart (`metametro.transit_stops.cluster_stops`). Names are compared case-insensitively with whitespace collapsed; different names are never merged, however close they are. The link is transitive. The merged stop keeps the smallest member id, and its longitude and latitude are the mean of the members. Consecutive visits of a trip that fall into one merged stop become one visit. The CFA node table stores `longitude` and `latitude` for every stop. 60 m is where the nearest cross-mode distance for one name in the Saint Petersburg feed stops falling; the CFA metadata records it under `source` as `same_stop_metres`, next to `feed_stops` and `physical_stops`.

## Coverage

The feed does not publish passenger counts, so coverage is a simulated passenger flow. Each route draws one intensity from a normal distribution whose mean `x` is the number of distinct stops on that route and whose standard deviation is `sqrt(x)`. A negative draw is set to 0. The intensity is added to every stop the route serves, so node coverage is the sum of the intensities of its routes. Edge coverage is the mean of the two endpoint node coverages. `passenger_seed` (default 0) fixes the draws, so the same feed and seed give the same coverage. The CFA records the rule as `coverage_rule: simulated_passenger_normal`, together with `passenger_seed`, `passenger_x: distinct_stops_on_route`, and `passenger_distribution`.

## Colours

Two namespaces, applied with `replace`:

| Namespace | Values |
| --- | --- |
| `transport_type` | `bus`, `trolley`, `tram` |
| `route` | `bus:193`, and the route id as well when that short name is shared |

A stop or a hop carries every colour that applies to it. A hop used only by one tram does not pick up the trolley colour of a stop it touches.

The mandatory tests for this builder use four stops and three modes, check the `k - 1` overlap, the coverage arithmetic, the colour sets, determinism, and that an unknown stop or an unknown mode fails before a graph is built.
