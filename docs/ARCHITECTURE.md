# Initial Architecture Notes

**Status:** proposed direction; not yet implemented.

## Goals
- Build an operating system kernel independently rather than modifying an existing general-purpose kernel.
- Start with x86_64.
- Keep the early kernel small and understandable.
- Make progress measurable through reproducible emulator tests.
- Delay graphical features until core kernel facilities exist.

## Initial platform
- CPU target: x86_64.
- Boot environment: UEFI.
- Emulator: QEMU.
- Debugger: GDB.
- Kernel implementation: C with a small amount of architecture-specific Assembly.

The exact boot protocol, compiler target, ABI, linker layout, and emulator machine configuration must be selected and documented before the first bootable milestone.

## Proposed subsystem boundaries
- `arch/x86_64/`: CPU-specific entry, tables, interrupt handling, and context switching.
- `kernel/`: architecture-independent kernel logic.
- `mm/`: physical and virtual memory management.
- `drivers/`: hardware and virtual-device drivers.
- `fs/`: filesystem interfaces and implementations.
- `include/`: shared kernel headers.

These are planning boundaries, not a promise that every directory already exists.

## Design principles
1. Keep hardware-specific code behind narrow interfaces where practical.
2. Avoid unnecessary dependencies in the kernel.
3. Make boot assumptions explicit.
4. Treat errors and exceptional CPU states as first-class engineering concerns.
5. Keep test instructions close to the subsystem they validate.

## Open decisions
- Bootloader versus a custom UEFI loader.
- GCC versus Clang cross-compilation target.
- SysV AMD64 ABI details and kernel calling conventions.
- Kernel image format and linker script.
- Serial output strategy for the first milestone.
- Whether the initial kernel will be monolithic (recommended for the first prototype).
