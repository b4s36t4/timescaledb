# AGENTS.md

## Cursor Cloud specific instructions

### Overview

TimescaleDB is a PostgreSQL extension (written in C) for high-performance time-series analytics. It compiles into shared libraries loaded by a PostgreSQL server. There is no standalone application—the "running service" is PostgreSQL with the TimescaleDB extension loaded.

### System dependencies (pre-installed in snapshot)

- PostgreSQL 17 with dev headers (`postgresql-17`, `postgresql-server-dev-17`)
- `libssl-dev`, `clang-format`, `tzdata-legacy`
- CMake 3.28+, GCC 13

### Build and install

```bash
cd /workspace
BUILD_FORCE_REMOVE=true ./bootstrap -DCMAKE_BUILD_TYPE=Debug
cd build && make -j$(nproc)
sudo make install
```

After installing, restart PostgreSQL so it picks up the new shared library:

```bash
sudo pg_ctlcluster 17 main restart
```

### PostgreSQL configuration

`shared_preload_libraries = 'timescaledb'` is set in `/etc/postgresql/17/main/postgresql.conf`. This is required for TimescaleDB to function.

### Starting PostgreSQL

```bash
sudo pg_ctlcluster 17 main start
```

Check it is running: `sudo -u postgres pg_isready`

### Running tests

```bash
cd /workspace/build
make regresscheck PGUSER=postgres        # 95 SQL regression tests
make isolationcheck PGUSER=postgres      # 12 isolation/concurrency tests
make installcheck PGUSER=postgres        # all of the above combined
```

Tests use `pg_regress` / `pg_isolation_regress` and spin up a temporary PostgreSQL instance on a non-default port. The `PGUSER=postgres` env var is required.

### Lint checks

- **License check:** `cd /workspace/build && make licensecheck`
- **Code formatting:** `bash /workspace/scripts/clang_format_all.sh` (uses clang-format; check `git diff` for violations)
- **Style guide:** see `docs/StyleGuide.md`

### Gotchas

- Ubuntu 24.04 ships `tzdata` without legacy timezone names (e.g. `US/Pacific`). The `tzdata-legacy` package must be installed or test cluster startup fails with `"invalid value for parameter TimeZone"`.
- The `bootstrap` script is interactive when `./build` already exists. Use `BUILD_FORCE_REMOVE=true ./bootstrap ...` in scripts to avoid the prompt.
- After `make install`, you must restart PostgreSQL (`sudo pg_ctlcluster 17 main restart`) for shared library changes to take effect—hot reload does not apply to C extensions.
