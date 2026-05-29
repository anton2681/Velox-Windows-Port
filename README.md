# Velox — MSVC Windows Port Snapshot

This is a **fork of [Meta Velox](https://github.com/facebookincubator/velox)** carrying the MSVC port commits needed by [anton2681/Gluten-Windows-Port](https://github.com/anton2681/Gluten-Windows-Port).

For the **original Meta Velox README** (what Velox is, supported features, build instructions for Linux/Mac), see [`README.upstream.md`](README.upstream.md) or the [upstream repo](https://github.com/facebookincubator/velox).

## Why this fork exists

Gluten depends on a specific Velox source tree. The Windows port of Gluten needs Velox patches that aren't in upstream Velox yet. This repo pins exactly the snapshot the companion Gluten fork builds against.

## What changed vs upstream

Two commits on top of upstream Velox:

| Commit | What it does |
|---|---|
| `d62c6b425` | gangpeng's original MSVC port — vcpkg manifests, build script changes, MSVC-incompatible code workarounds, removed Linux-only deps (libelf/libdwarf), folly `__int128` portfile fix, folly `/std:c++17` interface leak strip, etc. Detailed inventory in the companion Gluten repo's [`PORT_STATUS.md`](https://github.com/anton2681/Gluten-Windows-Port/blob/windows/port-spark-submit-runnable/PORT_STATUS.md) under "Velox MSVC port changes". |
| `f77a306fd` | Follow-up fixes for downstream Gluten Windows spark-submit bring-up — Arrow `/MT` CRT alignment, `ARROW_PARQUET=ON` + `ARROW_FILESYSTEM=ON`, etc. |

## How to use this with the Gluten Windows port

Expected repo layout for a working build:

```
C:\src\
├── gluten\   (anton2681/Gluten-Windows-Port)
└── velox\    (this repo, anton2681/Velox-Windows-Port)
```

plus a junction `gluten\ep\build-velox\build\velox_ep` → `C:\src\velox`.

Detailed build & smoke-test steps are in the Gluten repo's [`tools/windows/SETUP.md`](https://github.com/anton2681/Gluten-Windows-Port/blob/windows/port-spark-submit-runnable/tools/windows/SETUP.md).

## Open issues that may require Velox-side fixes

Two of the three open bugs in the Gluten port likely need work in this Velox tree to resolve properly:

- **Bug #1 (tzdb crash on full IANA `tzdata.zi`)** — crash sits in `facebook::velox::tzdb::time_zone::__create`. Needs bisection of the failing Zone record + a fix in `velox/external/tzdb` or `velox/type/tz`.
- **Bug #2 (BHJ proper fix)** — backport upstream Velox's 12-arg `HashJoinNode` constructor (with the trailing hash-table reuse args). The current 10-arg signature in this snapshot is why Gluten has to set `buildHashTableOncePerExecutor=false`.

See the Gluten repo's README for the full status.

## License

Apache License 2.0 — same as Meta Velox upstream.
