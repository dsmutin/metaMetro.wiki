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

## Coverage

Each stop in this feed belongs to one mode, so a count of modes would be 1 on every node. Node coverage is the mean number of routes over bus, trolley, and tram, and a mode with no route counts as 0. Edge coverage is the mean of the two stops. That number is not a passenger count; the feed does not publish one. The rule is recorded on the CFA as `coverage_rule: mean_route_count_over_bus_trolley_tram`.

## Colours

Two namespaces, applied with `replace`:

| Namespace | Values |
| --- | --- |
| `transport_type` | `bus`, `trolley`, `tram` |
| `route` | `bus:193`, and the route id as well when that short name is shared |

A stop or a hop carries every colour that applies to it. A hop used only by one tram does not pick up the trolley colour of a stop it touches.

The mandatory tests for this builder use four stops and three modes, check the `k - 1` overlap, the coverage arithmetic, the colour sets, determinism, and that an unknown stop or an unknown mode fails before a graph is built.
