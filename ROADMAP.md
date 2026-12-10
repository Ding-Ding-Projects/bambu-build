# Roadmap

## Completed transfer work

- [x] Preserve the public source repository and keep the destination public.
- [x] Transfer the source history in measured stages below the 1.5 GB transfer limit.
- [x] Read back the four source tags and preserve their exact destination SHAs.
- [x] Preserve transfer-stage tags 01 through 04 with exact SHA readback.
- [x] Create the destination `main` and set it as the public repository's default branch.
- [x] Transfer the payload release assets and six additional raw fallback assets with exact size and SHA-256 readback.
- [x] Preserve the 16-pointer manifest for 9,892,313,091 logical bytes and the 8,305-file build payload inventory.
- [x] Transfer both remaining source manifest snapshot tags and normal releases.
- [x] Run Cheap LFS compression: six new sidecars, zero raw-retained outcomes, and zero failed outcomes.
- [x] Run post-compression manifest verification on `main` at `fb6dab7b58acef9ecd222a1722ae92e1307ec669`.
- [x] Record the completed verifier release's actual start, publication, and duration values.

## Remaining transfer work

- [ ] Publish the verifier timing change and 8,320-file manifest update, then read back the follow-up run with 8,305 payload files, 16 pointers, and 38 bounded release assets.
- [ ] Finish the README, handoff, transfer summary, and copy-ready continuation record with the follow-up workflow result.
- [ ] Preserve the prepared wiki pages in `docs/wiki/pending/`; publish them only after a first wiki page exists, then read back page content and navigation.
- [ ] Push the reviewed task update, integrate it into destination `main`, and verify the exact default-branch readback.
- [ ] Update issue #1 and the linked Project with the final verified commit, workflow links, release data, and remaining external limits.

## Verification limits

No project test suite was run. The current manifest verifier run confirms 8,305 payload files, 16 pointers, and 38 bounded Release assets; it does not prove build, runtime, or installer behavior.
