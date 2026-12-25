# Design

The crate holds the wait-queue decisions of a kernel's inter-process communication (IPC): the
synchronous rendezvous, the notification, the timer and the address wait queues. Each part is a safe
state machine over intrusive queues, and the kernel wraps it with what the crate cannot see:
mailboxes, run queues, the one-shot reply capability, the thread table and the locks.

The four modules stay together because each is a safe state machine over `intrusive_queue`'s
unqueued tokens, they follow one rule for tokens and one form of proof, and the kernel protects all
four under one lock. The crate has no release, and which modules it holds may change before the
first one.

The crate takes no lock. The kernel serializes every access to these objects and to the nodes
queued on them, an interrupt handler's included.

## Terms

"The kernel" is the program that uses the crate. These words name parts of it:

- Bound receiver: the one thread a kernel may bind to a notification, so that a signal also reaches
  that thread while it waits in a rendezvous receive.
- Corpse: a supervised thread that has died and whose memory the kernel has not freed yet.
- Death message: the message that tells a corpse's supervisor about the death.
- Supervision rendezvous: the rendezvous where a supervisor receives death messages.
- Reaper: the kernel code that frees dead threads.
- File a slot: write a capability into a free slot of the receiver's capability table.
- Wait role: the kernel's record, in a blocked thread, of what the thread waits for. A reply waiter
  is a thread whose role says that it waits for the reply to its call.

## The rendezvous

A rendezvous owns wait queues, one side for senders and one for receivers, and a count of pending
signals. It decides what a send, a receive or a signal does with them, so the scheduler asks it for
that decision instead of writing the same branch at each call site.

The queues are intrusive, from the `intrusive_queue` crate. A queue entry is the thread control
block (TCB), threaded through the same link the run queues use. A blocked thread therefore waits on
exactly one rendezvous, because it has one link, and queuing never allocates.

### One waiting tag and two sender queues

A rendezvous carries one waiting tag, and the tag names a side only while a thread waits on it.
Senders and receivers never wait at once: a sender that finds a receiver meets it instead of
queuing, and a receiver that finds a sender collects it. The last pop from a side returns the tag
to nobody.

The sender side holds two queues, split by whether delivering a sender needs a slot in the
receiver's capability table. A plain send and a corpse's death message file nothing in that table,
so their senders join the slot-free queue. A call's one-shot reply capability and a sent capability
file a slot, so their senders join the slot-needing queue. Each queue keeps arrival order, and a
stamp orders the two against each other. Two queues and a stamp replace one queue a full receiver
walks. A receive with no free slot takes the head of the slot-free queue, and a receive with room
compares two heads, so no choice walks a queue under the lock.

### Arrival stamps

Each sender takes the rendezvous's next arrival stamp when it queues. `Arrival` is the unsafe trait
that says where the stamp lives: it returns a pointer to a `u64` inside the node, and it forms no
reference to the node. The rendezvous writes the stamp while it holds the node's token and reads it
while the node waits on it. The counter wraps, and two stamps compare by their wrapping difference,
which stays exact while fewer than 2^63 senders wait at once.

### Tokens, and the two obligations

The operations take and return `Unqueued` tokens, and none of them is `unsafe`. A token proves that
its node sits on no queue. A verdict that leaves the caller off a queue hands its token back, and
the one verdict that queues the caller keeps it. A token comes from a pop, from a removal, or from
thread creation.

A token is sound under two obligations, `Unqueued::new`'s. The node stays valid for as long as its
token, or a queue that holds it, can reach it. The node is on no queue and has no other token, and
while it waits on a queue, nothing but the queue writes its link and no reference to it is live
across a queue operation. The kernel meets both: the scheduler blocks a queued thread, and the
reaper never frees a blocked thread. Suppose a verdict handed back the partner's token in the
caller's place. The running thread would then hold a token for a thread its waker is about to queue.
That gives two tokens for one node, the double queuing the token exists to rule out.

The verdict enums compare and print by hand rather than by derive. A derive would demand
`T: PartialEq` and `T: Debug`, the kernel's TCB is neither, and the code compares only the
pointer.

### An endpoint bound to an interrupt

An endpoint that carries a hardware interrupt refuses every send. `bind_to_interrupt` sets a flag
that nothing clears, and `send` then answers `SendVerdict::Refused` and touches nothing. The bind
also empties the sender queue, handing each parked sender back to the caller, which wakes it with
the same refusal. A bound rendezvous therefore never holds a sender, and a receiver there can only
take a signal, so a sender cannot forge an interrupt's word.

The check runs before it pops a receiver, because the receiver on an interrupt's rendezvous is
the driver, and handing it a sender's words is the forgery the refusal exists to stop. `Refused`
is a variant rather than a check at each call site, so every path that deposits into a rendezvous
must say what it does with it. Binding has no inverse, because the kernel has none and only ever
overwrites a route. A rendezvous that once carried an interrupt is safer left refusing than
reopened to senders a driver does not expect.

### Taking a thread back off a queue

Two cases take one particular thread off a queue. A corpse can wait as a sender: a supervised
thread that dies with nobody receiving parks on its supervision rendezvous's sender queue, its
death message in its mailbox. A supervisor that reaps it without collecting the message unlinks it
first, because freeing a TCB that is still linked leaves a dangling pointer the next receive would
follow. A receiver can need removing too: destroying a memory region ends a resident thread that is
permanently blocked, and the commonest such thread is a server parked in a receive on somebody
else's rendezvous. Its TCB links there, so the reclaim unlinks it before freeing the page the TCB
sits on.

`remove_sender` and `remove_receiver` both call `Queue::remove`, which walks from the head and
writes the one link that bridges the gap. The queue's own proof keeps the survivors in order and
moves the tail back when the last node leaves. The code compares the victim by pointer and dereferences it
only when the queue holds it, and the cost is a walk to the victim on a teardown path.

A third caller knows where its thread waits. A notification's bound receiver still links on the
receiver queue it parked on, so its delivery calls `remove_receiver_unchecked`, which unlinks in
constant time through `Queue::remove_unchecked` without comparing or walking. That delivery runs
under the lock and, from a timer, with interrupts masked, where a walk past every receiver queued
ahead would cost the most.

The rendezvous offers two remove methods rather than one taking a queue. A single method would
make the caller name the queue, which means trusting the victim's recorded wait role. The kernel
records a call's caller that met no server as a reply waiter, and that caller sits on the sender
queue, so the role is a diagnostic rather than the fact. The kernel asks both queues and believes
neither.

## The notification

A notification is the asynchronous half of the IPC. A rendezvous is a meeting: a sender blocks
until a receiver takes its words. A notification is a doorbell: a signaler combines bits into a
word and never blocks, and a waiter takes whatever accumulated. Two signals before anyone waits
become one wake carrying both sets of bits. A notification says what happened since the last look,
not how many times. The word is a bitfield of binary semaphores, as seL4's is.

Its invariant restates the rendezvous's for a word: a non-zero word and a non-empty wait queue
never coexist. A waiter queues only when the word is zero, and a signal that finds a waiter hands
its bits straight to it.

`signal` takes `bound_receiving`, a boolean that says the bound thread sits in a receive right
now, because that state lives in the kernel's thread table and another object's queue. The verdict
order never varies. A thread waiting on the notification takes the bits (`SignalVerdict::Woke`);
otherwise a bound receiver parked in a receive takes the whole word (`SignalVerdict::ToBound`);
otherwise the bits accumulate into the word (`SignalVerdict::Counted`). Zero bits answer
`SignalVerdict::Empty` and change nothing.

## The timer

A timer holds at most one armed deadline and the target to signal when it passes. The kernel owns
the comparator on every architecture and signals a notification at the deadline on the holder's
behalf. The module supplies three things: a deadline word per timer, one cached earliest deadline,
and a walk that runs only when the tick finds the counter at or past the cache.

The invariant sits on the cache, not on a timer: the cached earliest is never later than any armed
deadline. It may be earlier, because a cancel does not raise it, and raising it would cost a walk.
An early cache costs one walk that fires nothing. A later cache would be a missed expiry that
nothing notices, and it is the one bug this structure can have. The cache drops under the same lock
as the arm, so anyone holding that lock sees the cache and the timers agree.

A deadline at or before `now` never arms. `arm` answers `ArmVerdict::DueNow` and the caller signals
at once, so a deadline that passed between the clock read and the lock does not slip a tick late.

The walk is an `ExpiryPass`, which the kernel takes in steps. A step fires the first due timer from
where the last step stopped, and the kernel signals it before stepping again from just past it. A
timer that is not due folds its deadline into the pass as the step reads it, and the last step
returns the exact earliest deadline left. A pass reads each timer once and signals each due one
once, linear in the timers however many are due. A walk that restarts from the first timer after
each firing reads n(n+1)/2 timers when all n are due: 526,848 reads for 1,024 timers on one tick,
under the lock every core needs.

`NEVER` is the cache word's value for "no deadline", so the cache fits one atomic word. `Timer`'s
`deadline` and the `earliest` function answer `Option<u64>` instead, so a timer armed at exactly
that value still reads as armed.

## The address wait queues

An address wait is a key, an address space and a virtual address, not an object. That keeps a
`std` `Mutex::new` const and free of system calls. The table holds `BUCKETS` buckets of intrusive
first in, first out (FIFO) queues. A key hashes to a bucket with Fibonacci hashing over both
halves, because an address's low two bits are always zero and its page offset repeats across
pages, so the multiply must spread the high bits down. Oldest waiter first within a key, and keys
collide in a bucket, so every lookup reads each waiter's key back through `key_of`, which the
caller supplies from its own record. A wake that has taken its maximum stops walking, and a wake
that finds fewer than its maximum walks the whole bucket.

## How it is proved

The harnesses are Kani proofs. They are inductive steps: assume an arbitrary valid state, apply one
operation, check the result. The harnesses model a non-empty queue with a single waiter, because every
decision and both invariants depend only on whether a queue is empty. An operation pops, which only
shrinks a queue, and pushes only to a queue that was empty, so the pattern of empty and non-empty
queues changes the same way for one waiter or many. First in, first out order within a queue is
`intrusive_queue`'s own proof.

The one `unsafe` left in each harness mints the tokens. Two obligations hold for every harness, and
Kani does not check them: every node outlives the object, and every node sits on no queue when it
arrives, and the harness mints it once. Kani would catch a dangling dereference that a proof reached, but
nothing proves the obligations hold.

`seed` makes the arbitrary state for the rendezvous harnesses: nobody waiting, or one sender or one
receiver under its tag, a symbolic pending count, and a symbolic interrupt binding. The layout
keeps senders and receivers from waiting at once, so the harnesses check what it leaves open: the
last pop from a queue returns the tag to nobody, and `is_idle` is never wrong. The send harness
folds the interrupt refusal in, the token harness checks both operations over every seeded state,
and the collected-sender harness states that a receive leaves no name for the sender behind. The
remove harness's interesting case is the miss: a walk over a queue the victim is not on must leave
that queue exactly as it was. It runs one symbolic remove per run, because a run of both removes
twice each did not finish in seventeen minutes.

Seven harnesses walk a queue or a set of timers, and each carries a loop bound
(`#[kani::unwind]`): three for the rendezvous, one for the notification and three for the timer.
Kani checks the unwinding assertion, so a bound that is too small fails the harness and hides
nothing. A queue of many waiters rests on an argument here, as in every other harness, not on a
proof.

The timer harnesses run over three timers. That covers the two orders a walk can get wrong: the
first due timer is not the only due timer, and a due timer sits between two that are not. Three
timers also cover the read bound, since a pass that rereads after a firing reads four or more, and
the harness requires exactly three.

The host tests check the decisions the harnesses leave to the code around them, over nodes of
their own. They measure walks: a removal of a thread whose queue the caller knows reaches no more
links behind a
thousand receivers than behind two, and a receive reaches no more behind a thousand senders. They
also drive the arrival counter through its wrap, the saturated pending count, and a sender moved
between the two sender queues. The address wait table has host tests and no harness: its work is a
hash and a bucket walk, which the tests exercise over colliding keys and measure for steps.
