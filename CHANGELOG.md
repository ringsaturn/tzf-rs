# Changelog

## v2.3.1 (2026-12-11)

### Data

Bumped tzf-dist to `0.0.2026-f-fix1`: the same upstream release
([timezone-boundary-builder 2026f](https://github.com/evansiroky/timezone-boundary-builder/releases/tag/2026f))
built with a corrected pipeline. `data_version()` still returns `"2026f"`.
No API change.

- `0.0.2026-f` left 63 regions in the lite data and 49 in the full data
  inside no polygon (308,604 m² and 276,281 m² in total; the largest is
  149,547 m² at 7.5°W 69.35°S). There `get_tz_name` returned `""` and
  `get_tz_names` an empty list. The new build has no such region.
- Borders that three or more polygons follow, such as the border of
  `Asia/Urumqi`, are simplified and stored once. The lite data goes from
  1,131,787 to 966,460 points and `lite.tzb` from 4,103,666 to 3,539,705
  bytes; `full.tzb` goes from 15,409,489 to 14,174,065 bytes.
- On 2,000,000 points drawn uniformly on the sphere, lookups return the
  same zone with both builds, for the lite and the full data (measured with
  the Go library on the same files).
- The lite `DefaultFinder::to_geojson()` output is 19.7 MB with this data
  (23.0 MB with `0.0.2026-f`).

### GeoJSON export

- Exported coordinates are now the stored 1e-5° grid values divided in `f64`,
  instead of being narrowed through `f32` first. Almost every exported vertex
  changes, by up to ~0.56 m on the bundled lite data, and exported borders now
  match the ones `get_tz_names` tests against. Lookup results are unchanged.
- The lite `DefaultFinder::to_geojson()` output shrinks from 44.2 MB to
  23.0 MB. (#222, thanks @guslipkin)

## v2.3.0 (2026-11-02)

### New API

- `DefaultFinder::get_tz_index(lng, lat) -> Option<usize>`: the position in
  `timezonenames()` of the timezone `get_tz_name` would return, or `None`
  when no timezone covers the point. Batch callers can resolve names once
  and index them per point instead of handling a string per lookup.
  `get_tz_name` is now built on it; its results are unchanged.

### DefaultFinder fuzzy-index lookup

No format change; results are identical (checked against probing every zoom
on `lite.tzb` and `full.tzb`, including tile corners/centres at every zoom,
NaN and out-of-range input).

- The FUZZY tiles are flattened at load into a tile grid: a root grid at
  zoom ≤ 8 plus 4×4 child blocks (two zoom levels each), with identical
  blocks deduplicated and nodes stored as `u16`. A lookup is one root read
  plus at most a few block reads, instead of a hash probe per zoom. This
  replaces the v2.2.0 1° zoom-range table.

Criterion, Apple M-series, bundled data: all-cities sweep −16%, edge cities
−10%, `DefaultFinder::new` +0.9% (within noise).

## v2.2.0 (2026-11-01)

### DefaultFinder fuzzy-index lookup

No format or API change; results are identical (the gated lookup is checked
against probing every zoom on `lite.tzb` and `full.tzb`, ~450k points each
including the polar caps, 1° cell edges and the ±85.0511° Mercator limit).

- The FUZZY tile map now uses FxHash (`rustc-hash`) instead of SipHash. The
  map is read-only after load, so HashDoS resistance buys nothing there.
- A 360×180 table built at load records, per 1° cell, the coarsest and finest
  zoom of any tile touching the cell. A lookup probes only that zoom range
  (and skips the map entirely for cells with no tiles) instead of every zoom
  from `agg_zoom` to `idx_zoom`. The table is ~130 KB.

Criterion, Apple M-series, bundled data: all-cities sweep 24.8 → ~17.9 ms
(−28%), edge cities 452 → ~360 ns/point (−20%), `DefaultFinder::new`
11.6 → 12.1 ms (+4%).

New dependency: `rustc-hash = "2"`.

## v2.1.4 (2026-11-01)

Bumped tzf-dist to `0.0.2026-f` (upstream
[timezone-boundary-builder 2026f](https://github.com/evansiroky/timezone-boundary-builder/releases/tag/2026f):
latest OSM data, since-1970 / since-now zone sets recalculated against the
current tz database). `data_version()` now returns `"2026f"`. No API change.

## v2.1.3 (2026-10-11)

Bumped tzf-dist to `0.0.2026-e` (upstream
[timezone-boundary-builder 2026e](https://github.com/evansiroky/timezone-boundary-builder/releases/tag/2026e):
latest OSM data, Chilean territorial waters only for `Pacific/Easter`,
since-1970 / since-now zone sets recalculated against the current tz
database). `data_version()` now returns `"2026e"`. No API change.

## v2.1.2 (2026-09-15)

Bumped tzf-dist to `0.0.2026-d`.

## v2.1.1 (2026-09-14)

Same content as v2.1.0. The v2.1.0 tag was cut on the branch commit before
the PR merge landed on `main`; v2.1.1 is the same tree tagged on `main`.
Prefer `2.1.1` in new pins.

## v2.1.0 (2026-09-14)

### EmbeddedFinder query path

No format or API change; results are byte-identical (parity swept over the
world cities, edge cities and a 0.25° global grid, ~2.25M points, on both
`lite.tzb` and `full.tzb`).

- Group point-count validation moved from every `group_at` to open
  (`validate_groups`): the query walk no longer re-reads a group's whole
  chunk run before deciding whether the group is even ray-relevant.
- `scan_group` reads each CHUNKDIR record once (lookahead) instead of three
  times, and skips 16-chunk blocks by a union bbox built during the
  open-time chunk validation pass.
- `StreamCursor` slices the chunk range once and inlines the one- and
  two-byte varint paths (98% of stored deltas); malformed-varint detection
  is unchanged.
- Integer pre-filter before `raycast_seg`: segments strictly above/below the
  query latitude or entirely left of the query longitude are skipped.
- FUZZY probes only the zoom levels that carry keys, each within its own
  key range, instead of every zoom in `agg_zoom..=idx_zoom` over the whole
  array (the 2026c preindex has keys at zooms 5–10 only, so a miss did 11
  full binary searches).
- Endpoint-parity skip: a ray-relevant group or chunk whose bbox lies
  strictly right of the query point is not decoded. Every crossing of such
  a polyline with the ray is counted and none of its segments can contain
  the point, so its parity contribution is decided by its two endpoints
  (GROUPDIR `first`/`last` for a group; the chunk's first point and the
  next chunk's first point for a chunk). Only chunks whose bbox straddles
  the query longitude are decoded — typically one or two per ring. Edge
  cities on 64-point-chunk artifacts: full mean 1,000 → 448 ns, p99 3,540
  → 1,222; lite 833 → 470, p99 2,430 → 1,056.
- Per-group chunk latitude stripes, built at open from the CHUNKDIR bboxes
  (about one stripe per four chunks): the query walk visits only the chunks
  whose latitude range covers the query instead of every chunk in a
  ray-relevant group. Costs ~1 ms open time and a few hundred KB of heap on
  full, well under that on lite. `EmbeddedFinder` therefore no longer holds
  "~1 KB of state": the open-time index is ~100 KB on lite.

### Data

- tzf-dist pinned to `0.0.2026-c-tzb2`: the same 2026c boundaries encoded
  at 64-point chunks (`topo2embed -chunk 64`, +5% lite / +11% full file
  size). The `.tzb` format is unchanged (1.1); either reader opens either
  data release.

Measured on Apple M3 Max, edge-city set (`benches/edges.json`), mean per
query: lite in place 4.37 → 2.04 µs, full in place 6.48 → 2.74 µs. With
artifacts re-encoded at 64-point chunks (`topo2embed -chunk 64`, +5% lite /
+11% full file size) the same reader reaches 1.15 µs and 1.65 µs.

## v2.0.0 (2026-09-11)

tzf-rs v2 is protobuf-free. The data source is the TZF embedded binary format
(`.tzb`) shipped by
[tzf-dist](https://github.com/ringsaturn/tzf-dist); the protobuf artifacts of
the v1 line are no longer published, so staying on v1 means staying on its
last data release.

MSRV: Rust 1.88 (edition 2024 plus let-chains), declared as `rust-version` in
`Cargo.toml`.

### Public surface

Two finder types, mirroring the Go `tzf/v2` design:

- `DefaultFinder` — the recommended finder. Loads a `.tzb` by expanding its
  geometry into geometry-rs polygons (`new()`, `new_full()`, `from_tzb`).
  `get_tz_name` answers from the FUZZY preindex tiles first and falls back
  to exact point-in-polygon; `get_tz_names` stays polygon-exact.
- `EmbeddedFinder` — the low-memory finder: queries `.tzb` bytes in place
  (~4 MB total for the bundled lite data), FUZZY-first with the
  compressed-geometry scan as fallback. `from_tzb` accepts `&'static [u8]`
  or `Vec<u8>`.

Both expose `get_tz_name`, `get_tz_names`, `timezonenames` and
`data_version`, and — under `export-geojson` — `to_geojson`,
`get_tz_geojson`, `to_preindex_geojson` and `get_tz_preindex_geojson`.
Alongside them the crate exports `Error` (new in v2), `deg2num`, and the
GeoJSON types (`BoundaryFile`, `FeatureItem`, `GeometryDefine`,
`PropertiesDefine`, `PolygonCoordinates`, `MultiPolygonCoordinates`) under
`export-geojson`. That is the whole public API.

### Removed

- Every protobuf-typed API: `Finder::from_pb`, `Finder::from_compressed_topo`
  (and their `*_with_options` variants), `FuzzyFinder::from_pb`, the `pbgen`
  module, the `prost` / `prost-build` dependencies, `anyhow`, `bytes`, and the
  protobuf build machinery (`build.rs`, `buf.yaml`, the `pb/` directory).
- The `Finder` and `FuzzyFinder` types. `DefaultFinder` covers `Finder`
  (`get_tz_names` is polygon-exact); tile-only lookup is no longer a public
  mechanism in any form — the preindex is the internal fast path inside every
  finder.
- `FinderOptions` and the `*_with_options` constructors — the YStripes index
  is always enabled.
- `revert_timezones` (it took a protobuf type).

### Migration

| v1                                        | v2                                                          |
| ----------------------------------------- | ----------------------------------------------------------- |
| `DefaultFinder::new()`                    | unchanged                                                    |
| `DefaultFinder::new_full()`               | unchanged (`full` feature, git-only data)                    |
| `DefaultFinder::{get_tz_name,get_tz_names,timezonenames,data_version}` | unchanged                        |
| `Finder` (polygon-only)                   | `DefaultFinder` (`get_tz_names` stays polygon-exact)         |
| `FuzzyFinder` (tile-only)                 | removed — the preindex is the fast path inside every finder  |
| `Finder::from_compressed_topo(pb)` / `from_pb(pb)` | `DefaultFinder::from_tzb(&[u8])`                    |
| `FuzzyFinder::from_pb(pb)`                | removed — no separate tile-only finder                       |
| `FinderOptions` / `*_with_options`        | removed — YStripes is always on                              |
| `tzf_rs::pbgen`                           | removed — no protobuf types in the public API                |
| `tzf_rs::revert_timezones(&pb)`           | removed — took a protobuf type                               |
| `finder.finder.get_tz_geojson(...)`       | `finder.get_tz_geojson(...)`                                 |
| `FuzzyFinder::to_geojson()`               | `DefaultFinder::to_preindex_geojson() -> Option<BoundaryFile>` |
| `FuzzyFinder::get_tz_geojson(name) -> Option<FeatureItem>` | `DefaultFinder::get_tz_preindex_geojson(name) -> Option<BoundaryFile>` |
| feature `bundled` (pb lite data)          | feature `bundled` (lite `.tzb`)                              |
| feature `full` (pb full data, git-only)   | feature `full` (full `.tzb`, still git-only)                 |
| features `clap`, `export-geojson`         | unchanged                                                    |
| —                                         | new: `EmbeddedFinder`, `tzf_rs::Error`                       |

### Behavior changes

- `get_tz_names` results are sorted lexicographically (matching the Go v2
  finder).
- GeoJSON exports omit the duplicated junction vertices the protobuf
  expansion retained (zero-length segments; query results are unaffected).
- Malformed data now surfaces as `Err(tzf_rs::Error)` from the byte
  constructors instead of an empty default finder: files are CRC-checked and
  structurally validated at open.
- The preindex GeoJSON exports return a `BoundaryFile` (FeatureCollection);
  v1's `FuzzyFinder::get_tz_geojson` returned a bare `FeatureItem`.

### Data features

- `bundled` (default): lite `.tzb` from tzf-dist on crates.io (~4 MB).
- `full`: full-precision `.tzb` (~14 MB), enables `new_full()`. The full
  dataset is git-only: it exceeds the crates.io package limit, so the registry
  `tzf-dist` package ships `lite.tzb` alone. Enabling `full` needs the tzf-dist
  git source, either by taking tzf-rs itself from git or by adding a
  `[patch.crates-io]` entry for `tzf-dist`; see the README. v1 had the same
  constraint; v2 documents it explicitly.
- `full` is mutually exclusive with `bundled`: use
  `default-features = false`. Enabling both is a `compile_error!`.

`.tzb` is the only format tzf-rs consumes. The `.tzm` memory image stays a
Go-runtime optimization (zero-copy ring aliasing); geometry-rs polygons own
their storage, so a Rust `.tzm` loader saved ~3 ms of open time while using
more memory — measured, then dropped. Opening `.tzm` bytes returns
`Error::Profile`.

### Measured

v1 (protobuf) → v2 (`.tzb`), Apple M3 Max, dataset `2026c`, measured
2026-08-28:

| Metric                            | v1 (pb)                          | v2 (.tzb)                     |
| --------------------------------- | -------------------------------- | ----------------------------- |
| `DefaultFinder` open, lite        | 71 ms                            | 18 ms cold / 12.7 ms warm     |
| `DefaultFinder` open, full        | 239 ms                           | 66 ms cold                    |
| Peak RSS, lite / full             | 77.8 / 300 MiB                   | 44.1 / 212.8 MiB              |
| Query, random city / edge city    | 316 / 457 ns                     | 260 / 403 ns                  |
| crates.io data payload            | 6.9 MB topo + 2.0 MB preindex    | 3.97 MB (one file)            |
| `EmbeddedFinder` (new in v2)      | —                                | 2.1 ms open, 5.9 MiB RSS, 1.6–3.9 µs/query |

Current `make bench` medians on the same machine (dataset `2026c`). The
whole-dataset sweep is the stable figure: the single-coordinate benches draw
one random city and reuse it for the whole measurement, so their absolute value
varies with the draw.

| Scenario                                            | DefaultFinder | EmbeddedFinder |
| --------------------------------------------------- | ------------: | -------------: |
| `get_tz_name` over 154,248 cities                   | 25.1 ms (~163 ns/query) | 147.0 ms (~950 ns/query) |
| `get_tz_name`, edge city (preindex miss)            | 434 ns        | 4.03 µs        |
| `get_tz_names`, edge city                           | 531 ns        | 5.71 µs        |
| open (`new()`)                                      | 13.0 ms       | 2.05 ms        |

### Parity

Cross-language and cross-mechanism parity is pinned by tests: `DefaultFinder`
(expanded) and `EmbeddedFinder` (in-place) return identical results, verified
against the Go `tzf/v2` reference over ~195k boundary-heavy samples per
artifact plus the world-cities dataset.
