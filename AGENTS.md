[//]: # (Copyright (c) 2026 by Delphix. All rights reserved.)

# AGENTS.md

This file provides guidance to AI agents when working with code in this repository.

## Project Overview

The Delphix Virtualization SDK (vSDK) is a Python framework for building custom data source plugins for the Delphix Dynamic Data Platform. Plugins ingest data from a source system (creating a dSource) and provision virtual copies of that data (VDBs) to target environments.

The SDK is distributed as five Python packages. It communicates with the Delphix Engine via gRPC using protobuf messages defined in a companion package (`dvp-api`) maintained in the `dlpx-app-gate` repository (`server/virtualizationApi/`).

## Repository Structure

```
virtualization-sdk/
├── common/        # dvp-common — shared base classes and utilities
├── libs/          # dvp-libs — remote execution helpers
├── platform/      # dvp-platform — plugin decorator API
├── tools/         # dvp-tools — CLI (dvp build, dvp upload, dvp init, dvp download-logs)
├── dvp/           # dvp — meta-package; installs the four packages above
├── docs/          # MkDocs documentation source (published to developer.delphix.com)
├── bin/           # Build, test, and release scripts
└── .github/       # GitHub Actions workflows
```

## The Five Python Packages

All five packages share a single version number and are always versioned and released together.

| Package | Source | Role |
|---------|--------|------|
| `dvp-common` | `common/` | Shared types: `RemoteConnection`, credential classes, base exceptions |
| `dvp-libs` | `libs/` | Remote execution wrappers: `run_bash()`, `run_powershell()`, `run_expect()`, `run_sync()`, credential helpers |
| `dvp-platform` | `platform/` | Plugin decorator API: `Plugin` class, operation decorators, source/mount data classes |
| `dvp-tools` | `tools/` | CLI tooling |
| `dvp` | `dvp/` | Meta-package that depends on all four above at the same version |

## dvp-api Dependency

`dvp-common`, `dvp-libs`, and `dvp-platform` all hard-pin a specific version of `dvp-api` in their `setup.py` files. `dvp-api` contains the gRPC/protobuf stubs for communicating with the Delphix Engine and is published to TestPyPI from the `dlpx-app-gate` repository.

**All three `setup.py` files (`common/`, `libs/`, `platform/`) must be updated together when the `dvp-api` version changes.**

### pip.conf for development virtualenvs

Because `dvp-api` is on TestPyPI (not main PyPI), every development virtualenv needs:

```ini
# <virtualenv-root>/pip.conf
[install]
index-url=https://pypi.org/simple/
extra-index-url=https://test.pypi.org/simple/
```

### Using a locally built dvp-api wheel

When iterating against an unreleased `dvp-api`, point the `setup.py` files to the locally built wheel using a `file://` reference instead of the TestPyPI pin. **Revert this before committing — the `file://` reference must never appear in a PR.**

## Build Commands

```bash
# Build all packages (install deps + editable install for each)
sh bin/build_project.sh -b

# Build a specific package only
sh bin/build_project.sh -b -m tools

# Run all unit tests across all packages
sh bin/build_project.sh -t

# Run tests for a specific package
sh bin/build_project.sh -t -m platform

# Run tests directly inside a package directory
python -m pytest src/test/python

# Run with coverage (combines reports across all packages)
sh bin/build_project.sh -c

# Run flake8 linting
sh bin/build_project.sh -f

# Editable install for fast CLI iteration
cd tools && pip install -e .
```

## Versioning

All five packages are versioned together using `bump2version`. The version string is maintained in five `VERSION` files and one test constant, all declared in `.bumpversion.cfg`.

```bash
bumpversion dev       # increments dev suffix (e.g. dev3 → dev4)
bumpversion patch     # increments patch
bumpversion minor     # increments minor
bumpversion major     # increments major
bumpversion release   # removes dev suffix (promotes to release)
```

**After bumping, manually update `DVP_VERSION` in `tools/src/test/python/dlpx/virtualization/_internal/test_package_util.py`** — this constant is not automatically updated by `bumpversion` and the test will fail if it drifts.

### Files tracked by bumpversion

- `dvp/src/main/python/dlpx/virtualization/VERSION`
- `common/src/main/python/dlpx/virtualization/common/VERSION`
- `platform/src/main/python/dlpx/virtualization/platform/VERSION`
- `libs/src/main/python/dlpx/virtualization/libs/VERSION`
- `tools/src/main/python/dlpx/virtualization/_internal/VERSION`
- `tools/src/test/python/dlpx/virtualization/_internal/test_package_util.py` (version constant)

## Release Process

### Automated — GitHub Actions

Pushing a commit that changes any `VERSION` file to `master`, `develop`, or `release` triggers `.github/workflows/publish-python-packages.yml`, which builds all five packages and publishes them to TestPyPI using the `VSDK_PYPI_TOKEN` secret.

### Manual — Delphix Artifactory

```bash
sh bin/upload.sh          # publish to Artifactory dev repo
sh bin/upload.sh --prod   # publish to Artifactory production repo
```

Requires `ARTIFACTORY_PYPI_USER` and `ARTIFACTORY_PYPI_PASS` environment variables. Reads the version from `.bumpversion.cfg`.

## Architecture

### Protobuf Abstraction

Plugin authors never interact with protobuf directly. The wrapper packages (`dvp-common`, `dvp-libs`, `dvp-platform`) translate between Python objects and the raw gRPC/protobuf messages from `dvp-api`. All engine communication is via a local gRPC channel.

### Plugin Decorator Pattern

The `Plugin` class in `platform/_plugin.py` is the entry point. It exposes four operation groups as properties — `discovery`, `linked`, `virtual`, `upgrade` — each backed by an operations class. Methods on these classes are decorators that plugin authors apply to their implementation functions.

Each decorator saves the implementation in an internal property and returns the original function unchanged. The operations class exposes corresponding `_internal_*` wrappers used by the engine-side gRPC server to handle protobuf conversion, input validation, and response building.

### Operation Groups

| Group | Operations class | Decorator namespace |
|-------|-----------------|-------------------|
| Discovery | `_discovery.py` | `@plugin.discovery.*` |
| Linked source | `_linked.py` | `@plugin.linked.*` |
| Virtual source | `_virtual.py` | `@plugin.virtual.*` |
| Data migration | `_upgrade.py` | `@plugin.upgrade.*` |

All defined operation constants are enumerated in `platform/operation.py`.

### Namespace Packages

All packages share the `dlpx.virtualization` namespace using `pkgutil.extend_path` in each `__init__.py`. This allows `dvp-platform`, `dvp-libs`, and `dvp-common` to be installed as separate packages while sharing the same import namespace.

The `platform/__init__.py` re-exports all public symbols — only symbols exported here are part of the plugin author API surface.

### CLI (dvp-tools)

Entry point: `dlpx.virtualization._internal.cli:delphix_sdk` (registered in `tools/setup.cfg`).

Built with [Click](https://click.palletsprojects.com/). `cli.py` is the single source of truth for command definitions. It must contain only Click declarations and a single delegation call per command — all business logic goes in modules under `commands/`.

Key internal modules in `tools/src/main/python/dlpx/virtualization/_internal/`:

| Module | Purpose |
|--------|---------|
| `cli.py` | Click command group and subcommands |
| `commands/build.py` | Plugin build: config validation, codegen, dependency packaging |
| `commands/upload.py` | HTTP upload to engine REST API with job polling |
| `commands/initialize.py` | Plugin scaffold generation |
| `commands/download_logs.py` | Log retrieval from engine |
| `codegen.py` | Swagger-based Python class generation from plugin JSON schemas |
| `plugin_util.py` | Plugin config YAML parsing and validation |
| `plugin_validator.py` | Validates required decorators are present in plugin code |
| `plugin_importer.py` | Dynamic import and validation of plugin modules |
| `plugin_dependency_util.py` | Dependency resolution and packaging |
| `schema_validator.py` | JSON schema validation |
| `delphix_client.py` | HTTP client for Delphix Engine REST API |
| `exceptions.py` | CLI exception hierarchy |
| `const.py` | Constants (host types, ingestion strategies) |
| `click_util.py` | Custom Click extensions |
| `package_util.py` | Package version and metadata helpers |
| `logging_util.py` | Logging configuration |
| `file_util.py` | File system utilities |

CLI global flags: `-v`/`--verbose` (up to 3×), `-q`/`--quiet` (up to 3×). User config: `~/.dvp/config` — supports `[defaults]` section (engine, user, password) and `[dev]` section (`vsdk_root` for local wrapper builds).

## Exception Hierarchy

Each package defines its own exception layer. All exceptions expose a `.message` property.

- **`tools`**: `UserError` (user-facing, actionable) and `SDKToolingError` (internal SDK errors)
- **`platform`**: `PlatformError` and its subtypes for operation validation, return type mismatches, and decorator misuse
- **`common`**: `PluginRuntimeError` and `IncorrectTypeError` (base types reused by platform and libs)
- **`libs`**: `LibraryError` and `PluginScriptError` for remote execution failures

## Code Conventions

- **Python version**: Python 3.11 only — enforced at CLI startup and in CI
- **Line length**: 88 characters (flake8)
- **Formatter**: yapf
- **License**: Apache 2.0 — all source files require a Delphix copyright header
- **Naming**: Private implementation files and modules are prefixed with `_`
- **Proto conversion**: Data classes that wrap protobuf messages implement `to_proto()` and `from_proto()` methods
- **Commit format**: `Fixes #<issue-id> <title>` with optional description (max 72 chars/line)
- **PR requirements**: All GitHub Actions checks must pass; code owner approval required

## Testing

Tests live at `<package>/src/test/python/` and are run with pytest.

```bash
python -m pytest src/test/python                         # all tests in a package
python -m pytest src/test/python -k "test_name"          # single test
sh bin/build_project.sh -t                               # all packages
sh bin/build_project.sh -c                               # with coverage
```

### Patterns

- **Fixtures**: Defined in `conftest.py` at each package's test root. The `tools` conftest is extensive — it provides fixtures for plugin configs, schema files, artifact files, and all definition types
- **Fake plugins**: `tools/src/test/python/.../fake_plugin/` contains valid and error-case plugin files used for end-to-end build/upload tests
- **Monkeypatching**: Used to mock external calls (HTTP, filesystem, subprocess)
- **Temporary directories**: Use the `tmpdir` fixture for filesystem tests

### CI

`.github/workflows/pre-commit.yml` runs on PRs to `master`, `develop`, and `release`. Runs pytest on Python 3.11 across Ubuntu, macOS, and Windows for all packages. Flake8 runs on Ubuntu only. `dvp-api` is fetched from TestPyPI during CI.

`.github/workflows/publish-docs.yml` deploys documentation to `developer.delphix.com` via GitHub Pages when changes land on the latest docs branch.

## Adding a New CLI Command

1. Add a Click command function to `cli.py` decorated with `@delphix_sdk.command()` — the method name becomes the command name
2. Implement all logic in a new module under `commands/`
3. Add tests in `tools/src/test/python/.../commands/`

## Adding a New Plugin Operation

1. Add the operation constant to `platform/operation.py`
2. Add the decorator method and `_internal_*` wrapper to the appropriate operations class
3. Export new public symbols from `platform/__init__.py` if they belong to the plugin author API
4. Add tests in `platform/src/test/python/`
5. Update `plugin_validator.py` if the operation should be required for a valid plugin
