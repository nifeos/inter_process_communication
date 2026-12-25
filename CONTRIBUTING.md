# Contributing

Issues first: the bug report and feature request forms are the front door, and blank issues are
off so a report lands in a shape somebody can act on. Changes go through pull requests; the
shared workflows are the gate, and a red job names its own fix.

## Who contributes

Outside contributions are welcome and are reviewed by what the diff does and what the proofs say.
Contributors may use any tools they like. Whether to say which is up to the author; the project
neither requires nor forbids it.

## Before you open a pull request

Run the main gates in your clone. `README.md` says how to install what they need:

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo build --lib --target aarch64-unknown-none-softfloat   # also riscv64imac-unknown-none-elf and x86_64-unknown-none
RUSTDOCFLAGS="-D rustdoc::broken_intra_doc_links -D rustdoc::invalid_html_tags" cargo doc --no-deps
cargo kani
```

The shared workflows run these and more, such as the spelling and prose checks, on the pull
request.

`.githooks/` holds git hooks for the AI agents that maintain the crate, and git runs them only after
`git config core.hooksPath .githooks`. One refuses a commit message without a `Co-Authored-By:`
line, and the others keep two agents from writing to one branch. You do not need them.

## What the gates will ask of a change

- The crate stays `no_std`-friendly, dual licensed `MIT OR Apache-2.0`, and free of vocabulary
  from any other tree (the `standalone` job reads for it).
- A proof harness carries a falsification patch, or a reason of at least 200 characters that it
  cannot.
- A dependency new to the graph holds the pull request until a maintainer approves it, and so does a
  breaking change against the last release. The hold check stays red until the maintainer clears
  the hold.
- Standing approval: `libfuzzer-sys` 0.4 is approved in advance as a dependency of the unpublished
  `fuzz/` crate (the cargo-fuzz layout) of any crate repository of this organization, and nowhere
  else, and so is that crate's path dependency on the crate it tests. A crate's own `Cargo.toml`
  never gets it. The labeler skips both only in a `fuzz/Cargo.toml` whose package sets
  `publish = false` and `[package.metadata] cargo-fuzz = true`, for `libfuzzer-sys` from crates.io at a
  requirement inside 0.4 and a path dependency on `..` named as that crate; any other dependency
  there holds the pull request like the rest. Its license, `(MIT OR Apache-2.0) AND` the
  National Center for Supercomputing Applications (NCSA) license, needs no `deny.toml` exception
  while `fuzz/` is a workspace of its own, because the supply-chain job reads the crate's manifest only.
