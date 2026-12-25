# inter_process_communication

[![check](https://github.com/nifeos/inter_process_communication/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nifeos/inter_process_communication/actions/workflows/ci.yml?query=branch%3Amain)
[![proofs](https://github.com/nifeos/inter_process_communication/actions/workflows/proofs.yml/badge.svg?branch=main)](https://github.com/nifeos/inter_process_communication/actions/workflows/proofs.yml?query=branch%3Amain)
[![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](https://github.com/nifeos/inter_process_communication#license)
[![minimum Rust version](https://img.shields.io/badge/rust-1.85%2B-blue.svg)](https://github.com/nifeos/inter_process_communication/blob/main/Cargo.toml)

The wait-queue decisions of a kernel's inter-process communication (IPC): the rendezvous, the
notification, the timer and the address wait queues, as safe state machines over intrusive queues.
The four modules stay together because each is a safe state machine over `intrusive_queue`'s
unqueued tokens, they follow one rule for tokens and one form of proof, and a kernel can protect
all four under one lock.

The crate takes no lock. The caller serializes every access to these objects and to the nodes
queued on them, an interrupt handler's included.

The crate is `no_std` with no allocator, and its one dependency is
[`intrusive_queue`](https://github.com/partsfoundry/intrusive_queue).

## What it does

- `Rendezvous`: the synchronous meeting. A sender that finds a receiver meets it, and a receiver
  that finds a sender collects it; otherwise the caller queues and the kernel blocks it. Senders
  queue in one of two queues by whether delivering them needs a slot in the receiver's capability
  table, and an arrival stamp orders the two queues against each other.
- `Notification`: the doorbell. A signaler combines bits into a word and never blocks, and a
  waiter takes whatever accumulated. A kernel may bind one thread to a notification, so that a
  signal also reaches that thread while it waits in a rendezvous receive. That thread is the bound
  receiver.
- `Timer`: one armed deadline per timer, the cached earliest deadline a tick compares against, and
  an expiry pass that reads each timer once.
- `AddressWaitTable`: threads parked on a memory word, found again by an address space and a
  virtual address, with the key hashed to one of a fixed number of buckets.

These operations return a verdict, an enum the caller matches on:

| operation | verdict |
|---|---|
| `Rendezvous::send`, `Rendezvous::send_needing_slot` | `SendVerdict` |
| `Rendezvous::receive` | `ReceiveVerdict` |
| `Notification::signal` | `SignalVerdict` |
| `Notification::wait` | `WaitVerdict` |
| `Timer::arm` | `ArmVerdict` |
| `ExpiryPass::step` | `ExpiryStep` |

A send, receive or wait verdict that leaves the caller off a queue hands its token back, and the
one that queues the caller keeps the token.

The other operations return plain types, and `cargo doc --open` lists them all. The main ones:
`Rendezvous::receive_slot_free` returns a `Result`: a `ReceiveVerdict`, or the caller's token when
every waiting sender needs a slot. `Rendezvous::signal` returns the token of the receiver it woke,
if any, and the remove methods return the token of the thread they took off, if it was there.
`Notification::try_wait` returns the word it took, which is zero when no signal was pending.
`Timer::cancel` returns whether it stopped a deadline, and `Timer::expire` returns the target when
the deadline is due. `AddressWaitTable::park` returns nothing, and `AddressWaitTable::take` returns
a queue of the waiters to wake.

`Rendezvous::bind_to_interrupt` makes an
endpoint refuse every send (`SendVerdict::Refused`), so a driver waiting on a hardware interrupt
never receives a sender's words.

## EXAMPLES

The crate is not on crates.io (its `Cargo.toml` sets `publish = false`) and has no release. Depend
on it by git, and on `intrusive_queue`, whose types its interface uses:

```toml
[dependencies]
inter_process_communication = { git = "https://github.com/nifeos/inter_process_communication" }
intrusive_queue = { git = "https://github.com/partsfoundry/intrusive_queue", rev = "d6724834611b9a00f26280f684fbeb7b57eadf13" }
```

Copy the second line exactly. Its `rev` is the one this crate's `Cargo.toml` pins. When you update
this crate, copy the line from this README again, because the pin may have moved. Cargo treats the
same commit named by a tag, or by the URL alone, as a different package, and then the two crates'
types do not match. `cargo doc --open` in a clone builds this crate's documentation.

The example uses three names from `intrusive_queue`. A `Node` is a type that can sit on a queue. A
`Link` is the field in the node that the queue writes. An `Unqueued` token proves that its node is
on no queue. `Unqueued::new` mints a token. It is `unsafe`, and its caller promises two things:

- The node stays valid for as long as its token, or a queue that holds it, can reach it.
- The node is on no queue and has no other token. While it waits on a queue, nothing but the queue
  writes its link, and no reference to the node is live across a queue operation.

Take the pointer from the node's owner: the one `Box::into_raw` returned, or `&raw mut` on a local
that the program does not name again. Never take it from a reference, as `NonNull::from(&mut node)`
does. A later borrow of the node invalidates a pointer made from a reference, or one made by
`&raw mut` on a local, and the queue's next use of it is undefined behavior.
[The caller's contract](https://github.com/partsfoundry/intrusive_queue#the-callers-contract) in
`intrusive_queue` has the full rules.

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

The build needs Rust, installed with [rustup](https://rustup.rs), and a C toolchain, because Rust
links with `cc`. On Ubuntu:

```sh
sudo apt-get update && sudo apt-get install -y build-essential curl git
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
. "$HOME/.cargo/env"
```

Then, in a clone of this repository:

```sh
cargo test
rustup target add aarch64-unknown-none-softfloat riscv64imac-unknown-none-elf x86_64-unknown-none
cargo build --lib --target aarch64-unknown-none-softfloat   # also riscv64imac-unknown-none-elf and x86_64-unknown-none
```

### Running the proofs

The proofs need Kani 0.68.0. Install it with `cargo install --locked kani-verifier --version
0.68.0`, then run `cargo kani setup`, which downloads a model checker and needs network access.
`cargo kani` then runs every harness. It took 353 seconds and 1.41 GiB of memory at its peak on an
Intel Xeon Platinum 8160. To measure your host, install the `time` package and run
`/usr/bin/time -v cargo kani`. One harness:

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
- The crate has no release, and which of the four modules it holds may change before the first one.

## Minimum Rust version

Rust 1.85. To check it:

```sh
rustup toolchain install 1.85 --profile minimal
rustup target add --toolchain 1.85 aarch64-unknown-none-softfloat riscv64imac-unknown-none-elf x86_64-unknown-none
cargo +1.85 test
cargo +1.85 build --lib --target aarch64-unknown-none-softfloat   # also riscv64imac-unknown-none-elf and x86_64-unknown-none
```

## License

Licensed under either of the MIT license (`LICENSE-MIT`) or the Apache License, Version 2.0
(`LICENSE-APACHE`), at your option.
