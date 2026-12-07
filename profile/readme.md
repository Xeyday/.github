<h1 align="center">
  Xeyday
</h1>

Xeyday is a game engine built upon a modular multimedia application framework primarily focused on game development.
Each module can be integrated into your project individually, along with any required dependencies.

- **Kernel**
    - [Xeyday.Fundamentals](https://github.com/Xeyday/fundamentals) — a common foundation for the entire framework: target environment detection, compiler abstractions and intrinsics, constants, fundamental types, and CMake and CI support
- **Core** — independent low-level modules that provide basic and extensible functionality
    - [Xeyday.Log](https://github.com/Xeyday/log)
    - Xeyday.Debug
    - Xeyday.VFS — an extensible virtual file system
    - [Xeyday.Math](https://github.com/Xeyday/math)
    - Xeyday.HLRHI (High-Level Render Hardware Interface) — a frame graph–based rendering abstraction implemented directly on top of graphics APIs, without an intermediate low-level RHI layer
    - Xeyday.Sound — a sound scene API
- **Middleware** — domain-specific modules built on top of lower-level modules
    - Xeyday.Forge — an asset manager built on Xeyday.VFS
    - Xeyday.Symphony — a sound manager built on Xeyday.Sound
    - Xeyday.Telemetry — a data collection module for telemetry, including statistics and output from Xeyday.Log and Xeyday.Debug
- **Framework**
    - Xeyday — an umbrella module that aggregates everything into a game engine, allowing your project to use it by linking against a single module
