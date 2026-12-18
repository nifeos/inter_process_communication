# inter_process_communication

[![check](https://github.com/nifeos/inter_process_communication/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nifeos/inter_process_communication/actions/workflows/ci.yml?query=branch%3Amain)
[![proofs](https://github.com/nifeos/inter_process_communication/actions/workflows/proofs.yml/badge.svg?branch=main)](https://github.com/nifeos/inter_process_communication/actions/workflows/proofs.yml?query=branch%3Amain)
[![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](https://github.com/nifeos/inter_process_communication#license)
[![minimum Rust version](https://img.shields.io/badge/rust-1.85%2B-blue.svg)](https://github.com/nifeos/inter_process_communication/blob/main/Cargo.toml)

The wait-queue decisions of a kernel's inter-process communication (IPC): the rendezvous, the
notification, the timer and the address wait queues, as safe state machines over intrusive queues.
The four modules stay together because each is a safe state machine over `intrusive_queue`'s
unqueued tokens, they share one token discipline and one proof shape, and the kernel protects all
four under its IPC-tables lock. The publish review settles the scope if the crate ever goes to a
release.
The crate is `no_std` with no allocator, and its one dependency is `intrusive_queue`.

## What it does

- `Rendezvous`: the synchronous meeting. A sender that finds a receiver meets it, and a receiver
  that finds a sender collects it; otherwise the caller queues and the kernel blocks it. Senders
  queue in one of two queues by whether delivering them needs a slot in the receiver's capability
  table, and an arrival stamp orders the two queues against each other.
- `Notification`: the doorbell. A signaler combines bits into a word and never blocks, and a
  waiter takes whatever accumulated.
- `Timer`: one armed deadline per timer, the cached earliest deadline a tick compares against, and
  an expiry pass that reads each timer once.
- `AddressWaitTable`: threads parked on a memory word, found again by an address space and a
  virtual address, with the key hashed to one of a fixed number of buckets.

Every operation returns a verdict: `SendVerdict`, `ReceiveVerdict`, `SignalVerdict`, `WaitVerdict`,
`ArmVerdict` or `ExpiryStep`. The verdict that leaves the caller off a queue hands its token back,
and the one that queues the caller keeps the token. `Rendezvous::bind_to_interrupt` makes an
endpoint refuse every send (`SendVerdict::Refused`), so a driver waiting on a hardware interrupt
never receives a sender's words.

## EXAMPLES

One server parks in a receive; a client sends, meets it, and both tokens come back:

```rust
use core::ptr::NonNull;
use intrusive_queue::{Link, Node, Unqueued};
use inter_process_communication::{Arrival, ReceiveVerdict, Rendezvous, SendVerdict};

struct Thread { link: Link<Thread>, arrival: u64 }

// SAFETY: `link` projects to the one `link` field by `&raw mut` and does nothing else.
unsafe impl Node for Thread {
    unsafe fn link(t: NonNull<Self>) -> NonNull<Link<Self>> {
        // SAFETY: `t` points to a live node (the caller's promise), so its field is non-null.
        unsafe { NonNull::new_unchecked(&raw mut (*t.as_ptr()).link) }
    }
}
// SAFETY: as `link`, over the `arrival` field.
unsafe impl Arrival for Thread {
    unsafe fn arrival(t: NonNull<Self>) -> NonNull<u64> {
        // SAFETY: as `link`.
        unsafe { NonNull::new_unchecked(&raw mut (*t.as_ptr()).arrival) }
    }
}

let mut server = Thread { link: Link::new(), arrival: 0 };
let mut client = Thread { link: Link::new(), arrival: 0 };
let mut endpoint: Rendezvous<Thread> = Rendezvous::new();
// Each local's place, taken once by `&raw mut`; the locals are not named again.
let server_pointer = NonNull::new(&raw mut server).unwrap();
let client_pointer = NonNull::new(&raw mut client).unwrap();
// SAFETY: both nodes are live locals declared before `endpoint`, on no queue, each minted once.
let (server_token, client_token) =
    unsafe { (Unqueued::new(server_pointer), Unqueued::new(client_pointer)) };

// A receive with nobody sending parks the server, giving up its token.
assert_eq!(endpoint.receive(server_token), ReceiveVerdict::Blocked);
// A send that finds the server rendezvouses instead of queuing, and both tokens come back.
match endpoint.send(client_token) {
    SendVerdict::Rendezvous(receiver, sender) => {
        assert!(receiver.as_non_null() == server_pointer);
        assert!(sender.as_non_null() == client_pointer);
    }
    other => panic!("{other:?}"),
}
assert!(endpoint.is_idle());
```

The `## Building and testing` section has the commands to build and test the crate.

## What is proven

Each claim below names a Kani harness, and the name in the bullet runs it alone. The
properties are inductive steps over at most one waiter per queue, stated in `docs/design.md`.

- `verification::send_preserves_the_invariant`: a send preserves the one-queue invariant.
- `verification::receive_preserves_the_invariant`: a receive preserves it.
- `verification::signal_preserves_the_invariant`: a signal preserves it and never panics on a
  count.
- `verification::removing_a_waiter_preserves_the_invariant`: a remove preserves it, whether or not
  the victim waited there.
- `verification::a_bound_rendezvous_never_yields_a_sender`: binding refuses the senders already
  parked, and a receive there never collects one.
- `verification::send_rendezvous_iff_a_receiver_waited`: a send rendezvouses exactly when a
  receiver waited, and with that receiver.
- `verification::a_token_comes_back_exactly_when_its_node_did_not_queue`: the caller's token comes
  back only when the caller did not queue.
- `verification::receive_drains_a_pending_signal_first`: a receive drains a pending signal before
  it collects a sender.
- `verification::a_collected_sender_is_forgotten`: after a receive collects a sender, no later
  receive produces it again.
- `verification::next_sender_is_the_sender_a_receive_collects`: the peek names what the receive
  returns.
- `verification::receive_slot_free_preserves_the_invariant`: a slot-free receive preserves the
  invariant.
- `verification::a_slot_free_receive_takes_no_sender_that_needs_a_slot`: it refuses, and changes
  nothing, when every sender needs a slot.
- `verification::a_receive_takes_the_sender_that_arrived_first`: the stamp orders the two sender
  queues, across the counter's wrap.
- `verification::a_sender_moved_to_the_slot_free_queue_keeps_its_turn`: a revoked sender changes
  no one's place.
- `notification::verification::every_operation_preserves_the_invariant`: every notification
  operation preserves its invariant.
- `notification::verification::a_signal_loses_no_bit`: a signal loses no bit.
- `notification::verification::a_waiter_is_woken_before_the_bound_receiver`: a waiter takes the
  bits before the bound receiver does.
- `notification::verification::a_wait_returns_a_nonzero_word_or_blocks`: a wait returns a non-zero
  word or blocks.
- `timer::verification::the_cache_is_never_later_than_an_armed_deadline`: the cached earliest is
  never later than an armed deadline.
- `timer::verification::a_walk_fires_exactly_the_due_timers`: a walk fires exactly the due timers,
  each once.
- `timer::verification::an_expiry_pass_reads_each_timer_once`: an expiry pass reads each timer
  once, however many are due.
- `timer::verification::a_canceled_or_rearmed_timer_never_fires_stale`: a canceled or re-armed
  timer never fires its old deadline.

## Building and testing

```sh
cargo test
rustup target add aarch64-unknown-none-softfloat riscv64imac-unknown-none-elf x86_64-unknown-none
cargo build --lib --target aarch64-unknown-none-softfloat   # also riscv64imac-unknown-none-elf and x86_64-unknown-none
```

### Running the proofs

The proofs need Kani 0.68.0. Install it with `cargo install --locked kani-verifier --version
0.68.0`, then run `cargo kani setup`, which downloads a model checker and needs network access.
`cargo kani` then takes about half a minute and peaks near 330 MiB, the recorded Kani 0.68.0
measurement for this crate. One harness:

```sh
cargo kani --harness verification::send_preserves_the_invariant --exact
```

A passing run also prints warnings about unstable features, unsupported constructs and unreachable
code. They mean nothing; the last line is the answer: `Complete - 22 successfully verified
harnesses, 0 failures, 22 total.`

### Running one falsification patch

```sh
patch -p1 --no-backup-if-mismatch < falsifications/verification.send_preserves_the_invariant.patch
cargo kani --harness verification::send_preserves_the_invariant --exact   # ends VERIFICATION:- FAILED
git checkout -- src
```

The patch leaves the tag on an empty receiver queue after the last receiver leaves, so the harness
finds a rendezvous that calls itself busy with nobody on it. Every harness carries one patch under
`falsifications/`, and each patch's `Falsifies` line names its harness.

## BUGS

- A wake that misses walks its whole bucket.
- The harnesses state two token obligations that Kani does not check: every node outlives the
  object that queues it, and every node sits on no queue when it arrives and the harness mints it
  once.
- The proofs are inductive steps over one waiter per queue. A queue of many waiters rests on the
  argument in `docs/design.md`, not on a proof.
- The address wait table has host tests and no harness.
- The crate holds the four modules together, and the publish review settles the scope if the
  crate ever goes to a release.

## Minimum Rust version

Rust 1.85. To check it: `rustup toolchain install 1.85 --profile minimal`, then `cargo +1.85 test`,
and the bare-metal build with the same `+1.85`.

## License

Licensed under either of the MIT license (`LICENSE-MIT`) or the Apache License, Version 2.0
(`LICENSE-APACHE`), at your option.
