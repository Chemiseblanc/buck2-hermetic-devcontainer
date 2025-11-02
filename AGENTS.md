# AGENTS.md: Buck2 Hermetic Toolchain Testing Guide

## Overview

This workspace implements a **Hermetic Buck2 Toolchain Framework** using a dedicated `hermit` cell. The framework provides reusable, hermetic C/C++ toolchains that work across multiple platforms and architectures without depending on host system libraries or compilers.

## Repository Structure

```
/workspace/
├── .buckconfig              # Root cell configuration
├── hermit/                  # Hermit cell: all toolchain logic
│   ├── .buckconfig          # Hermit cell config
│   ├── BUCK                 # Cell-level targets
│   ├── constraints/BUCK     # Platform constraint definitions
│   ├── platforms/           # OS/CPU platform definitions
│   │   ├── BUCK
│   │   └── execution/BUCK
│   └── toolchains/BUCK      # Toolchain resolver and definitions
├── toolchains/BUCK          # Root toolchain references
├── src/                     # Example source code
│   ├── BUCK                 # Build targets
│   └── main.cpp             # Simple Hello World program
└── docs/REQUIREMENTS.md     # Complete specification
```

## Cell Configuration

The workspace uses Buck2 cells as defined in `.buckconfig`:

- **root** (`.`): Main project cell
- **hermit**: Toolchain and platform definitions
- **toolchains**: Toolchain references
- **prelude**: Build rule prelude (hermit)
- **none**: Empty cell

## Supported Platform Matrix

| OS          | Architecture              | Compiler       | Linker               | libc                  | C++ stdlib         |
|-------------|---------------------------|----------------|----------------------|-----------------------|--------------------|
| **Linux**   | x86_64, aarch64, riscv64  | Clang, GCC     | lld, gold            | glibc, musl           | libstdc++, libc++  |
| **macOS**   | aarch64 only              | Clang only     | ld64                 | system                | libc++             |
| **Windows** | x86_64, aarch64           | Clang only     | lld-link, lld-mingw  | UCRT, MinGW           | libc++, libstdc++  |

### Platform Constraints

- **riscv64**: Linux only
- **macOS**: aarch64 only (Apple Silicon)
- **Windows**: Clang compiler only (no GCC support)

## Configuration Options

All toolchain configuration is controlled via `.buckconfig`:

### C++ Compiler Configuration

```ini
[cxx]
compiler = clang-18        # Options: clang-18, clang-17, gcc-14, gcc-13, etc.
libc = glibc               # Options: glibc, musl (Linux only)
cxx_stdlib = libc++        # Options: libstdc++, libc++
```

### Kernel Headers (Linux only)

```ini
[kernel]
headers = enabled          # Options: enabled, disabled
version = 6.6.58           # Required when headers=enabled
```

## Testing Different Platform Configurations

### 1. Testing Linux x86_64 with Clang + glibc + libc++

**Configuration** (`.buckconfig`):
```ini
[cxx]
compiler = clang-18
libc = glibc
cxx_stdlib = libc++

[kernel]
headers = enabled
version = 6.6.58
```

**Build command**:
```bash
buck2 build //src:main --target-platforms=@hermit//platforms:linux-x86_64
```

**Expected toolchain**: `@hermit//toolchains/cxx:clang-18-linux-x86_64-glibc-libc++-lld`

### 2. Testing Linux aarch64 with GCC + musl + libstdc++

**Configuration** (`.buckconfig`):
```ini
[cxx]
compiler = gcc-14
libc = musl
cxx_stdlib = libstdc++

[kernel]
headers = disabled
```

**Build command**:
```bash
buck2 build //src:main --target-platforms=@hermit//platforms:linux-aarch64
```

**Expected toolchain**: `@hermit//toolchains/cxx:gcc-14-linux-aarch64-musl-libstdc++-gold`

### 3. Testing macOS aarch64 (Apple Silicon)

**Configuration** (`.buckconfig`):
```ini
[cxx]
compiler = clang-18
# libc and cxx_stdlib use system defaults for macOS
```

**Build command**:
```bash
buck2 build //src:main --target-platforms=@hermit//platforms:macos-aarch64
```

**Expected toolchain**: `@hermit//toolchains/cxx:clang-18-macos-aarch64-system-libc++-ld64`

### 4. Testing Windows x86_64 with Clang

**Configuration** (`.buckconfig`):
```ini
[cxx]
compiler = clang-18
cxx_stdlib = libc++
```

**Build command**:
```bash
buck2 build //src:main --target-platforms=@hermit//platforms:windows-x86_64
```

**Expected toolchain**: `@hermit//toolchains/cxx:clang-18-windows-x86_64-ucrt-libc++-lld-link`

### 5. Testing RISC-V 64-bit (Linux only)

**Configuration** (`.buckconfig`):
```ini
[cxx]
compiler = gcc-14
libc = glibc
cxx_stdlib = libstdc++

[kernel]
headers = enabled
version = 6.6.58
```

**Build command**:
```bash
buck2 build //src:main --target-platforms=@hermit//platforms:linux-riscv64
```

**Expected toolchain**: `@hermit//toolchains/cxx:gcc-14-linux-riscv64-glibc-libstdc++-gold`

## Static vs Dynamic Linking Tests

### Testing Static Linking

**Build command**:
```bash
buck2 build //src:main --target-platforms=@hermit//platforms:linux-x86_64 \
    -c cxx.link_style=static
```

**Verification**:
```bash
file buck-out/v2/gen/root/.../main
# Should show: statically linked

ldd buck-out/v2/gen/root/.../main
# Should show: not a dynamic executable (for fully static)
```

### Testing Dynamic Linking

**Build command**:
```bash
buck2 build //src:main --target-platforms=@hermit//platforms:linux-x86_64 \
    -c cxx.link_style=shared
```

**Verification**:
```bash
ldd buck-out/v2/gen/root/.../main
# Should show hermetic interpreter and library paths only
```

## Validation and Testing Checklist

### ✓ Hermeticity Validation

1. **No host library leakage**:
   ```bash
   # Linux/macOS
   ldd buck-out/v2/gen/root/.../main | grep -v hermit
   
   # Should only show hermetic sysroot paths
   ```

2. **No host include path leakage**:
   ```bash
   buck2 build //src:main -v 5 2>&1 | grep -E '/usr/include|/usr/local'
   # Should return no matches
   ```

3. **Reproducibility test**:
   ```bash
   buck2 build //src:main
   sha256sum buck-out/v2/gen/root/.../main > hash1.txt
   
   buck2 clean
   buck2 build //src:main
   sha256sum buck-out/v2/gen/root/.../main > hash2.txt
   
   diff hash1.txt hash2.txt
   # Should show identical hashes
   ```

### ✓ Invalid Configuration Tests

These should **fail** with clear error messages:

1. **GCC on Windows** (unsupported):
   ```bash
   # Edit .buckconfig: compiler = gcc-14
   buck2 build //src:main --target-platforms=@hermit//platforms:windows-x86_64
   # Expected: Analysis error - GCC not supported on Windows
   ```

2. **musl on macOS** (invalid):
   ```bash
   # Edit .buckconfig: libc = musl
   buck2 build //src:main --target-platforms=@hermit//platforms:macos-aarch64
   # Expected: Analysis error - musl only valid on Linux
   ```

3. **riscv64 on macOS** (unsupported):
   ```bash
   buck2 build //src:main --target-platforms=@hermit//platforms:macos-riscv64
   # Expected: Platform definition error - riscv64 only supported on Linux
   ```

## Cross-Compilation Testing

### Build for different target from current host

```bash
# Example: Build Linux ARM64 binary from x86_64 host
buck2 build //src:main --target-platforms=@hermit//platforms:linux-aarch64

# Verify cross-compilation
file buck-out/v2/gen/root/.../main
# Should show: ARM aarch64 executable
```

### Testing with QEMU (optional)

If QEMU integration is enabled:

```bash
# Run cross-compiled binary in hermetic QEMU environment
buck2 run //src:main --target-platforms=@hermit//platforms:linux-riscv64
# Should execute via qemu-riscv64 with hermetic sysroot
```

## Querying Available Toolchains

```bash
# List all available toolchain targets
buck2 targets @hermit//toolchains/cxx/...

# Query toolchain for specific configuration
buck2 cquery "kind(cxx_toolchain, @hermit//toolchains/cxx/...)" \
    --target-platforms=@hermit//platforms:linux-x86_64
```

## Debugging Build Issues

### Enable verbose output

```bash
buck2 build //src:main -v 5
```

### Inspect toolchain resolution

```bash
buck2 audit config cxx
buck2 audit config kernel
```

### View resolved toolchain details

```bash
buck2 cquery //src:main --target-platforms=@hermit//platforms:linux-x86_64
```

### Check action commands

```bash
buck2 build //src:main --show-simple-output --show-full-simple-output
```

## Common Issues and Solutions

### Issue: Toolchain not found

**Symptom**: Error resolving toolchain label

**Solution**: 
1. Verify `.buckconfig` has valid `[cxx]` section
2. Check platform/compiler/libc combination is supported (see matrix above)
3. Ensure hermit cell BUCK files define the required toolchain target

### Issue: Host library leakage

**Symptom**: `ldd` shows `/usr/lib/` paths

**Solution**:
1. Verify toolchain sysroot is correctly configured
2. Check linker flags include `-nostdlib` and hermetic library paths
3. Ensure `DT_INTERP` points to hermetic interpreter

### Issue: Build not reproducible

**Symptom**: Different hashes on rebuild

**Solution**:
1. Verify `-ffile-prefix-map` flags are set
2. Check timestamps are normalized
3. Ensure no host environment variables leak into build

## Remote Execution Considerations

When using remote execution:

1. Toolchains and SDKs must be declared as action inputs
2. All artifact URLs must be accessible from remote workers
3. Hash verification ensures identical toolchains across workers
4. Sandbox configuration must prevent host library access

## Manifest and Provenance

Each build produces a manifest recording:

- Toolchain version (compiler, linker, libc, stdlib)
- Kernel headers version (if enabled)
- Platform configuration (OS, arch)
- SDK versions
- Build configuration hash

**Location**: `buck-out/v2/gen/root/.../main.manifest`

## Next Steps for Implementation

Since the BUCK files are currently empty, you will need to:

1. **Define platform constraints** in `hermit/constraints/BUCK`
2. **Create platform definitions** in `hermit/platforms/BUCK`
3. **Implement toolchain resolver** in `hermit/toolchains/BUCK`
4. **Define concrete toolchains** for each supported configuration
5. **Create build rules** in `src/BUCK` for the example C++ program
6. **Test each configuration** using the commands above

## Source Control Conventions

This project follows Linux kernel commit message guidelines for all Git commits.

### Commit Message Format

```
<subsystem>: <short description (50 chars or less)>

<detailed description of the change, wrapped at 72 characters>

<explanation of why the change is needed, any side effects, etc.>
```

### Guidelines

1. **Subject line**:
   - Start with subsystem/area prefix (e.g., `hermit/toolchains:`, `platforms:`, `docs:`)
   - Use imperative mood ("add" not "added" or "adds")
   - No period at the end
   - Keep under 50 characters when possible

2. **Body**:
   - Separate from subject with a blank line
   - Wrap at 72 characters
   - Explain **what** and **why**, not **how**
   - Reference issues or previous commits when relevant

3. **Format**:
   - **Do not** include `Signed-off-by` tags
   - Keep commits atomic and focused on a single logical change
   - Use multiple commits for unrelated changes

### Examples

**Good commit**:
```
hermit/toolchains: add support for Clang 18 on Windows aarch64

Implement Windows ARM64 toolchain configuration using Clang 18
with lld-link linker and UCRT runtime library.

This extends cross-compilation support to cover the Windows on
ARM platform, which is increasingly relevant for server and
desktop workloads.
```

**Simple change**:
```
docs: fix typo in platform matrix table
```

**Multi-paragraph explanation**:
```
platforms: restrict riscv64 to Linux-only configurations

The RISC-V 64-bit architecture is currently only supported on
Linux systems. This commit adds constraint validation to prevent
invalid platform combinations such as macOS or Windows with riscv64.

Without this validation, users could attempt to build for unsupported
platform combinations, resulting in confusing toolchain resolution
errors during the build process.
```

### Subsystem Prefixes

Common prefixes used in this repository:

- `hermit/constraints:` - Platform constraint definitions
- `hermit/platforms:` - Platform and execution platform definitions
- `hermit/toolchains:` - Toolchain resolver and definitions
- `toolchains:` - Root cell toolchain references
- `src:` - Example source code and build targets
- `docs:` - Documentation updates
- `build:` - Build configuration changes (`.buckconfig`, etc.)
- `ci:` - Continuous integration configuration
- `test:` - Test additions or modifications

## References

- Full specification: `docs/REQUIREMENTS.md`
- Buck2 documentation: https://buck2.build/
- Example source: `src/main.cpp`
