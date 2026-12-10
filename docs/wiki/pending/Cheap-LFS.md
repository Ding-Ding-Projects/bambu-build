# Cheap LFS pointer and restoration guide

## What is stored

The current manifest lists 16 large files with a combined logical size of 9,892,313,091 bytes. The manifest records each path, original size, SHA-256 digest, release object names and any compressed sidecar. The current payload release is [bambu-build-20260723-1105-41718cda](https://github.com/Ding-Ding-Projects/bambu-build/releases/tag/bambu-build-20260723-1105-41718cda).

The payload release contains 38 assets totaling 11,432,992,976 bytes: 19 raw fallback assets and 19 compressed sidecars. Six new sidecars were produced by run [48495822665](https://github.com/Ding-Ding-Projects/bambu-build/actions/runs/48495822665). The run reported `6 compressed, 0 kept raw, 0 failed safely.`

| Source file | Compressed asset | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| `libslic3r_cgal.pdb` | `libslic3r_cgal.pdb.cheap-lfs-e1bcdaf14794.deflate` | 9,779,112 | `a894ed622dbe9615007e33b79c5857aa635a6d8f4108b52cec362833668cbfd6` |
| `ColorUtils.obj` | `ColorUtils.obj.cheap-lfs-cc800eb6f251.deflate` | 8,210,488 | `ac6ba9e4eedc08bb648499694f70542b2749e7123d6a3b87e16be97937df2e49` |
| `OpenVDBUtils.obj` | `OpenVDBUtils.obj.cheap-lfs-d80bfc74018a.deflate` | 8,597,637 | `8027b751c77f921a8e1938ffc55d9e7ded10eba7073bf6aa6c9dba8db89b9a3c` |
| `PlaceholderParser.obj` | `PlaceholderParser.obj.cheap-lfs-ea16839cde41.deflate` | 6,940,674 | `175cf9b239be57f421ddbbb9e4b10e1926b5df8bbf02403d95222c03a07139e3` |
| `CutSurface.obj` | `CutSurface.obj.cheap-lfs-a32a2bce4eb8.deflate` | 8,318,333 | `0f4f36ae622c1ee2fd8eb4b940140e7fab3ac4db5c61eef5be7018590c60fe47` |
| `mcut.lib` | `mcut.lib.cheap-lfs-d2fd7d6a424b.deflate` | 7,179,197 | `b92131c8aed9779de39f84239d1fafa9094368eff68031cd97dd74b6a2751970` |

## Restoration steps

1. Use the repository's compatible Cheap LFS client and allow it to read `.github/bambu-build-manifest.json`.
2. For each pointer, download the compressed sidecar when listed. If that object is unavailable or invalid, use its retained raw fallback asset.
3. Verify the downloaded object against the manifest's size and SHA-256 after decompression.
4. Place the verified bytes at the manifest path. Do not replace a file until its downloaded bytes pass verification.
5. Confirm that all 16 pointers have been materialized before building from the snapshot.

No standard Git LFS pointer storage is used. A plain Git clone does not restore these files by itself.

## Verification

Manifest run [48498057879](https://github.com/Ding-Ding-Projects/bambu-build/actions/runs/48498057879) validated 8,305 payload files, 16 pointers, and 38 bounded Release assets. It did not build or run the application.

## 粵語

目前 manifest 列出 16 個大檔，邏輯大小合共 9,892,313,091 bytes。manifest 記錄每個 path、原始大小、SHA-256、release object 名稱同壓縮 sidecar。payload release 係 [bambu-build-20260723-1105-41718cda](https://github.com/Ding-Ding-Projects/bambu-build/releases/tag/bambu-build-20260723-1105-41718cda)。

payload release 有 38 個 assets，總共 11,432,992,976 bytes，包括 19 個 raw fallback assets 同 19 個壓縮 sidecars。run [48495822665](https://github.com/Ding-Ding-Projects/bambu-build/actions/runs/48495822665) 新增六個 sidecars，摘要係 `6 compressed, 0 kept raw, 0 failed safely.`

使用兼容 Cheap LFS client 讀取 `.github/bambu-build-manifest.json`，逐件下載 sidecar 或 raw fallback，解壓後核對大小同 SHA-256，再放到 manifest 指定位置。未通過核對嘅檔案不可取代原檔。16 個 pointers 全部還原完成後先使用 build snapshot。

呢個流程冇使用 standard Git LFS pointer storage。一般 Git clone 唔會自行還原大型檔案。manifest run [48498057879](https://github.com/Ding-Ding-Projects/bambu-build/actions/runs/48498057879) 核對咗 8,305 個 payload files、16 個 pointers 同 38 個 bounded Release assets，但冇 build 或啟動應用程式。
