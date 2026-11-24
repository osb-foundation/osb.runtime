# O8.3.7 — RuntimeExport proof (provenance & validation)

**Status:** Experimental proof of concept. Hosted Linux NativeAOT only.
Not a production OSB runtime. No OSB Ring3 execution.

## Provenance

- Milestone: O8.3.7 (NATIVEAOT RUNTIMEEXPORT POC).
- Upstream baseline: `dotnet/runtime` `v10.0.11`
  (`79d0c463f1b55624c874a11585f7e47731e8d675`).
- Original experiment checkout: `/mnt/Data/kilo-work/o8.3.7/runtime`
  (shallow clone at the pinned commit; contained an uncommitted modification to
  `RuntimeExports.cs`).
- Original patch artifact: `/mnt/Data/kilo-work/o8.3.7/osb-runtimeexport.patch`.
- Preserved here as `osb/patches/o8.3.7-runtimeexport-poc.patch` (copied
  verbatim; contents not modified).

## Patch contents

Adds a single minimal C# `[RuntimeExport]` to
`src/coreclr/nativeaot/Runtime.Base/src/System/Runtime/RuntimeExports.cs`:

```csharp
[RuntimeExport("OsbPocHelper")]
public static int OsbPocHelper(int x)
{
    return x + 1;
}
```

The patch changes only that one file and adds no allocation, GC, threading, TLS,
or exception handling.

## Validation evidence (from O8.3.7 / reproduced in O8.3.8)

- Patch applies cleanly to the pinned baseline (`git apply --check` passes).
- Patched CoreLib builds successfully
  (`System.Private.CoreLib.dll` SHA-256 `b60d4a28…`).
- Exported symbol present in the generated native object:
  `T OsbPocHelper` (and ILC alias `S_P_CoreLib_System_Runtime_RuntimeExports__OsbPocHelper`).
- Positive execution: prints `41 + 1 = 42`, exit code `0`.
- Negative control (stock CoreLib): `OsbPocHelper` is undefined and the control
  link fails, confirming the symbol is genuinely provided by the OSB patch.

## Limitations

- Hosted Linux only; OSB Ring3 execution has **not** been validated.
- `OsbPocHelper` must be `internal` to CoreLib, so the patch modifies CoreLib
  source (visibility constraint of `RuntimeExportAttribute`).
- This is a proof, not a production runtime component.