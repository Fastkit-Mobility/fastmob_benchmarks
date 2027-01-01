# next_location cross-library benchmark: HuMobi vs. fastmob (nightly)

Speed comparison of individual next-location prediction between HuMobi's
`predictors.markov.MarkovChain` and fastmob's new
`fastmob.models.NextLocationPredictor`. It fits an order-*k* Markov chain
with backoff to each user's location ID sequence to predict that user's next
location. The `fastmob.models.next_location` module docstring names
HuMobi's `MarkovChain` (`.move`/`.move_from_build`) as the source of the
port. The `NextLocationPredictor` added this capability to fastmob. This
benchmark adds a comparison for it, as
[`../trajectory_hierarchy`](../trajectory_hierarchy) did for the trackintel
hierarchy.

## Why user-count tiering, not row-count slicing

Every fastmob function is *per-user* here (a Markov chain fit over one
user's own sequence). As in
[`../trajectory_hierarchy/prepare_data.py`](../trajectory_hierarchy/prepare_data.py),
a `.head(n)` row slice of the (user, check-in_time)-sorted frame doesn't give
a realistic population at small sizes. Confirmed live:
Brightkite's per-user check-in counts are extremely skewed (median 27, max
2,100 across 51,406 users), so
[`../jump_lengths`](../jump_lengths)'s smallest row-count tier
(`.head(1_000)`) turned out to cover **exactly one user**. That tier could
not test a per-user model at population scale.
[`prepare_data.py`](prepare_data.py) instead tiers by cumulative **complete
user count**: 500 / 2,000 / 8,000 / 20,000 / 51,406 (full) users, giving row
counts of roughly 257k / 754k / 2.17M / 3.68M / 4.75M. The tiers represent
real populations with increasing user counts.

## Brightkite tiers and the 100M-row YJMob100K scale

Brightkite has only ~4.75M rows. The 100M-row scale already used by
[`../social_recast`](../social_recast) and
[`../mobility_laws`](../mobility_laws) requires a larger dataset.
[`prepare_yjmob_data.py`](prepare_yjmob_data.py) slices YJMob100K at
the same `.head(n)` row-count ladder those two benchmarks use (100k / 1M /
10M / 100M / full ≈ 111.5M), with the same H3-tessellation location-id
assignment (`fastmob.preprocessing.latlng_to_h3`, resolution 9) they already
establish as this repo's YJMob convention. Plain `.head(n)` row slicing is
fine here (unlike Brightkite, above): YJMob100K's 100,000 users each have a
full, roughly *even* 75-day trace (~1,115 rows/user on average, not
Brightkite's 1-to-2,100-row skew), so even the smallest 100k-row tier still
covers on the order of ~74 real, mostly-complete users rather than
Brightkite's single-user degenerate case.

`analyze_results.py` gives each dataset its own sections and tables and never
puts them on a shared size axis. As "Findings" shows, fastmob's fit() is
clearly faster on YJMob and slower on Brightkite. A shared axis would have
hidden that difference or made it look like measurement noise.

## Data

Brightkite: reuses the already-downloaded check-in dataset at
`<data>/raw/loc-brightkite_totalCheckins.txt.gz` (fetched and
checksum-verified by `scripts/fetch_data.sh`). See
[`../jump_lengths/prepare_data.py`](../jump_lengths/prepare_data.py) for the shared loader. Brightkite's native `location_id` column (a
32-character hex string) means no H3 tessellation step is needed here.

YJMob100K: reuses the manually downloaded `<data>/raw/yjmob_wgs84_simple.parquet`
(`datasets.yjmob_path()`, override with `$FASTMOB_YJMOB_DATA_PATH`). The `location_id` column stores the IDs of H3 cells (resolution 9) as
integers. This difference from Brightkite's string IDs affects fastmob's
performance (see "Findings").

## Population-scale call pattern

fastmob's `NextLocationPredictor.fit()` fits **one order-*k* Markov model per
user in one parallel Rust call across the whole population**
(`fastmob-core/src/models/next_location.rs::markov_fit_indexed`, rayon
`par_iter` over users). HuMobi doesn't offer an equivalent API for a whole
population. The closest entry point is `predictors.wrapper.markov_wrapper`'s
per-user training loop (`for uid, train_values in
train_frame.groupby(level=0): predictions_dic[uid] =
MarkovChain(list(train_values.values), state_size)`), which
[`compute_humobi.py`](compute_humobi.py) reuses verbatim as its "fit" stage
instead of calling `markov_wrapper()` itself, which runs an evaluation as
described below. The loop builds each user's `MarkovChain` **sequentially in
pure Python**. The parallel Rust call and sequential Python loop reflect
how the libraries fit models for the population.

Both `compute_fastmob.py` and `compute_humobi.py` filter to users with more
than `order` observations (the minimum for a Markov chain of that order to
have any transitions at all) before timing. That filter gives both libraries
the same population in every comparison.

| Stage | fastmob | HuMobi |
|---|---|---|
| fit | `NextLocationPredictor(order, backoff=True).fit(df, ...)` (one parallel call for all users) | `{uid: MarkovChain(seq, order) for uid, seq in sequences.items()}` (sequential Python loop, one object per user) |
| predict | `model.predict(top_k=1)` (one batched call for all users) | `{uid: model.move_from_build(horizon=order + 1, update=False) for uid, model in models.items()}` (one Python call per user) |

`markov_wrapper()` itself was deliberately **not** used as the fit+predict
entry point because it splits the data into training and test sets and
runs an *online* evaluation, feeding true held-out values back in as context
at each step. This benchmark times `fit()`+`predict()` for one next step
using the end of the training history as context, as specified in
fastmob's `NextLocationPredictor.predict()` docstring.

## A real behavioral difference: deterministic vs. stochastic prediction

fastmob's `predict()` is a **deterministic** top-1-by-count argmax
(`next_location.rs::predict_one` sorts candidates by descending observed
count). HuMobi's `.move()` (called internally by `.move_from_build()`) is a
**stochastic** draw (`np.random.choice(list(transit.keys()),
p=list(transit.values()))`) weighted by normalized transition frequency.
**The libraries' predictions can differ row for row even when their
transition counts match.** That difference comes from how the APIs choose
predictions. When backoff is enabled, both fall back to progressively
lower orders on an unseen context. At order 0, both use the most frequent
location as the baseline (HuMobi's `TopLoc` and fastmob's existing order-0
table). Backoff is enabled by default in each library and throughout this
benchmark.

## A discovered HuMobi-side quirk at order 0

`MarkovChain.move_from_build` slices `self.sequence[-self.state_size:]` to
seed prediction. In Python, `x[-0:]` means the **whole list**, not an empty
one, since `-0 == 0`. At `state_size=0` this silently hands `.move()` the
entire training sequence as "context" instead of the empty context order-0
prediction is supposed to use. The benchmark leaves order 0 out of the
sweep because of this behaviour in HuMobi. The scripts leave HuMobi's
prediction logic as it is.

## Findings

### fastmob has much lower `predict()` times than HuMobi at every scale tested

At the full YJMob tier (111.5M rows, 100,000 users), the minimum of 3 timings
was 1.13s for fastmob-pandas versus 15.01s for HuMobi (**13.3x**). At the
full Brightkite tier (4.73M rows, 39,058 users), the minimum of 3 was 0.35s
versus 2.35s (**6.7x**). fastmob makes one Rust call for the population
(`markov_predict_batch`), while HuMobi makes a Python `.move_from_build()`
call for each user. Each call can trigger an O(order × sequence-length)
pure-Python rescan if the context is missing from the cache. See the
`next_location.rs` docstring and `predictors/markov.py`'s `build_single`.

### `fit()`: found and fixed a real bottleneck, then found and fixed a real regression in the fix

At the Brightkite full tier, fastmob's original `fit()` took ~1.3x as
long as HuMobi's even with one parallel Rust call to fit every user's model.
Profiling traced this to `NextLocationPredictor.fit()`, which always built
`self._sequences`, a plain Python `dict[uid, list[int]]`, with one
`pyarrow.compute.take(...).to_pylist()` call per user. Only `evaluate()`
needed that dictionary to walk each user's full history. Building it took
2.72s of the 3.69s total for `fit()` at the Brightkite full tier. The parallel
Rust fit itself took 0.55s.

**Fix, round 1:** made `self._sequences` lazy (built only if `evaluate()` is
actually called), and rewrote `predict_proba()`'s context-building to extract
just each user's short trailing context via a vectorized `numpy`/`pyarrow`
batch operation instead of a per-user Python loop over the (now-gone) full
sequence dict.

**Re-measuring after round 1 showed a regression.** Brightkite full-tier
`predict()` went from 0.116s before any change to ~0.35s after round 1.
Profiling showed that the new `_batched_tail_contexts()` helper called
`indices.to_numpy(zero_copy_only=False)` on the entire `indices` array
(length = total row count) for every `predict()` call, even though it needed
only `n_users × order` values. The call itself took almost no time because
PyArrow's `to_numpy()` is zero-copy for a null-free uint64 array. It wasn't
the main source of the regression. The largest remaining part of
`predict()` was the sequential Rust `predict_batch` loop, at ~0.24s on this
tier both before and after the two fit() changes. Round 2 addressed the
eager materialization of an `O(total_rows)`-sized array on every `predict()`
call because avoiding that work was a goal of the optimization regardless
of how much it contributed to the regression.

**Fix, round 2:** replaced the `.to_numpy()` + fancy-indexing gather with
`pyarrow.compute.take(indices, flat_positions)`, an Arrow-native gather that
reads only the requested context and never materializes the full-length
array. To check the effect independently of variation in wall-clock
reruns, we profiled the helper in process. `_batched_tail_contexts()` alone
took ~0.002s at the Brightkite full tier. Context extraction accounted for
little of the total time either before or after this fix.

### The `fit()` comparison differs consistently between YJMob100K and Brightkite

After both fixes, **fastmob's `fit()` is ~2.1x faster than HuMobi's on
YJMob100K** (39.68s vs. 83.80s at the full ~111.5M-row tier) but **still
~1.3x *slower* on Brightkite** (3.74s vs. 2.86s at the full ~4.73M-row tier).
Every tier of each dataset shows the same ordering. YJMob's `location_id`
stores the ID of an H3 cell as an **integer**, while Brightkite stores IDs
as **32-character hex strings**. Profiling the Arrow
factorization step alone (`fastmob.utils._common._factorize_arrow_values`,
which every `fit()` call pays regardless of the two rounds of fixes above)
confirms this: **0.388 µs/row** for Brightkite's string ids vs.
**0.239 µs/row** for YJMob's integer ids. Arrow's factorizer takes longer
to hash strings than integers. This work is `O(total_rows)` and scales
with the dataset regardless of population skew. With the main per-user
Python bottleneck removed, factorization is the next place to reduce
`fit()` time if Brightkite-like inputs with string keys are a priority.
Factorization is independent of the earlier fixes. We documented the
finding and stopped after two rounds of changes to keep the benchmark
from turning into an open-ended fastmob optimization project.

### A note on measurement conditions

Every measurement in `results/` took place while a consistency check on
the RAID array competed for disk I/O and CPU on this host. The check
(`/proc/mdstat`) was unrelated to fastmob, HuMobi and the benchmark. See
the Notes section of `results/next_location_benchmark.md`. Absolute
timings vary under that contention, and a few cases timed out (see the
`status` column). The relative comparison at each tier still holds
because the two libraries always ran back to back under the same
contention.

## Timing method

The timed loop runs in process (`utils.py:run_timed_stage` uses 1 warmup
call + N iterations and times them with `time.perf_counter_ns()`).
Like [`../trajectory_hierarchy`](../trajectory_hierarchy), it measures each
stage without starting a subprocess per run. It times `fit` and `predict`
separately for each library. Each stage reuses its output object across
iterations because neither stage mutates its input in place.

## fastmob build

Run through the repo's pinned fastmob interpreter (`scripts/setup_env.sh` creates `.venv`). Set
`$FASTMOB_PYTHON` to override the interpreter. Both `pandas` and `polars` backends are swept (`--backend` on
`compute_fastmob.py`), matching fastmob's own convention.

## Running it

```bash
# One-time setup (untimed)
scripts/fetch_data.sh                                          # Brightkite raw download
$FASTMOB_PYTHON benchmarks/next_location/prepare_data.py
$FASTMOB_PYTHON benchmarks/next_location/prepare_yjmob_data.py   # needs the manual YJMob100K parquet

# Sanity check before spending the full sweep's time budget
cd benchmarks/next_location && ./smoke_test.sh

# The real sweep (Brightkite + YJMob100K tiers, plus the secondary order sweep)
./run_suite.sh > run_suite.log 2>&1 &

# Collect + report
python3 benchmarks/next_location/analyze_results.py
```

## Results

`results/next_location_benchmark.{csv,md,tex}` (git-ignored; written by a run) are
generated by `analyze_results.py` from `results/raw/*.json` (gitignored),
with separate results for Brightkite and YJMob100K (see "Brightkite tiers and the 100M-row YJMob100K scale"). The
primary sweep is order=2 (HuMobi's own `markov_wrapper` default) across all
tiers of both datasets; a secondary sweep covers order 1/2/3 at the
Brightkite n8000 tier only.
