# 0003: Evaluate listing the NeedleTools Blood 3D format libraries

## Status

Proposed

## Date

2027-01-01

## Context

This is a research lead, not a decision. In a post dated 2026-12-31, `hybridherbst` of NeedleTools presents a set of 3D format libraries. The post claims that they read, edit, validate and compress glTF, that they cover MaterialX, splats, HDR, KTX2, OpenEXR, Draco and Meshopt, and that all of it is written in Blood.

The repository, `needle-tools/blood-3d-formats` (MIT, v0.3.1 when read), calls itself an early pre-release whose APIs can change. It also offers WebAssembly and C builds.

The claims come from the author and have not been verified here.

This list already has another project by the same owner, `needle-tools/bloodwork`. It does not have `blood-3d-formats`.

## Decision

Proposal: evaluate `needle-tools/blood-3d-formats` for a list entry. It would touch:

- `README.md`, under "Libraries" or "Databases and data formats";
- the generated data that follows the list (`BLOOD_LOC.md`, `site/public/catalog.json`).

Nothing is added to the list with this record. Whether an entry belongs in this fork or upstream in `ExtraBinoss/awesome-blood` is also open.

## Consequences

- **Expected benefit:** readers find glTF, texture and mesh compression support from one source.
- **Risk:** the APIs may change, and one entry for many formats can promise more than each library delivers today.
- **To check or measure before accepting:**
  - which formats can be read, which can be written, and which are only planned;
  - whether any codec wraps C or C++ code, since the post says everything is Blood;
  - that a sample glTF file survives a read, compress and validate round trip;
  - whether one entry or several fits the list better.

## Sources

- Post: https://x.com/hybridherbst/status/2138688194879107566
- Repository: https://github.com/needle-tools/blood-3d-formats
