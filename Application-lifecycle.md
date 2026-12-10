# Application lifecycle

A Runtime *session* is one instance of an application from startup through shutdown. A factory supplies the definition and module. The *owner thread* controls that session and runs its callbacks. Pick the [entry model](https://github.com/hs366399/parity-runtime/wiki/Choose-your-integration-model) based on who will schedule that thread's work.

## Start a session

The framework Entry and a custom host use the same factory contract. The factory returns a name and an owned module in `ApplicationDefinition`. Use `ComposeManaged()` to connect services and optional actions or State. Add services in dependency order so they start after their dependencies. A failed start rolls back the services that started successfully. Each `Application` is single-use, including a failed start. [Managed app header](https://github.com/hs366399/parity-runtime/blob/alpha-0.1.0/include/Parity/Application/ManagedApplication.h)

## Drive a session

| Call | What it does |
| --- | --- |
| `RunApplication()` | Creates, starts and drives a session until stop or failure. Your caller resumes after the session finishes. |
| `Application::Start()` | Composes and starts a session for a host that will drive it. |
| `Application::Tick()` | Runs one owner turn, including due timers and bounded ready work. The host controls event pumping and waiting. |
| `Application::NextDeadline()` | Reads the earliest pending Runtime timer deadline, if there is one. Future work can also arrive through a host notification. |
| `Application::Stop()` | Closes a running session. Inside an active callback, teardown waits until that callback returns. |

Blocking Runtime-owned execution can wait on idle. A host-owned session returns after each turn so the host can schedule its own events and rendering. A successful turn may report `WorkRemaining`, `Idle`, or `Stop`. Handle failure before reading the successful value. [Public lifecycle header](https://github.com/hs366399/parity-runtime/blob/alpha-0.1.0/include/Parity/Application/Application.h)

## Close a session

When a turn requests stop or fails, Runtime closes the session. During close it clears pending timers, stops started services in reverse order and destroys the module. On host shutdown, cancel any pending host callbacks that would call Runtime and stop a still-running session on its owner thread. Quiesce producers before destroying the borrowed objects used by actions and callbacks.

If you also run workers, give them an explicit shutdown path and publish their results back to the owner. Avoid waiting on the owner for work that requires another owner turn. [Threading and shutdown](https://github.com/hs366399/parity-runtime/blob/alpha-0.1.0/docs/architecture/threading.md) · [Background Jobs example](https://github.com/hs366399/parity-runtime/blob/alpha-0.1.0/examples/background_jobs/README.md)

[Use your own main](https://github.com/hs366399/parity-runtime/wiki/Use-your-own-main) · [Run a host-owned loop](https://github.com/hs366399/parity-runtime/wiki/Host-owned-event-loop) · [Troubleshooting](https://github.com/hs366399/parity-runtime/wiki/Troubleshooting)
