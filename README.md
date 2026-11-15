# go_channels

**Status:** no new releases are planned. For most code, `Stream` and
`StreamQueue` cover the same ground, as [Against Stream and
StreamQueue](#against-stream-and-streamqueue) shows.

Go-style concurrency for Dart: typed channels, a faithful `select` over many
channel operations, and structured task scopes with cooperative cancellation.

Dart's `dart:async` gives you futures and streams, but not the primitives Go
and Kotlin developers reach for: a typed channel, a `select` that waits on
several operations at once, or a scope where one task's failure cancels its
siblings. `go_channels` adds those, in plain Dart, on a single isolate.

```dart
import 'package:go_channels/go_channels.dart';

final ch = Channel<int>(capacity: 1);
await ch.send(1);
print(await ch.receive()); // 1
```

![The multi-way select example running: several channels are read at once and
the output shows which one won each turn](https://raw.githubusercontent.com/Yusufihsangorgel/go_channels/main/doc/demo.gif)

## Why this instead of what you already have

**Instead of `Future.any`.** Racing two channel receives is what `dart:async`
already offers, and it cannot withdraw the loser. `Future.any` attaches a
callback to every future in the list and returns the first result
(`future.dart:645-646`, Dart 3.11); the losing `b.receive()` stays registered.
Send to `b` afterwards and that abandoned receive takes the value: `b.length`
is `0` and nothing is awaiting what it took. A `select` withdraws instead. A
send branch commits only when it wins the shared claim (`channel.dart:194`),
and a branch that loses is removed from the queue by the closure
`_addSelectSend` returns (`channel.dart:239`).

**Losing send branches.** A `select` here withdraws losing receive and send
branches alike. A receive branch that loses is removed from the queue by the
closure `_addSelectReceive` returns (`channel.dart:228`), and a send branch that
loses is removed by the one `_addSelectSend` returns (`channel.dart:239`). If a
timeout branch wins, the value you offered on the send branch stays with you.

## Reach for it when

- You are porting a Go service and want `select` to keep its meaning, including
  on the send side.
- A producer must not commit a value when a timeout or cancellation branch wins
  the race.
- One task's failure should cancel its siblings without threading a `Completer`
  through every call.

### Against Stream and StreamQueue

`Stream` is built in, and `StreamQueue` from
[`package:async`](https://pub.dev/packages/async) adds pull-style `next`,
`take` and `skip` on top of it. Most Dart code should start there. This table
covers the cases where the choice is close.

| Your situation | Better fit |
| --- | --- |
| The values already arrive as a `Stream` and you read them with `listen`, `await for` or `StreamQueue.next`. | `Stream` and `StreamQueue`. It is the idiomatic Dart choice, and this package adds nothing for that case. |
| You need to look ahead or read a fixed count, with `peek`, `lookAhead`, `take`, `skip` or `rest`. | `StreamQueue`. A `Channel` has no peek or take-n. |
| You are porting Go code that uses `select` with a send branch, a timeout and a default. | `go_channels`. `select` has `onReceive`, `onSend`, `onTimeout` and `onDefault`, and picks one ready branch at random. `StreamQueue` has no send side. |
| You race several receives and the losing ones must not take a value. | `go_channels`, where every losing branch is withdrawn with no extra code. With `Future.any([qa.next, qb.next])` the losing `next` stays pending and takes the next event of its queue (checked against `async` 2.13.1). `StreamQueue.cancelable` can withdraw it, and you wrap and cancel each loser yourself. |

## Channels

A `Channel<T>` passes values between asynchronous tasks. Unbuffered channels
(the default) rendezvous: a `send` completes only when a receiver takes the
value. Buffered channels hold up to `capacity` values before a `send` blocks.

The whole distinction is *when `send` completes*, which is what decides whether
the sender feels backpressure the instant the receiver stalls:

![On the left, an unbuffered channel: send waits until receive takes the value. Send completes at the moment of receive, a rendezvous. On the right, a buffered channel with capacity 2: send(1) and send(2) return at once because the buffer has room, and send(3) waits only once the buffer is full.](https://raw.githubusercontent.com/Yusufihsangorgel/go_channels/main/doc/buffered-vs-unbuffered.png)

```dart
final jobs = Channel<String>();              // unbuffered
final queue = Channel<String>(capacity: 32); // buffered

await for (final job in jobs.stream) {        // ranges until the channel closes
  handle(job);
}
```

Closing a channel lets receivers drain what is left, then observe closure.
`receiveOr` mirrors Go's `v, ok := <-ch`:

```dart
final (value, ok) = await ch.receiveOr();
if (!ok) print('channel closed');
```

## select

`select` waits on several channel operations and runs exactly one. It then
withdraws the branches that lost. That second half is the whole point, and it is
what you cannot write with `dart:async`.

Race two receives the way Dart invites you to, and both of them pull a value out
of their channel *before* `Future.any` ever looks. The loser's value is handed to
a future nobody awaits, and it is gone:

```dart
// Silently loses a value. Both receives run; only one result is ever read.
final first = await Future.any([a.receive(), b.receive()]);
```

Nothing throws, no test fails, and both producers see a *successful* send. No
signal anywhere says that a value reached nobody. A caller cannot fix this
either: Dart offers no way to cancel a pending `receive`, which leaves the
withdrawal to the channel itself. That is what `select` does:

```dart
final label = await select<String>((s) {
  s.onReceive(jobs, (job, ok) => ok ? 'job: $job' : 'jobs closed');
  s.onSend(results, 42, () => 'sent a result');
  s.onTimeout(const Duration(seconds: 1), () => 'timed out');
});
```

`example/select_multiway.dart` measures both spellings back to back. One run,
same winner both times. The only thing that differs is whether the losing
channel kept its value:

```
won: a=1  ->  a: empty, b: still holds 2      # select: the 2 is still there
Future.any won: a=1  ->  a: empty, b: empty   # Future.any: the 2 is destroyed
```

The withdrawal also matters when *nothing* wins, which is the case a worker
waiting on work-or-shutdown spends all day in. A `select` that times out parks a
waiter on every channel it was watching and takes all of them back out again,
leaving the loop flat; the `Future.any` spelling abandons two receivers per round
and the channel holds them for as long as it lives. Five rounds of each, from the
same example:

```
after 5 select rounds:     a.waiters=0, b.waiters=0
after 5 Future.any rounds: c.waiters=5, d.waiters=5   # one per round, each
```

If more than one branch is ready at once, `select` picks one at random, matching
Go's fairness. A busy channel cannot starve a quiet one. Declaration order is
not priority: the same run split 2000 ties 973 to 1027.

Add `onDefault` to make the whole `select` non-blocking:

```dart
await select<void>((s) {
  s.onReceive(events, (e, ok) => handle(e));
  s.onDefault(() {}); // returns immediately if nothing is ready
});
```

## Structured task scopes

`withTaskScope` runs a group of tasks and returns only once all of them finish.
If any task fails, the scope's token is cancelled so the siblings can stop, and
the first error is rethrown. Nothing spawned inside outlives the scope.

```dart
final results = await withTaskScope((scope) async {
  final a = scope.spawn((_) => fetchA());
  final b = scope.spawn((_) => fetchB());
  return [await a, await b];
});
```

`waitAll` is the common case in one call:

```dart
final pages = await waitAll([
  (_) => fetch('/a'),
  (_) => fetch('/b'),
  (_) => fetch('/c'),
]);
```

## Cancellation

Dart futures cannot be forcibly killed, so cancellation is cooperative: a task
observes its `CancelToken` and stops itself. Check `isCancelled`, call
`throwIfCancelled`, or await `whenCancelled`. A `select` cannot wait on a token,
because every branch is a channel operation. To wake a parked `select`, close a
shutdown channel when the token is cancelled and add an `onReceive` branch for
that channel.

```dart
await withTimeout(const Duration(seconds: 5), (token) async {
  while (!token.isCancelled) {
    await doOneChunk();
  }
});
```

`example/cancellation.dart` counts the steps each task got done: a failing task
cutting its siblings short, a deadline the second task never reads and outlives,
and a worker parked in `select` waiting on work-or-shutdown.

## A note on parallelism

`go_channels` coordinates asynchronous tasks on one isolate. It does not add
parallelism by itself: use it to structure concurrent work, and combine it with
isolates when you need more than one core.

## Choosing a capacity

The obvious reason to buffer a channel is speed, and on one isolate that turns
out not to be the reason. Pushing 200,000 values from one task to another,
every buffered size lands within a few percent of every other, about 10% above
the unbuffered rendezvous:

![Bar chart of throughput in millions of values per second. Unbuffered rendezvous 2.32; capacity 1 gives 2.70; capacity 16 gives 2.55; capacity 256 gives 2.60; capacity 4096 gives 2.59; capacity 256 drained through select gives 2.90. Every buffered size is within a few percent of the others and about ten percent above the rendezvous.](https://raw.githubusercontent.com/Yusufihsangorgel/go_channels/main/doc/capacity-throughput.png)

A waiting rendezvous does not block the isolate. A `send` with no receiver in
sight is a pending future, and other tasks and timers keep running. There is no
stalled thread for a buffer to buy back, as there would be with OS threads.

What capacity actually decides is **when a producer feels backpressure**:
unbuffered, `send` waits for a receiver, so a slow consumer throttles the
producer immediately; buffered, the producer runs ahead until the buffer fills.
Pick it for that, not for throughput.

Draining through `select` is not a slow path either. Measured on the same
channel it came out slightly *faster* than a direct `receive`; a worker that
waits on work-or-shutdown pays nothing for the extra branch.

Numbers from `benchmark/capacity_benchmark.dart` on an Apple M-series core,
stable across runs; `benchmark/throughput_benchmark.dart` measures the raw
round-trip rate separately.

Dart is landing shared-memory multithreading (`Isolate.runShared`, tracked in
[dart-lang/sdk#56841](https://github.com/dart-lang/sdk/issues/56841)). As that
stabilizes, `go_channels` will offer a shared-memory execution path behind a
capability check, and the same channel and `select` code will run across
threads unchanged.

## Status

No new releases are planned. The surface is small and follows Go's, and every
public type is `final`.
