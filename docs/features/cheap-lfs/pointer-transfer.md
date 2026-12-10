# Pointer format, assets, and verification

## How the transfer works

Large files in the current source tree are stored as short UTF-8 pointer files. Each pointer records the format version, release tag, asset name, original byte size, and SHA-256 digest. The matching raw fallback asset is stored on that GitHub release. The Cheap LFS cloud-compression workflow may add compressed side assets and update the pointer after verifying the downloaded bytes. A raw fallback remains available when compression is not smaller.

The tracked inventory is `.github/bambu-build-manifest.json`. Its `pointers` array maps each tree path to the original release asset metadata. `cheapLfsPointerCount` and `cheapLfsLogicalBytes` must match the complete pointer inventory. The verifier checks the manifest against the exact commit tree and reads every referenced release asset by name, size, and digest.

## Current inventory

The transfer snapshot has 16 pointer paths representing 9,892,313,091 logical bytes. Six additional compiler outputs contribute 463,629,700 bytes:

- `OpenVDBUtils.obj`, 99,377,834 bytes
- `PlaceholderParser.obj`, 94,657,427 bytes
- `ColorUtils.obj`, 64,215,756 bytes
- `libslic3r_cgal.pdb`, 79,040,512 bytes
- `CutSurface.obj`, 71,441,365 bytes
- `mcut.lib`, 54,896,806 bytes

The verifier rejects a current-tree file at or above 50 MB unless its path is covered by a Cheap LFS pointer. Existing history is preserved, so earlier commits may still contain the original raw blobs.

## Failure modes and integrity

A missing release asset, duplicate asset name, size mismatch, digest mismatch, malformed pointer, inconsistent manifest total, or unpointered large current-tree blob fails verification. Upload the raw fallback and read back its exact size and SHA-256 before publishing a pointer to it. Do not remove a fallback merely because a compressed side asset exists; it provides recovery if compression or materialization is unavailable.

The files are public assets of a public repository. Do not add credentials or private data to a pointer, release asset, workflow log, or transfer record.

## Verification status

The six added raw fallbacks were read back from the release with matching sizes and SHA-256 values. Local pointer metadata reconciled to 16 entries, 9,892,313,091 logical bytes, and 19 raw fallback assets. The remote verifier and compression results for the pointer update are pending.
