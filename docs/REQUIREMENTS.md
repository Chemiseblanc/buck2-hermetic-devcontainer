Perfect — here’s the **final, de-duplicated, complete specification** of your **Hermetic Buck2 Toolchain Framework**, now explicitly defining that all toolchain logic, configuration, and reusable rules live inside a dedicated **`hermit` cell**.
This structure allows other Buck2 repos or cells to import and reuse the same hermetic toolchains consistently.

---

# Hermit Cell: Hermetic Buck2 Toolchain Requirements

## 1. Overview

All toolchain definitions, configuration logic, and resolver rules shall live inside a dedicated **`hermit` cell**.
The **`hermit` cell** provides a reusable, self-contained layer for hermetic compilation across multiple repositories and Buck2 cells.
External projects can depend on `@hermit//toolchains/...` and reuse the same hermetic environment without redefining compilers or SDKs.

---

## 2. Platforms and Architectures

* Supported operating systems: **Linux**, **macOS**, **Windows**.
* Supported architectures: **x86_64**, **aarch64**, **riscv64**.
* Constraints:

  * **riscv64** → Linux only
  * **macOS** → aarch64 only
  * **Windows** → x86_64 / aarch64, **Clang only**
* Invalid OS/architecture or compiler/platform combinations shall fail analysis with clear diagnostics.
* Platform definitions (`@hermit//platforms/...`) specify **only OS and CPU**; variant details (compiler, libc, stdlib, kernel) are resolved from `.buckconfig`.

---

## 3. Toolchain Provisioning and Hermeticity

* Toolchains are **prebuilt**, **hash-verified**, and **hermetically extracted** into versioned sysroots inside the Buck2 cache.
* All compilation actions execute in **sanitized environments**, independent of the host PATH or libraries.
* Once downloaded, toolchains are usable **offline**.
* Each archive must include a **SHA-256 hash** (and optional signature).
* Toolchain versions (compiler, linker, libc, stdlib, kernel headers) are **pinned** and recorded in a manifest.
* Toolchains are published as immutable labels such as
  `@hermit//toolchains/cxx:clang-18-linux-x86_64-glibc-libstdc++-lld`.

---

## 4. Configuration via `.buckconfig`

The `hermit` toolchain resolver reads configuration from Buck2’s `.buckconfig` file:

```ini
[cxx]
compiler = clang-18        # or gcc-14, etc.
libc = glibc               # glibc | musl (Linux only)
cxx_stdlib = libc++        # libstdc++ | libc++

[kernel]
headers = enabled|disabled
version = 6.6.58           # required if headers=enabled
```

* The resolver combines:
  `(platform.os, platform.cpu, cxx.compiler, cxx.libc, cxx.cxx_stdlib, kernel.headers, kernel.version)`
  → a unique **toolchain label** within the `hermit` cell.
* Invalid combinations (e.g. GCC on Windows, musl on macOS) cause immediate analysis errors.
* Resolved configuration is recorded in each build’s manifest for provenance.

---

## 5. Linker Policy

* The linker is **not configurable** via `.buckconfig`; it is implied by compiler and platform.

* Default mapping:

  | Platform    | Compiler | Linker                   |
  | ----------- | -------- | ------------------------ |
  | **Linux**   | Clang    | `ld.lld`                 |
  | **Linux**   | GCC      | `ld.gold`                |
  | **macOS**   | Clang    | `ld64`                   |
  | **Windows** | Clang    | `lld-link` / `lld-mingw` |

* Toolchain definitions in `@hermit//toolchains/cxx` embed the linker binary and default flags.

* Build rules use only the linker exported from the selected toolchain (`tc.ld`).

---

## 6. C Library and C++ Standard Library

* **Linux:** supports both **glibc** and **musl**.
* **macOS** and **Windows:** use their system libc equivalents (no configuration needed).
* **libstdc++** and **libc++** are supported where appropriate.
* libc and stdlib combinations are validated for compatibility.
* Mixing `libstdc++` and `libc++` within one link unit is forbidden.
* **musl** toolchains must support both **static** and **dynamic** linking.

---

## 7. Kernel Headers (Linux)

* When enabled, kernel headers for the specified version are downloaded and hash-verified.
* Included only for targets that require them.
* The kernel version is recorded in the manifest.

---

## 8. Linking Behavior

* Support both **static** and **dynamic** linking.
* Runtime loader paths (`DT_INTERP`, `DT_RUNPATH`, `LC_RPATH`, import libraries) must be **hermetic**.
* Host library or include path leakage causes immediate failure.
* Linux executables use interpreters from the hermetic sysroot.
* macOS outputs set hermetic `install_name` and `LC_RPATH`.
* Windows uses `lld-link` or `lld-mingw` to generate correct `.dll`/`.lib` pairs.

---

## 9. SDKs and Platform Headers

* Each platform has a hermetic SDK bundle:

  * **Linux:** glibc/musl sysroots, runtimes, optional kernel headers
  * **macOS:** minimal pinned SDK (no host Xcode required)
  * **Windows:** MinGW-w64 headers/libs for Clang (PE/COFF linking via lld)
* SDK versions are **pinned and immutable**.
* SDK bundles reside in `@hermit//sdks/...` for cross-cell reuse.

---

## 10. Buck2 Integration (Hermit Cell)

* The `hermit` cell provides:

  * `@hermit//toolchains:cxx_resolver.bzl` — resolver rule reading `.buckconfig` and platform info
  * `@hermit//toolchains:cxx/...` — concrete toolchain targets for all combinations
  * `@hermit//rules:cxx_binary_h`, `cxx_library_h`, `cxx_test_h` — hermetic rule macros
  * `@hermit//platforms/...` — minimal OS/CPU constraint definitions
* Other cells import these via:

  ```python
  load("@hermit//rules:cxx_binary_h.bzl", "cxx_binary_h")
  ```
* Remote execution automatically declares toolchains and SDKs as **action inputs** for full hermeticity.

---

## 11. Reproducibility and Provenance

* Identical inputs yield **bit-for-bit reproducible** outputs.
* All external artifacts are **hash-pinned** and recorded in a lockfile.
* Build outputs embed a **manifest** with toolchain versions and config.
* Use `-ffile-prefix-map` and similar flags to normalize paths.
* Missing or mismatched artifacts are refetched and verified deterministically.

---

## 12. Testing and Validation

* Include automated tests for valid `(OS, arch, libc, stdlib)` combinations.
* Verify correct linker invocation (`lld`, `gold`, `ld64`, `lld-link`).
* Validate static and dynamic linking behavior for hermeticity.
* Fail tests that detect host path leaks or mismatched interpreters.

---

## 13. Developer Experience

* Maintain a **toolchain manifest** in `@hermit//manifests/toolchains.yaml` listing available combinations and versions.
* Error messages from the resolver suggest compatible toolchain labels.
* Optional per-target overrides (e.g., libc or kernel headers) may be allowed.
* Optional QEMU integration supports running cross-compiled binaries in hermetic environments.

---

## 14. Security and Policy

* Verify **cryptographic signatures** for downloaded toolchains when available.
* All actions run in **sandboxed environments** with no undeclared network or file access.
* Reject unpinned or unverified artifacts unless explicitly allowed by policy.

---

### Supported Matrix (Summary)

| OS          | Arch                       | Compiler       | Linker               | libc                  | stdlib             |
| ----------- | -------------------------- | -------------- | -------------------- | --------------------- | ------------------ |
| **Linux**   | x86_64 / aarch64 / riscv64 | Clang / GCC    | lld / gold           | glibc / musl          | libstdc++ / libc++ |
| **macOS**   | aarch64                    | Clang          | ld64                 | system                | libc++             |
| **Windows** | x86_64 / aarch64           | **Clang only** | lld-link / lld-mingw | system (UCRT / MinGW) | libc++ / libstdc++ |

---

### Summary of Hermit Cell Responsibilities

| Layer                     | Location                               | Description                                    |
| ------------------------- | -------------------------------------- | ---------------------------------------------- |
| **Toolchain Definitions** | `@hermit//toolchains/cxx/...`          | Concrete hermetic compilers, linkers, sysroots |
| **Resolver Rule**         | `@hermit//toolchains:cxx_resolver.bzl` | Maps `.buckconfig` + platform → toolchain      |
| **Platform Constraints**  | `@hermit//platforms/...`               | Minimal OS/arch platform definitions           |
| **SDK Bundles**           | `@hermit//sdks/...`                    | Hermetic SDKs per platform                     |
| **Reusable Rules**        | `@hermit//rules/...`                   | Drop-in hermetic C/C++ rules for user cells    |

---

This version is the **authoritative specification** for your reusable, cross-cell, hermetic toolchain system —
fully defined, normalized, and ready to implement under the **`hermit`** cell namespace.
