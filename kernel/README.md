# Kernel

This directory is reserved for the RAPTURE Kernel implementation.

No kernel code has been added yet. The initial implementation will begin after the boot protocol, cross-compiler target, linker layout, and build environment are documented.

Planned responsibilities:
- kernel entry and early initialization;
- diagnostic output;
- CPU and interrupt management;
- memory management;
- task scheduling;
- core kernel services.

Architecture-specific code is expected to live under `arch/` once the first implementation is established.
