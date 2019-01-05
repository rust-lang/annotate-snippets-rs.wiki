`annotate-snippets-rs` is available on crates.io as [annotate-snippets](https://crates.io/crates/annotate-snippets).

### Setup

To publish new versions, first follow the [setup instructions](http://doc.crates.io/crates-io.html).

### Publishing new versions

 1. Update version number in `Cargo.toml`
 2. Commit:

        $ git commit -m "annotate-snippets X.Y.X"

 3. On GitHub releases click `Draft a new release` and list the changes.

 4. Publish:

        $ cargo publish