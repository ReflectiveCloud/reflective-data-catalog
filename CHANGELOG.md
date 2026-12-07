# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- A public `reflective_geomip` entry for the [Reflective GeoMIP store](https://source.coop/reflective/geomipzarr)
  on Source Cooperative: essential 2D atmosphere outputs (30 monthly
  variables, daily `tas` and `pr`, CMOR names) for every GeoMIP G6
  scenario and SSP2-4.5 across CESM2-WACCM, CESM2-WACCM-MA, CESM2-CAM,
  E3SMv2, E3SMv3, MIROC-ES2H and UKESM1-1. Parameters are `model`,
  `scenario`, `frequency` (month/day) and `ensemble` (default `'all'`,
  since member labels differ by model). Experimental.
- `catalog.esgf` keeps downloaded ESGF files in a shared S3 cache,
  `s3://reflective-persistent-prod-large/esgf-cache/`, instead of the local
  `~/.esgf/` directory, which fills the small home volumes on the hub. Each
  dataset version goes under its DRS path, with a manifest uploaded after
  the last file. Cached datasets open straight from S3; others are
  downloaded through intake-esgf, uploaded, and their local copies deleted.
  If the bucket can't be reached or an upload fails, a warning is shown
  and the local cache is used. Set `REFLECTIVE_ESGF_CACHE` (a URL, or
  `off`) or call `catalog.esgf.set_cache(...)` to change it.
- `CloudFileSystem.put()` writes one object (bytes, or a local file sent
  in multipart chunks).
- Four public entries for [CarbonPlan's SAI downscaling dataset](https://source.coop/carbonplan/srm-downscaling):
  `carbonplan_cesm2_waccm_downscaled` and `carbonplan_ukesm1_downscaled`
  (daily, 0.25° ERA5 grid) plus `carbonplan_cesm2_waccm_debiased_coarse`
  and `carbonplan_ukesm1_debiased_coarse` (bias-corrected on the GCM
  grid, with `dtr`). Parameters are `method` (bcsd/qdmsd), `scenario`
  (historical/ssp245/g6_1p5k, plus g6_1p5k_end on CESM), `variable`,
  `ensemble` (its default follows the scenario) and `version`, the
  dataset release (default `v1.0.0`).
- A new `icechunk` driver: opens a versioned Icechunk repository at a branch
  or tag (`args.ref`) and reads one group. Discovery, missing-group
  recovery and the guidance errors work the same way as on grouped Zarr
  entries. `icechunk>=2` is now a dependency on Python >= 3.12; on 3.11
  these entries raise an `ImportError` explaining this.
- `scripts/bucket_audit.py` audits Icechunk entries, and its new `--only
  ENTRY ...` flag merges just those entries into the committed fixture.
- `CatalogSource.params` (a read-only view of the resolved values) and
  `CatalogSource.param_origins`, which says how each value was bound:
  `explicit`, `default`, `derived` (from `value_map`) or `recovered`.
  `recovered` marks a defaulted group segment that opening replaced with
  the store's only matching group (e.g. `table='day'` turns the
  `atmos_3d` realm default into `atmos_2d`); the source's repr now lists
  those parameters instead of changing them silently.

### Changed

- The `[esgf]` extra now requires `intake-esgf>=2026.11.28` (was
  `>=2026.6.4,!=2026.9.4`). 2026.11.28 fixes the CMIP6 file-access
  regression in 2026.9.4 and was checked against the live federation
  (`catalog.esgf.ssp.ssp245()` and `catalog.esgf.geomip.g6sulfur()` both
  load). The untested 2026.9.28 is no longer allowed.

### Fixed

- The core dependency is now `h5netcdf[h5py]`. h5netcdf 1.8 stopped
  installing h5py by default, so on a fresh install every h5netcdf-based
  NetCDF open failed with "No module named 'h5py'".
- Recovering a defaulted group segment now clears the source's cached
  discovery results, which were computed against the old values.
- Reading a hub-only entry (any `s3://reflective-*` bucket) from outside
  the Reflective cloud hub now raises a `MissingCredentialsError` that says
  the bucket is hub-only and whether no AWS credentials were found or the
  ones found were not authorized, instead of a raw botocore/obstore error.
  Discovery (`list_ensembles()` etc.) on those entries raises the same error
  rather than returning `[]` with a "found nothing" warning.
- S3 region resolution for dotted bucket names (e.g.
  `us-west-2.opendata.source.coop`) used the virtual-hosted endpoint,
  which fails TLS for such names, so the region silently came back
  `None`. It now uses path-style for those buckets.

## [1.0.1]

### Fixed

- The `[esgf]` extra pins `intake-esgf>=2026.6.4,!=2026.9.4`. The 2026.9.4
  release cannot resolve file access for standard CMIP6 datasets
  (`DatasetLoadError` from e.g. `catalog.esgf.ssp.ssp245()` — an upstream
  regression, reproduced independently of network/environment), and the
  2025.x line is broken with current globus-sdk and pandas. Because the
  maintained intake-esgf line requires Python >= 3.12, **the ESGF helpers
  now need Python >= 3.12** — on 3.11 the extra installs nothing and
  `catalog.esgf` raises an `ImportError` saying so (the core catalog is
  unaffected). After a failure,
  `print(catalog.esgf.ssp._get_catalog().session_log())` shows the
  per-index/per-link detail.

- `list_variables()` on the grouped public Zarr entries (CESM/MIROC/
  simulator) returned `[]` silently — `variable` is not a declared
  parameter there, and the scan bailed out before reading the store. It
  now enumerates data variables from the store's consolidated metadata:
  group parameters you pass pin their segment, unpinned segments
  aggregate (`list_variables()` is the whole store,
  `list_variables(table='day')` is everything under `day/*`), a new
  `realm=` argument pins an exact group, and `variant=` reads the right
  MIROC store. A value matching no group warns instead of staying silent.

- Opening a grouped Zarr entry with only `table=` failed when the default
  `realm` did not exist under that table (e.g.
  `cesm2_waccm_g6_1p5k_hilla(table='day')` tried `day/atmos_3d`). A
  defaulted realm now resolves to the table's only subgroup (`day` →
  `atmos_2d`); an explicitly passed value is never substituted. When the
  group still cannot be resolved, the error names the values that exist at
  the missing segment (`realm 'atmos_3d' does not exist under 'Omon'; pass
  realm= one of ['ocean_2d', 'ocean_3d']`), or says the table is empty.
- `miroc_es2h_g6_1p5k_hilla(variant='G6-1.5K-HiLLA')` failed with its
  defaults: that store has no `Mon/atmos_2d`. It now defaults to
  `Amon/atmos_2d_r10` (`tas`, all ten members) via the new
  `metadata.defaults_by` catalog field, which lets one parameter's value
  supply other defaults (validated at catalog load; explicit kwargs win).
- The CESM `table` descriptions no longer offer `Lday`/`Oyr`, which are
  empty groups in the stores.

### Added

- `list_realms(table=)` lists the realm groups under a table on grouped
  Zarr entries (`list_realms(table='Omon')` → `['ocean_2d', 'ocean_3d']`).
- `Example.ipynb` walks the full workflow: list tables and realms, choose a
  realm, pick one variable from the lazily opened store, subset and load a
  20-year mean, and map it.

## [1.0.0] — 2026-09-02

The v1.0 migration: one source-registration mechanism, a self-parsed loader,
and a deliberately frozen public API. The full old→new mapping ships in the
package as `migration_matrix.yaml` and is rendered at
[docs/migration-matrix.md](docs/migration-matrix.md). Users mid-analysis can
pin the final pre-migration release: `pip install "reflective-data-catalog<1"`.

### Breaking changes

- The FlexibleSource system is removed (`flexible_sources.py`,
  `reflective_data.py`, `FlexibleSourceConfig`). All sources are registered
  in `data-catalog.yaml` (schema v2) and loaded by a self-parsed loader;
  intake is no longer a runtime dependency.
- The 8 documented source names are unchanged, but the CESM and MIROC
  experiment sources switched backends from NetCDF file sets to public Zarr
  stores; parameter *values* changed with them (e.g. CESM `table='AMON'` →
  `'Amon'`, and variables are selected from the opened dataset instead of
  the path). Old values raise a guidance error carrying the matrix mapping —
  never a silent substitution. UKESM, E3SM, and `cesm2_waccm_historical`
  stay NetCDF with their old vocabularies intact.
- Unknown keyword arguments raise `TypeError` (typos were previously
  silently ignored and loaded default data).
- Both UKESM hub entries (`ukesm1_ssp245`, `ukesm1_g6_1p5k_hilla`) stay
  NetCDF in their pre-1.0 stream/time layouts: UM stream `table=` values
  (ap4..onm), the `time=` kwarg, and the old defaults keep working.
- MIROC baseline data is `variant='baseline'` on the two `miroc_es2h_*`
  entries; the standalone parenthesized SSP2-4.5 entries are absorbed.
- `get_source_config()` and the `is_flexible` key are removed;
  `get_parameters()` unifies on `{name, driver, description, parameters}`.
- `search()`/`list_sources()`/`list_tags()` return structured records;
  printing moved behind `verbose=True` (default on).
- Unknown source names raise `SourceNotFoundError` (an `AttributeError`
  subclass) with close-match suggestions.
- Core dependencies changed: `intake`, `intake-esm`, `intake-esgf` moved out
  of the core install; `catalog.esm` needs
  `pip install "reflective-data-catalog[esm]"`, `catalog.esgf` needs
  `[esgf]`. The load path (`h5netcdf`, `dask`, `zarr`, `s3fs`, `fsspec`,
  `pyyaml`) is now declared — a clean install can actually load data.

### Added

- Ten `simulator_*` entries for the public simulator-input stores
  (`simulator-inputs/` on the R2 bucket): CESM2-WACCM-MA (0.5K/1.0K/1.5K
  SAI, baseline, historical) and MIROC-ES2H (G6-0.5K/1.5K SAI, baseline,
  historical, ssp245). Grouped Zarr stores of 2D atmosphere fields
  (`Mon/atmos_2d` default plus derived and tasminmax realm groups) with a
  3-member ensemble, selected like the other public CESM/MIROC entries; no
  credentials needed.
- `catalog.get_source(name)` — string-keyed, typed access to any entry.
- Typed exceptions: `CatalogError`, `SourceNotFoundError`,
  `DataNotFoundError`, `MissingCredentialsError` (names the missing
  `CLOUDFLARE_R2_ACCOUNT_ID` instead of a botocore stack trace).
- Permanent kwarg aliases: `ensemble_member`/`member_id` → `ensemble`,
  `table_id` → `table`, `variable_id` → `variable`.
- Real discovery: `list_variables()`/`list_ensembles()`/`list_tables()` use
  delimiter listings and return what is actually in the bucket; an empty
  scan returns `[]` with a warning — never the parameter default.
- Selection-purity guards: a multi-file open that matches mixed
  ensembles/streams/variants raises instead of silently combining; combined
  time axes are checked for monotonicity.
- Per-entry anonymous access honored end-to-end (public ARISE sources work
  with no credentials); S3 bucket regions resolve automatically.
- CDF-5 NetCDF sources (the E3SM entries) load via the netcdf4 engine with
  a temporary local download — h5netcdf cannot read CDF-5, and netCDF4
  cannot read remote file objects.
- `scripts/bucket_audit.py` (rerunnable bucket inventory) and
  `scripts/equivalence_gate.py` (NetCDF→Zarr equivalence verification with
  partial-upload detection).
- The wheel ships `data-catalog.yaml`, `migration_matrix.yaml`, `py.typed`,
  verified by CI wheel-content checks.

### Fixed

- `read()` on Zarr sources now loads data (previously returned lazy data
  silently).
- `arise_sai_15`: the default parameters could never match a file
  (monthly-stream glob against the 5-daily directory); bucket-verified fix.
- `ukesm1_arise_cmip6`: default version corrected to the only version the
  bucket contains (v20190715).
- Publishing is gated on green tests; TestPyPI publishes only from `main`
  (previously every push to any branch attempted a publish).

## [0.0.5] and earlier

Pre-migration releases carrying the dual flexible-source/intake systems.
