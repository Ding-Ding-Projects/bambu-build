# Transfer handoff

## Current state

- Source: public `codingmachineedge/bambu-build`, with source `main` at `c93403ebbc275c455f0440bfeb75fa84f6599522`.
- Destination: public `Ding-Ding-Projects/bambu-build`, with default branch `main`.
- Destination `main` currently reads `fb6dab7b58acef9ecd222a1722ae92e1307ec669`. It preserves the source history and the four measured transfer stages.
- The four source tags now exist in the destination at the matching SHAs: `assets`, `bambu-build-20260723-1105-41718cda`, `bambu-build-verify-30054805137`, and `bambu-build-verify-30110054624`. The four `transfer-stage-01` through `transfer-stage-04` tags remain at their verified SHAs.
- The task ref is `refs/heads/ai/transfer/20261209-bambu-build-ddp`. Its local tip was advanced to `fb6dab7b58acef9ecd222a1722ae92e1307ec669`; the destination readback for that ref remains `2c1b5f99ce8c0e6929ae79d290091d29905162e2` until the current task changes are pushed. The four pending wiki-preparation files increase the candidate tree count to 8,320 while payload remains 8,305. The manifest and verifier now expect 8,320; run 48498057879 verified the prior 8,316-file tree.

## Verified release data

- The payload release `bambu-build-20260723-1105-41718cda` is normal and contains 38 assets totaling 11,432,992,976 bytes: 19 raw assets and 19 compressed sidecars.
- Cheap LFS run `48495822665` completed successfully with `6 compressed, 0 kept raw, 0 failed safely.` It added six compressed sidecars. Their exact names, sizes, and SHA-256 values are recorded in the verified progress comment on Discussion #3.
- Snapshot releases `bambu-build-verify-30054805137` and `bambu-build-verify-30110054624` are normal. Each has one 5,489-byte `bambu-build-manifest.json` asset with SHA-256 `234e88a446073d59c293e40966b6cbcfa080e21467fe14df840452d0c04694b3`. Their tags resolve to source commits `712ad85f92f9002474f0f13b6bb6991153d586af` and `c93403ebbc275c455f0440bfeb75fa84f6599522`.
- Manifest run `48498057879` succeeded on `fb6dab7b58acef9ecd222a1722ae92e1307ec669` with the exact summary `Validated 8305 payload files, 16 pointers, and 38 bounded Release assets.` Normal release `bambu-build-verify-48498057879` has an 8,261-byte manifest asset at SHA-256 `2b9dd59b0389995323601f7a621958f69aa01cfe319ba22177308dc496bb0613`. Its notes now include measured timing from job start at `2026-12-10T07:43:16Z` to publication at `2026-12-10T07:43:28Z`, duration `00:00:12`.

## Remaining work

- Update `.github/workflows/verify-bambu-build.yml` so later snapshot releases include the measured start, publication time, and duration automatically. The workflow edit is local and has not been pushed.
- Finish `README.md`, `ROADMAP.md`, `TRANSFER_SUMMARY.md`, `CLOSEOUT_PROMPT.md`, and the pending wiki pages, then run the public-language scan before staging.
- Push the reviewed task changes to the task ref, integrate them into destination `main`, and read back both refs. Update issue #1 and the linked Project only with verified state.
- The target wiki is enabled but uninitialized. Prepared pages belong under `docs/wiki/pending/`; wiki publication remains pending until a first page exists.

## Preserved local files and verification limits

Sixteen materialized build outputs remain modified in the current working directory and are excluded from staging. They are preserved exactly as found:

- `src/Release/BambuStudio.dll`
- `src/Release/BambuStudio.pdb`
- `src/libslic3r/Release/libslic3r.lib`
- `src/libslic3r/Release/libslic3r.pdb`
- `src/libslic3r/Release/libslic3r_cgal.lib`
- `src/libslic3r/Release/libslic3r_cgal.pdb`
- `src/libslic3r/libslic3r.dir/Release/ColorUtils.obj`
- `src/libslic3r/libslic3r.dir/Release/OpenVDBUtils.obj`
- `src/libslic3r/libslic3r.dir/Release/PlaceholderParser.obj`
- `src/libslic3r/libslic3r.dir/Release/cmake_pch.pch`
- `src/libslic3r/libslic3r_cgal.dir/Release/CutSurface.obj`
- `src/libslic3r/libslic3r_cgal.dir/Release/MeshBoolean.obj`
- `src/mcut/Release/mcut.lib`
- `src/slic3r/Release/libslic3r_gui.lib`
- `src/slic3r/Release/libslic3r_gui.pdb`
- `src/slic3r/libslic3r_gui.dir/Release/cmake_pch.cxx.pch`

No project test suite was run. The source repository remains unchanged.
