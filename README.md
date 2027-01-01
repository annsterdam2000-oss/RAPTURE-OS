# RAPTURE OS

**An independent operating system built from scratch.**

RAPTURE OS is an experimental operating system project targeting the x86_64 architecture. Its kernel is developed from the ground up in C and Assembly, with the goal of understanding and implementing the fundamental mechanisms of a modern operating system.

The project starts with a small bootable kernel and will grow incrementally. A graphical environment is intentionally out of scope until the kernel foundation is established.

> Built from the ground up. Designed to go deeper.

## Project status

**Early development — initial repository setup.**

No usable operating system or bootable kernel release is available yet. Features listed in the roadmap are goals, not completed functionality.

## Initial technical direction

| Area | Initial choice |
| --- | --- |
| Target architecture | x86_64 |
| Kernel languages | C and Assembly |
| Boot environment | UEFI |
| Development target | QEMU |
| Debugging | GDB |
| License | GPL-3.0-only |

Toolchain details and boot protocol will be documented before the first kernel implementation.

## Roadmap

1. Establish the build environment and cross-compilation toolchain.
2. Boot a minimal kernel in QEMU.
3. Add CPU tables, exception handling, and interrupt management.
4. Implement physical and virtual memory management.
5. Introduce timers and task scheduling.
6. Add foundational drivers and a basic kernel interface.
7. Design the user-space boundary and system-call interface.
8. Consider a graphical subsystem after the kernel foundation is stable.

See [ROADMAP.md](docs/ROADMAP.md) for the current development plan and [ARCHITECTURE.md](docs/ARCHITECTURE.md) for initial design notes.

## Building

Build instructions will be added once the toolchain and boot path are selected and verified.

## Contributing

The project is in its initial stage. Design discussions, documentation improvements, and carefully scoped code contributions are welcome. Please open an issue before proposing major architectural changes.

## License

RAPTURE OS is licensed under the **GNU General Public License v3.0 only**. See [LICENSE](LICENSE) for the full license text.
