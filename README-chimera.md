# Chimera

Chimera is a from-scratch, cross-platform binary runtime written in Rust.
It executes ELF, Windows PE, and macOS Mach-O programs on Linux through a
shared, format-independent loading pipeline.

Chimera is MIT licensed and designed around permissive, zero-copyleft
dependencies.

## Project overview

The loader performs binary parsing, segment mapping, stack construction,
entry-point handoff, and platform-specific runtime integration without using
Wine, Darwin emulation, or a GPL-derived compatibility implementation.

Supported and in-progress areas include:

- ELF/Linux binaries, including PIE and dynamic-loader integration
- Windows PE binaries and a growing Win32 console runtime
- macOS Mach-O binaries and BSD-syscall support
- Shared memory, stack, and entry-point infrastructure across formats
- Reproducible Docker-based builds and automated tests
- Clean-failure reporting for missing runtime functionality

## Engineering highlights

- Built reusable Rust infrastructure for loading three different executable
  formats through one pipeline.
- Maps executable segments with the correct base address and memory
  protections for fixed and position-independent binaries.
- Implements format-specific stacks and entry-point transitions.
- Provides machine-readable loader diagnostics for CI and test automation.
- Uses pinned Rust and container toolchains for reproducible builds.
- Separates format parsing, loading, runtime translation, and CLI concerns.

## Architecture

```text
Source binary
  -> format parser
  -> common load/map pipeline
  -> format-specific runtime translation
  -> native entry-point handoff
```

The shared common crate owns the parts that are independent of file format.
ELF, PE, and Mach-O crates retain format-specific parsing and compatibility
behavior.

## Technologies

- Rust
- Linux system calls and ELF process setup
- Windows PE parsing and Win32 compatibility
- Mach-O parsing and BSD syscall translation
- Docker
- Cargo and automated workspace testing

## Quality and reproducibility

- Workspace-level unit and integration tests
- Hand-crafted ELF, PE, and Mach-O fixtures
- Machine-readable loader output
- Pinned compiler and container versions
- License-dependency verification
- Cross-format regression coverage

For build and test instructions, open the repository's public build
documentation. Detailed compatibility boundaries and unpublished development
plans are intentionally not included in this overview.

## License

This project is MIT licensed.
