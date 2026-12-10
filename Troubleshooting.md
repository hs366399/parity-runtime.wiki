# Troubleshooting

## Build and link

| Symptom | What to check |
| --- | --- |
| CMake cannot find the generator or preset | Use Windows Command Prompt or Linux Bash with the [required tools](https://github.com/hs366399/parity-runtime/wiki/System-requirements). Run presets from the directory containing `CMakePresets.json`. |
| `find_package(ParityRuntime)` fails in your own project | Set `ParityRuntime_DIR` to the directory holding `ParityRuntimeConfig.cmake`. Check that the install is complete and that architecture, compiler, linkage, Release configuration and CRT match. [Use the Windows SDK](https://github.com/hs366399/parity-runtime/wiki/Use-the-Windows-SDK) |
| The linker reports duplicate `main()` | If you own `main()`, omit `Parity::Entry` and `Parity::CliEntry` from that executable. [Choose your integration model](https://github.com/hs366399/parity-runtime/wiki/Choose-your-integration-model) |
| An installed component or a DLL is missing | Confirm the SDK includes the requested component and stage the matching DLLs for shared linkage. Start a new build directory after changing SDKs. [Standalone CMake example](https://github.com/hs366399/parity-runtime/blob/alpha-0.1.0/examples/integration/CMakeLists.txt) |

## Start and drive the application

| Symptom | What to check |
| --- | --- |
| Startup returns an error before the first turn | Inspect the returned `Result`. Check the factory, owned arguments, module composition and service startup. A retry uses a new `Application`. |
| Your event loop stops responding | Use the [host-owned lifecycle](https://github.com/hs366399/parity-runtime/wiki/Host-owned-event-loop) to schedule short turns. Keep blocking work out of owner callbacks and leave waiting to the host. |
| A timer or worker result never arrives | Schedule another owner turn. Use `NextDeadline()` for timers and a host-native notification for other ready work. |
| A tick reports a conflict after shutdown | Cancel pending host callbacks when the session stops or fails. Schedule ticks only while the session is running and do so from its owner thread. |
| CLI or client discovery cannot see an action | Check the [CLI](https://github.com/hs366399/parity-runtime/wiki/Counter-CLI) or [local MCP](https://github.com/hs366399/parity-runtime/wiki/Connect-a-local-MCP-client) build profile and verify that the chosen caller has a grant for the action. |

For a reproducible starting point, run the smallest matching [example](https://github.com/hs366399/parity-runtime/wiki/Examples), then compare how your application links and schedules Runtime. [Application lifecycle](https://github.com/hs366399/parity-runtime/wiki/Application-lifecycle) · [Home](https://github.com/hs366399/parity-runtime/wiki/Home)
