# Bambu build transfer continuation

Continue the public transfer of `codingmachineedge/bambu-build` into public `Ding-Ding-Projects/bambu-build`. The source remains unchanged.

## Verified destination state

- Destination default branch: `main`, currently `fb6dab7b58acef9ecd222a1722ae92e1307ec669`.
- Source `main`: `c93403ebbc275c455f0440bfeb75fa84f6599522`.
- All four source tags and transfer-stage tags 01 through 04 have exact SHA readback. Exact mapping and bounded pack sizes are in `TRANSFER_SUMMARY.md`.
- Payload release `bambu-build-20260723-1105-41718cda` is normal, with 38 assets totaling 11,432,992,976 bytes.
- Cheap LFS run `48495822665` completed successfully with six new compressed sidecars, zero raw-retained objects, and zero failures.
- Snapshot releases `bambu-build-verify-30054805137` and `bambu-build-verify-30110054624` are normal, with source-matching tags and manifest assets.
- Manifest run `48498057879` succeeded on `fb6dab7b58acef9ecd222a1722ae92e1307ec669` and read back 8,305 payload files, 16 pointers, and 38 bounded Release assets. Its normal manifest release has a verified 8,261-byte asset and recorded timing.

## Current local state

The local task branch was advanced to the destination `main` without changing working-file bytes. The destination task ref still reads `2c1b5f99ce8c0e6929ae79d290091d29905162e2`. Four pending wiki-preparation files raise the candidate total tree to 8,320 while payload remains 8,305; run 48498057879 verified the prior 8,316-file tree. The verified timing improvement for `.github/workflows/verify-bambu-build.yml`, README and handoff updates, transfer summary, roadmap, and pending wiki pages are being prepared locally.

Preserve the 16 materialized build outputs listed in `HANDOFF.md`. Do not stage or discard them. Stage only the reviewed workflow, documentation, and wiki-preparation files.

## Next actions

1. Review the workflow timing change and the complete public-language scan.
2. Finish `docs/wiki/pending/`; publication stays pending until the destination wiki has a first page.
3. Create one bilingual commit with the public update, push the task ref, then integrate the completed task update into destination `main`.
4. Read back the task ref, `main`, new automatic workflow runs, and their normal releases. Confirm timing comes from the first job start through release publication.
5. Update issue #1 and Project #69 with the verified commit and run links. Keep the issue open until workflow automation and documentation readbacks are complete.
6. Continue the remaining requested repository transfers. The fleet-wide final integration and cleanup pass remains outstanding until every transfer is complete.

No project test suite was run, and no build, runtime, or installer proof is claimed.
