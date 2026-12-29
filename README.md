# XGC State Machine

C++17 value-state kernel. A single owner dispatches typed input to the active
alternative, then explicitly applies `Stay` or `Enter<T>`. Every entry, including
same-kind reentry, destroys the previous state's resources. The owner supplies
time. The state machine has no background thread.

```cmake
find_package(xgc_state_machine 0.2.0 REQUIRED CONFIG)
target_link_libraries(your_target PRIVATE xgc_state_machine::state_machine)
```

Include `<state_machine/adt_machine.hpp>`. The exported INTERFACE target supplies
the include path and C++17 requirement. There is no state-machine shared library.
`Spec` supplies its `State` variant, `Time` value and typed `handle` overloads.
`dispatch` returns the handler's result. The owner calls `apply` at the domain's
commit point. States must have nonthrowing move construction and destruction.
A parent may own a child `AdtMachine`. Transitions keep ownership local.

## Optional worker

Request the workers component when using the asynchronous worker or owner wait loop.

```cmake
find_package(xgc_state_machine 0.2.0 REQUIRED CONFIG COMPONENTS workers)
target_link_libraries(your_target PRIVATE xgc_state_machine::workers)
```

The workers target includes the kernel and the platform thread library.

`AsyncWorker<Request, Result>` owns one compute thread. Start it before
submitting work. It rejects submissions while busy and preserves the pending
request. The worker computes and publishes outside the handoff mutex. Once
idle, it sends any notification requested by the publisher.

Serialize start, close and join on the owner thread. `close()` stops admission
and discards unclaimed work. `join()` waits for any claimed work to finish.
`stop()` performs both operations. Calls from a worker callback can deadlock.

## Owner scheduling (standard C++17)

All installed headers and exported targets are independent of ROS and native host APIs.
`owner_schedule.hpp` provides `QueuedTurn` and `DeadlineArm<Time>`.
The caller retains its original owner/lock and queue. Only turn requests coalesce,
not input samples or FIFO events. Call `beginTurn()` first in the queued callback.
`cancel(remove)` removes the callback without adding a join or restart contract.

`DeadlineArm::arm(value, install)` suppresses equal deadlines before calling the
lazy installation function. A changed deadline is recorded only after installation
returns. Earlier and later values both replace the old arm; `consumed()` clears it
before notifying the owner. `cancel(remove)` invokes removal only when armed.
`update(optional_value, install, remove)` combines those operations. Each boundary
maps cancellation to its own API; there is no negative-time sentinel in this library.
Clocks, due-now decisions, rounding and business phases remain with their owners.

`owner_loop.hpp` provides `OwnerWake`, `OwnerLoop` and `projectOwnerDeadline`.
The loop borrows a queue with `dispatchOne()` and `empty()`, then executes exactly
one callback, work and demand per turn. Remaining callbacks continue before waiting.
A revision captured before dispatch is checked under the wait mutex, so an input
or completion arriving during work or before sleep is retained. Idle waiting uses
a steady deadline or notification, without polling or creating a thread. Link the
existing optional `workers` target for standard thread support when using this wait.

`projectOwnerDeadline` preserves the existing double domain/steady deadline
projection. A future external-clock deadline waits for a clock notification;
a separate steady deadline still wakes. Clock reads stay lazy and the existing
ceil-to-nanoseconds conversion is retained. Separate typed `DeadlineArm` instances
must be used for obligations from different clock domains.

## License

[LicenseRef-XGC-NonCommercial-1.0](LICENSE) permits noncommercial research,
teaching, learning, evaluation and reproduction of research results.
Commercial use requires separate written authorization.
