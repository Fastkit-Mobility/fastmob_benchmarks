# trajectory_hierarchy: trackintel vs. fastmob (nightly) hierarchy benchmark

This benchmark directly compares how fast trackintel and fastmob process the trajectory
hierarchy (`Positionfixes -> Staypoints -> Triplegs -> Trips -> Tours` plus `Locations`).
The data model is named for and based on trackintel. fastmob's version is currently
available only on the `nightly` branch. See the fastmob docs for how it relates to
trackintel.

## Why GeoLife, not Brightkite

Every other benchmark in this repo (`../jump_lengths/`) uses the Brightkite check-in dataset.
This benchmark uses **GeoLife**, which records dense GPS traces from 182 real users
with points every 1-5 seconds. The output of `prepare_data.py` confirms that the full
dataset has **24,876,978 rows**. Staypoint-detection distance/time thresholds (both libraries' `dist_threshold`/
`spatial_radius_km`, `time_threshold`/`minutes_for_a_stop`) were designed for continuous GPS
tracking. Sparse check-ins don't match that use case. GeoLife provides continuous GPS
traces and millions of data points without synthetic replication.

## Sizing: by user count, not row count

`prepare_data.py` tiers by **cumulative complete users** (`n5`, `n20`, `n60`, `full` = all 182
users). The `.head(n)` row slicing used by `jump_lengths` could cut a user's trajectory
mid-stream. Each stage groups by user and assumes a *continuous* timeline, so a cut
could make it look as if a trip failed to return or ended before a staypoint. Actual
row counts per tier (from a real `prepare_data.py` run):

| Tier | Users | Rows |
|---|---:|---:|
| `n5` | 5 | 1,455,317 |
| `n20` | 20 | 4,997,092 |
| `n60` | 60 | 11,601,490 |
| `full` | 182 | 24,876,978 |

## Pipeline stages and parameter equivalence

Both libraries follow the same real call order (verified directly against installed
trackintel==1.4.2 and fastmob's nightly-branch source):

```
positionfixes -> generate_staypoints -> create_activity_flag -> generate_locations
              -> generate_triplegs -> generate_trips -> generate_tours
```

Units differ (meters+minutes vs. km+minutes) and default values are **not** equivalent
between the two libraries out of the box, so every parameter below is set explicitly rather
than relying on each library's own default:

| Concept | trackintel | fastmob | Value used |
|---|---|---|---|
| Stop spatial radius | `dist_threshold` (m) | `spatial_radius_km` | 100 m / 0.1 km |
| Stop minimum duration | `time_threshold` (min) | `minutes_for_a_stop` (min) | 20.0 |
| Activity dwell threshold | `create_activity_flag(time_threshold=...)` | `create_activity_flag(time_threshold_min=...)` | 20.0 |
| Tracking-gap cutoff | `gap_threshold` (min) | `no_data_for_minutes` (min) | 15.0 |
| Location cluster radius | `epsilon` (m) | `epsilon_km` | 100 m / 0.1 km |
| Location min samples | `num_samples` | `min_samples` | 1 |

**The gap-threshold mapping matters a lot in practice.** fastmob's `stay_locations` defaults
`no_data_for_minutes` to `1e12` (effectively disabled) while trackintel defaults
`gap_threshold=15`; leaving fastmob's default in place inflated its staypoint count ~10x
relative to trackintel's in early testing of this benchmark (3,928 vs. 408 staypoints at the
`n5` tier). The parameter mismatch accounted for the inflated count. With
`no_data_for_minutes=15.0`, fastmob found 407 staypoints and trackintel found 408.

## Findings from initial testing (n5 tier, 1 iteration)

| Stage output | trackintel | fastmob (pandas/polars, identical) |
|---|---:|---:|
| Staypoints | 408 | 407 |
| Locations | 162 | 168 |
| Triplegs | 4,146 | 388 |
| Trips | 4,145 | 388 |
| Tours | 61 | 72 |

Once the parameters are aligned, staypoint and location counts are close. This is
strong evidence that the two libraries agree on the semantics of stop detection and
clustering. **Tripleg and trip counts differ because of a documented feature gap.**
The fastmob `Triplegs` module docstring states that `gap_threshold_min` is
"reserved for future gap-based tripleg splitting; unused by the current
`between_staypoints` method," whereas trackintel's `generate_triplegs` *does* split a tripleg
wherever a tracking gap exceeds `gap_threshold`. GeoLife has many such gaps, with
182 users recorded in 18,670 separate session files and large gaps between sessions.
trackintel reports a tripleg at each session boundary or staypoint. fastmob nightly
reports one tripleg per staypoint-to-staypoint span and undercounts by ~10x on this
dataset. **Until fastmob supports splitting at gaps, the triplegs/trips/tours rows in
`results/` measure different work.** Report the difference in functionality alongside
the timings.

**trackintel's `generate_tours` can also raise an internal `AssertionError` on real data at
some tiers.** We reproduced the failure directly, and the benchmark scripts do not cause it. At the
`n20` tier, `trips.generate_tours(staypoints=sp)` raises
`AssertionError: dtype of started_at is object but has to be datetime64 and timezone aware`
from trackintel's own `model/tours.py:58` `Tours.validate()`, called from
`preprocessing/trips.py:188` when it constructs `Tours(tours)`. trackintel's
`generate_tours` builds a `tours` DataFrame with `started_at` of type `object`.
We verified that the input `trips` was fully populated and had non-null values of the
correct `datetime64[us, UTC]` type. The scripts preserve this trackintel failure on real
data. The `generate_tours` stage in `compute_trackintel.py` catches it and records
`status="error"` for the stage and tier in `results/`. The rest of the sweep continues.

## Timing method

In-process timed loop (`utils.py:run_timed_stage` uses 1 warmup call + N iterations, timed with
`time.perf_counter_ns()`), mirroring the shared protocol in `benchmarks/_common/measure.py` (not a whole-process, subprocess-per-run design). This
pipeline is 6 chained stages per tier;
re-paying interpreter/import/data-load cost via a fresh subprocess per stage would be wasteful
and awkward to chain (each stage consumes the *previous stage's output object*, not the raw
CSV). Each stage's own object is reused across iterations rather than rebuilt from scratch,
since every stage returns a new object rather than mutating its input.

## fastmob build

Run through the repo's pinned fastmob interpreter (`scripts/setup_env.sh` creates `.venv`). Set
`$FASTMOB_PYTHON` to override the interpreter. Both `pandas` and `polars` backends are swept (`--backend` on
`compute_fastmob.py`), matching fastmob's own convention.

## Running it

```bash
# One-time setup (untimed)
scripts/fetch_data.sh   # GeoLife raw download
$FASTMOB_PYTHON benchmarks/trajectory_hierarchy/prepare_data.py

# Sanity check before spending the full sweep's time budget
cd benchmarks/trajectory_hierarchy && ./smoke_test.sh

# The real sweep (backgrounded recommended -- expect a long run, especially trackintel
# at the n60/full tiers; see run_suite.sh for any tier skipped/capped per library)
./run_suite.sh > run_suite.log 2>&1 &

# Collect + report
python3 benchmarks/trajectory_hierarchy/analyze_results.py
```

## Results

`results/trajectory_hierarchy_benchmark.{csv,md}` (git-ignored; written by a run) are
generated by `analyze_results.py` from `results/raw/*.json` (gitignored).
