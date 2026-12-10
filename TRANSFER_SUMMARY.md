# Transfer summary

## Scope and visibility

- Source: public `codingmachineedge/bambu-build`.
- Destination: public `Ding-Ding-Projects/bambu-build`.
- The source remains unchanged. The destination remains public and uses `main` as its default branch.
- Source `main`: `c93403ebbc275c455f0440bfeb75fa84f6599522`.
- Destination `main`: `fb6dab7b58acef9ecd222a1722ae92e1307ec669`.
- Target repository Project #69 is formally linked to this repository.

## History and tags

All source tags are present in the destination with exact SHA readback:

| Tag | SHA |
| --- | --- |
| `assets` | `b3ea6e1f6f36b5c76d40a1268e9ae62cda457b97` |
| `bambu-build-20260723-1105-41718cda` | `b3ea6e1f6f36b5c76d40a1268e9ae62cda457b97` |
| `bambu-build-verify-30054805137` | `712ad85f92f9002474f0f13b6bb6991153d586af` |
| `bambu-build-verify-30110054624` | `c93403ebbc275c455f0440bfeb75fa84f6599522` |

The four bounded transfer tags remain:

| Tag | SHA | Measured pack bytes |
| --- | --- | ---: |
| `transfer-stage-01` | `639d566b015e3ff9ccecc3b9d3422ac5a8aef8db` | 884,582,612 |
| `transfer-stage-02` | `ecba66a036c1f6fbc626017c8aea21484a05fb4b` | 934,630,995 |
| `transfer-stage-03` | `f451b4ee5dd81243d764b4bd5361375239ff9e11` | 921,921,804 |
| `transfer-stage-04` | `d9500a5f7333e2d99528b7c95193b71e215fe23f` | 959,839,779 |

The destination task ref `refs/heads/ai/transfer/20261209-bambu-build-ddp` still reads back as `2c1b5f99ce8c0e6929ae79d290091d29905162e2`. Its local working ref was advanced to the current destination `main` without changing the working-file bytes; the reviewed task update is still awaiting publication.

## Large-file handling

The current target candidate contains 8,320 tracked files, of which 8,305 are build payload files representing 14,809,588,162 source bytes. Four pending wiki-preparation files account for the increase from the previously verified 8,316-file tree; they are excluded from the payload count. Sixteen files are represented by release-backed Cheap LFS pointers for 9,892,313,091 logical bytes. The current payload release contains 38 assets totaling 11,432,992,976 bytes: 19 raw fallback assets and 19 compressed sidecars. Earlier source history still contains its original raw blobs; no source history was rewritten.

Cheap LFS run [48495822665](https://github.com/Ding-Ding-Projects/bambu-build/actions/runs/48495822665) completed successfully with `6 compressed, 0 kept raw, 0 failed safely.` It added the following sidecars; GitHub's release API read back each exact size and digest:

| Source file | Sidecar | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `libslic3r_cgal.pdb` | `libslic3r_cgal.pdb.cheap-lfs-e1bcdaf14794.deflate` | 9,779,112 | `a894ed622dbe9615007e33b79c5857aa635a6d8f4108b52cec362833668cbfd6` |
| `ColorUtils.obj` | `ColorUtils.obj.cheap-lfs-cc800eb6f251.deflate` | 8,210,488 | `ac6ba9e4eedc08bb648499694f70542b2749e7123d6a3b87e16be97937df2e49` |
| `OpenVDBUtils.obj` | `OpenVDBUtils.obj.cheap-lfs-d80bfc74018a.deflate` | 8,597,637 | `8027b751c77f921a8e1938ffc55d9e7ded10eba7073bf6aa6c9dba8db89b9a3c` |
| `PlaceholderParser.obj` | `PlaceholderParser.obj.cheap-lfs-ea16839cde41.deflate` | 6,940,674 | `175cf9b239be57f421ddbbb9e4b10e1926b5df8bbf02403d95222c03a07139e3` |
| `CutSurface.obj` | `CutSurface.obj.cheap-lfs-a32a2bce4eb8.deflate` | 8,318,333 | `0f4f36ae622c1ee2fd8eb4b940140e7fab3ac4db5c61eef5be7018590c60fe47` |
| `mcut.lib` | `mcut.lib.cheap-lfs-d2fd7d6a424b.deflate` | 7,179,197 | `b92131c8aed9779de39f84239d1fafa9094368eff68031cd97dd74b6a2751970` |

## Release readbacks

- Payload release `bambu-build-20260723-1105-41718cda`: normal release, 38 assets, 11,432,992,976 total bytes.
- Snapshot release `bambu-build-verify-30054805137`: normal release targeting the source commit `712ad85f92f9002474f0f13b6bb6991153d586af`; one 5,489-byte manifest asset, SHA-256 `234e88a446073d59c293e40966b6cbcfa080e21467fe14df840452d0c04694b3`.
- Snapshot release `bambu-build-verify-30110054624`: normal release targeting the source commit `c93403ebbc275c455f0440bfeb75fa84f6599522`; one 5,489-byte manifest asset with the same source-verified digest.
- Post-compression manifest run [48498057879](https://github.com/Ding-Ding-Projects/bambu-build/actions/runs/48498057879): success on `fb6dab7b58acef9ecd222a1722ae92e1307ec669`. Exact summary: `Validated 8305 payload files, 16 pointers, and 38 bounded Release assets.`
- Its normal snapshot release `bambu-build-verify-48498057879` has tag `fb6dab7b58acef9ecd222a1722ae92e1307ec669` and one 8,261-byte manifest asset at SHA-256 `2b9dd59b0389995323601f7a621958f69aa01cfe319ba22177308dc496bb0613`.
- That release records the measured interval from job start `2026-12-10T07:43:16Z` through final publication `2026-12-10T07:43:28Z`, duration `00:00:12`. Run `48498057879` preceded the four pending wiki files and verified the prior 8,316-file tree. The updated 8,320-file candidate still needs its own manifest readback after integration.

## Remaining work and limits

- The current `.github/workflows/verify-bambu-build.yml` edit adds exact timing to future releases. It remains local and has not been read back from a new GitHub Actions run.
- Transfer documents are being refreshed. The target wiki is enabled but uninitialized; prepared pages belong in `docs/wiki/pending/` and publication remains pending.
- No project test suite was run. The manifest verifier validates the tree, pointer inventory, and release assets; it does not prove a build, runtime, or installer.
- Sixteen local materialized build files remain modified and are excluded from staging. They are listed in `HANDOFF.md`.
