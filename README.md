# Elasticsearch for Neruvik

This native Marketplace plugin runs Elasticsearch 7–9 requests and supplies the
declarative views for the Elasticsearch workspace in Neruvik. Neruvik renders the
workspace and stores project connections and credentials.

## Build and install locally

Build with Rust 1.100 or later. This repository pins the upstream Neruvik Plugin
SDK and protocol to a Git revision.

```sh
cargo build --locked
python3 scripts/package-marketplace.py target/debug/neruvik-elastic target/local-catalog
```

On Windows use `neruvik-elastic.exe`. The catalog script uses Python 3.11+ and
OpenSSL with Ed25519 support. It generates an ephemeral key for the local
catalog. In Neruvik, open **Manage plugins → Sources**, add a **Local file or
directory** source with the absolute catalog directory and the key from
`public-key.txt`, then open **Catalog**, choose **Install** and **Allow and run**.
Open a project, then use **Data → Open Elasticsearch**.

To update an existing catalog, bump the package version in `Cargo.toml`, build
the worker, then pass the same external `--signing-key` and an increased
`--revision`. Publish the signed catalog and its binary together at the existing
source. Marketplace verifies the artifact and requests approval of the new version.

## Checks

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
```

For host-side QA, run `sh scripts/stage-worker.sh target/debug` to prepare a
fixture manifest beside the executable. Point `NERUVIK_QA_ELASTIC_PLUGIN_DIR`
at that directory and `NERUVIK_QA_ELASTIC_CATALOG` at the signed catalog
directory when running Neruvik's QA scenarios. The configured fixture directory
is used only by the QA harness.

Originally developed in the MIT-licensed Neruvik repository as `crates/elastic`.
