# enzim-vte

VTE parser fork used by enzUI Terminal. Based on upstream **vte 0.15.0**, with
upstream history, tests and licenses retained. The crate name remains `vte`.

The fork processes terminal string bodies and printable ASCII in runs, while
preserving per-character defaults for existing consumers. It also avoids
formatting disabled OSC debug messages.

See [fork changes and provenance](FORK.md), the [upstream README](README.upstream.md),
and the retained [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE) licenses.

## Build and test

```sh
cargo test --all-features
cargo check --no-default-features
```

The matching Alacritty fork consumes this source at an exact Git revision.
Cargo package names and versions remain compatible with upstream; this fork is
not a new crates.io package. Select it by Git source and pin the chosen commit
in application manifests and lockfiles.
