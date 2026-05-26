# Velox Windows Port — Status

**Last updated:** 2026-05-26
**Author:** [anton2681](https://github.com/anton2681) (Huajiang Jiang, Microsoft intern, 2026)
**Base work:** Forked from [gangpeng/velox](https://github.com/gangpeng/velox) commit `d62c6b425 [WINDOWS] Add MSVC/Windows port for Velox`.

> See also [anton2681/Gluten-Windows](https://github.com/anton2681/Gluten-Windows) for the gluten side of the work — most of the porting effort lives there. This Velox repo only contains the upstream-side dependency-build fixes needed to produce a `velox.dll` that works with the gluten port.

---

## Scope of changes in this repo

This branch adds **only the minimum changes needed on the velox side** for the downstream gluten port to work. Everything is in CMake / dependency build glue — no velox engine source modifications.

### Real changes (2 files)

| File | Change | Why |
|---|---|---|
| `CMakeLists.txt` (root) | Add `cmake_policy(CMP0091 NEW)` + `CMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded$<$<CONFIG:Debug>:Debug>` inside `if(WIN32)` block **before** `project()` | Forces /MT static CRT for all 116 velox sublibs. Without this, sublibs compile with default /MD and downstream gluten link sees hundreds of `__imp_<math_fn>` LNK2019 unresolved externals (cbrt/expm1/hypot/log1p/...) |
| `CMake/resolve_dependency_modules/arrow/CMakeLists.txt` | Switch Arrow ExternalProject from `ARROW_PARQUET=OFF` to `ON`, and add `ARROW_FILESYSTEM=ON` | Velox uses Arrow's Parquet writer and FileSystem abstraction. Default Linux velox builds enable these elsewhere; on Windows the dependency module must opt them in explicitly |

### Mechanical CRLF normalization

`.gitattributes` (new) — declares `*.patch -text` so vcpkg patch files retain LF line endings on Windows (CRLF in patches breaks `git apply` / `z_vcpkg_apply_patches`).

---

## What this fork does NOT fix (still needs work)

These are velox-side issues encountered during the gluten port that have **not yet been resolved upstream** in this branch. The gluten-side workarounds documented at [Gluten-Windows/PORT_STATUS.md](https://github.com/anton2681/Gluten-Windows/blob/windows/port-spark-submit-runnable/PORT_STATUS.md) cover them tactically but the root cause is here.

1. **Velox tzdb parser crashes on full IANA `tzdata.zi`** — `time_zone::__create` receives a corrupted `unique_ptr` when parsing some specific Zone record on Windows. Confirmed reproducible with full IANA data; works around with a minimal UTC-only `tzdata.zi`. Root cause needs debugging of `velox/external/tzdb/tzdb.cpp`'s `__parse_tzdata` Zone parser on MSVC.
2. **`HashJoinNode` 12-arg constructor missing** — gangpeng's velox snapshot only exposes the 10-arg signature without the trailing reuse-hashtable args used by gluten's BHJ optimization. Causes broadcast hash joins to return empty results downstream. Needs upstream merge of newer HashJoinNode signature.
3. **`HiveConfig::kAllowInt32NarrowingSession` constant not exposed** — downstream config code falls back to a literal string which velox silently ignores. Needs the upstream constant added or the feature backported.
4. **Manual edit needed in Arrow's `ThirdpartyToolchain.cmake`** — `thrift-static-crt.patch` is shipped but doesn't apply cleanly (line offset mismatch against current Arrow 18.0.0). Currently worked around with a manual edit in the build output directory. Needs the patch file's hunk header offset adjusted.

---

## Build (quick reference)

```powershell
# Assumes gluten's vcpkg env is already set up
cd C:\src\gluten\ep\build-velox
.\build-velox-windows.ps1 -BuildType Release
```

Produces ~116 sublib `.lib` files under `_build/release/velox/` plus `arrow_static.lib`, `parquet_static.lib` etc. under `C:\ae\install\lib\`.

---

## Attribution

This port stands on:
- **Meta Velox** (Apache License 2.0) — upstream
- **[gangpeng](https://github.com/gangpeng)** — initial MSVC compile-passing port (`[WINDOWS] Add MSVC/Windows port for Velox`)

Modifications in this branch are released under Apache License 2.0 (matching upstream).
