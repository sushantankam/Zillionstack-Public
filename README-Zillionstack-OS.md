# Zillionstack OS

Zillionstack OS is an operating-system research project built around a
format-agnostic application model. It runs native Linux binaries alongside
Windows PE and macOS Mach-O applications from one shared command and runtime
path.

The project combines Linux kernel engineering, systems programming,
cross-format runtimes, sandboxing, packaging, and boot/release infrastructure
into a custom operating system image.

## What the project demonstrates

- A custom Linux-based OS with an automated build and boot-test pipeline
- One universal dispatcher for scripts, ELF, PE, Mach-O, and foreign-ISA
  binaries
- Integration with the Chimera cross-format runtime
- Declarative runtime manifests and format-based routing
- CLI application management across multiple binary ecosystems
- Sandbox profiles for native and foreign application execution
- Session and application state continuity
- Signed and sealed OS image workflows
- System-wide command logging with disclosure and sensitive-flag redaction
- Observability for processes, CPU, memory, devices, and resource control

## System architecture

```text
Application execution request
  -> kernel binary-format registration
  -> universal Rust dispatcher
  -> format detection
  -> declarative runtime selection
  -> native or compatibility runtime
  -> application process
```

Linux executables pass through the native path. PE and Mach-O executables use
owned runtime backends. Foreign instruction-set binaries can be routed through
a user-space translation backend.

The architecture keeps format detection and execution policy separate:

- **Kernel layer:** custom kernel configuration and binary registration
- **Detection layer:** shared format probe exposed through a C-compatible ABI
- **Dispatch layer:** runtime manifest lookup and process launch
- **Management layer:** CLI tools for applications, sessions, sandboxing,
  logging, updates, and system state
- **Build layer:** reproducible ISO generation, boot testing, packaging, and
  release validation

## Key capabilities

### Universal execution

Zillionstack OS uses one execution entry point rather than separate
desktops or user-facing compatibility layers. The format of an application is
handled as an implementation detail by the runtime system.

### Application identity

The OS is designed around application identity across delivery formats.
Installed applications are tracked and managed independently of the format
used to deliver them.

### Sandboxing

Application execution can be constrained through named, manifest-declared
sandbox profiles. Profiles support ecosystem-specific testing and stricter
untrusted-program isolation.

### CLI management

The `zsctl` management surface covers application and runtime operations,
session management, logging, system monitoring, resource limits, and software
generation management.

### Observability

The system provides process and resource visibility across native ELF,
Windows PE, macOS Mach-O, and translated applications. It is designed to
degrade safely on machines without optional sensors or accelerators.

### Build and verification

The OS image is built reproducibly and can be boot-tested in virtual
machines. Release workflows validate bootability and apply fail-closed checks
before publishing artifacts.

## Technologies

- Rust
- C and POSIX systems interfaces
- Linux kernel configuration
- Docker and reproducible build containers
- Python build and test automation
- ELF, PE, and Mach-O binary formats
- binfmt-style format registration
- systemd, cgroups, and Landlock
- dm-verity and encrypted persistent state
- Signed OS and application artifacts
- QEMU and virtual-machine acceptance testing
- GitHub Actions CI

## Engineering outcomes

- Designed and implemented a cross-format process-dispatch pipeline
- Built a custom kernel and CLI-focused live/installed OS workflow
- Integrated native, PE, Mach-O, and foreign-architecture execution paths
- Added fail-closed sandbox and logging controls
- Automated image construction and boot smoke testing
- Created managed application identity and installed-state handling
- Built CLI monitoring and resource-control surfaces
- Implemented measurable cross-format compatibility testing

## Project boundary

This overview describes the public architecture and completed project areas.
Internal roadmaps, unpublished compatibility approaches, signing procedures,
credentials, private infrastructure details, and future commercial plans are
not part of this document.
