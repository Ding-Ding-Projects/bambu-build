# Transfer summary

## Scope and visibility

- Source: public `codingmachineedge/bambu-build`.
- Destination: public `Ding-Ding-Projects/bambu-build`.
- The destination remains public, matching the source visibility.
- Source `main` baseline: `c93403ebbc275c455f0440bfeb75fa84f6599522`.
- The destination currently has the initial source tags plus `transfer-stage-01` through `transfer-stage-04`. It does not yet have a `main` ref.

## Large-file handling

The build snapshot contains 8,305 payload files representing 14,809,588,162 source bytes. Sixteen files are represented by Cheap LFS pointers for 9,892,313,091 logical bytes. Six additional compiler outputs account for 463,629,700 bytes. Their release fallback assets were uploaded one at a time and read back with matching sizes and SHA-256 values.

The current pointer manifest and verifier describe all 16 files and reject an unpointered current-tree file at or above 50 MB. The existing source history remains intact. Earlier commits retain their original raw blobs; no source history was rewritten.

## Transfer status

The destination has one normal payload release, `bambu-build-20260723-1105-41718cda`, with 32 assets totaling 11,383,967,535 bytes. The six added fallback assets were read back by exact size and SHA-256. Transfer stages 3 and 4 landed at `f451b4ee5dd81243d764b4bd5361375239ff9e11` and `d9500a5f7333e2d99528b7c95193b71e215fe23f`, with measured packs of 921,921,804 and 959,839,779 bytes. The destination task ref is `refs/heads/ai/transfer/20261209-bambu-build-ddp` at `60de8cb6e0e6e1e6f521f08db7b59e893c9f29d8`. Source `main` is preserved in that ref's ancestry, but the destination has no `main` ref. The local verifier correction sets the total tree count to 8,316 and keeps the build-payload count at 8,305. Publishing the correction, verifying the resulting GitHub Actions and Cheap LFS compression runs, and transferring the two remaining source manifest snapshot tags and releases are pending.
