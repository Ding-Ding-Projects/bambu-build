# Transfer and verification status

## Repositories and visibility

- Source: public `codingmachineedge/bambu-build`.
- Destination: public `Ding-Ding-Projects/bambu-build`.
- Source `main`: `c93403ebbc275c455f0440bfeb75fa84f6599522`.
- Destination default `main`: `fb6dab7b58acef9ecd222a1722ae92e1307ec669`.
- The source repository remains unchanged.

## History

All source tags are present at exact SHAs: `assets` and `bambu-build-20260723-1105-41718cda` at `b3ea6e1f6f36b5c76d40a1268e9ae62cda457b97`; `bambu-build-verify-30054805137` at `712ad85f92f9002474f0f13b6bb6991153d586af`; and `bambu-build-verify-30110054624` at `c93403ebbc275c455f0440bfeb75fa84f6599522`.

Transfer stages 01 through 04 remain at `639d566b015e3ff9ccecc3b9d3422ac5a8aef8db`, `ecba66a036c1f6fbc626017c8aea21484a05fb4b`, `f451b4ee5dd81243d764b4bd5361375239ff9e11`, and `d9500a5f7333e2d99528b7c95193b71e215fe23f`.

## Releases

- Payload release: `bambu-build-20260723-1105-41718cda`, normal release, 38 assets, 11,432,992,976 bytes.
- Snapshot releases: `bambu-build-verify-30054805137` and `bambu-build-verify-30110054624`, each normal with its exact source tag and one verified manifest asset.
- Current manifest snapshot: [bambu-build-verify-48498057879](https://github.com/Ding-Ding-Projects/bambu-build/releases/tag/bambu-build-verify-48498057879), normal release on `fb6dab7b58acef9ecd222a1722ae92e1307ec669`. The manifest asset is 8,261 bytes with SHA-256 `2b9dd59b0389995323601f7a621958f69aa01cfe319ba22177308dc496bb0613`.

## Verification

- Compression run [48495822665](https://github.com/Ding-Ding-Projects/bambu-build/actions/runs/48495822665) succeeded with six new compressed sidecars, zero raw-retained results and zero failed results.
- Manifest run [48498057879](https://github.com/Ding-Ding-Projects/bambu-build/actions/runs/48498057879) succeeded with the exact summary `Validated 8305 payload files, 16 pointers, and 38 bounded Release assets.`
- The manifest release notes record first job start `2026-12-10T07:43:16Z`, final publication `2026-12-10T07:43:28Z`, and duration `00:00:12`.
- The four prepared wiki files raise the candidate tree from 8,316 to 8,320 tracked files while the build payload remains 8,305 files. Run 48498057879 verified the earlier 8,316-file tree, so a new manifest run is still required after integration.
- No project test suite, build, runtime, or installer verification was run.

The current verifier workflow timing change and its follow-up run remain pending. See the [transfer summary](../../../TRANSFER_SUMMARY.md) for the complete asset sizes and digests.

## 粵語

來源同目標都係公開 repositories。來源 `main` 係 `c93403ebbc275c455f0440bfeb75fa84f6599522`；目標預設 `main` 而家係 `fb6dab7b58acef9ecd222a1722ae92e1307ec669`。來源保持不變。四個來源 tags 同四個 transfer-stage tags 都有相同 SHA 讀回。

Payload release 有 38 個 assets，合共 11,432,992,976 bytes。兩個剩餘 source snapshot releases 已複製成正常 releases。壓縮 run [48495822665](https://github.com/Ding-Ding-Projects/bambu-build/actions/runs/48495822665) 成功新增六個 compressed sidecars，冇 raw-retained 或 failed 結果。manifest run [48498057879](https://github.com/Ding-Ding-Projects/bambu-build/actions/runs/48498057879) 成功核對 8,305 個 payload files、16 個 pointers 同 38 個 bounded Release assets。

目前 manifest release 嘅 workflow timing 由 job 開始 `2026-12-10T07:43:16Z` 計到最後發布 `2026-12-10T07:43:28Z`，共 `00:00:12`。四個 pending wiki files 會將 candidate tree 由 8,316 增至 8,320 個 tracked files，payload 仍係 8,305 個。run 48498057879 核對嘅係加入 wiki files 之前嘅 tree，整合後需要再跑 manifest run。之後亦要完成 verifier workflow 自動記錄 timing 嘅更新。冇跑產品 test suite，亦冇 build 或啟動應用程式。
