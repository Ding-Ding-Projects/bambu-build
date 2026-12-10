# Roadmap

## Transfer baseline

- [x] Keep the destination under `Ding-Ding-Projects` with the source repository's public visibility.
- [x] Read back source `main` at `c93403ebbc275c455f0440bfeb75fa84f6599522`.
- [x] Read back destination tags `assets`, `bambu-build-20260723-1105-41718cda`, and `transfer-stage-01` through `transfer-stage-04`.
- [x] Upload and read back six additional release fallback assets by exact size and SHA-256.
- [x] Transfer the remaining build payload paths in measured stages 3 and 4 below the 1.5 GB limit.
- [x] Add six current-tree pointer records and update the Cheap LFS manifest totals.
- [x] Add a verifier rule for unpointered current-tree files at or above 50 MB.
- [x] Preserve the reviewed pointer and documentation update on the task ref after transferring the source tree in bounded stages.

## Remaining transfer work

- [ ] Publish the current tracked-file count correction: 8,316 total files and 8,305 build payload files, then read back a passing manifest verifier run.
- [ ] Transfer source `main` and create the destination `main` ref with the pointer and documentation update.
- [ ] Transfer the two remaining source manifest snapshot tags and normal releases.
- [ ] Read back the Cheap LFS compression run and verify the final pointer assets on `main`.
- [ ] Update `TRANSFER_SUMMARY.md` with final refs, asset inventory, and verification results.
