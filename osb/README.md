# osb.runtime — OSB Foundation .NET Runtime

This repository is the OSB Foundation's working copy of the official .NET Runtime,
used for OSB Ring3 NativeAOT research. The root of the tree is the unmodified
official `dotnet/runtime` source. All OSB-owned material lives under `osb/`.

- **OSB origin:** https://github.com/osb-foundation/osb.runtime.git
- **Upstream (Microsoft):** https://github.com/dotnet/runtime.git
- **Pinned upstream baseline:** `v10.0.11`
- **Pinned upstream commit:** `79d0c463f1b55624c874a11585f7e47731e8d675`
- **OSB working branch:** `osb/main`

## Why OSB maintains this repository

OSB needs a small number of controlled, C#-only `[RuntimeExport]` additions to
CoreLib to research a freestanding NativeAOT runtime for the OSB Ring3
environment. Maintaining a real Git continuation of the official history (rather
than a source snapshot) gives us:

- Full, traceable Microsoft history and provenance for every file.
- The ability to deliberately merge future official releases.
- An auditable record of exactly which OSB patches are applied on top of which
  upstream commit.

## Why upstream history must remain intact

The OSB branch is a *continuation* of the official history, not a replacement.
`osb/main` descends directly from the pinned upstream commit, so the complete
official history reachable from that commit is preserved in this repository and
in the OSB remote. Rewriting, squashing, or force-pushing that history would
destroy provenance and break future upstream synchronization. **Do not rewrite
upstream history. Do not force-push.**

## Remote policy

| Remote     | URL                                            | Role                    |
|------------|------------------------------------------------|-------------------------|
| `origin`   | `https://github.com/osb-foundation/osb.runtime.git` | OSB Foundation (ours)   |
| `upstream` | `https://github.com/dotnet/runtime.git`        | Microsoft (official)    |

- `origin` is the OSB Foundation repository. This is where OSB work is pushed.
- `upstream` is the official Microsoft repository. It is the source of truth for
  official releases and must never be removed.
- Neither remote should be removed casually. Upstream synchronization is a
  deliberate, reviewed operation (see `upstream.md`).

## Repository layout

```text
osb.runtime/
├── [official dotnet/runtime source tree — unmodified]
└── osb/
    ├── README.md                              # this file
    ├── upstream.md                            # remote policy, sync workflow, patch policy
    ├── patches/
    │   ├── o8.3.7-runtimeexport-poc.patch     # O8.3.7 OsbPocHelper proof
    │   ├── o8.3.8-memset-poc.patch            # O8.3.8 memset proof
    │   └── card24/                            # Card 24 Route C ILC patchset + README
    │       ├── 0001-newarr-oom-check.patch
    │       └── README.md
    └── investigations/
        ├── O8.3.7/                            # O8.3.7 provenance & validation
        └── O8.3.8/                            # O8.3.8 provenance & validation
```

OSB-owned material is kept clearly separate from upstream files. Build caches,
generated NativeAOT libraries, test executables, intermediate object files, and
duplicated checkouts are intentionally **not** stored here.

## Current maturity (real status)

- O8.3.7 `[RuntimeExport]` proof passed on hosted Linux.
- O8.3.8 automated reproduction succeeded.
- The C# `memset` `[RuntimeExport]` proof succeeded.
- NativeAOT progressive matrix T0–T7 passed.
- Engine.Core (T8) was **not** attempted.
- **No OSB Ring3 NativeAOT application has been executed successfully.**
- OSB does **not** yet have a production NativeAOT runtime.

This repository is establishment only. It does not contain a production runtime
and does not imply that NativeAOT runs on OSB Ring3.

See `upstream.md` for the update/synchronization workflow and patch policy, and
`investigations/` for per-experiment provenance and validation evidence.