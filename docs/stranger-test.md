# The stranger cadence

The release's whole claim is that a stranger, given this repository and nothing else, can build
the crate and run its proofs from the README alone. An agent with no prior knowledge of the project runs that check on a
cadence, and the weekly `stranger cadence` job fails when the
last run is past 28 days.

What a run is:

1. Start from nothing: a fresh agent with no memory, instructions or other context about the project,
   on a clean stock Ubuntu host, cloning the repository from GitHub. It reads only what a stranger
   finds: this repository, the pages it links to, its public issues, crates.io and docs.rs.
2. Follow the README and nothing else: build, test, and run the proofs.
   The README must name the build and test commands (with any feature a test target needs), the
   bare-metal build with `rustup target add`, the Kani install before the first `cargo kani`, how
   long the proofs take and how to run one harness, what a passing run prints that looks alarming,
   how to run and revert one falsification patch, and how to check the minimum Rust version.
   Each one it lacks is a finding.
3. Note every place the README lied, omitted, or assumed. Those are findings against the README,
   not against the stranger.
4. Commit the agent's report unchanged as `docs/stranger-test-runs/YYYY-MM-DD.md`, record its date
   on the line below, and add a paragraph after that line that begins `Result of that run:`, states
   the outcome in a sentence and links the report. Each finding becomes an issue only when it
   gives a wrong result, is a security matter or blocks other work, and otherwise goes on the
   repository's cleanup issue, the one open issue titled `Cleanup: small findings` (open it if
   there is none). Report a vulnerability privately, as `SECURITY.md` says, never in a public
   issue; when the report describes one, record the date now, and commit and link the report only
   after a release carries the fix, or after the default branch does when the crate has no release.
   Link each public issue from that paragraph. The report sits in its own folder because
   the prose gates read `docs/*.md` only, and the standalone vocabulary and spelling checks skip
   `docs/stranger-test-runs/`; a report kept unchanged is not written to pass them.

Last run: 2026-12-25

Result of that run: the stranger built the crate, passed its 49 unit tests and 6 documentation
tests, proved all 22 Kani harnesses and turned all 22 falsification patches red, after installing
the Rust and C toolchains that the README does not name. It found the README's proof time and
memory figures wrong, its bare-metal minimum Rust version check failing, and its dependency,
token contract, verdict and warnings text wrong or incomplete. The full record is in
[docs/stranger-test-runs/2026-12-25.md](stranger-test-runs/2026-12-25.md). Findings with their own
issues are [#10](https://github.com/nifeos/inter_process_communication/issues/10) (finding 1, no
Rust install step), [#11](https://github.com/nifeos/inter_process_communication/issues/11)
(finding 2, no C toolchain prerequisite),
[#12](https://github.com/nifeos/inter_process_communication/issues/12) (finding 3, the proof time
and memory), [#13](https://github.com/nifeos/inter_process_communication/issues/13) (finding 4,
no dependency line or unpublished note),
[#14](https://github.com/nifeos/inter_process_communication/issues/14) (finding 5, adding
`intrusive_queue` by URL or tag fails),
[#15](https://github.com/nifeos/inter_process_communication/issues/15) (finding 7, "every
operation returns a verdict"), [#16](https://github.com/nifeos/inter_process_communication/issues/16)
(finding 10, the bare-metal minimum Rust version check) and
[#17](https://github.com/nifeos/inter_process_communication/issues/17) (finding 11, the bounded
harnesses in docs/design.md). Finding 9, the Miri undefined behavior in
`tests::a_known_receiver_leaves_without_a_walk`, is
[#19](https://github.com/nifeos/inter_process_communication/issues/19); pull request
[#8](https://github.com/nifeos/inter_process_communication/pull/8) fixes it. The small findings sit on
[Cleanup: small findings](https://github.com/nifeos/inter_process_communication/issues/18):
finding 6 (the token contract), finding 8 (the warnings list), finding 12 (insider terms),
finding 13 (SECURITY.md's supported version) and finding 14 (CONTRIBUTING.md's local gate
commands).
