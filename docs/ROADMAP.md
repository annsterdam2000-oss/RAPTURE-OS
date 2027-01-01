# Development Roadmap

This roadmap describes intended milestones. A milestone is complete only after its implementation has been tested and documented.

## M0 — Project foundation
- [x] Create repository and initial project documentation.
- [ ] Decide the boot protocol and exact toolchain versions.
- [ ] Add contribution and coding conventions.
- [ ] Add a reproducible build environment.

## M1 — First boot
- [ ] Create a minimal x86_64 kernel entry point.
- [ ] Establish the bootloader-to-kernel handoff.
- [ ] Set up a basic serial or framebuffer output path.
- [ ] Boot under QEMU.
- [ ] Document the exact reproduction steps.

**Exit criterion:** a reproducible QEMU run reaches the kernel and prints a diagnostic message produced by the kernel itself.

## M2 — CPU foundations
- [ ] Define the kernel's CPU initialization sequence.
- [ ] Configure descriptor tables as required by the chosen boot environment.
- [ ] Add exception handlers.
- [ ] Add interrupt descriptor and dispatch infrastructure.
- [ ] Add a programmable timer source.

## M3 — Memory management
- [ ] Parse the memory map provided by the boot environment.
- [ ] Implement a physical page-frame allocator.
- [ ] Establish and document the virtual memory layout.
- [ ] Configure paging and kernel mappings.
- [ ] Add a kernel heap allocator.

## M4 — Tasks and scheduling
- [ ] Define task and context structures.
- [ ] Implement context switching.
- [ ] Add a basic scheduler.
- [ ] Add synchronization primitives.

## M5 — Kernel services
- [ ] Define a driver model.
- [ ] Add foundational device drivers.
- [ ] Design a virtual filesystem interface.
- [ ] Implement a minimal initial filesystem.
- [ ] Define a system-call boundary.

## M6 — User space
- [ ] Define executable and process-loading strategy.
- [ ] Load a first user-space program.
- [ ] Add basic process isolation.
- [ ] Create a minimal command-line environment.

## M7 — Graphics (deferred)
- [ ] Specify graphics and input architecture.
- [ ] Add display and input drivers.
- [ ] Design a windowing or compositor model.

Graphics work starts only after the kernel foundation is stable enough to support it.

## Engineering rules
- Prefer small, reviewable changes.
- Document architectural decisions before they become difficult to reverse.
- Test in QEMU before relying on physical hardware.
- Do not mark roadmap items complete without a reproducible test.
- Keep third-party code and its licenses clearly identified.
