# Transfer handoff

## Current state

- Source: public `codingmachineedge/bambu-build`.
- Destination: public `Ding-Ding-Projects/bambu-build`.
- Source `main` is `c93403ebbc275c455f0440bfeb75fa84f6599522`. The destination has no `main` ref yet.
- The destination currently has tags `assets`, `bambu-build-20260723-1105-41718cda`, and `transfer-stage-01` through `transfer-stage-04`.
- Stage 3 `f451b4ee5dd81243d764b4bd5361375239ff9e11` transferred 2,447 paths in a 921,921,804-byte pack. Stage 4 `d9500a5f7333e2d99528b7c95193b71e215fe23f` transferred 2,640 paths in a 959,839,779-byte pack. Both tag SHAs were read back from the destination.
- The destination release `bambu-build-20260723-1105-41718cda` is normal and has 32 assets totaling 11,383,967,535 bytes. Six added raw fallback assets were read back with their expected byte sizes and SHA-256 values.
- The destination task ref `refs/heads/ai/transfer/20261209-bambu-build-ddp` now reads back as `53ef653e97f71e9b21bc18cb1566951bc5f60825`. Its history contains the reviewed pointer and documentation changes, the verifier count correction, source `main`, and the verified stage 4 transfer commit. The destination `main` ref is still absent.
- The verifier correction is published on the task ref. It sets the total tracked tree to 8,316 and keeps the build-payload count at 8,305 by excluding the seven added documentation files. The 53ef task-ref update carried `[skip ci]`, so no verifier run completed for that update.
- Ten previously materialized local build files remain outside the reviewed change set. Preserve them and exclude them from staging.

## Next actions

1. Create destination `main` from task ref `53ef653e97f71e9b21bc18cb1566951bc5f60825` without rewriting source history.
2. Manually dispatch the manifest verifier and Cheap LFS compression workflows because the integrated tip carries `[skip ci]`; read back both terminal results.
3. Transfer the two remaining source manifest snapshot tags and normal releases, then update `TRANSFER_SUMMARY.md` with final readbacks.

## Verification limits

No project test suite has been run. The final remote verifier and compression results remain pending.
