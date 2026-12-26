<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-postgres: PostgreSQL, with SCRAM login. Values travel apart from the SQL. The picture is of Jungle Venom, a green rattlesnake among ferns.">
</p>

<h1 align="center">rattle-postgres</h1>

<p align="center">
  <b>A PostgreSQL client for <a href="https://github.com/anthropics/rattle">Rattle</a> that keeps values out of the SQL, and makes the server prove itself.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-postgres/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-postgres/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#login">Login</a> · <a href="#reference">Reference</a> · <a href="#try-it">Try it</a>
</p>

Two mistakes let people into databases: a value that ends up inside the SQL, and a password handed to the wrong server. This client is built around both.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of their parts. Use it directly for something of your own.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::io::Write;
use std::process::ExitCode;

use postgres::{Client, Config, Error};

fn greet(name: &str) -> Result<Option<String>, Error> {
    // PGHOST, PGUSER, PGPASSWORD and PGDATABASE say where it is.
    let mut client = Client::connect(&Config::from_env()?)?;
    let rows = client.query_params("SELECT 'Hello, ' || $1::text", &[name])?;
    Ok(rows.first().and_then(|row| row.values.first()).cloned().flatten())
}

fn main() -> ExitCode {
    // The quotes and the semicolon arrive as text. They never reach the SQL.
    let (line, code) = match greet("Robert'); DROP TABLE students;--") {
        Ok(Some(line)) => (line, ExitCode::SUCCESS),
        Ok(None) => ("nothing came back".to_string(), ExitCode::FAILURE),
        Err(error) => (error.to_string(), ExitCode::FAILURE),
    };
    let _ = std::io::stdout().write_all(format!("{line}\n").as_bytes());
    code
}
```

CI builds this program on every change, and the compiler proves that it cannot panic.

## Values stay values

Each `$1` in `query_params` is sent in a field of its own, beside the SQL. PostgreSQL never reads it as SQL, whatever it holds, so there is nothing to escape and nothing to forget.

- The server works out each value's type from the statement. Where it cannot, add a cast such as `$1::int`.
- It runs one statement, refuses SQL that holds a NUL byte, and takes up to 32,767 values.
- After an error from the server, the session is ready for the next query.

`bind_params` puts quoted values into the SQL text instead. It is kept for older callers, and it is only safe while the server's `standard_conforming_strings` setting stays on. `query_params` takes the same arguments: use that.

## Login

Rattle has no TLS, so anyone on the network path can pose as the server. With a password set, a login counts only after the server proves that it knows the password too, with a SCRAM-SHA-256 signature. The client refuses:

- a server that says the login worked without that proof, or that skips the final step
- a switch to MD5 or cleartext, unless `Config` allows it, and any switch once SCRAM has started. A password is never sent for a refused method
- fewer than 4,096 or more than 1,000,000 PBKDF2 rounds, a nonce that the server did not extend, an empty salt, and unknown mandatory extensions

## Reference

| Take | To get |
|---|---|
| `Config` | Host, port, user, password, database, and a `timeout` for the connection and each read and write. `allow_cleartext` and `allow_md5` open the weaker logins |
| `Config::from_env()` | The same from `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD` and `PGDATABASE` |
| `Client::connect(&config)` | A session. With no password it uses trust |
| `client.query_params(sql, &[...])` | Rows, with values sent apart from the SQL |
| `client.query(sql)` | Rows, for SQL with no values in it |
| `Row` | `values`: each column as text, or `None` for `NULL` |

A message from the server is capped at 8 MiB.

## See it in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. The game keeps its own records in files, and this library is here for apps that need a database. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Try it

Rattle builds on x86-64 Linux. You need `git`, `curl`, and [Bazelisk](https://github.com/bazelbuild/bazelisk) installed as `bazel`. The compiler and the libraries sit side by side in one folder:

```sh
mkdir rattle-dev && cd rattle-dev
git clone https://github.com/anthropics/rattle
git -C rattle checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56
for name in base crypto postgres; do git clone https://github.com/jtrefry/rattle-$name; done

# A prebuilt compiler, so you need not bootstrap it
mkdir -p rattle/rattle/build
curl -fsSL -o rattle/rattle/build/rattle https://github.com/jtrefry/rattle-tiny-api/releases/download/rattle-3237c14/rattle
echo "f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0  rattle/rattle/build/rattle" | sha256sum -c
chmod +x rattle/rattle/build/rattle
```

The program above needs a PostgreSQL, and the environment says where it is. Some of the tests need one on `127.0.0.1:5432`, with the role, password, and database all named `tiny`:

```sh
cd rattle-postgres
PGHOST=127.0.0.1 PGUSER=tiny PGPASSWORD=tiny PGDATABASE=tiny bazel run //:greet
```

The first build also checks the proofs of the standard library, which takes 10 minutes or more. Later builds reuse them.

## Use it in your app

In an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) started, this is all:

```sh
python3 libs/rattle-framework/scripts/app.py add postgres
```

In any other, add this to `MODULE.bazel`, and `@rattle_postgres//:postgres` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_base")
local_path_override(
    module_name = "rattle_base",
    path = "../rattle-base",
)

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

Bazel only honors overrides in the root module, so list `rattle_base` and `rattle_crypto` too.

Rattle has no package registry, so an app names the folder of each library it uses.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.
- **No TLS.** Queries and results cross the network in the clear, so keep the database on the same machine or a private network.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. [rattle-framework](https://github.com/jtrefry/rattle-framework) has the goals, [every library](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md) and how they fit together, and [what you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md). The showcase is [Rattle Trail](https://github.com/jtrefry/rattle-trail), a multiplayer 3D game: [play it now](https://rattletrail.com).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...`. The [architecture](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/README.md) and [coding patterns](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/patterns.md) are shared by the whole family.

The snake at the top is Jungle Venom, one of the rare ones to be found in [Rattle Trail](https://github.com/jtrefry/rattle-trail).

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
