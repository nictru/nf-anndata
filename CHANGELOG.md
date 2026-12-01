# Changelog

All notable changes to nf-anndata will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update GitHub Actions for Node.js 24 and pin each action to a full commit SHA.

## [0.5.5] - 2026-12-01

### Fixed

- Fix AnnData and DataFrame property access on Nextflow 26.11.0-edge, including reading observation columns with `ad.obs.get(column).data`. ([#20](https://github.com/nictru/nf-anndata/issues/20))

## [0.5.4] - 2026-11-23

### Fixed

- Publish remote H5AD cache files only after the download completes, so concurrent readers cannot open a partial file and failed downloads can be retried.

## [0.5.3] - 2026-10-13

### Added

- **Zarr v3 read support** — local `.zarr` AnnData stores written in Zarr format v3 (e.g. anndata with `zarr_write_format=3`) can now be read; v3 nodes are recognised via `zarr.json`
- **Zarr v3 strings in patched zarr-java** — v3 `string` data type and `vlen-utf8` array-to-bytes codec added to `deps/zarr-java`
- **`.v3.zarr` fixtures and parity tests** — every test case now also has a Zarr v3 fixture (`*.v3.zarr`); the per-fixture tests run on a new `zarr3` backend and an h5ad vs Zarr v3 parity test was added

### Changed

- **Upgraded zarr-java to 0.3.1** — merge upstream zarr-java 0.3.1 into the patched `deps/zarr-java` fork (local artifact `0.3.2-SNAPSHOT`) while keeping vlen-utf8 support for AnnData string arrays

### Fixed

- **Zarr directory detection** — `AnnDataStore.open` now checks `.zgroup` as a regular file (it previously used `Files.isDirectory`) and also accepts `zarr.json`
- **Multi-chunk vlen-utf8 strings** — fixed reading and writing of string arrays spanning multiple chunks in the patched zarr-java

## [0.5.2] - 2026-08-02

### Changed

- **Upgraded jhdf** — bump the patched `deps/jhdf` fork to upstream v0.13.0 while keeping the empty shuffle `filterData` / chunked-dataset fixes for R-generated h5ad files
- **Upgraded zarr-java** — bump the patched `deps/zarr-java` fork to upstream 0.2.0 (local artifact `0.2.1-SNAPSHOT`) while keeping v2 vlen-utf8 support for AnnData string arrays

### Fixed

- **Nullable string arrays (anndata 0.13)** — `obs`/`var` indices and columns encoded as `nullable-string-array` (`values` + `mask`) are now decoded correctly instead of being misread as categorical groups. This restores compatibility with files written under anndata 0.13 / pandas nullable strings.

## [0.5.1] - 2026-06-02

### Added

- **End-to-end remote staging test** — `AnnDataPluginRemoteTest` installs the plugin and runs Nextflow with a remote h5ad URL to catch PF4J/Guava classloader conflicts that Gradle unit tests miss

### Fixed

- **Remote h5ad staging classloader conflict** — exclude Guava from the plugin bundle so `CacheHelper.hasher()` uses Nextflow's classpath instead of triggering a PF4J `LinkageError` when staging remote files

## [0.5.0] - 2026-05-28

### Added

- **Zarr backend support** — load local `.zarr` AnnData stores in addition to `.h5ad` files; backend is selected automatically from the path
- **Backend-neutral store layer** — `AnnDataStore` / `StoreGroup` / `StoreArray` abstractions isolate HDF5 and Zarr I/O from plugin logic
- **h5ad/zarr parity tests** — paired fixtures and cross-backend assertions for structure, indices, and metadata

## [0.4.1] - 2026-03-16

### Added

- **`yaml` property on `AnnData`** (breaking change from 0.4.0) — now returns a `Map<String, Object>` instead of a YAML string. nf-test serialises Maps as pretty-printed JSON, so snapshot assertions are rendered cleanly with each field on its own line:
  ```groovy
  assert path(output).anndata().yaml == snapshot.match()
  ```

### Fixed

- **Categorical group indices** — `obs` and `var` indices stored as a categorical HDF5 group (`encoding-type: categorical`, with `categories` + `codes` children) are now decoded correctly instead of throwing a `ClassCastException`. This affects h5ad files produced by tools that write a `pd.CategoricalIndex` as the obs/var index.

## [0.4.0] - 2026-03-23

### Added

- **`yaml` property on `AnnData`** — returns a structured YAML summary of the AnnData object (dimensions, obs/var column names, available layers/obsm/varm/obsp/varp/uns keys). Designed for nf-test snapshot assertions:
  ```groovy
  assert path(output).anndata().yaml == snapshot.match()
  ```

- **Support for R-generated h5ad files (e.g. decontX output)**
  - Variable-length byte string indices written by R's `rhdf5` package are now correctly decoded to strings
  - `int64` categorical codes (used by R vs `int8` in Python) are handled correctly
  - CSC sparse matrices and empty `obsm`/`varm`/`obsp`/`varp` groups are supported

## [0.3.4] - 2026-03-17

### Added

- **Support for R-generated h5ad files (e.g. decontX output)**
  - Variable-length byte string indices written by R's `rhdf5` package are now correctly decoded to strings
  - `int64` categorical codes (used by R vs `int8` in Python) are handled correctly
  - CSC sparse matrices and empty `obsm`/`varm`/`obsp`/`varp` groups are supported

## [0.3.3] - 2026-03-16

### Added

- **Support for chunked HDF5 datasets**
  - h5ad files using HDF5 chunked storage layout are now read correctly
  - Previously, chunked datasets would fail or return incorrect data

- **Test coverage for internally gzip-compressed h5ad files**
  - Added test files `compression_gzip.h5ad` and `compression_gzip_high.h5ad` to verify that reading gzip-compressed HDF5 datasets works correctly
  - Note: This refers to internal HDF5 dataset compression, not externally gzipped files (`.h5ad.gz`)

## [0.3.2] - 2026-01-29

### Fixed

- **Fixed SLF4J classloader conflict warning** when using nf-anndata in Nextflow pipelines
  - Excluded `slf4j-api` from runtime classpath to prevent conflict with Nextflow's logging implementation
  - The warning "SLF4J(E): A service provider failed to instantiate... LogbackServiceProvider not a subtype" no longer appears

## [0.3.1] - 2026-01-27

### Fixed

- **Fixed OutOfMemoryError for large S3 files** ([#6](https://github.com/nictru/nf-anndata/issues/6))
  - S3-backed files were being loaded entirely into memory, causing `OutOfMemoryError` for files larger than ~2GB
  - Root cause: When `workDir` is remote (e.g., S3), the staging directory was also remote, triggering Nextflow's `S3FileSystemProvider.newByteChannel()` which buffers the entire file in memory
  - Now stages remote files to a local temporary directory (`/tmp/nf-anndata-cache/`) using efficient streaming download via AWS TransferManager

### Changed

- **Improved remote file staging**
  - Staging now uses `FilesEx.copyTo()` which leverages provider-specific optimizations (e.g., AWS TransferManager for S3)
  - Cache is based on file path hash only, allowing reuse across pipeline runs on the same machine
  - Staged files are automatically cleaned up when the Nextflow session ends
  - Thread-safe concurrent access handling with proper lock management

## [0.3.0] - 2026-01-19

### Added

- **Automatic remote file staging** - Remote files (S3, GCS, Azure, HTTP, HTTPS, FTP) are now automatically staged to local storage before reading
  - Uses Nextflow's built-in `FileHelper.getLocalCachePath()` for efficient caching
  - Cached files are reused across tasks within the same session
  - No need to manually stage files or use dummy processes

### Fixed

- Fixed `UnsupportedOperationException: Position operation not supported` error when reading h5ad files from remote storage

## [0.2.3] - 2026-01-18

### Changed

- Test release to verify automated release workflow

## [0.2.2] - 2026-01-18

### Changed

- Refactored CI workflows to eliminate redundancy using reusable workflows

## [0.2.1] - 2026-01-18

### Changed

- Test release to verify automated release workflow

## [0.2.0] - 2026-01-18

### Added

- **DataFrame Index API** - New `index` property on DataFrames (similar to pandas)
  - `index.unique()` - Get unique values in the index
  - `index.n_unique()` - Get number of unique index values
  - `index.contains(value)` - Check if a value exists in the index
  - `index.name` - Get the name of the index column
  - `index.values` - Get all index values as array
  - `index.size()` - Get the number of elements in the index

- **Support for all h5ad data types**
  - Categorical columns (ordered and unordered)
  - Nullable integers and booleans with proper null handling
  - All numeric types (int8, int16, int32, int64, uint8, float32, float64)
  - Boolean columns
  - String columns
  - Unicode characters in indices and values

- **Support for various h5ad structures**
  - Named indices (custom index column names)
  - Integer indices (stored as strings)
  - Empty observations/variables
  - Optional X matrix (X can be None)
  - Sparse matrices (CSR, CSC)
  - Dense matrices (float32, float64)

- **Comprehensive test suite**
  - 175+ test cases covering all supported features
  - Tests against real-world data (pbmc3k_processed.h5ad)

### Changed

- `DataFrameColumn.unique()` is now a method instead of a property (use `column.unique()` instead of `column.unique`)
- Improved error messages for missing columns and invalid data types

### Fixed

- Fixed handling of categorical codes stored as different integer types (byte, short, int, long)
- Fixed boolean mask handling for nullable columns
- Fixed index reading for named indices (reading `_index` attribute)

## [0.1.0] - 2025-01-01

### Added

- Initial release
- Basic AnnData file reading
- Access to `n_obs`, `n_vars` dimensions
- Access to `obs` and `var` DataFrames
- Access to `obs_names` and `var_names`
- Access to keys of `layers`, `obsm`, `varm`, `obsp`, `varp`, `uns`
- DataFrame column access with `get(columnName)`
- Column unique values with `n_unique()`
- Nextflow plugin integration with `anndata()` function

[0.5.5]: https://github.com/nictru/nf-anndata/compare/v0.5.4...v0.5.5
[0.5.4]: https://github.com/nictru/nf-anndata/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/nictru/nf-anndata/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/nictru/nf-anndata/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/nictru/nf-anndata/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/nictru/nf-anndata/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/nictru/nf-anndata/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/nictru/nf-anndata/compare/v0.3.4...v0.4.0
[0.3.4]: https://github.com/nictru/nf-anndata/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/nictru/nf-anndata/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/nictru/nf-anndata/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/nictru/nf-anndata/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/nictru/nf-anndata/compare/v0.2.3...v0.3.0
[0.2.3]: https://github.com/nictru/nf-anndata/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/nictru/nf-anndata/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/nictru/nf-anndata/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/nictru/nf-anndata/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/nictru/nf-anndata/releases/tag/v0.1.0
