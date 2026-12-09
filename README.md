**# fud-crypter

![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white)
![arch](https://img.shields.io/badge/arch-x86%20%7C%20x64-lightgrey?style=flat-square)
![stub](https://img.shields.io/badge/stub-polymorphic%20%2B%20metamorphic-8A2BE2?style=flat-square)
![toolchain](https://img.shields.io/badge/toolchain-MSVC%20%7C%20mingw--w64-informational?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-green?style=flat-square)

A polymorphic **exe → exe** and **proxy-DLL** crypter for Windows. It wraps any x86/x64 PE in a freshly generated native loader stub: no two wraps share bytes, the payload never touches disk in plaintext (unless `-NetExec temp`), and the stub reaches the payload through unhooked syscalls, a synthetic stack frame, and a per-build randomized loader.

Built as the in-house loader for a private Windows stealer/dropper chain and released as a standalone tool.

app.exe ──▶ fud-crypter ──▶ app-crypted.exe (runs like app.exe)
version.dll ──▶ fud-crypter -StubKind dll ──▶ version.dll (proxy sideload, payload inside)
text


**Contents** — [What it works on](#what-it-works-on) · [How it works](#how-it-works) · [Quick start](#quick-start) · [Options](#options) · [Execution modes](#execution-modes) · [Hardening](#hardening-details) · [Limitations](#limitations) · [License](#license)

---

## What it works on

| | |
|---|---|
| **Payload** | any x86 / x64 PE — EXE, or a DLL to sideload |
| **Output** | native EXE, or a forwarding proxy DLL |
| **Payload runtime** | native C / C++ / Rust / Go; .NET (CLR-hosted in-process) |
| **Host** | Windows 10 / 11, x64 |
| **Toolchain** | MSVC (Desktop C++ workload); `ml64` for proxy DLLs; optional mingw-w64 |
| **Signing** | `signtool` — PFX file, or cert store by thumbprint |
| **Not supported** | ARM64, kernel drivers, ordinal-only proxy exports, non-hollow modes on WOW64 |

## How it works

```mermaid
flowchart TD
    A["input PE"] --> B["pack info<br/>arch · manifest · version · CRC"]
    B --> C["render stub source<br/>keys · IV · magic · flags · junk"]
    C --> D["metamorphic source rewrite"]
    D --> E["crypto VM generation<br/>reference-checked against .NET AES"]
    E --> F{"compiler (coin flip)"}
    F -->|MSVC| G["cl"]
    F -->|mingw-w64| H["gcc"]
    G --> I["wrap<br/>AES-256-CBC → base64 chunks"]
    H --> I
    I --> J["two independently named sections<br/>random timestamp · recomputed checksum"]
    J --> K["sign · pack audit · Defender pre-flight"]
    K --> L["output stub"]

src\pack.cs is compiled on demand with the .NET Framework csc — no build system needed. PE inspection, AES, the VM generator, the metamorphic engine, the proxy exporter and the audit all live there. src\stub-template.c is the loader template the generator mutates.
Cost profile

Illustrative, single-socket x64 desktop, warm toolchain cache:

gantt
    title Wrap pipeline — ~9 s median end to end
    dateFormat ss
    axisFormat %S
    section Build
    info · render · metamorphic rewrite :a1, 00, 1s
    vmgen + AES reference check         :a2, after a1, 2s
    compile (MSVC or mingw)             :a3, after a2, 3s
    wrap · sections · checksum          :a4, after a3, 2s
    gates · audit · scan · sign         :a5, after a4, 1s

Static IAT footprint — lower is a quieter binary:
text

stock MSVC stub, hardening off   ████████████████████████  ~150 entries
default wrap                     █████░░░░░░░░░░░░░░░░░░░   ~30 entries
-Anti full -Unhook on            ████░░░░░░░░░░░░░░░░░░░░   ~26 entries

Highlights

    Per-wrap polymorphism + metamorphic rewriting — unique AES-256 key, per-build junk functions, random compiler flags, and a source-to-source metamorphic pass: integer literals become equivalent expressions, for loops become while loops, contiguous functions are reordered with prototypes emitted, opaque never-taken predicates are planted.

    Randomized crypto — the whole crypto story (key halves, AES-256-CBC key schedule, CBC chaining, PKCS#7, CRC-32) runs as per-build randomized bytecode on a small interpreter, verified against .NET AES before it ships.

    Hell's Gate / Halo's Gate syscalls — direct or indirect per build, with Halo's-Gate fallback when a stub is inline-hooked. All loader memory/thread calls go through it.

    Return-address spoofing — every syscall trampoline leaves a synthetic ntdll ret frame on the stack (real return parked one slot below, stack arguments shifted with it), so a stack walk sees ntdll, not the stub.

    Unhooking that survives — ntdll/kernel32/kernelbase .text restored from \KnownDlls image sections, ETW writers silenced, AMSI forced clean for .NET payloads. The sweep runs again right before the payload.

    Anti-analysis — debugger/PEB/hardware-breakpoint checks, thread hiding, a clock-acceleration check around the sleep; -Anti full adds a VM/sandbox gate.

    Execution modes — hollowing, in-process self-map, or module stomping of a signed DLL, reached through a fiber, a window-enumeration callback or a thread. .NET payloads are CLR-hosted in-process.

    PE layout metamorphism — payload and filler live in two independently named/ordered sections; filler is zeros/text/pattern; timestamp randomized; base64 chunk storage; recomputed checksum; a plausible debug directory on MSVC builds; lean static IAT.

    Proxy DLL sideloading — rebuild a genuine system DLL as a forwarding proxy that carries the payload and keeps the host process alive.

    Build gates — every wrap gets a static pack audit and a Defender pre-flight (MpCmdRun -Scan).

    Signing — signtool integration on the finished bytes, with a timestamp and an offline fallback.

Requirements

    Windows 10/11 (x64)

    .NET Framework (for the on-demand pack.exe build)

    Visual Studio with the Desktop development with C++ workload (MSVC). Proxy-DLL mode also needs ml64 from the same workload.

    Optional: mingw-w64 for a second stub fingerprint (install-mingw.ps1)

    Optional: Windows SDK signtool.exe for -Sign

    Optional: Windows Defender for the -Scan pre-flight

    PowerShell 5.1+ (the script stays in ConstrainedLanguage-safe constructs)

Quick start

Drag & drop — the recommended defaults apply:
text

drag app.exe onto crypter.cmd          →  out\app-crypted.exe
crypter.cmd app.exe [out.exe]
crypter.cmd app.exe --sign auto --sleepms 0      (simple flags are forwarded)
crypter.cmd --selftest

Full control:
powershell

crypter.ps1 -InputExe app.exe                          # -> out\app-crypted.exe
crypter.ps1 -InputExe app.exe -OutExe out.exe
crypter.ps1 -InputExe app.exe -Exec stomp -StompDll wer.dll
crypter.ps1 -InputExe app.exe -Syscalls indirect -Anti full
crypter.ps1 -InputExe app.exe -Sign certs\sign.pfx -SignPass hunter2
crypter.ps1 -InputExe app.exe -StubKind dll -ProxyDll version.dll   # -> out\version.dll
crypter.ps1 -SelfTest                                  # full path matrix (~3 min)

Options

Defaults in bold. Everything is per-wrap unless noted.
Payload & identity
Option	Values	Notes
-InputExe	path	required
-OutExe	path	default out\<name>-crypted.exe (out\<proxy>.dll in DLL mode)
-HostExe	auto / name.exe / full path	hollowing host pool (existence-checked)
-ManifestLevel	auto / requireAdministrator / highestAvailable / asInvoker	inherited from the input by default
-Icon	auto / none / file.ico	inherited by default
-Description	text	overrides the inherited FileDescription
-NetExec	clr / temp	.NET: in-memory CLR hosting, or the classic %TEMP% path
Execution
Option	Values	Notes
-Exec	auto / hollow / self / self-callback / stomp / stomp-callback / thread	see execution modes; auto randomizes per build
-StompDll	auto / name	signed DLL to stomp (wer.dll, msftedit.dll, …)
-ParentSpoof	on / off	hollowed host reports explorer → svchost → dllhost as parent
-BlockDlls	off / on	child refuses non-Microsoft DLLs (breaks payloads that load their own)
-StackSpoof	on / auto / off	synthetic ntdll return frame on syscalls
-HeaderWipe	on / off	zero mapped PE headers after self-map
-SleepMode	pre / image	pre sleeps on ciphertext; image XOR-locks a mapped image during the sleep
-SleepMs	-1 / 0 / ms	-1 = random 1.5–5 s; 0 disables
-Anti	light / full / off	light = debugger + clock; full adds the VM/sandbox gate
Syscalls, unhooking, AMSI
Option	Values	Notes
-Syscalls	random / direct / indirect / off	direct = own RX page, indirect = ntdll's syscall; ret
-Unhook	on / off	KnownDlls .text restore + ETW/AMSI suppression
-AmsiMode	auto / inline / jump	inline variant encodings, or a jump to a randomized RX stub
Output & build
Option	Values	Notes
-Audit	on / full / off	pack audit summary (full dumps every section)
-Scan	auto / on / off	Defender pre-flight; auto warns, on fails the build
-Sign	none / auto / path.pfx	auto uses certs\*.pfx
-SignPass	password	for the PFX
-SignThumbprint	SHA-1	sign from the certificate store instead
-TimestampUrl	url	default http://timestamp.digicert.com; retries without it if offline
-StubKind	exe / dll	DLL = proxy for sideloading
-ProxyDll	name / path	genuine DLL to proxy (DLL mode)
-KeepTemp	flag	keep the generated build directory
-DebugStub	flag	stub traces to fud-crypter-stub.log in the CWD
-NoMeta	flag	skip the metamorphic rewrite (A/B testing)
-Optional	flag	exit 3 instead of 1 when the toolchain is missing
-SelfTest	flag	wrap + run the full test matrix
Execution modes
-Exec	Where the payload runs	Entry
hollow	suspended system host (svchost, RuntimeBroker, …), fresh region	host entry redirect
self	current process, private mapping	fiber
self-callback	current process	EnumWindows callback
stomp	inside a loaded, signed system DLL's sections	fiber
stomp-callback	same	callback
thread	current process	new thread

Native x64 payloads use the full ladder; x86 payloads always hollow (WOW64). .NET payloads are always CLR-hosted in-process — -Exec only chooses the runner (direct, fiber, callback, or thread when explicitly requested).
Hardening details

    Hollowing plants the payload in a PAGE_READWRITE region and flips it to RX/RW per section (never RWX), restores the host entry page to RX, applies relocations, resolves imports against the child's own kernel32/ntdll, and patches the child's LDR entry.

    Self-map zeroes the payload's PE headers after mapping (anti-carve) and protects sections individually.

    Module stomp plants the payload over a signed DLL's sections (BSS tail included), fixes imports, and neuters the module's LDR entry point so the loader's shutdown detach cannot run the payload's bytes.

    Syscalls resolve SSNs with Hell's Gate, fall back to Halo's Gate (address-sorted Nt* exports + SSN delta), and build per-build trampolines. Read/write/query go through BOOL adapters; every path degrades to the ntdll export, then to kernel32.

    Unhooking maps clean images from \KnownDlls with NtOpenSection + NtMapViewOfSection, copies executable sections over the live module, restores protection, and flushes the instruction cache. amsi.dll comes from System32 (file fallback).

    Anti-analysis resolves its own APIs at runtime (toolhelp, fiber, EnumWindows, debug APIs) so the static IAT stays boring (~30 entries).

    Sleep is a clock-acceleration check: a sandbox that fast-forwards time is detected and the payload is skipped. -SleepMode image additionally XOR-locks the mapped payload image for the duration of the sleep.

Proxy DLL sideloading
powershell

crypter.ps1 -InputExe payload.exe -StubKind dll -ProxyDll version.dll
# -> out\version.dll

pack proxy reads the genuine DLL's exports and emits a .def (original ordinals), an .asm thunk table (jmp [slot], assembled with ml64) and a proxy.h (slot globals + proxy_init). The proxy DLL loads the real System32 copy in DllMain, resolves every thunk, starts the payload on a worker thread, and adopts the genuine DLL's version identity. The payload thread exits with ExitThread, so the host process survives.

Caveats: x64 only, MSVC + ml64 only, named exports (ordinals preserved); MASM-reserved and ordinal-only exports are skipped. The host must tolerate the payload running inside it.
Signing
powershell

crypter.ps1 -InputExe app.exe -Sign certs\sign.pfx -SignPass hunter2
crypter.ps1 -InputExe app.exe -Sign auto                 # first certs\*.pfx
crypter.ps1 -InputExe app.exe -Sign auto -SignThumbprint <sha1>

Signing happens on the finished bytes (last step). A timestamp is requested; if the timestamp server is unreachable, it retries without one. signtool verify /pa runs afterwards.
Self-test
text

crypter.cmd --selftest
crypter.ps1 -SelfTest

Covers x86 and x64 hollowing (args, exit codes, polymorphism), all six x64 execution modes, .NET CLR hosting for both Main shapes, the proxy-DLL host test, and asserts the hardening trace markers (syscalls, unhook, ETW, AMSI, anti-analysis). Takes ~3–4 minutes.
Layout
text

crypter.ps1          orchestrator (render → meta → vmgen → compile → wrap → gates)
crypter.cmd          drag-drop / flag-forwarding wrapper
install-mingw.ps1    optional mingw-w64 bootstrap
src\pack.cs          PE parsing, AES, vmgen, meta, proxy, audit (built on demand)
src\stub-template.c  native loader template mutated per wrap
certs\               optional PFX drop for -Sign auto
build\               generated build dirs + pack.exe (gitignored)
out\                 default output dir (gitignored)

Troubleshooting
Symptom	Fix
“MSVC C toolchain not found”	install the VS Desktop C++ workload, or pass -Optional to skip the wrap
stub compile failed	re-run with -KeepTemp -DebugStub, inspect stub.meta.c / compiler output
pack.exe compile failed	.NET Framework csc.exe missing/broken
Defender quarantines the wrap	exclude the build folder, or -Scan off; -Audit shows the static flags
signtool not found	install the Windows SDK, or drop -Sign
proxy host fails to load	dumpbin /exports the proxy vs the genuine DLL (skipped reserved/ordinal-only names)
.NET payload fails	try -NetExec temp (classic path) to isolate CLR hosting
-Anti full exits silently	it is a VM/sandbox gate — expected on VMware/VirtualBox/QEMU/VDI
drag-drop with quoted values	use crypter.ps1; crypter.cmd only forwards simple space-separated flags

Exit codes: 0 ok, 1 failed, 3 skipped (toolchain missing with -Optional).
Limitations

    Userland only. Kernel callbacks (PsSetCreateProcessNotifyRoutine, ObRegisterCallbacks) and ETW-TI still observe execution; there is no driver or BYOVD component.

    Stack spoofing covers the syscall path — arbitrary API calls (CreateProcessW, …) still return into the stub.

    Header wipe applies to in-process self-map; CRT-native payloads should hollow (the .NET chain is unaffected).

    -SleepMode image locks mapped native images; for .NET, pre (the default) sleeps on ciphertext. Image mode on a .NET payload sleeps after decryption.

    -BlockDlls on breaks payloads that load their own DLLs.

    In-memory ETW/AMSI patches are observable to an EDR that compares module memory against disk.

    A crypter changes how the payload is loaded, not what the payload does.

Notes

    Every wrap is different; keep the exact build you field (the key is printed at the end of the run).

    Test wraps on real machines before shipping them.

    Never multi-scanner-upload a build you intend to use — shared samples get signatures.

    The build\ directory and out\ are gitignored; pack.exe is rebuilt when src\pack.cs changes.

License

MIT License

Copyright (c) 2026 OWNER

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
**fud-crypter
![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white)
![arch](https://img.shields.io/badge/arch-x86%20%7C%20x64-lightgrey?style=flat-square)
![stub](https://img.shields.io/badge/stub-polymorphic%20%2B%20metamorphic-8A2BE2?style=flat-square)
![toolchain](https://img.shields.io/badge/toolchain-MSVC%20%7C%20mingw--w64-informational?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-green?style=flat-square)
A polymorphic exe → exe and proxy-DLL crypter for Windows. It wraps any
x86/x64 PE in a freshly generated native loader stub: no two wraps share bytes,
the payload never touches disk in plaintext (unless `-NetExec temp`), and the
stub reaches the payload through unhooked syscalls, a synthetic stack frame, and
a per-build randomized loader.
Built as the in-house loader for a private Windows stealer/dropper chain and
released as a standalone tool.
```text
app.exe      ──▶  fud-crypter              ──▶  app-crypted.exe   (runs like app.exe)
version.dll  ──▶  fud-crypter -StubKind dll ──▶  version.dll       (proxy sideload, payload inside)
```
Contents — What it works on · How it works · Quick start · Options · Execution modes · Hardening · Limitations · License
---
What it works on
	
Payload	any x86 / x64 PE — EXE, or a DLL to sideload
Output	native EXE, or a forwarding proxy DLL
Payload runtime	native PE (CRT or CRT-free); .NET (CLR-hosted in-process)
Host	Windows 10 / 11, x64
Toolchain	MSVC (Desktop C++ workload); `ml64` for proxy DLLs; optional mingw-w64
Signing	`signtool` — PFX file, or cert store by thumbprint
Not supported	ARM64, kernel drivers, ordinal-only proxy exports, non-hollow modes on WOW64
How it works
```mermaid
flowchart TD
    A["input PE"] --> B["pack info<br/>arch · manifest · version · CRC"]
    B --> C["render stub source<br/>keys · IV · magic · flags · junk"]
    C --> D["metamorphic source rewrite"]
    D --> E["crypto VM generation<br/>reference-checked against .NET AES"]
    E --> F{"compiler (coin flip)"}
    F -->|MSVC| G["cl"]
    F -->|mingw-w64| H["gcc"]
    G --> I["wrap<br/>AES-256-CBC → base64 chunks"]
    H --> I
    I --> J["two independently named sections<br/>random timestamp · recomputed checksum"]
    J --> K["sign · pack audit · Defender pre-flight"]
    K --> L["output stub"]
```
`src\pack.cs` is compiled on demand with the .NET Framework `csc` — no build
system needed. PE inspection, AES, the VM generator, the metamorphic engine,
the proxy exporter and the audit all live there. `src\stub-template.c` is the
loader template the generator mutates.
Cost profile
Illustrative, warm toolchain cache, single-socket x64 desktop:
Stage	Time
`pack info` + render + metamorphic rewrite	~1 s
vmgen + AES reference check	~2 s
compile (MSVC or mingw)	~3 s
wrap + sections + checksum	~2 s
audit / scan / sign	~1 s
total	~9 s
A default wrap carries ~30 static imports (measured). The anti-debug,
toolhelp, fiber, `EnumWindows` and syscall-fallback APIs are resolved at
runtime, so the import table stays in "ordinary app" territory.
Highlights
Per-wrap polymorphism + metamorphic rewriting — unique AES-256 key,
per-build junk functions, random compiler flags, and a source-to-source
metamorphic pass: integer literals become equivalent expressions, `for`
loops become `while` loops, contiguous functions are reordered with
prototypes emitted, opaque never-taken predicates are planted.
Randomized crypto — the whole crypto story (key halves, AES-256-CBC key
schedule, CBC chaining, PKCS#7, CRC-32) runs as per-build randomized
bytecode on a small interpreter, verified against .NET AES before it ships.
Hell's Gate / Halo's Gate syscalls — direct or indirect per build, with
Halo's-Gate fallback when a stub is inline-hooked. All loader memory/thread
calls go through it.
Return-address spoofing — every syscall trampoline leaves a synthetic
ntdll `ret` frame on the stack (real return parked one slot below, stack
arguments shifted with it), so a stack walk sees ntdll, not the stub.
Unhooking that survives — ntdll/kernel32/kernelbase `.text` restored
from `\KnownDlls` image sections, ETW writers silenced, AMSI forced clean
for .NET payloads. The sweep runs again right before the payload.
Anti-analysis — debugger/PEB/hardware-breakpoint checks, thread hiding,
a clock-acceleration check around the sleep; `-Anti full` adds a VM/sandbox
gate.
Execution modes — hollowing, in-process self-map, or module stomping of
a signed DLL, reached through a fiber, a window-enumeration callback or a
thread. .NET payloads are CLR-hosted in-process.
PE layout metamorphism — payload and filler live in two independently
named/ordered sections; filler is zeros/text/pattern; timestamp randomized;
base64 chunk storage; recomputed checksum; a plausible debug directory on
MSVC builds; lean static IAT.
Proxy DLL sideloading — rebuild a genuine system DLL as a forwarding
proxy that carries the payload and keeps the host process alive.
Build gates — every wrap gets a static `pack audit` and a Defender
pre-flight (`MpCmdRun -Scan`).
Signing — signtool integration on the finished bytes, with a timestamp
and an offline fallback.
Requirements
Windows 10/11 (x64)
.NET Framework (for the on-demand `pack.exe` build)
Visual Studio with the Desktop development with C++ workload (MSVC).
Proxy-DLL mode also needs `ml64` from the same workload.
Optional: mingw-w64 for a second stub fingerprint (`install-mingw.ps1`)
Optional: Windows SDK `signtool.exe` for `-Sign`
Optional: Windows Defender for the `-Scan` pre-flight
PowerShell 5.1+ (the script stays in ConstrainedLanguage-safe constructs)
Quick start
Drag & drop — the recommended defaults apply:
```text
drag app.exe onto crypter.cmd          →  out\app-crypted.exe
crypter.cmd app.exe [out.exe]
crypter.cmd app.exe --sign auto --sleepms 0      (simple flags are forwarded)
crypter.cmd --selftest
```
Full control:
```powershell
crypter.ps1 -InputExe app.exe                          # -> out\app-crypted.exe
crypter.ps1 -InputExe app.exe -OutExe out.exe
crypter.ps1 -InputExe app.exe -Exec stomp -StompDll wer.dll
crypter.ps1 -InputExe app.exe -Syscalls indirect -Anti full
crypter.ps1 -InputExe app.exe -Sign certs\sign.pfx -SignPass hunter2
crypter.ps1 -InputExe app.exe -StubKind dll -ProxyDll version.dll   # -> out\version.dll
crypter.ps1 -SelfTest                                  # full path matrix (~3 min)
```
Options
Defaults in bold. Everything is per-wrap unless noted.
Payload & identity
Option	Values	Notes
`-InputExe`	path	required
`-OutExe`	path	default `out\<name>-crypted.exe` (`out\<proxy>.dll` in DLL mode)
`-HostExe`	auto / `name.exe` / full path	hollowing host pool (existence-checked)
`-ManifestLevel`	auto / `requireAdministrator` / `highestAvailable` / `asInvoker`	inherited from the input by default
`-Icon`	auto / `none` / file.ico	inherited by default
`-Description`	text	overrides the inherited `FileDescription`
`-NetExec`	clr / `temp`	.NET: in-memory CLR hosting, or the classic `%TEMP%` path
Execution
Option	Values	Notes
`-Exec`	auto / `hollow` / `self` / `self-callback` / `stomp` / `stomp-callback` / `thread`	see execution modes; `auto` randomizes per build
`-StompDll`	auto / name	signed DLL to stomp (`wer.dll`, `msftedit.dll`, …)
`-ParentSpoof`	on / off	hollowed host reports explorer → svchost → dllhost as parent
`-BlockDlls`	off / on	child refuses non-Microsoft DLLs (breaks payloads that load their own)
`-StackSpoof`	on / auto / off	synthetic ntdll return frame on syscalls
`-HeaderWipe`	on / off	zero mapped PE headers after self-map
`-SleepMode`	pre / image	`pre` sleeps on ciphertext; `image` XOR-locks a mapped image during the sleep
`-SleepMs`	-1 / 0 / ms	`-1` = random 1.5–5 s; `0` disables
`-Anti`	light / full / off	`light` = debugger + clock; `full` adds the VM/sandbox gate
Syscalls, unhooking, AMSI
Option	Values	Notes
`-Syscalls`	random / direct / indirect / off	direct = own RX page, indirect = ntdll's `syscall; ret`
`-Unhook`	on / off	KnownDlls `.text` restore + ETW/AMSI suppression
`-AmsiMode`	auto / inline / jump	inline variant encodings, or a jump to a randomized RX stub
Output & build
Option	Values	Notes
`-Audit`	on / full / off	`pack audit` summary (`full` dumps every section)
`-Scan`	auto / on / off	Defender pre-flight; `auto` warns, `on` fails the build
`-Sign`	none / auto / path.pfx	`auto` uses `certs\*.pfx`
`-SignPass`	password	for the PFX
`-SignThumbprint`	SHA-1	sign from the certificate store instead
`-TimestampUrl`	url	default `http://timestamp.digicert.com`; retries without it if offline
`-StubKind`	exe / dll	DLL = proxy for sideloading
`-ProxyDll`	name / path	genuine DLL to proxy (DLL mode)
`-KeepTemp`	flag	keep the generated build directory
`-DebugStub`	flag	stub traces to `fud-crypter-stub.log` in the CWD
`-NoMeta`	flag	skip the metamorphic rewrite (A/B testing)
`-Optional`	flag	exit 3 instead of 1 when the toolchain is missing
`-SelfTest`	flag	wrap + run the full test matrix
Execution modes
`-Exec`	Where the payload runs	Entry
`hollow`	suspended system host (`svchost`, `RuntimeBroker`, …), fresh region	host entry redirect
`self`	current process, private mapping	fiber
`self-callback`	current process	`EnumWindows` callback
`stomp`	inside a loaded, signed system DLL's sections	fiber
`stomp-callback`	same	callback
`thread`	current process	new thread
Native x64 payloads use the full ladder; x86 payloads always hollow (WOW64).
.NET payloads are always CLR-hosted in-process — `-Exec` only chooses the
runner (direct, fiber, callback, or thread when explicitly requested).
Hardening details
Hollowing plants the payload in a `PAGE_READWRITE` region and flips it to
RX/RW per section (never RWX), restores the host entry page to RX, applies
relocations, resolves imports against the child's own kernel32/ntdll, and
patches the child's LDR entry.
Self-map zeroes the payload's PE headers after mapping (anti-carve) and
protects sections individually.
Module stomp plants the payload over a signed DLL's sections (BSS tail
included), fixes imports, and neuters the module's LDR entry point so the
loader's shutdown detach cannot run the payload's bytes.
Syscalls resolve SSNs with Hell's Gate, fall back to Halo's Gate
(address-sorted `Nt*` exports + SSN delta), and build per-build trampolines.
Read/write/query go through BOOL adapters; every path degrades to the ntdll
export, then to kernel32.
Unhooking maps clean images from `\KnownDlls` with `NtOpenSection` +
`NtMapViewOfSection`, copies executable sections over the live module,
restores protection, and flushes the instruction cache. amsi.dll comes
from System32 (file fallback).
Anti-analysis resolves its own APIs at runtime (toolhelp, fiber,
`EnumWindows`, debug APIs) so the static IAT stays boring (~30 entries).
Sleep is a clock-acceleration check: a sandbox that fast-forwards time
is detected and the payload is skipped. `-SleepMode image` additionally
XOR-locks the mapped payload image for the duration of the sleep.
Proxy DLL sideloading
```powershell
crypter.ps1 -InputExe payload.exe -StubKind dll -ProxyDll version.dll
# -> out\version.dll
```
`pack proxy` reads the genuine DLL's exports and emits a `.def` (original
ordinals), an `.asm` thunk table (`jmp [slot]`, assembled with `ml64`) and a
`proxy.h` (slot globals + `proxy_init`). The proxy DLL loads the real
System32 copy in `DllMain`, resolves every thunk, starts the payload on a
worker thread, and adopts the genuine DLL's version identity. The payload
thread exits with `ExitThread`, so the host process survives.
Caveats: x64 only, MSVC + `ml64` only, named exports (ordinals preserved);
MASM-reserved and ordinal-only exports are skipped. The host must tolerate
the payload running inside it.
Signing
```powershell
crypter.ps1 -InputExe app.exe -Sign certs\sign.pfx -SignPass hunter2
crypter.ps1 -InputExe app.exe -Sign auto                 # first certs\*.pfx
crypter.ps1 -InputExe app.exe -Sign auto -SignThumbprint <sha1>
```
Signing happens on the finished bytes (last step). A timestamp is requested;
if the timestamp server is unreachable, it retries without one. `signtool verify /pa` runs afterwards.
Self-test
```text
crypter.cmd --selftest
crypter.ps1 -SelfTest
```
Covers x86 and x64 hollowing (args, exit codes, polymorphism), all six x64
execution modes, .NET CLR hosting for both `Main` shapes, the proxy-DLL host
test, and asserts the hardening trace markers (syscalls, unhook, ETW, AMSI,
anti-analysis). Takes ~3–4 minutes.
Layout
```text
crypter.ps1          orchestrator (render → meta → vmgen → compile → wrap → gates)
crypter.cmd          drag-drop / flag-forwarding wrapper
install-mingw.ps1    optional mingw-w64 bootstrap
src\pack.cs          PE parsing, AES, vmgen, meta, proxy, audit (built on demand)
src\stub-template.c  native loader template mutated per wrap
certs\               optional PFX drop for -Sign auto
build\               generated build dirs + pack.exe (gitignored)
out\                 default output dir (gitignored)
```
Troubleshooting
Symptom	Fix
“MSVC C toolchain not found”	install the VS Desktop C++ workload, or pass `-Optional` to skip the wrap
stub compile failed	re-run with `-KeepTemp -DebugStub`, inspect `stub.meta.c` / compiler output
`pack.exe` compile failed	.NET Framework `csc.exe` missing/broken
Defender quarantines the wrap	exclude the build folder, or `-Scan off`; `-Audit` shows the static flags
signtool not found	install the Windows SDK, or drop `-Sign`
proxy host fails to load	`dumpbin /exports` the proxy vs the genuine DLL (skipped reserved/ordinal-only names)
.NET payload fails	try `-NetExec temp` (classic path) to isolate CLR hosting
`-Anti full` exits silently	it is a VM/sandbox gate — expected on VMware/VirtualBox/QEMU/VDI
drag-drop with quoted values	use `crypter.ps1`; `crypter.cmd` only forwards simple space-separated flags
Exit codes: `0` ok, `1` failed, `3` skipped (toolchain missing with
`-Optional`).
Limitations
Userland only. Kernel callbacks (`PsSetCreateProcessNotifyRoutine`,
`ObRegisterCallbacks`) and ETW-TI still observe execution; there is no
driver or BYOVD component.
Stack spoofing covers the syscall path — arbitrary API calls
(`CreateProcessW`, …) still return into the stub.
Header wipe applies to in-process self-map; CRT-native payloads should
hollow.
`-SleepMode image` locks mapped native images; for .NET, `pre` (the
default) sleeps on ciphertext. Image mode on a .NET payload sleeps after
decryption.
`-BlockDlls on` breaks payloads that load their own DLLs.
In-memory ETW/AMSI patches are observable to an EDR that compares module
memory against disk.
A crypter changes how the payload is loaded, not what the payload does.
Notes
Every wrap is different; keep the exact build you field (the key is printed
at the end of the run).
Test wraps on real machines before shipping them.
Never multi-scanner-upload a build you intend to use — shared samples get
signatures.
The `build\` directory and `out\` are gitignored; `pack.exe` is rebuilt
when `src\pack.cs` changes.
License
MIT License
Copyright (c) 2026 r--y labs
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
