# Upstream synchronization and patch policy

This document describes how `osb.runtime` is maintained: the remote policy, the
deliberate upstream synchronization workflow, and the rules for OSB patches.

## Remote policy

| Remote     | URL                                            | Role                    |
|------------|------------------------------------------------|-------------------------|
| `origin`   | `https://github.com/osb-foundation/osb.runtime.git` | OSB Foundation (ours)   |
| `upstream` | `https://github.com/dotnet/runtime.git`        | Microsoft (official)    |

- `origin` is the OSB Foundation repository — the target of OSB pushes.
- `upstream` is the official Microsoft repository — the source of official
  releases. **Never remove the `upstream` remote.**
- Neither remote should be removed casually. Any change to remotes must be
  deliberate and reviewed.

Verify the configuration at any time:

```bash
git remote -v
```

Expected:

```text
origin   https://github.com/osb-foundation/osb.runtime.git (fetch)
origin   https://github.com/osb-foundation/osb.runtime.git (push)
upstream https://github.com/dotnet/runtime.git (fetch)
upstream https://github.com/dotnet/runtime.git (push)
```

## Pinned baseline

- Upstream repository: `https://github.com/dotnet/runtime.git`
- Upstream tag: `v10.0.11`
- Upstream commit: `79d0c463f1b55624c874a11585f7e47731e8d675`
- OSB branch: `osb/main` (based on the pinned commit; retains full upstream
  ancestry)

## Update workflow (deliberate, reviewed)

Do **not** automate arbitrary upstream merges. Each synchronization is a
reviewed, manual operation:

1. **Fetch upstream.**
   ```bash
   git fetch upstream --tags
   ```
2. **Inspect new official releases and changes.** Review tags and the commit log
   between the current baseline and the candidate target.
3. **Select a target upstream commit.** Record the exact commit SHA and tag.
4. **Integrate official changes into the OSB branch.** Merge or rebase the chosen
   upstream commit onto `osb/main` (no history rewrite of already-pushed OSB
   commits; prefer merge for shared branches).
5. **Reapply or adapt OSB patches.** Re-apply `osb/patches/*.patch` onto the new
   baseline; resolve any conflicts deliberately.
6. **Build CoreLib and NativeAOT.** Build
   `src/coreclr/nativeaot` and the AOT CoreLib, and confirm a clean build.
7. **Run RuntimeExport regressions.** Re-run the O8.3.7 / O8.3.8 style proofs
   (symbol defined, positive/negative controls, execution result).
8. **Review the diff.** Confirm only intended OSB changes are present and no
   unrelated files or artifacts are included.
9. **Commit.** Commit with a clear message referencing the upstream commit.
10. **Push to OSB Foundation.**
    ```bash
    git push origin osb/main
    ```

Never force-push and never rewrite upstream history.

## Patch policy

- **Minimal OSB modifications.** OSB patches must be as small as possible.
- **RuntimeExports written in C#.** OSB runtime helpers are added as C#
  `[RuntimeExport]` methods on CoreLib types.
- **Patch reproducibility.** Every patch must apply cleanly to the documented
  baseline and be reproducible.
- **Clear provenance.** Every patch records which milestone/experiment produced
  it and the exact upstream baseline it targets.
- **No unnecessary rewriting of upstream source.** Patches add; they do not
  restructure Microsoft's source.
- **Justified and validated.** Every patch must have a rationale and validation
  evidence (see `investigations/`).
- **OSB-owned code must be identifiable.** Additions are clearly commented as
  OSB-specific (e.g. `// OSB O8.3.x ...`).
- **Assembly only when technically justified.** No assembly is introduced unless
  a C# RuntimeExport cannot express the requirement.
- **No silent C/C++/Rust.** No maintained C, C++, or Rust implementation code is
  introduced silently.

## Patch inventory

| Patch                              | Milestone | Symbol / helper        | Target file                                   |
|------------------------------------|-----------|------------------------|-----------------------------------------------|
| `patches/o8.3.7-runtimeexport-poc.patch` | O8.3.7    | `OsbPocHelper` (`int -> int`) | `src/coreclr/nativeaot/Runtime.Base/src/System/Runtime/RuntimeExports.cs` |
| `patches/o8.3.8-memset-poc.patch`  | O8.3.8    | `memset` (`OSBMemset`) | `src/coreclr/nativeaot/Runtime.Base/src/System/Runtime/RuntimeExports.cs` |
| `patches/card24/0001-newarr-oom-check.patch` | Card 24 Route C Phase 1 | heap `newarr` null check + non-allocating OOM return + CFG fix | `src/coreclr/jit/objectalloc.cpp` |

The Card 24 patch is a JIT/source patchset, not a `RuntimeExports` append. It
is documented, built and tested in isolation; see
`patches/card24/README.md` for the baseline, apply/build procedure, compile/CFG
matrix, limitations and upstream maintenance/porting procedure. It is not
merged into `develop`, not committed by this phase, and not integrated into a
release.

## Card 24 maintenance policy (summary)

- Pinned baseline: `v10.0.11` / `79d0c463f1b55624c874a11585f7e47731e8d675`.
- Every patch records its baseline, purpose, validation and source diff.
- Review every relevant upstream release/servicing update and at least every
  three months; record the date, upstream version, patch status, regression
  results and decision.
- Port in a dedicated branch/worktree; never rewrite upstream history or
  silently change the pinned baseline.
- Prefer upstreaming generic fixes; retain only OSB-specific changes.
- No automated updater may change the compiler baseline.

The two patches are independent proofs against the pristine baseline and are
intentionally **not** merged. Each appends at the end of the `RuntimeExports`
class, so they are applied separately (not stacked). If a future change ever
needs both simultaneously, reconcile them deliberately and record the reason.