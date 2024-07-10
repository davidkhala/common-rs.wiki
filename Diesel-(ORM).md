# Diesel CLI

Diesel CLI is an optional tool Diesel provides to manage your database schema. 
- to run database migrations
- to create a Rust file representing your database schema.

[config guide](https://diesel.rs/guides/configuring-diesel-cli.html)

## install
`cargo install diesel_cli --no-default-features ...`
- At least one backend (either mysql/postgres/sqlite) must be specified for use with this crate.
- e.g. to select postgres: `cargo install diesel_cli --no-default-features --features postgres`
- default feature is `mysql`: you need libmysqlclient pre-installed in your os.
  - for debian-like: `apt-get -y install libmysqlclient-dev`
  - for centos stream: TODO


