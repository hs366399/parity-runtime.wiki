# Build from source

Build the included Hello World to check your [toolchain](https://github.com/hs366399/parity-runtime/wiki/System-requirements).

## Windows (Command Prompt)

1. Open Command Prompt in the parent directory where you want the checkout. Clone Runtime and initialize its pinned logging dependency.

```bat
git clone --branch alpha-0.1.0 https://github.com/hs366399/parity-runtime.git
cd parity-runtime
git submodule update --init third_party/spdlog
```

2. From the Runtime root, configure the headless Debug preset and compile the Hello World target.

```bat
cmake --preset win-headless-debug -DPARITY_BUILD_EXAMPLES=ON -DPARITY_BUILD_TESTS=OFF
cmake --build --preset win-headless-debug --target parity_hello_world
```

3. Run the greeting.

```bat
build\win-headless-debug\Debug\parity_hello_world.exe --headless
```

## Linux (Bash)

1. From the parent directory, clone Runtime and initialize its pinned logging dependency.

```bash
git clone --branch alpha-0.1.0 https://github.com/hs366399/parity-runtime.git
cd parity-runtime
git submodule update --init third_party/spdlog
```

2. From the Runtime root, configure the portable Ninja preset and compile Hello World.

```bash
cmake --preset portable-core-debug -DPARITY_BUILD_EXAMPLES=ON -DPARITY_BUILD_TESTS=OFF
cmake --build --preset portable-core-debug --target parity_hello_world
```

3. Run the greeting.

```bash
./build/portable-core-debug/parity_hello_world --headless
```

The portable preset is available in the source tree. Independent native Linux verification remains open for this candidate.

## Check the result

Hello World should print the same line on either platform and exit.

```text
Hello from Parity HelloWorld (headless)
```

Try editing [HelloWorld.cpp](https://github.com/hs366399/parity-runtime/blob/alpha-0.1.0/examples/hello_world/HelloWorld.cpp), then rebuild and rerun. Rerun configure when you change CMake options. Browse `include/Parity` for headers, `src` for implementations, and `examples` for applications.

### Common setup problems

| Symptom | What to check |
| --- | --- |
| Clone cannot access the repository | Check the repository URL and your Git connection. |
| CMake reports a missing preset | Run it from the checkout containing `CMakePresets.json`. |
| CMake cannot find the compiler or generator | Recheck the [toolchain](https://github.com/hs366399/parity-runtime/wiki/System-requirements). |
| The logging dependency is missing | Initialize `third_party/spdlog` and rerun configure. |
| The executable is missing | Check the target built successfully, then look in the output directory shown in the run command. |

### Build Counter for the CLI and optional MCP walkthroughs

From the Runtime root in Windows Command Prompt, initialize the additional dependencies and build in a separate directory.

```bat
git submodule update --init third_party/spdlog third_party/cpp-httplib third_party/nlohmann-json
cmake --preset win-headless-debug -B build/wiki-counter -DPARITY_BUILD_EXAMPLES=ON -DPARITY_BUILD_TESTS=OFF -DPARITY_ENABLE_CLI=ON -DPARITY_ENABLE_MCP=ON
cmake --build build/wiki-counter --config Debug --target parity_cli_counter
```

Open Command Prompt in `build\wiki-counter\Debug` for the [Counter CLI walkthrough](https://github.com/hs366399/parity-runtime/wiki/Counter-CLI). Counter starts a listener only when explicitly requested.

[Check your tools](https://github.com/hs366399/parity-runtime/wiki/System-requirements) · [Install the SDK](https://github.com/hs366399/parity-runtime/wiki/Use-the-Windows-SDK) · [Home](https://github.com/hs366399/parity-runtime/wiki/Home)
