<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-postgres: A PostgreSQL client that stops SQL injection. The picture is of Jungle Venom, a green rattlesnake among ferns.">
</p>

<h1 align="center">rattle-framework-postgres</h1>

<p align="center">
  <b>A PostgreSQL client for <a href="https://github.com/anthropics/rattle">Rattle</a> that protects you from SQL injection.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-postgres/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-postgres/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#add-it-to-your-app">Add it to your app</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

This library connects to a PostgreSQL database and runs your SQL. You write `$1` in the SQL where a value belongs, and pass the values separately.

If you only want to save and load records, [rattle-framework-store-postgres](https://github.com/jtrefry/rattle-framework-store-postgres) is easier, and you do not need to write any SQL.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. You can add this library to either one.

## Why it is built this way

If a program puts a visitor's text directly into an SQL command, the visitor can change what the command does. This is called SQL injection, and it is one of the oldest and most damaging security bugs. When values are sent separately, PostgreSQL never treats them as SQL, so there is nothing to escape and nothing to forget.

The library also checks the server. Rattle does not support TLS yet, so another machine on the network could pretend to be your database. With a password, the library continues only after the server has proven that it knows the password too.

## An example

This program sends the database a name that contains SQL.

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

The database greets `Robert'); DROP TABLE students;--` by that name, and nothing is dropped. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is included

| Name | What it does |
|---|---|
| `Config::from_env()` | Reads the usual settings from the environment: `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD` and `PGDATABASE` |
| `Config` | The same settings, set in your code, and a `timeout` for connecting, reading and writing |
| `Client::connect(&config)` | Connects to the database |
| `client.query_params(sql, &[...])` | Runs SQL with values, and returns the rows |
| `client.query(sql)` | Runs SQL that has no values in it |
| `Row` | One row. `values` has each column as text, or `None` for `NULL` |

## Good to know

- PostgreSQL works out the type of each value from your SQL. If it cannot, tell it the type, as in `$1::int`.
- `query_params` runs one SQL statement at a time, with up to 32,767 values.
- After an error from the database, you can keep using the connection.
- A single message from the database can be up to 8 MiB.
- Do not use `bind_params` in new code. It puts the values into the SQL text, and it is only safe if the server's `standard_conforming_strings` setting is on. It is still here for older programs.

## Signing in to the database

The library uses SCRAM-SHA-256, PostgreSQL's standard way to check a password without sending it. It stops if the server:

- says that the password is correct, but cannot prove that it knows the password
- asks for the password unencrypted, or with the outdated MD5 method. You can allow these with `allow_cleartext` and `allow_md5`, but only do that on a network you trust
- asks for settings that would make the password too easy to guess, or the check extremely slow

If you do not set a password, the library connects only if the database does not ask for one.

## Add it to your app

If you created your app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), run this in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add postgres
```

It also adds any other libraries that this one needs.

If you set up your app by hand, add this to `MODULE.bazel`, and add `@rattle_framework_postgres//:postgres` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_postgres")
local_path_override(
    module_name = "rattle_framework_postgres",
    path = "../rattle-framework-postgres",
)
```

Rattle does not have a package registry yet, so your app has to list the folder of every library it uses. Add entries for `rattle-framework-base` and `rattle-framework-crypto` in the same way.

## Run the example yourself

You need x86-64 Linux, `git`, `curl`, and [Bazelisk](https://github.com/bazelbuild/bazelisk) installed as `bazel`. Put the compiler and the libraries next to each other in one folder:

```sh
mkdir rattle-dev && cd rattle-dev
git clone https://github.com/anthropics/rattle
git -C rattle checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56
for name in base crypto postgres; do git clone https://github.com/jtrefry/rattle-framework-$name; done

# Download the compiler, so that you do not have to build it
mkdir -p rattle/rattle/build
curl -fsSL -o rattle/rattle/build/rattle https://github.com/jtrefry/rattle-framework-api/releases/download/rattle-3237c14/rattle
echo "f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0  rattle/rattle/build/rattle" | sha256sum -c
chmod +x rattle/rattle/build/rattle
```

The program above needs a PostgreSQL database. Some of the tests need one on `127.0.0.1:5432`, where the user, the password and the database are all named `tiny`:

```sh
cd rattle-framework-postgres
PGHOST=127.0.0.1 PGUSER=tiny PGPASSWORD=tiny PGDATABASE=tiny bazel run //:greet
```

The first build takes 10 minutes or more, because it also checks the proofs of Rattle's own library. Later builds are much faster.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. The game keeps its own records in files, and this library is here for apps that need a database. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It does not prove that the library does the right thing. We use tests for that. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.
- **There is no TLS.** Your queries and their results are not encrypted, so keep the database on the same machine or on a private network.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Jungle Venom, one of the rare ones to be found in [Rattle Trail](https://github.com/jtrefry/rattle-trail).

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
