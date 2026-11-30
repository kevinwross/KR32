# AGENTS.local.md

Loaded immediately after `AGENTS.md`, and never overwritten by `DevTemplate` sync. This file is the repository's own layer: everything that is true of *this* project and not of every project.

Add entries here rather than editing the managed blocks in `AGENTS.md`; an edit inside a managed block is replaced on the next `--update` and will be lost.

**Keep this file current.** When a condition named here changes — a plan leaves DRAFT, a missing directory is created, a trap stops reproducing — update or delete the entry in the same change. A stale instruction is worse than a missing one: it is believed.

**This file holds standing rules, not status.** Progress, milestone state, counts, and completion notes belong in the project's tracker, wherever it keeps one. A recorded project had its agent append milestone state here in 117 of 135 commits: the file grew by half, and the rules governing the work changed almost every commit with nothing reviewing them.

## Family build guide

`../KRCompiler/docs/kr-build-instructions.md` is the family build and gate guide
(`../krcompiler/docs/kr-build-instructions.md` in a WSL mirror): how the six trees
are configured and built, the preset names that exist, the gate flags, the
prefixes they install into, which test images the build generates rather than
tracks, and the clean-build procedure. Read it before configuring a build or
running the family gate; it is the entry point for a session that starts one, and
this file carries only what is specific to this repository.

## Plan

**Status.** approved — implementation is active; M9 is complete (2026-11-02); stage B is complete (2026-11-20) and krc is the only toolchain.

**Authoritative for.** `implementation.md` — milestone scope, checklist, dependency record, test gate, and running log. Read §0 and the current milestone before implementing; the rest is background. `KR32-plan.md` holds the architecture and decision record, and `docs/` the subsystem detail.

**Standing constraints.** The test gate must pass on Windows and WSL (ARM64 when available). Build natively for ARM64; do not cross-compile. `src/platform` is the only OS/SDL boundary; `src/ui` must not include OS or SDL headers. `main` is the landing branch and the ARM64 tester polls `main`; `adopt-krc` is kept for history and is not polled.

## Definition of done

- [ ] Windows gate: `pwsh -File scripts/run-gate.ps1` - build and tests with the job count sized to the machine
- [ ] WSL gate: `bash scripts/run-gate.sh` - same rule; the script sizes the job count itself: x86_64 is capped at eight, ARM64 uses the processor count, and the sanitizer preset is capped at four
- [ ] New behaviour has unit or integration coverage
- [ ] Documentation updated for any change to behaviour, configuration, or public interface
- [ ] Change committed; the milestone tag is created when a milestone closes
- [ ] `implementation.md` running log has an entry, timestamped with `local-datetime`
- [ ] No secrets, debug output, or unrelated edits in the diff

`KR32_WARNINGS_AS_ERRORS` is ON, so `/W4 /WX` on MSVC and `-Wall -Wextra -Wpedantic -Werror` elsewhere make a green build the warning gate; there is no separate linter.

## The OS images

`bios.kr32` and `kernel.kr32` are build products, not fixtures, and nothing under `src/resources/os` is committed. The configure resolves `krc` through `cmake/KrGuest.cmake`, and a custom command runs `kr32os/build.ps1` (Windows) or `kr32os/build.sh` (Linux) into `build/<preset>/os-images`; `tools/embed_os` then turns the pair into `generated/os/embedded_os.cpp`. The images are per host because the compiler embeds source paths in the debug sections.

`kr32_os_images_match_source` (on by default, `KR32_CHECK_OS_IMAGES`) rebuilds them twice and requires both builds, and the copy the VM embedded, to match byte for byte, so a nondeterministic OS build fails there rather than varying the embedded kernel.

Each regeneration starts from an empty directory: the script caches `user_*.kro` in its output, and a rerun after a compiler change would otherwise pack stale objects.

## Commit and test cadence

During an optimization inner loop, do not commit every change.

- **Accumulate first.** Delay the commit until the tree holds **five functional
  changes**, or the diff reaches **180 changed lines of code**. Count `src/` and
  `tests/` (added plus removed); exclude `docs/` and `implementation.md`. Either
  limit ends the batch.
- **Inner loop.** After each change, build and run only the focused tests for the
  code touched (`kr32_tests.exe --source-file="*test_<area>.cpp"`, or the single
  ctest entry). Do not run the full suite per change.
- **Before the commit.** Run the full regression: the Windows and WSL gates
  above. Anything red blocks the commit.
- **One commit per batch**, with the running-log entry and the measurements for
  the whole batch. If a change is risky or the tree must be left green for
  someone else, commit early and say why.

## Platform targets

<!-- Generated by `sync.mjs --targets=...`; regenerated on `--update`. The Notes column is
     yours and is preserved. The universal portability rules in AGENTS.md apply whether or
     not anything is listed here. -->
<!-- project:targets:start — generated from .dev-template.json targets; edit the Notes column, not the rows -->
| Target | Architecture | Verified by | Notes (yours — preserved on update) |
|---|---|---|---|
| Windows | x64 | <windows-latest in CI, or name the dev machines> | BIGBRAIN (MSVC 14.51.36231); 40/40 at e146759 (main), 2026-11-21 |
| WSL Ubuntu | x64 | <ubuntu-latest in CI, or manual — keep the checkout under ~/, never /mnt/c> | Hukilau WSL2 (Ubuntu 26.04); 40/40 at e146759 (main), 2026-11-21 |

Target-specific notes:

- **Windows:**
  - Long paths beyond 260 characters fail unless long-path support is enabled.
  - Use the language path API even though Windows accepts `/`; the tool that rejects a slash is usually native, not the runtime.
- **WSL Ubuntu:**
  - Install dependencies inside the environment that runs them. Never run a package manager from WSL against a `/mnt/c` checkout.
  - A `/mnt/c` checkout reports every file as `755`, so git records spurious mode changes. Keep repositories under `~/`, or set `core.fileMode false` for that repository.
  - Bind to `0.0.0.0` when testing across the Windows/WSL boundary; `127.0.0.1` does not reach in every networking mode.
<!-- project:targets:end -->

## Architecture boundaries

- `src/platform` is the only OS/SDL boundary. `src/ui` must not include OS or SDL headers; `tests/boundary` enforces this.
- The installed krc toolchain compiles guest C/C++, and the `kr32` executable loads, runs, disassembles and debugs the resulting `.kr32` images. There is no in-tree compiler, assembler, linker or runtime to keep in step.

## Environment

**Build entry point.** No wrapper script: configure and build with the presets below, passing the installed krc package prefix. Use a **Developer PowerShell for Visual Studio 18**, the preferred shell: it puts the MSVC tools, CMake, Ninja, and ctest on `PATH`. In a plain PowerShell those tools are not on `PATH`; use the full paths in `AGENTS.md`. Windows: `cmake --preset windows-msvc -DCMAKE_PREFIX_PATH=<krc install>` then `cmake --build --preset windows-msvc-debug`; WSL/Linux: `cmake --preset linux-gcc-debug -DCMAKE_PREFIX_PATH=<krc install>` then `cmake --build --preset linux-gcc-debug`. The sanitizer preset is `linux-sanitize`.

**The package and the build must share a configuration**; [toolchain-embedding.md](../krcompiler/docs/toolchain-embedding.md) states why. Locally that means `build/windows-msvc` (Debug) configured with `-DCMAKE_PREFIX_PATH=C:/Users/kevin/krc-debug`, and `build/windows-msvc-release` (Release) with `-DCMAKE_PREFIX_PATH=C:/Users/kevin/krc`.

**Doctor.** `.agents/templates/doctor.msvc.ps1` — the delivered starting point, not wired into a wrapper. Exits 0 on BIGBRAIN and reports the MSVC, Windows SDK, and CMake it resolved; run it when a build cannot find its toolchain and quote its output.

**Toolchain.** MSVC 14.51.36231 at `C:\Program Files\Microsoft Visual Studio\18\Community\VC\Tools\MSVC\14.51.36231\bin\Hostx64\x64`; CMake 4.3.1-msvc1 and Ninja 1.13.2 bundled with Visual Studio 18 (not on `PATH`); Windows SDK 10 at `C:\Program Files (x86)\Windows Kits\10\Include`; all found with `vswhere` via the doctor. WSL2 Ubuntu 26.04 figures — GCC 15.2.0, Clang 21.1.8, CMake 4.2.3, Ninja 1.13.2 — are from Hukilau (recorded 2026-11-02 in `implementation.md` §1) and have not been re-verified on BIGBRAIN. Guest C/C++ needs an installed `krc-toolchain` package (the family prefix here reports `krc 0.2.0`, `KRC_BUILD_TOOLS=ON`) exporting `KRC_SYSROOT` and `KRC_KR32_RUNTIME_DIR`; there is no in-tree fallback.

**Verified on** BIGBRAIN **at** `e146759` (`main`): Windows gate → 40/40 passed, WSL gate → 40/40 passed (`2026-11-21T06:37:48-08:00`).

**Install (requires approval).** SDL2 via `scripts/install-sdl2.ps1` (vendored under `third_party/SDL2`); the krc package from its installer; on WSL, `sudo apt install build-essential cmake ninja-build pkg-config libsdl2-dev clang git`.

## Known traps

- CMake, Ninja, and `ctest` are not on `PATH` in a plain PowerShell; use the Visual Studio developer environment or the full paths in `AGENTS.md`. A failing `where cmake` is not a missing toolchain.
- The krc package's CRT configuration must match the KR32 build: a Debug `krc-toolchain.lib` links into a Release build and fails with unresolved `__imp__CrtDbgReport`. Use the Release-CRT krc install for a Release configure.

## WSL builds

A WSL build runs on an ext4 mirror, never on `/mnt/c`. A build under the mount carries
mount paths in its debug data and its file timestamps are too coarse for incremental
work, so the mirror is refreshed with the family tool and the gate runs from there:

    sh ../krcompiler/scripts/kr-mirror.sh kr32
    cd ~/mirrors/kr32 && bash scripts/run-gate.sh

A gate that supports it does this itself when it is started from a `/mnt/c` path: it
prints the mirror it used and re-executes there, and `--in-place` opts out for the
rare case where a mount build is intended. Editing happens on Windows; the mirror is
disposable and is never committed.
