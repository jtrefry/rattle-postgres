# rattle-postgres

PostgreSQL client over TCP for [Rattle](https://github.com/anthropics/rattle).

This library is part of [Rattle Tiny API](https://github.com/jtrefry/rattle-tiny-api). Goals, architecture, and coding patterns live in that repository:

- [Architecture](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/README.md)
- [Coding patterns](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/patterns.md)
- [Library plan](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/plans/libraries.md)

This crate has no matching Axum crate. It speaks the PostgreSQL frontend protocol.

## Public API

This slice covers:

- `Config` with host, port, user, password, and database
- `Client::connect` and `Client::query`
- `Row` values as optional strings
- `bind_params` and `quote_literal` for `$1` text parameters
- Trust, cleartext, MD5, and SCRAM-SHA-256 authentication
- Backend messages capped at 8 MiB. A failed query drains until the session is ready again.

## Clone

Develop on x86-64 Linux. Sibling clones under one parent folder are the local Bazel layout:

```
git clone https://github.com/anthropics/rattle.git
git clone https://github.com/jtrefry/rattle-postgres.git
git clone https://github.com/jtrefry/rattle-tiny-api.git
```

On the VM those folders live under `/home/j`. `MODULE.bazel` points `rattle` at `../rattle/rattle`.

## Build and test

```
bazel test //:postgres_test
```

A faster unproved build of the library:

```
bazel build //:postgres_unproved
```

The IO tests expect PostgreSQL on `127.0.0.1:5432` with role `tiny`, password `tiny`, and database `tiny`.

## Use from another Bazel module

```
bazel_dep(name = "rattle_postgres")
local_path_override(
    module_name = "rattle_postgres",
    path = "../rattle-postgres",
)
```

Then depend on `@rattle_postgres//:postgres`.

## Publishing

Rattle has no official crate registry. Publish this library by tagging a GitHub release, such as `v0.1.0`. Consumers depend on that git revision with Bazel. Local builds use the sibling clone.

## License

MIT License. See [LICENSE](LICENSE).
