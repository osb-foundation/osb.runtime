# Card 24 Route C — OSB ILC patchset (implementation phase 1)

This directory is the permanent, version-controlled home of the OSB-specific
ILC/JIT changes required by Card 24, Route C, implementation phase 1. It is
deliberately separate from the upstream source tree: upstream files are never
edited in place in the repository, and every OSB change is applied as a named,
reviewable patch on top of a pinned baseline.

## Baseline and provenance

| Item | Value |
|---|---|
| Upstream repository | `https://github.com/dotnet/runtime.git` |
| Upstream tag | `v10.0.11` |
| Pinned upstream commit | `79d0c463f1b55624c874a11585f7e47731e8d675` |
| OSB fork repository | `https://github.com/osb-foundation/osb.runtime.git` |
| OSB fork baseline commit | `11b148e7733df8e712bcaa989f2863be8ad50ad4` (`develop`, OSB scaffolding) |
| OSB feature branch | `feature/card-24-route-c-ilc-fork` |
| Production ILC version | `10.0.11-servicing.26373.116+e2f47b0110ed922f21a1522da67279133ce28f32` |
| Installed ILC SHA-256 | `154f6e832de4cfe8200fe043aa0de6235d8f3abc6d18cda4d80d67b2e6a365c3` |
| Installed ILC size | 13,491,992 bytes |
| Public-tag source used | `v10.0.11` commit above |
| Source equivalence caveat | The servicing build (`...26373.116...`) is not proven byte-identical to the public `v10.0.11` tag. The public tag is the reproducible baseline; any divergence between the installed servicing compiler and this source is recorded, not assumed away. |

The patchset applies to `src/coreclr/jit/objectalloc.cpp` and adds two
declarations to `src/coreclr/jit/objectalloc.h`. No other upstream source
file is modified by this patchset.

Patched source / patchset hashes (phase 1):

| Artifact | SHA-256 |
|---|---|
| `objectalloc.cpp` (patched) | `15f795498dd35f3e17c0933010775b688e03a3f962c0aa20f343e2363ede9fde` |
| `objectalloc.h` (patched) | `ef73e86641d36b29afef8166df9ae41ecb7ce737b504e915e6761ecb5ee41eff` |
| `0001-newarr-oom-check.patch` | `3efcf3e0924eb42b1893e1905151044d20220512d9a032915698b0337b1aa468` |
| baseline `objectalloc.cpp` | `cb950874bacc2c500d8cbd88eb64eaf667aff40117cd1a71cf0fbd84a127d5da` |

## Patch inventory

| Patch | Purpose | Target |
|---|---|---|
| `0001-newarr-oom-check.patch` | Insert a null check after heap `newarr` allocation calls; route the null into a non-allocating OSB OOM return; fix the failure-block CFG invariant. | `src/coreclr/jit/objectalloc.cpp` |

The patch does three things:

1. Adds `ObjectAllocator::MorphNewArrChecks()`, which finds
   `GT_STORE_LCL_VAR` statements whose data is a helper call to
   `CORINFO_HELP_NEWARR_1_DIRECT/PTR/VC/ALIGN8` and records the allocation
   site.
2. Inserts a cold null check after the allocation store. The check block is
   `BBJ_COND`; the true edge goes to a cold failure block.
3. Replaces the earlier fixed-address diagnostic signal with a **NULL return**
   from the failure block. For a reference-returning method, the failure block
   executes `GT_RETURN` with a null reference. The OSLANG owner of the
   allocation observes the NULL and records the non-throwing OOM in
   `Osb.Engine.Core.Heap.OomSignal`; the interpreter stops the current
   operation with `ControlFlow.OOM`. Nothing is allocated, thrown, or written
   to a fixed address on the failure path.

The failure block is converted with
`SetKindAndTargetEdge(BBJ_RETURN)` after inserting the `GT_RETURN`. This is the
CFG correction validated in the disposable Stage A work: a block created as
`BBJ_ALWAYS` and left without a target violates the `BBJ_ALWAYS` requires-target
invariant and crashes the JIT in Release / asserts in Debug.

Scope guard: the pass only applies to methods whose return type is `TYP_REF`.
Void-returning methods and constructors are intentionally skipped so that a
failure cannot expose a partially initialized object by returning early from
them. This is why the first vertical slice uses `IntList.Grow()` (returns
`int[]`) rather than a void `Grow()`.

## Applying the patch

From a clean worktree of the OSB fork at the documented baseline:

```bash
git switch -c feature/card-24-route-c-ilc-fork develop
git apply --check osb/patches/card24/0001-newarr-oom-check.patch
git apply osb/patches/card24/0001-newarr-oom-check.patch
git diff --check
```

Expected patched `src/coreclr/jit/objectalloc.cpp` SHA-256 is recorded in the
build log/report. If the patch does not apply, stop: the baseline moved and the
patchset must be ported deliberately (see the maintenance procedure), never
forced.

## Build procedure

The custom ILC is built in an isolated worktree/output directory. It is never
installed globally and never replaces the system ILC.

Prerequisites (exact versions used for phase 1):

- .NET SDK 10.0.109 (the repository `global.json` pins it; roll-forward major
  is allowed for the host SDK only if the pinned SDK is unavailable).
- CMake 3.28.3, Ninja or the generated build system, clang/LLVM 18.1.3,
  LLD 18.1.3.
- The upstream source at the pinned commit plus the OSB scaffolding commit.

Release build:

```bash
./build.sh Clr.Jit -c release -p:NuGetAudit=false
```

Debug build:

```bash
./build.sh Clr.Jit -c debug -p:NuGetAudit=false
```

The JIT artifacts are:

```text
artifacts/bin/coreclr/linux.x64.Release/libclrjit_unix_x64_x64.so
artifacts/bin/coreclr/linux.x64.Release/libclrjit.so
artifacts/bin/coreclr/linux.x64.Release/libjitinterface_x64.so
```

To exercise the patched compiler with the existing prebuilt ILC (`ilc` 5b2d1bb2...),
copy the built `libclrjit_unix_x64_x64.so` (and `libjitinterface_x64.so` if the
ILC load requires it) into an isolated ILC toolchain directory and run the ILC
from there. Do not modify the NuGet ILC package in place; use a disposable copy.

The build is incremental after the first clean build. The reproducible clean
build must be recorded with the tool versions, the exact command, the exit
code, the wall time, and the SHA-256 of the produced `libclrjit_unix_x64_x64.so`.

## Compile/CFG matrix (phase 1)

The phase-1 acceptance matrix is the 23-case expansion of the Stage A matrix
(23 scenarios × 4 JIT configurations: baseline, fixed Release, fixed Debug,
and the unpatched full PoC for contrast). The phase-1 patch replaces the PoC's
fixed signal with the NULL-return design, so the matrix is run with:

- baseline JIT (unpatched),
- phase-1 patch Release,
- phase-1 patch Debug,
- unpatched full PoC (contrast only).

Expected: baseline and both phase-1 builds compile all 23 cases with exit 0 and
non-empty `OSLANG.o`/`OSLANG.map`; the unpatched full PoC reproduces the known
8 failures (`A01`–`A06`, `B01`, `original`) as a contrast. The matrix proves
compilation/CFG validity, not runtime OOM behavior.

The phase-1 OSLANG evidence (see the Card 24 implementation report) is narrower than the
original design: a dedicated `MakeBig(2000)` probe with the bump limit set to 7000
returns 0 and stops the current script without a page fault, while the
`IntList.Grow(100000)` probe with the limit 500000 faults at `CR2=0x8` (null+8) and is
therefore **not** covered by the pass in this build. The freestanding OSLANG entry stops
after the OOM signal but does not yet print the OOM message or exit with code 3. The
JIT-generated check and the C# NULL check are not isolated by these probes; disassembling
the patched OSLANG object and adding a caller that dereferences the result without a C#
NULL check is the next milestone. No complete freestanding OOM path is claimed.

## Limitations / non-claims

- This patch covers heap `newarr` in reference-returning methods. It does not
  cover `newobj`, stack allocations, frozen allocators, R2R helpers, or every
  allocation shape. `newobj` is audited separately and is not claimed.
- The NULL is the OOM signal only where the owning OSLANG code checks it. Other
  reference-returning allocation sites inserted by the pass are compiled with
  the check but are not all wired to `OomSignal`; they are coverage gaps until
  the caller audit is completed.
- The patch does not implement GC, reclamation, Free, arenas, pools, dynamic
  VA/MEMGROW, page-table, permission, or TLS-layout changes. No kernel ABI
  change is required by this patch.
- The patch does not make the freestanding runtime OOM-safe in general. It
  implements the first `newarr` path and the non-allocating signal mechanism.

## Upstream maintenance

See `osb/upstream.md` for the remote policy and the deliberate sync workflow.
This patchset follows the same rules: minimal OSB additions, explicit
`OSB Card 24` comments, no history rewrite, no silent baseline changes, and a
dedicated branch/worktree for porting.

Porting procedure when a new upstream release is reviewed:

1. Fetch and inspect the new upstream tag/commit; record the exact SHA.
2. Create a dedicated branch/worktree from the new baseline; do not rewrite
   the current OSB branch.
3. Apply `0001-...patch` with `git apply --3way` (or a manually ported diff).
4. Resolve conflicts in `objectalloc.cpp` only if the pass moved/changed;
   record every hunk and the reason.
5. Build Release and Debug; run the 23-case matrix; run the OSLANG OOM slice.
6. Compare the new `__managedcode`/object/map hashes against the baseline for
   the unaffected cases; any unexpected difference is a compatibility risk.
7. Decide: update the pinned baseline, keep the current baseline, or split the
   patch. Never update silently; record the review date, upstream version,
   patch status, regression results, and decision.

Review cadence: every relevant upstream release/servicing update, plus a
scheduled review at least once every three months. The review record belongs
in the Card 24 report/registry, not in an automated silent updater.