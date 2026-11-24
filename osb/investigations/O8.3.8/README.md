# O8.3.8 — memset RuntimeExport proof (provenance & validation)

**Status:** Experimental proof of concept. Tested using hosted Linux NativeAOT.
`RuntimeExport` was validated; buffer filling and return value were validated.
Not a production OSB runtime implementation. No OSB Ring3 execution.

## Provenance

- Milestone: O8.3.8 (NATIVEAOT RUNTIME AUTOMATION AND DEPENDENCY CLOSURE).
- Upstream baseline: `dotnet/runtime` `v10.0.11`
  (`79d0c463f1b55624c874a11585f7e47731e8d675`).
- Original experiment checkout: `/mnt/Data/kilo-work/o8.3.8/phase5-runtime`
  (shallow clone at the pinned commit; working tree contained the O8.3.7
  `OsbPocHelper` block plus the O8.3.8 `memset` block).
- Test app: `/mnt/Data/kilo-work/o8.3.8/test-apps/phase5-memset`
  (`Program.cs`, `phase5-memset.csproj`) with a stock negative control at
  `test-apps/phase5-memset-control`.
- No standalone patch file existed in O8.3.8; the memset-only patch
  (`osb/patches/o8.3.8-memset-poc.patch`) was generated from the pristine
  baseline by adding **only** the memset block, so it is preserved separately
  from the O8.3.7 proof.

## Patch contents

Adds a single C# `[RuntimeExport]` to
`src/coreclr/nativeaot/Runtime.Base/src/System/Runtime/RuntimeExports.cs`:

```csharp
[RuntimeExport("memset")]
public static unsafe void* OSBMemset(void* s, int c, ulong n)
{
    byte* p = (byte*)s;
    byte b = (byte)c;
    for (ulong i = 0; i < n; i++)
    {
        p[i] = b;
    }
    return s;
}
```

This provides the libc `memset` primitive as a C# RuntimeExport so the symbol is
defined by CoreLib rather than the host PAL/libc. No allocation, GC, threading,
TLS, or exception handling. The symbol name `memset` comes solely from
`[RuntimeExport("memset")]` via ILC — no manual alias, C shim, or assembly.

## Validation evidence (from O8.3.8)

- Patch applies cleanly to the pinned baseline (`git apply --check` passes) and
  is independent of the O8.3.7 patch (no cross-contamination).
- Patched CoreLib builds successfully (CoreLib SHA differs from O8.3.7 because
  `memset` was added — expected).
- Exported symbol present: `T memset` at a fixed address plus ILC alias
  `T S_P_CoreLib_System_Runtime_RuntimeExports__OSBMemset` (same address).
- Positive execution: buffer filled with `0x5B`, function returns the original
  pointer, exit code `0`.
- Negative control (stock CoreLib): `memset` remains undefined (`U memset`); the
  link succeeds only because the hosted environment resolves it from host GLIBC.
  This demonstrates `memset` is a hosted-platform (Category E) dependency, not
  something CoreLib itself provides.
- Progressive NativeAOT matrix T0–T7 all linked and ran with expected exit codes
  (0, 7, 11, 15, 42, 2, 1, 7). T8 (Engine.Core workload) was **not** attempted.

## Limitations

- Experimental; **not** a production OSB runtime implementation.
- Hosted Linux only; OSB Ring3 execution has **not** been validated.
- The C# byte-fill loop is correct for non-overlapping fills (memset has no
  source-overlap concern) but is not performance-optimized.
- Kept separate from the O8.3.7 proof by design; the two patches are not merged.