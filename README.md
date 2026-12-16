# fud-crypter

![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white)
![arch](https://img.shields.io/badge/arch-x86%20%7C%20x64-lightgrey?style=flat-square)
![stub](https://img.shields.io/badge/stub-polymorphic%20%2B%20metamorphic-8A2BE2?style=flat-square)
![crypto](https://img.shields.io/badge/crypto-ChaCha20%20%2B%20SSE%20KDF-6f42c1?style=flat-square)
![toolchain](https://img.shields.io/badge/toolchain-MSVC%20%7C%20mingw--w64-informational?style=flat-square)
[![license](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

A Windows PE wrapping utility that creates native EXE or proxy-DLL loaders around existing applications and libraries. It supports native x86/x64 payloads and CLR-hosted .NET payloads.

> [!IMPORTANT]
> This repository snapshot contains only this README and the license. The implementation scripts and source files documented below are not currently included, so the commands will not run until they are restored or added.

> [!WARNING]
> Use this project only in systems and environments you own or are explicitly authorized to test. The tool can alter process memory, replace module contents, suppress runtime security interfaces, and proxy or sideload DLLs. Running or distributing wrapped payloads may violate security controls or local law. Test in an isolated lab and do not upload samples to public malware-scanning services.

```text
app.exe      ──> fud-crypter              ──> app-crypted.exe
version.dll  ──> fud-crypter -StubKind dll ──> version.dll
```

## Contents

- [Supported configurations](#supported-configurations)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Options](#options)
- [Execution modes](#execution-modes)
- [Proxy DLL mode](#proxy-dll-mode)
- [Signing](#signing)
- [Self-test](#self-test)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Repository layout](#repository-layout)

## Supported configurations

| Component | Supported |
|---|---|
| Payload | Any x86 or x64 PE: EXE, or a DLL intended for proxy/sideload use |
| Native payload | CRT or CRT-free |
| .NET payload | CLR-hosted in-process |
| Host | Windows 10 or 11, x64 |
| Stub toolchains | MSVC or optional mingw-w64 |
| Proxy-DLL toolchain | MSVC plus `ml64` |
| Signing | PFX file or certificate-store thumbprint |
| Not supported | ARM64, kernel drivers, ordinal-only proxy exports, non-hollow execution modes on WOW64 |

## How it works

```mermaid
flowchart TD
    A[Input PE] --> B[Inspect and package PE metadata]
    B --> C[Render and mutate loader source]
    C --> D[Generate VM and crypto code]
    D --> E{Choose compiler}
    E -->|MSVC| F[cl]
    E -->|mingw-w64| G[gcc]
    F --> H[Build wrapped output]
    G --> H
    H --> I[Apply layout and audit checks]
    I --> J[Optional scan and signing]
    J --> K[Write output]
```

`src\pack.cs` is compiled on demand with the .NET Framework C# compiler. PE inspection, ChaCha20 generation, VM generation, metamorphic rewriting, proxy-DLL export generation, and auditing are implemented there. `src\stub-template.c` is the loader template used for each build.

Each wrap uses two independently generated 32-byte key halves. The loader derives the payload key at runtime and encrypts the payload using ChaCha20. A per-build VM performs payload validation and checks PKCS#7 padding and CRC-32.

### Cost profile

Typical timings on a warm, single-socket x64 desktop:

| Stage | Approximate time |
|---|---:|
| Package metadata and rewrite stub | ~1 s |
| Generate and verify VM and crypto | ~2 s |
| Compile stub | ~3 s |
| Wrap and update PE layout | ~2 s |
| Audit, scan, and sign | ~1 s |
| Total | ~9 s |

## Requirements

- Windows 10 or 11, x64
- .NET Framework, for the on-demand `pack.exe` build
- Visual Studio with the **Desktop development with C++** workload
  - `ml64` is also required for proxy-DLL builds
- Optional: mingw-w64
- Optional: Windows SDK `signtool.exe`
- Optional: Windows Defender
- PowerShell 5.1 or later

## Quick start

Once the implementation files are present, drag-and-drop mode forwards simple wrapper flags:

```text
drag app.exe onto crypter.cmd
crypter.cmd app.exe [out.exe]
crypter.cmd app.exe --sign auto --sleepms 0
crypter.cmd --selftest
```

Use PowerShell for quoted values and full control:

```powershell
crypter.ps1 -InputExe app.exe
crypter.ps1 -InputExe app.exe -OutExe out.exe
crypter.ps1 -InputExe app.exe -Exec stomp -StompDll wer.dll
crypter.ps1 -InputExe app.exe -Syscalls indirect -Anti full
crypter.ps1 -InputExe app.exe -Sign certs\sign.pfx -SignPass "<password>"
crypter.ps1 -InputExe app.exe -StubKind dll -ProxyDll version.dll
crypter.ps1 -SelfTest
```

Default output names:

- EXE mode: `out\<input-name>-crypted.exe`
- DLL mode: `out\<proxy-name>.dll`

## Options

Defaults are shown in **bold** where applicable.

### Payload and identity

| Option | Values | Notes |
|---|---|---|
| `-InputExe` | path | **Required** |
| `-OutExe` | path | Defaults to `out\<name>-crypted.exe`, or `out\<proxy>.dll` in DLL mode |
| `-HostExe` | `auto`, name, or full path | Hollowing host pool |
| `-ManifestLevel` | `auto`, `requireAdministrator`, `highestAvailable`, `asInvoker` | Inherited from the input by default |
| `-Icon` | `auto`, `none`, or `.ico` path | Inherited by default |
| `-Description` | text | Overrides the inherited file description |
| `-NetExec` | `clr`, `temp` | CLR-hosted in memory, or a temporary `%TEMP%` payload path |

### Execution

| Option | Values | Notes |
|---|---|---|
| `-Exec` | `auto`, `hollow`, `self`, `self-callback`, `stomp`, `stomp-callback`, `thread` | `auto` varies per build |
| `-StompDll` | `auto` or DLL name | Signed DLL used by module-stomp modes |
| `-ParentSpoof` | `on`, `off` | Applies to hollowed hosts |
| `-BlockDlls` | `off`, `on` | May reject payload dependencies |
| `-StackSpoof` | `on`, `auto`, `off` | Controls synthetic return frames on syscall paths |
| `-HeaderWipe` | `on`, `off` | Zeroes mapped PE headers after in-process self-map |
| `-SleepMode` | `pre`, `image` | Sleep before or after mapping |
| `-SleepMs` | `-1`, `0`, milliseconds | `-1` selects a random 1.5-5 second delay; `0` disables it |
| `-Anti` | `light`, `full`, `off` | `light` enables debugger/clock checks; `full` adds a VM/sandbox gate |

### Syscalls and runtime hooks

| Option | Values | Notes |
|---|---|---|
| `-Syscalls` | `random`, `direct`, `indirect`, `off` | Controls loader syscall resolution |
| `-Unhook` | `on`, `off` | Restores selected module text and suppresses runtime instrumentation |
| `-AmsiMode` | `auto`, `inline`, `jump` | Selects an AMSI patch strategy for .NET payloads |

### Output and build

| Option | Values | Notes |
|---|---|---|
| `-Audit` | `on`, `full`, `off` | `full` prints the complete section audit |
| `-Scan` | `auto`, `on`, `off` | Defender pre-flight |
| `-Sign` | `none`, `auto`, PFX path | `auto` uses the first `certs\*.pfx` |
| `-SignPass` | password | PFX password |
| `-SignThumbprint` | SHA-1 thumbprint | Signs using the certificate store |
| `-TimestampUrl` | URL | Defaults to `http://timestamp.digicert.com` |
| `-StubKind` | `exe`, `dll` | DLL mode creates a forwarding proxy |
| `-ProxyDll` | name or path | Genuine DLL to proxy |
| `-Compiler` | `auto`, `msvc`, `mingw` | Stub compiler |
| `-KeepTemp` | flag | Keeps generated build files |
| `-DebugStub` | flag | Writes `fud-crypter-stub.log` in the current directory |
| `-NoMeta` | flag | Skips metamorphic rewriting |
| `-Optional` | flag | Returns exit code 3 instead of 1 when a toolchain is missing |
| `-SelfTest` | flag | Runs the test matrix |

## Execution modes

| Mode | Where the payload runs | Entry mechanism |
|---|---|---|
| `hollow` | Suspended system host | Host entry redirect |
| `self` | Current process | Fiber |
| `self-callback` | Current process | `EnumWindows` callback |
| `stomp` | Loaded signed system DLL | Fiber |
| `stomp-callback` | Loaded signed system DLL | Callback |
| `thread` | Current process | New thread |

Native x64 payloads support the full mode matrix. x86 payloads use hollowing under WOW64. .NET payloads are CLR-hosted in-process; `-Exec` only selects the runner mechanism.

> [!CAUTION]
> `stomp`, `stomp-callback`, `-BlockDlls on`, and `-Anti full` change host behavior or may cause silent termination. Use only on isolated test machines with a known-good revert path.

## Hardening details

- Hollowing preserves per-section protections and avoids RWX mappings.
- In-process mapping can clear payload headers and apply protection independently to each section.
- Module-stomp modes remap signed DLL sections and isolate the payload entry point.
- Syscall resolution can use direct or indirect paths, with fallback behavior for hooked modules.
- Sleep modes include clock-acceleration checks.
- PE layout, filler, section names, chunk ordering, key material, and stub source are varied per build.
- Static and runtime audit output is available through `-Audit` and `-DebugStub`.

These features are not guarantees of evasion. Defensive products, kernel components, and EDRs may observe, block, or report them.

## Proxy DLL mode

```powershell
crypter.ps1 -InputExe payload.exe -StubKind dll -ProxyDll version.dll
```

The result is written to `out\version.dll`.

Proxy-DLL mode reads a genuine DLL's exports and generates forwarding thunks that preserve export ordinals. The proxy loads the real DLL and starts the payload on a worker thread so the host process can remain alive.

Limitations:

- x64 only
- MSVC plus `ml64` required
- MASM-reserved and ordinal-only exports are skipped
- The host process must tolerate an additional worker thread

## Signing

```powershell
crypter.ps1 -InputExe app.exe -Sign certs\sign.pfx -SignPass "<password>"
crypter.ps1 -InputExe app.exe -Sign auto
crypter.ps1 -InputExe app.exe -Sign auto -SignThumbprint "<sha1>"
```

Signing occurs after the wrapped bytes are complete. The tool requests a timestamp and retries without one if the server is unavailable, then runs `signtool verify /pa`.

Signing authenticates a certificate identity; it does not make the payload safe or acceptable to security policy.

## Self-test

```text
crypter.cmd --selftest
crypter.ps1 -SelfTest
```

The matrix covers x86/x64 hollowing, all x64 execution modes, both .NET entry-point shapes, proxy-DLL loading, crypto known-answer checks, and selected runtime hardening traces. It takes approximately 3-4 minutes on a suitable test machine.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `MSVC C toolchain not found` | Install the Visual Studio Desktop C++ workload, or use `-Optional` |
| Stub compile fails | Re-run with `-KeepTemp -DebugStub` and inspect the generated source and compiler output |
| `pack.exe` compile fails | Verify the .NET Framework C# compiler is available |
| Defender quarantines the wrap | Test in a controlled directory and use `-Scan off` only when results are understood |
| `signtool` is not found | Install the Windows SDK or omit `-Sign` |
| Proxy host fails | Compare the proxy and genuine DLL exports with `dumpbin /exports` |
| .NET payload fails | Try `-NetExec temp` to isolate CLR-hosting behavior |
| `-Anti full` exits silently | This is a VM/sandbox gate; test on the intended execution platform |
| Drag-and-drop rejects quoted values | Use `crypter.ps1`; `crypter.cmd` forwards only simple space-separated arguments |

Exit codes:

- `0`: success
- `1`: failure
- `3`: skipped because `-Optional` was used and the toolchain is missing

## Limitations

- Userland-only behavior; kernel callbacks and ETW-TI can still observe execution
- Stack spoofing only covers the syscall path
- Header wiping only applies to in-process self-map
- `-BlockDlls on` may break payloads that load their own DLLs
- In-memory runtime patches can be observed by memory-comparison or hypervisor-based controls
- A crypter changes payload loading and layout, not payload behavior
- Compatibility depends on the target Windows build, payload type, and runtime dependencies
- Test in a controlled environment before deployment

Keep the exact build and its metadata for audit and rollback. Output directories and temporary build artifacts may contain sensitive payload material.

## Repository layout

The current repository snapshot does not contain these files. This is the layout the implementation is documented to use:

```text
crypter.ps1          Build orchestrator
crypter.cmd          Drag-and-drop wrapper
install-mingw.ps1    Optional mingw-w64 bootstrap
src\pack.cs          PE and crypto implementation
src\stub-template.c  Native loader template
certs\               Optional PFX certificates
build\               Generated build files (gitignored)
out\                 Default output directory (gitignored)
```

## License

This project is licensed under the [MIT License](LICENSE).
