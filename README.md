# rattle-postgres

PostgreSQL client over TCP for [Rattle](https://github.com/anthropics/rattle).

**Building an app?** This is one of the parts. Start with [Rattle Web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [Rattle Tiny API](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs: frameworks for building with AI, where the compiler checks the work.

This library is part of [Rattle Tiny API](https://github.com/jtrefry/rattle-tiny-api). Goals, architecture, and coding patterns live in that repository:

- [Architecture](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/README.md)
- [Coding patterns](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/patterns.md)
- [Library plan](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/plans/libraries.md)

This crate has no matching Axum crate. It speaks the PostgreSQL frontend protocol.

## Public API

This slice covers:

- `Config` with host, port, user, password, database, timeout, `allow_cleartext`, and `allow_md5`
- `Client::connect` and `Client::query`
- `Client::query_params` for `$1` text parameters sent apart from the SQL, through the extended query protocol
- `Row` values as optional strings
- `bind_params` and `quote_literal`, which quote `$1` text parameters into the SQL, kept for existing callers
- SCRAM-SHA-256 authentication, using [`rattle-crypto`](https://github.com/jtrefry/rattle-crypto), and trust when no password is set. Cleartext and MD5 only when `Config` allows them
- Backend messages capped at 8 MiB. A failed query drains until the session is ready again.

## Query parameters

Use `query_params` for any value that came from outside the program:

```rust
let rows = client.query_params("SELECT body FROM records WHERE id = $1", &[id])?;
```

It sends Parse, Bind, Execute, and Sync. Each value is a length-prefixed protocol field, so the server never reads it as SQL, whatever it holds. The server infers each parameter's type from the statement; cast where it cannot, as in `$1::int`. It runs one statement, refuses SQL that holds a NUL byte, and caps a call at `MAX_PARAMS` (32,767) values. After a server error, the session is ready for the next query.

`bind_params` quotes values into the SQL text instead. Its quoting is tested, but it depends on the server's `standard_conforming_strings` setting staying on. Move callers to `query_params`: the arguments are the same.

## Login security

Rattle has no TLS, so anyone on the network path can pose as the server. With a password set, the client accepts a login only after the server proves it knows the password with a SCRAM-SHA-256 signature, checked in constant time. It refuses:

- a server that says the login worked without that proof, or that skips the final step
- a switch to MD5 or cleartext, unless `Config` allows it, and any switch once SCRAM has started. A password is never sent for a refused method
- fewer than 4,096 or more than 1,000,000 PBKDF2 rounds, a nonce the server did not extend, an empty salt, and unknown mandatory extensions

Keep the database on loopback or a private network: queries and results still cross in the clear.

## Clone

Develop on x86-64 Linux. Sibling clones under one parent folder are the local Bazel layout:

```
git clone https://github.com/anthropics/rattle.git
git clone https://github.com/jtrefry/rattle-crypto.git
git clone https://github.com/jtrefry/rattle-postgres.git
git clone https://github.com/jtrefry/rattle-tiny-api.git
```

`MODULE.bazel` points `rattle` at `../rattle/rattle` and `rattle_crypto` at `../rattle-crypto`.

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
bazel_dep(name = "rattle_crypto")
local_path_override(
    module_name = "rattle_crypto",
    path = "../rattle-crypto",
)

bazel_dep(name = "rattle_postgres")
local_path_override(
    module_name = "rattle_postgres",
    path = "../rattle-postgres",
)
```

Bazel only honors overrides in the root module, so list `rattle_crypto` too.

Then depend on `@rattle_postgres//:postgres`.

## Publishing

Rattle has no official crate registry. Publish this library by tagging a GitHub release, such as `v0.1.0`. Consumers depend on that git revision with Bazel. Local builds use the sibling clone.

## License

MIT License. See [LICENSE](LICENSE).
