# <img src="./docs/echelon-icon.svg" width="32" height="32" align="absmiddle" alt="Echelon" /> Echelon — Linux Systems `/INIT`

[![Layer: PID 1 /INIT](https://img.shields.io/badge/Layer%204-PID%201%20%2FINIT-f59e0b?style=flat-square&labelColor=f1f5f9)](https://github.com/michkochris/echelon)
[![Solarus: ANSI C89 Zero-Heap](https://img.shields.io/badge/Solarus-ANSI%20C89%20Zero--Heap-d97706?style=flat-square&labelColor=f1f5f9)](https://en.wikipedia.org/wiki/ANSI_C)
[![Titan: C++20 DAG](https://img.shields.io/badge/Titan-C%2B%2B20%20DAG-ea580c?style=flat-square&labelColor=f1f5f9)](https://github.com/michkochris/echelon)
[![Dependencies: Zero](https://img.shields.io/badge/Dependencies-Zero-94a3b8?style=flat-square&labelColor=f1f5f9)](#build--installation)
[![License: GPLv3 Platinum Shield](https://img.shields.io/badge/License-GPLv3%20Platinum%20Shield-b45309?style=flat-square&labelColor=f1f5f9)](https://www.gnu.org/licenses/gpl-3.0)

> [!TIP]
> `BUILD STATE:` `STEADY STABLE`  
> `STATUS:` `[████████████████] 100%` `PROGRESS: Solarus + Titan Live`
> ```text
> [!] Layer 4 Sovereign /INIT — Solarus (ANSI C89 PID 1) + Titan (C++20 DAG Supervisor)
> ```
> 🍃 Zero-heap, zero-`stdio`, zero-dependency Linux initialization & service supervision...

**Echelon** decouples Linux system initialization (`/INIT`) from service supervision by dividing responsibilities into two isolated tiers connected over a zero-heap `AF_UNIX` `SOCK_SEQPACKET` IPC bus (**OMNI-SPEECH**), with live zero-`/proc` telemetry (`echctl hud` & timed `echctl pulse`) backed by A/B ping-pong shared memory (`/run/echelon/state.shm` v2).

---

## <img src="./docs/echelon-icon.svg" width="32" height="32" align="absmiddle" alt="Echelon" /> Architecture Overview

```text
                       ┌─────────────────────────────────────────┐
                       │               LINUX KERNEL              │
                       └────────────────────┬────────────────────┘
                                            │ PID 1 Boot
                                            ▼
                       ┌─────────────────────────────────────────┐
                       │         SOLARUS (Tier 1 Floor)          │
                       │         omnivault_solaris.c (C89)       │
                       │  * Zero Heap (malloc-free)              │
                       │  * Zero stdio (raw POSIX read/write)    │
                       │  * signalfd + epoll Event Pump          │
                       │  * VFS Coldplug & Netlink Hotplug       │
                       │  * 4-Stage Self-Healing Fallback Ladder │
                       └────────────────────┬────────────────────┘
                                            │ OMNI-SPEECH Binary Bus
                                            ▼
                       ┌─────────────────────────────────────────┐
                       │          TITAN (Tier 2 Supervisor)      │
                       │         omnivault_titan.cc (C++20)      │
                       │  * Parallel DAG Service Supervision     │
                       │  * Service State Machine (*.svc)        │
                       │  * pidfd & timerfd Readiness Tracking   │
                       │  * Zero-/proc SHM Telemetry (hud/pulse) │
                       └─────────────────────────────────────────┘
```

---

## <img src="./docs/echelon-icon.svg" width="32" height="32" align="absmiddle" alt="Echelon" /> Build & Installation

### Host System Requirements (Debian / Kali)
Run inside `echelon/` before building (each dependency script automatically runs `./version.sh` to verify your host toolchain):

```sh
cd echelon

./basic_depends.sh    # Standard GNU/Linux GCC/G++ toolchain + core build tools
./clang_depends.sh    # Optional: Clang / LLVM + lld toolchain
./musl_depends.sh     # Optional: Static musl libc (musl-gcc) toolchain
./version.sh          # Check host toolchain & C89/C++20 compiler sanity
```

### Build & Stage
All build artifacts stage cleanly inside `_install/` with zero symlinks.

```sh
# Build full Echelon init suite & Layer 0 libraries (staged under _install/)
make all -j4

# Build statically linked musl PID 1 init binary
make musl-all

# Clean object files or deep-clean _install/
make clean
make clean-all
```

### Staging Layout (`_install/`):
- **`_install/sbin/init`**: PID 1 Init & Titan Supervisor executable.
- **`_install/bin/`**: Standalone executables (`echelon`, `echelond`, `echctl`, `arch-utils`, `service`).
- **`_install/lib/`**: `libarchutils.a` & `libarchutils.so`.
- **`_install/include/omnivault.h`**: Umbrella C89 / C99 ABI header.

---

## <img src="./docs/echelon-icon.svg" width="32" height="32" align="absmiddle" alt="Echelon" /> Usage

![Echelon CLI and Pulse Usage](./docs/echelon-usage-logo.svg)

Echelon acts as PID 1 (`/init`, `halt`, `poweroff`, `reboot`), the `echelond` supervisor daemon, and the `echctl` operator CLI — including `echctl pulse [sec]`, a timed yellow/gold zero-`/proc` process-life & cycle monitor that runs a live soak window (e.g. 10 seconds) and exits cleanly with a nominal summary.

```sh
# Timed 10-second live process-life & cycle monitor (auto-exits on completion)
echctl pulse 10

# Interactive live zero-/proc supervisor dashboard
echctl hud

# Unit status, critical-path boot blame, and Kahn DAG wave tree
echctl list
echctl status sshd-socket
echctl blame
echctl tree

# Lifecycle control & supervisor recovery
echctl restart dbus-broker
echelond --recover
echelon --version
```

---

## ⚡ Binary Autocomplete

`echelon` includes a ready-to-source `bashrc` helper inside `echelon/` that puts `_install/bin` on your `PATH`:

```sh
# Instant setup in the current shell (from echelon/)
source ./bashrc

# Persist across new terminals
echo "source $(pwd)/bashrc" >> ~/.bashrc
```

---

## <img src="./docs/echelon-icon.svg" width="32" height="32" align="absmiddle" alt="Echelon" /> Polyglot FFI & Developer Integration (`omnivault.h`)

Echelon exports a clean C89 / C99 ABI via `_install/include/omnivault.h` and libraries (`libarchutils.a`, `libarchutils.so`), enabling C, C++, Python, and Rust developers to embed rescue utilities directly in-memory.

### 1. C / C++ Integration Example

```c
#include <stdio.h>
#include <stdlib.h>
#include "omnivault.h"

int main(int argc, char **argv) {
    char *grep_args[] = { "grep", "-n", "Echelon", "README.md" };
    int status;

    omni_library_init();
    printf("Echelon / Arch-Utils Runtime: %s\n", omni_get_version());

    status = omni_dispatch_call("grep", 4, grep_args);
    return (status == 0) ? EXIT_SUCCESS : EXIT_FAILURE;
}
```

### 2. Python Polyglot FFI (`ctypes`) Example

```python
import ctypes
import os

lib_path = os.path.abspath("_install/lib/libarchutils.so")
echelon = ctypes.CDLL(lib_path)

echelon.omni_library_init.restype = ctypes.c_int
echelon.omni_get_version.restype = ctypes.c_char_p
echelon.omni_dispatch_call.argtypes = [ctypes.c_char_p, ctypes.c_int, ctypes.POINTER(ctypes.c_char_p)]
echelon.omni_dispatch_call.restype = ctypes.c_int

echelon.omni_library_init()
print(f"Loaded: {echelon.omni_get_version().decode('utf-8')}")
```

---

## <img src="./docs/echelon-icon.svg" width="32" height="32" align="absmiddle" alt="Echelon" /> Architectural Guardrails & Rules

All PID 1 development complies strictly with the non-negotiable rules in [vines_readme/INIT_RULES.md](vines_readme/INIT_RULES.md):
1. Zero Dynamic Heap Allocation (`malloc`-free).
2. Zero Buffered `stdio` (`FILE *`-free).
3. Pure ANSI C89 Compliance (`-std=c89 -pedantic`).
4. Non-Blocking Event Pump (`signalfd` + `epoll`).
5. Zero Package Managers or Heavy Parsers in PID 1.
6. Explicit HFSM Lifecycle Transitions.
7. File Descriptor & Signal Hygiene across `execve()`.
8. Enforced 4-Stage Fallback Escalation.

---

## Philosophy & Contact

*Built on Unix process isolation principles, Solaris SMF self-healing design, and clean-room **GPLv3** systems craft — a sovereign PID 1 metal floor engineered to boot, supervise, and recover without black boxes or external dependencies.*

🧙 [michkochris@gmail.com](mailto:michkochris@gmail.com)

<img src="./docs/echelon-wide-logo.svg" width="100%" alt="Echelon" />
