# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this codebase.

## Project Overview

Reflective Data Catalog is a pip-installable Python package that provides a unified interface for accessing SAI (Stratospheric Aerosol Injection) climate model data stored in cloud storage (S3, GCS, Azure, Cloudflare R2). It wraps multiple climate model sources (CESM2-WACCM, MIROC-ES2H, UKESM1, E3SMv3, ARISE, GAUSS, CarbonPlan downscaling, the Reflective GeoMIP store) behind a consistent xarray-based API. All sources are registered in a single packaged YAML catalog and opened by a self-parsed loader — `intake` is not a runtime dependency.

## Project Structure

- `src/reflective_data_catalog/` — Package source (src layout)
  - `main.py` — `ReflectiveCatalog` class, the main entry point
  - `loader.py` — `load_catalog()` (schema validation) and `CatalogSource` (the per-entry runtime: kwargs, URL rendering, open, discovery)
  - `exceptions.py` — Typed exception hierarchy (leaf module; imports nothing package-internal)
  - `storage.py` — `CloudFileSystem` class wrapping obstore for multi-cloud access
  - `esgf.py` — `ESGFHelper` for ESGF data access (`[esgf]` extra)
  - `esgf_cache.py` — Shared S3 cache for ESGF downloads (`S3DatasetCache`, and the `ESGFCatalog` subclass from `cached_catalog_class()`)
  - `esm.py` — `ESMCatalog` and `GeoMIPCloudHelper` for Google Cloud CMIP6 catalog via intake-esm (`[esm]` extra)
  - `help_text.py` — Help text, generated from the loaded catalog (not hand-maintained)
  - `data-catalog.yaml` — THE source registry (schema v2, 32 entries); ships in the wheel
  - `migration_matrix.yaml` — Machine-readable old→new dispositions and per-entry stability; ships in the wheel
  - `py.typed` — Ships in the wheel (typed public API)
- `tests/` — Unit tests (pytest)
  - `conftest.py` — Shared fixtures and mocks
  - `test_catalog.py` — ReflectiveCatalog integration
  - `test_catalog_entries.py` — Instantiates every shipped catalog entry unmocked
  - `test_storage.py` — CloudFileSystem (including R2)
  - `test_esgf.py` — ESGFHelper (mocked)
  - `test_esgf_cache.py` — S3 ESGF cache (fake storage; catalog tests need intake-esgf)
  - `test_esm.py` — ESMCatalog, GeoMIPCloudHelper (mocked)
- `scripts/bucket_audit.py` — Rerunnable audit: renders every entry's default URL and verifies it against the buckets via delimiter listings (read-only credentials suffice; Icechunk entries via the package's metadata walk); writes `tests/fixtures/bucket_inventory.json`; `--only ENTRY ...` merges selected entries into the fixture; `--render` regenerates `docs/migration-matrix.md` from the matrix
- `docs/migration-matrix.md` — Rendered from `migration_matrix.yaml`; do not edit by hand
- `pyproject.toml` — Package metadata, dependencies, extras (`esm`, `esgf`, `dev`), and Ruff config
- `.github/workflows/` — CI: tests gate all publishes; TestPyPI from `main` only, PyPI from tags; the release workflow verifies the wheel contains `data-catalog.yaml` and `migration_matrix.yaml`

## Key Architecture

- **`data-catalog.yaml`** is the single registration mechanism. Entries declare `driver: zarr|netcdf|icechunk`, `args` (allowlist: `urlpath`/`group`/`combine`/`concat_dim`/`xarray_kwargs`/`storage_options`/`consolidated` (zarr-only)/`ref` (icechunk-only)), `parameters` (canonical names `ensemble`/`table`/`variable` plus per-entry extras like `variant`, `realm`, `time_frequency`, `version`), and a `metadata` block for custom fields. `urlpath` templates use `{{param}}` placeholders. `metadata.defaults_by` (`{selector: {value: {param: default}}}`, validated at load) lets one parameter's value supply other defaults — e.g. `miroc_es2h_g6_1p5k_hilla` with `variant='G6-1.5K-HiLLA'` defaults to `Amon/atmos_2d_r10`; explicit kwargs always win.
- **`load_catalog()`** (loader.py) parses the file with `yaml.safe_load` only, asserts `metadata.reflective_schema_version` matches `SUPPORTED_SCHEMA_VERSION` (currently 2), and validates every entry — unknown args keys, unknown storage options, or a missing urlpath fail the whole catalog load with `CatalogError`.
- **`CatalogSource`** (loader.py) is one entry bound to resolved parameters and the shared filesystem. It normalizes kwarg aliases (`ensemble_member`/`member_id` → `ensemble`, `table_id` → `table`, `variable_id` → `variable`), raises `TypeError` on unknown kwargs (typos never load defaults silently), derives mapped parameters from `metadata.value_map` (e.g. `ensemble='r1'` → `ensemble_id='001'` on the CESM2 entries; derived params cannot be set directly), records each parameter's binding state in `param_origins` (`ParamOrigin`: `explicit`/`default`/`derived`/`recovered`; the only post-construction transition is `default → recovered`, via `_rebind()` during missing-group recovery, which also clears the discovery cache — never mutate `_params` directly), exposes `.params` (read-only view), and provides `.to_dask()` (lazy), `.read()` (loads), `.url`, `.list_variables()`, `.list_ensembles()`, `.list_tables()`, and `.discover()` (returns a dict; printing is main's job).
- **Opening data**: zarr via `xr.open_zarr` on an fsspec/obstore-translated URL; icechunk via `xr.open_zarr` on a read-only session of the repository at `args.ref` (a branch or tag; unknown refs raise `DataNotFoundError` listing the real ones), sharing zarr's group-recovery path; netcdf via fsspec + h5netcdf, with multi-file glob support (`combine: by_coords|nested`). Multi-file opens are guarded for **selection purity**: a match set that mixes facet values (e.g. two ensembles) or produces a non-monotonic combined time axis raises `DataNotFoundError` instead of silently combining wrong data.
- **Discovery** is delimiter-based: `_scan()` renders the urlpath with a marker at the target parameter, lists one level at that template depth via `CloudFileSystem.ls`, and extracts the observed values. Icechunk entries have no `zarr.json`; `_store_metadata()` walks the session's node tree instead (same dict shape), so group scans and missing-group recovery are shared. On grouped Zarr entries (where `variable` is not a declared parameter), `list_variables()` enumerates data variables from the store's consolidated metadata: group parameters the caller passes pin their segment, unpinned segments aggregate across groups, and `realm=` pins an exact group. Empty scans return `[]` with a warning — never the parameter defaults. Results are cached per source (pass `refresh=True` to rescan).
- **`CloudFileSystem`** (storage.py) wraps `obstore` (glob, ls, exists, open, `fsspec_info`) across S3, GCS, Azure, Cloudflare R2; auto-detects the provider from the URL scheme (`s3://`, `gs://`, `az://`, `r2://`). Stores are cached keyed on (scheme, bucket, frozen per-entry storage options) so one entry's options can't fix the config for another entry on the same bucket. S3 bucket regions are resolved from the `x-amz-bucket-region` header (obstore doesn't follow cross-region redirects). Region lookup uses path-style for dotted bucket names. One named translation point maps fsspec `anon: true` ↔ obstore `skip_signature=True`. `fsspec_info()` is the only fsspec handoff, used at the xarray boundary; `icechunk_storage()` is the Icechunk handoff (`s3://` and `file://` only, region resolved up front, `anon` → `anonymous=True`).
- **`ReflectiveCatalog`** (main.py) loads the catalog **eagerly at construction** — a corrupt catalog fails at `ReflectiveCatalog()` as `CatalogError`. `__getattr__` exposes entries as callables (e.g. `catalog.cesm2_waccm_ssp245(variable=...)`); `get_source(name)` gives string-keyed access; `list_sources()`/`list_tags()`/`search()` return structured records (printing behind `verbose=True`; every search result carries its `kind`); `get_parameters(name)` returns `{name, driver, description, parameters}`. Also exposes `catalog.esm` / `catalog.geomip_cloud` (Google Cloud CMIP6 Zarr) and `catalog.esgf`.
- **ESGF S3 cache** (esgf_cache.py): `catalog.esgf` builds its `ESGFCatalog` as a subclass whose `to_path_dict()` serves fully cached dataset versions from `s3://reflective-persistent-prod-large/esgf-cache/<DRS path>/` (a `.rdc-manifest.json` uploaded after the last file marks a version as complete), downloads the rest through intake-esgf, uploads them, and deletes the local copies under intake-esgf's `local_cache`. `clone()` keeps the subclass so cell-measure lookups are cached too, and `to_dataset_dict()` puts h5netcdf first in xarray's engine order so `s3://` URLs open over fsspec. An unreachable bucket or a failed upload warns once and falls back to the local cache for the session. `REFLECTIVE_ESGF_CACHE` (URL or `off`) or `catalog.esgf.set_cache()` override it. The subclass leans on intake-esgf internals (`df`, `project`, `_set_project()`, `_minimal_key_format()`), so recheck it whenever the intake-esgf floor moves.
- **Exceptions** (exceptions.py): `CatalogError` (base), `SourceNotFoundError` (subclasses `AttributeError` so `hasattr`/tab-completion keep working), `DataNotFoundError`, `MissingCredentialsError`. Import direction is `exceptions <- storage <- loader <- main` — no back-edges.

## Common Commands

```bash
# Install in development mode
pip install -e ".[dev]"

# Lint
ruff check .

# Auto-fix lint issues
ruff check --fix .

# Format
ruff format .

# Run tests
pytest

# Run tests with coverage
pytest --cov=reflective_data_catalog --cov-report=term-missing

# Instantiate every shipped catalog entry (offline)
pytest tests/test_catalog_entries.py

# Audit catalog entries against the buckets (needs read-only credentials)
python scripts/bucket_audit.py --diff
```

## Code Style

- Uses Ruff for linting and formatting (configured in `pyproject.toml`)
- Line length: 88 characters
- Double quotes for strings
- All imports use relative paths within the package (e.g., `from .loader import CatalogSource`)

## Important Notes

- The catalog is parsed with `yaml.safe_load` only — never `yaml.load`.
- The loader asserts the catalog schema version (`metadata.reflective_schema_version: 2`); bump `SUPPORTED_SCHEMA_VERSION` deliberately and in step with the file.
- Endpoint smuggling is rejected by design: `storage_options` allows only `anon`; endpoints are always derived in code from the URL scheme, never entry-supplied.
- `intake` is not a runtime dependency. `intake-esm`/`intake-esgf` are reachable only via the `[esm]`/`[esgf]` extras (`catalog.esm`, `catalog.geomip_cloud`, `catalog.esgf`). The `[esgf]` extra needs Python >= 3.12 and pins `intake-esgf>=2026.11.28` (the floor that was tested against live ESGF; it excludes 2026.9.4, which cannot resolve CMIP6 file access, and the 2025.x line, which is broken with current globus-sdk/pandas) — on 3.11 the extra installs nothing and `catalog.esgf` raises an explanatory `ImportError`.
- Canonical kwargs are `ensemble`/`table`/`variable` with permanent aliases (`ensemble_member`, `member_id`, `table_id`, `variable_id`). Unknown kwargs raise `TypeError`. Old (pre-1.0) parameter values are never silently translated — they raise guidance errors rendered from `migration_matrix.yaml`, which is the single owner of old→new dispositions.
- MIROC-ES2H registers two entries: `miroc_es2h_g6_1p5k_hilla` and `miroc_es2h_g6_1p5k_sai`, each taking `variant=`. `variant='baseline'` selects the SSP2-4.5 reference outputs under that experiment prefix (the default on the HiLLA entry; the old standalone MIROC ssp245 sources were absorbed as this variant). Do not use `variant='G6-1.5K-SAI'` on the HiLLA entry — the SAI experiment lives under a different prefix; use `miroc_es2h_g6_1p5k_sai`.
- Both UKESM hub entries stay NetCDF in their pre-1.0 stream/time layouts (`ukesm1_ssp245` under `SSP245`, `ukesm1_g6_1p5k_hilla` under `G6-1p5K-HiLLA` — 1p5K spelling); the `time=` kwarg and UM stream `table=` values (ap4..onm) are retained on both. On `ukesm1_ssp245` the filename member label can differ from the directory member (r12i1p1f1 dir, r12i1p1f2 filenames), so the entry globs the filename member. CESM/MIROC `table='AMON'`-style vocabulary changed with the Zarr switches. Both e3smv3 entries are NetCDF-only on the hub (CDF-5 files under `{{variable}}/gn/<version>/`, opened via netCDF4 with a temporary local download) and keep E3SM-native variable names (`T`, `TREFHT` — no `tas`) — see `docs/migration-matrix.md`.
- The four `carbonplan_*` entries are CarbonPlan's SAI downscaling on Source Cooperative (`s3://us-west-2.opendata.source.coop/carbonplan/srm-downscaling/output/production/<GCM>-ERA5-global.icechunk`, public): Icechunk **format v2**, so they need `icechunk>=2`, i.e. Python >= 3.12 (a core dependency with a version marker; on 3.11 they raise `ImportError`). Groups are `{method}/{scenario}/{variable}/{ensemble}` (`debiased_coarse/` inserted after the method on the `*_debiased_coarse` entries); ensemble labels differ by scenario (CESM historical `r1i1p1f1`…, others `001`…; UKESM historical `u-by791`), so `metadata.defaults_by.scenario` sets the ensemble default. `version` → `args.ref` pins the release branch (`v1.0.0`). Audit them with `python scripts/bucket_audit.py --only <entries>` (a full audit without hub credentials would downgrade the hub entries in the fixture).
- `reflective_geomip` is the public Reflective GeoMIP store on Source Cooperative (`s3://us-west-2.opendata.source.coop/reflective/geomipzarr`, consolidated Zarr v3, `anon: true`): groups are `{model}/{scenario}/{realm}/{frequency}` (`atmos_2d` only; `month` or `day`), CMOR variable names. Member labels differ by model and scenario (UKESM even between SSP2-4.5 `f1` and G6 `f2`), so `ensemble` defaults to `'all'` and selects directly along `member` (no `value_map`). A defaulted `frequency` recovers to the only group present (e.g. UKESM1-1/G6-1.5K-MCB is day-only).
- Entry stability (`stable`/`experimental`) lives in `migration_matrix.yaml`. The three `*_g6_1p5k_sai` entries, `cesm2_waccm6_gauss_historical` (GAUSS) and `reflective_geomip` are experimental.
- Credentials: the four ARISE entries are public (`anon: true`); the Reflective hub buckets (`s3://reflective-*`) need AWS credentials (env or `~/.aws`) and are effectively hub-only — access failures on them (no credentials, 403, IMDS timeout) are converted to a hub-specific `MissingCredentialsError` in `CatalogSource._hub_access_error()`, including during discovery (never an empty scan); `r2://` URLs need `CLOUDFLARE_R2_ACCOUNT_ID` (or `CLOUDFLARE_ACCOUNT_ID`) — missing credentials raise `MissingCredentialsError` naming the fix.
- CESM2-WACCM historical/ssp245 derive `ensemble_id` filename ids from `ensemble` via `metadata.value_map` (`r1` → `001`); users cannot pass `ensemble_id` directly.
- Tests use the real packaged `data-catalog.yaml` through the real registration path and mock storage I/O only; `pytest` needs no network or cloud credentials.
- The wheel ships `data-catalog.yaml`, `migration_matrix.yaml`, and `py.typed`; publishes are gated on green tests (TestPyPI from `main`, PyPI from tags).
