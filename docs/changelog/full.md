### 0.3.0

_Released 2026 Dec 06_

#### Breaking Changes

- The minimum Kotlin required version is now 2.5.0 (from 2.4.0).
- Removed deprecated Kotlin native targets:
  - `androidNativeArm32`, `androidNativeArm64`, `androidNativeX64`, `androidNativeX86`
  - `watchosArm32`

---

### 0.2.0

_Released 2026 Jun 12_

#### Added

- Serializers for `DataMessage` and `SessionUpdateMessage` are now public.
- Updated support Kotlin targets.
    - Added: `androidNativeArm32`, `androidNativeArm64`, `androidNativeX64`, `androidNativeX86`, `watchosDeviceArm64`
    - Removed: `macosX64`, `tvosX64`

#### Breaking Changes

- The minimum Kotlin required version is now 2.4.0 (from 2.1.0).
- Dropped support for `macosX64` and `tvosX64` targets.


---

### 0.1.1

_Released 2025 Feb 24_

#### Overview

This release does not contain any change to the DRF API client library itself.
Instead, it updates the required version of Ktor to `3.1.1` which comes with a
handful of bug fixes for JS and Wasm targets that affect the DRF API client.


---

### 0.1.0

_Released 2025 Feb 02_

#### Overview

A Kotlin Multiplatform library for working with the unofficial [Drop Research Facilities](https://drf.rs)
(DRF) API.

The library is fully written in common Kotlin code. Prebuilt binaries are
available for JVM (Java 11 or later), JS, Wasm, and all native targets.