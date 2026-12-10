# Bambu build snapshot

This public repository preserves the Bambu build snapshot and its large-file restoration metadata. The source history is kept intact, while the current tree uses release-backed Cheap LFS pointers for large build outputs.

## Start here

- [Restore large files with Cheap LFS](Cheap-LFS.md)
- [Current transfer and verification status](Transfer-Status.md)
- [Project README](../../../README.md)
- [Detailed transfer summary](../../../TRANSFER_SUMMARY.md)
- [Cheap LFS feature guide](../../features/cheap-lfs/README.md)

## Clone and restore

1. Clone the repository using a compatible client.
2. Let the client read the tracked manifest and download each required object from the normal payload release.
3. Compressed sidecars may reduce network transfer size. Decompression happens on the local computer.
4. Wait until the client reports that large files are ready before using the build tree. A plain Git client leaves pointer text in place.

## Provenance

The source snapshot commit is `c93403ebbc275c455f0440bfeb75fa84f6599522`. Earlier history remains available and was not rewritten during transfer.

## 粵語

呢個公開 repository 保存 Bambu build snapshot 同大檔還原資料。來源歷史保持原樣，現行 tree 使用 release-backed Cheap LFS pointers 管理大型 build outputs。

閱讀：[大檔還原方法](Cheap-LFS.md) · [傳送及核實狀態](Transfer-Status.md) · [完整傳送摘要](../../../TRANSFER_SUMMARY.md)。

使用兼容工具 clone repository，再按 manifest 下載 payload release objects。壓縮 sidecars 可以減少網絡傳送量，但只會喺本機解壓。一般 Git client 會保留 pointer 文字，必須等工具顯示大型檔案準備好先使用 build tree。
