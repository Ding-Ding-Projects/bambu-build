# Transfer handoff

## Current state

- Source: public `codingmachineedge/bambu-build`.
- Destination: public `Ding-Ding-Projects/bambu-build`.
- Source `main` is `c93403ebbc275c455f0440bfeb75fa84f6599522`. The destination has no `main` ref yet.
- The destination currently has tags `assets`, `bambu-build-20260723-1105-41718cda`, and `transfer-stage-01` through `transfer-stage-04`.
- Stage 3 `f451b4ee5dd81243d764b4bd5361375239ff9e11` transferred 2,447 paths in a 921,921,804-byte pack. Stage 4 `d9500a5f7333e2d99528b7c95193b71e215fe23f` transferred 2,640 paths in a 959,839,779-byte pack. Both tag SHAs were read back from the destination.
- The destination release `bambu-build-20260723-1105-41718cda` is normal and has 32 assets totaling 11,383,967,535 bytes. Six added raw fallback assets were read back with their expected byte sizes and SHA-256 values.
- The destination task ref `refs/heads/ai/transfer/20261209-bambu-build-ddp` now reads back as `60de8cb6e0e6e1e6f521f08db7b59e893c9f29d8`, a 61,723-byte transfer. Its first parent contains the reviewed pointer and documentation commit; its second parent is the verified stage 4 transfer commit. The destination `main` ref is still absent.
- The local verifier correction sets the total tracked tree to 8,316 and keeps the build-payload count at 8,305 by excluding the seven added documentation files. This correction is not yet in the pushed task ref.
- Ten previously materialized local build files remain outside the reviewed change set. Preserve them and exclude them from staging.

## Next actions

1. Review and stage only the six pointer files, manifest, verifier, and transfer documentation.
2. Commit and publish the tracked-file-count correction to the task ref, then create destination `main` from that verified history without rewriting source history.
3. Read back the manifest verifier and Cheap LFS compression run.
4. Transfer the two remaining source manifest snapshot tags and normal releases, then update `TRANSFER_SUMMARY.md` with final readbacks.

## Verification limits

No project test suite has been run. The final remote verifier and compression results remain pending.
