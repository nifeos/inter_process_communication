# Security policy

A security report here is about shipped code: a way to make the crate corrupt memory it confines,
spend unbounded resources, or verify a property that does not hold. Report through GitHub's
private vulnerability reporting, which this repository has enabled. What you get back is a real
person reading the report, not a triage queue.

Two facts about how this code is written are worth knowing before you read it. Most of it was
written by AI agents working in parallel, with one human reviewing the design and the
outcomes. And every property the crate claims is a Kani harness in the tree, with a falsification
patch that shows what turns it red; a report that contradicts a harness is also a bug in the
harness, and both halves are interesting.

## Supported versions

The latest commit on `main`. The crate has no release yet, so a fix lands there, and you take it by
moving the `rev` or running `cargo update`. Then copy the `intrusive_queue` line from the README
again, because the pin may have moved. Once the crate has a release, the newest one is the supported
version.

Dependabot proposes updates of the GitHub Actions and of the `intrusive_queue` pin weekly. A pull
request that moves the pin fails the tests until the `intrusive_queue` line in the README moves with
it. The shared workflows in
[crate-workflows](https://github.com/partsfoundry/crate-workflows) have a `lag` job, which fails
when this repository calls a version of them that lacks a release more than 7 days old.
