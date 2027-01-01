# Alternative fix for `anomalyco/blood#14066`

Alternative implementation for **anomalyco/blood#14066** (the upstream fix is **anomalyco/blood#14180**).

## Problem

Darwin crash symbolization referenced `@__dso_handle` as a hidden external symbol. When a linked dylib also exports `___dso_handle`, `ld-prime` rejects the arm64 `adrp` fixup with:

```text
ld: fixup error (kind=arm64_adrp_lo12) ..., target '___dso_handle' does not have address
```

Nothing from the dylib needs to be called to trigger the link failure.

## Changes

- Executable/HostExport runtimes use `_mh_execute_header`.
- Library runtimes (cdylib/staticlib) resolve their own Mach-O header with `dladdr` in the synchronous trap path; library builds install no signal handler.
- The Darwin development provider starts `@__blood_program_header` from `_mh_dylib_header`.
- Added IR tests for the image paths and an end-to-end macOS arm64 test that links Program and Library runtimes against a dylib exporting `___dso_handle` and checks trap backtraces.

## Verification

- `blood check` on all changed files -> ok
- `blood test -k 'Mach-O runtime' compiler/llvm/crash_trace_tests.blood` -> 2 passed
- `blood test compiler/llvm/crash_trace_tests.blood` -> 18 passed
- `blood test compiler/llvm/llvm_unit_rt_tests.blood compiler/llvm/llvm_rt_sigs_tests.blood compiler/llvm/llvm_unit_rt_primitives_tests.blood` -> 81 passed
- Built a compiler from this branch and verified the issue repro (`blood build repro.main` with `libbad.dylib`): built and ran successfully. Also verified `--emit cdylib` and `--emit staticlib` against the same dylib.

## Comparison with upstream #14180

| Aspect | Upstream #14180 (`segment$start$__TEXT`) | This branch (`_mh_*_header` + `dladdr`) |
| --- | --- | --- |
| Approach | One linker-synthesized `segment$start$__TEXT` symbol resolves the Mach-O header for every image kind | Different header source per image: `_mh_execute_header`, `_mh_dylib_header`, and `dladdr` for libraries |
| Generality | Works uniformly for executable, dylib, cdylib, staticlib, and dev provider | Depends on `CrashImage`/`RtMode`; `_mh_dylib_header` assumes the dev provider is a dylib, `_mh_execute_header` assumes an executable |
| Async-signal safety | Pure static symbol reference everywhere | `dladdr` is used for `Library`; safe only because library mode currently installs no signal handler (an implicit assumption) |
| Dependencies | None | Adds a `dladdr` import to the Library runtime |
| Production diff size | ~15 changed lines across 2 files; no enum/signature changes | ~78 changed lines across 3 files; expands `CrashImage`, changes image selection in `unit_rt_ir`, adds an alloca |
| Tests | Dedicated `symbolize_tests.blood`: IR checks plus real executable/local/dylib links against `libbad.dylib`, asserting magic `0xfeedfacf` and filetype (2 executable, 6 dylib) | IR checks plus an end-to-end trap-backtrace test for Program and Library; does not separately verify the `Bridged` link path or a dylib artifact |
| Invariants | Preserves async-signal safety and adds no runtime dependency; minimal diff | Requires justifying `dladdr` inside the shared symbolizer |

**Assessment:** upstream #14180 is the better implementation: it is simpler, more general, keeps the symbolizer async-signal-safe on every path, and has stronger direct tests for the header value/image type. This branch is preserved as an alternative implementation; its one advantage is an end-to-end trap-backtrace check through the Library path.
