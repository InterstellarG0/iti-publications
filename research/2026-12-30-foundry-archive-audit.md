# December Foundry archive audit — December 30, 2026

This follow-up to the [continuity reconciliation](2026-12-30-continuity-reconciliation.md) records only file identity and structural validation for the available archives. The JPEGs, captions, previews and private Library links remain outside the public repository. No distribution, copyright clearance, editorial approval, current recipient access or amended publishing permission is implied.

## Results

- **38 distinct ZIP files passed**: 36 archives spanning all 18 batches RP-022–039 (one research and one lesson per batch), plus two alternate Dec 18 research revisions. Each ZIP opened, passed CRC checks, contained exactly seven distinct entries, and all entries decoded as 1080 × 1080 JPEGs. Baseline Dec 13 files were recovered from Library; both separately recorded Dec 13 v1.1 chat attachment filenames could not be materialized (content missing). Do not use originals as though they were the unavailable revised version.
- For Dec 18, use Levant v1.2 as the current research review revision, with original Dec 18 lesson; keep v1.0 and v1.1 as historical research versions. For Dec 15, the research v1.1 file was verified alongside the original lesson.
- Dec 13 lesson cover confirms **Be Fair Before You Judge**; Dec 16 lesson cover confirms **Understand Before You Disagree**. Both titles were read from archived JPEGs. Dec 13 original lesson disclaimer still has the historical /si suffix and footer order differs from the current standard; this is not a corrected edition. The separate Dec 16 caption/source text from earlier chat was not recoverable; do not reconstruct it as historical copy.
- Checks cover binary integrity/dimensions of available copies and distinct SHA-256 fingerprints, not all historical revisions, text bounds, claim accuracy, current editorial requirements, current live download links, or social receipt status. These files should not be retrospectively labeled approved or ready to reissue without review.

## Checked ZIP manifest

SHA-256 fingerprints identify the exact checked bytes and permit future comparison if a copy is recovered. No archive bytes or access links published.

| Archive filename | Bytes | SHA-256 |
|---|---:|---|
| ITI_2026-12-13_lesson.zip | 961627 | `421d5ed15c7e92bd77808a81f69f2d23c64431b7f54a9b17f182608581039092` |
| ITI_2026-12-13_research.zip | 917877 | `cf93e588b1c0cfc2466790747661de19696f925dfc9f1a906299fc0b7eade076` |
| ITI_2026-12-14_lesson.zip | 939808 | `516cf483d2e7a199fe41f923e6010849d4697a925d692cfc3daa3fc440ca316d` |
| ITI_2026-12-14_research.zip | 953269 | `bee0d0001741c93ed5e2175df800e0b58b5f8e0df0ebd29072f69af4a236dd63` |
| ITI_2026-12-15_lesson.zip | 763099 | `31f5705688b3ea78ccc10b9242f3b9d6e561b233a0c1c9a8112bf0001948395d` |
| ITI_2026-12-15_research_v1.1.zip | 849223 | `50bdf7a039bcfead2590b27a912e9fe1cfa33d2c9b41c5216cad11cb6a1ec6df` |
| ITI_Batch025_2026-12-16_lesson.zip | 880703 | `957f6dc5c9a2bdca1039456c98350e7c0d810708a4f80c8e63f916e15d2d6dcd` |
| ITI_Batch025_2026-12-16_research.zip | 889133 | `790b5cdd741caafd72cfabc687cc3b19c8d15957c33da4c894c67a1421c1e7a1` |
| ITI_Batch026_2026-12-17_lesson.zip | 1231139 | `fd2a95a871dd43c76089e8e742b3ec1a3a7cd293ba1ae0e9fccb05ae05b77d20` |
| ITI_Batch026_2026-12-17_research.zip | 1421298 | `c2550ab0e00777cb097cc134e99e7502133a04a77fee26663b7e9a8935e21bd1` |
| ITI_Batch027_2026-12-18_lesson.zip | 1295598 | `d1431d7860333c99a15afaa936ceddccb204a5b9d3e2e9e7aa68c8190fee6f9f` |
| ITI_Batch027_2026-12-18_Levant_v1.1_research.zip | 1437270 | `f3d4f5c0c99e0efadfeca8187726610a6214d4c7a307702df8df7bcfb6b08617` |
| ITI_Batch027_2026-12-18_Levant_v1.2_research.zip | 1461305 | `d90482a0ff423eb0b20122778f7d15b61d00e17159b16e4737688d8b9ce55d76` |
| ITI_Batch027_2026-12-18_research.zip | 1428782 | `c9641152be7a75f77fb30a4a258db823b4ce32174ccb87a427e3013ffdcb5330` |
| ITI_Batch028_2026-12-19_lesson.zip | 589904 | `1ec3aa01a4704d325bf98b6147cd5a6e17f8269fd21fb0a0a946da6feb087378` |
| ITI_Batch028_2026-12-19_research.zip | 684976 | `6a3bb0a8b5fe9a46108b9434fbd7a0513bfa4ecf9cde07b628685bc36dd21cd1` |
| ITI_Batch029_2026-12-20_lesson.zip | 874553 | `08d38dc7bb9580ef8fc940b33fa3b7ccf25f8ba939e30ecafc1a3e995db30335` |
| ITI_Batch029_2026-12-20_research.zip | 893055 | `f72e8131e07c915f80c157a672cf896d5939c128acbb208002ab6119615f46de` |
| ITI_Batch030_2026-12-21_lesson.zip | 1018584 | `e1ce96a4833215212b721841df29f7ebd7ea5d69fce4e944023841affda00d12` |
| ITI_Batch030_2026-12-21_research.zip | 1058472 | `ac1fb5e0d24206354d93fe1d1e7d9b37ba7b21088e8cc7f039df8cbf3455d90c` |
| ITI_Batch031_2026-12-22_lesson.zip | 1149970 | `6def19cc50da5a0ecfd716f2af676d46011b0f11ae03175efcacc8d65fb04afa` |
| ITI_Batch031_2026-12-22_research.zip | 1350890 | `ecac25b6e131c1f97a8141a82683654e05c9fd92f3cc91344171dfb06377590e` |
| ITI_Batch032_2026-12-23_lesson.zip | 1262290 | `af54a4374b6047c6cfedf7d67ff8784163782690981f983a0f9adf73000e103f` |
| ITI_Batch032_2026-12-23_research.zip | 1510281 | `d2865780c3edd2a8fbbe919ae76f70c8c0c971591f6b65a82f75bc787fd6e730` |
| ITI_Batch033_2026-12-24_lesson.zip | 1066668 | `fbed52755c054fde462d61e0393a115dc5b429388cf727745173d536e6ef17d5` |
| ITI_Batch033_2026-12-24_research.zip | 1262518 | `84bed9c638659f03eb61316a57d6dddd3391760b0dde720dccdf6be7df2cf4b3` |
| ITI_Batch034_2026-12-25_lesson.zip | 1193467 | `4889ec57ce4d0ac2b7d1b07dc8eb0df9c3fa14bf630a4f2a777c29b84e10c557` |
| ITI_Batch034_2026-12-25_research.zip | 1429918 | `5e8213a99f6be9fcca89f33bcec5d6fcd09a8c150f33f7099f9050d0895e1b5a` |
| ITI_Batch035_2026-12-26_lesson.zip | 1253014 | `7f8bd1e915c55802fce986849aa9d058ecd6ae933beb59b59adb6e358173420d` |
| ITI_Batch035_2026-12-26_research.zip | 1427716 | `2316412db1b366ac9fdc6c26fbd37c4b350057b2a69b7b0022de04b44e245644` |
| ITI_Batch036_2026-12-27_lesson.zip | 1186363 | `bf3a2d34e860e8949ee1aa46abac6a7e5b4eb68342ded2e30b8d51f164c02a66` |
| ITI_Batch036_2026-12-27_research.zip | 1242730 | `0cc9f26ccce651feae736ea323f243a478ec9bfb551b2527d38aac25c01018fd` |
| ITI_Batch037_2026-12-28_lesson.zip | 1166639 | `0e0cd8fa679fb9386709cd8381124a92408a36a76dee1eafb11964faabb67176` |
| ITI_Batch037_2026-12-28_research.zip | 1402678 | `9843249ff5b46a5c31d99ff731032420c586214e085617a21092feb960ed74df` |
| ITI_Batch038_2026-12-29_lesson.zip | 1188707 | `9e2f73cf0f3d95126971747c75b48854dcccc86a5effb5ba332fa8b0bfec00fb` |
| ITI_Batch038_2026-12-29_research.zip | 1367899 | `269ea23afa5cb108e38268186912b37e1d734b6edabe79ea45d1f0f32f4a2d92` |
| ITI_Batch039_2026-12-30_lesson.zip | 1196668 | `448f5009c9e7954813c56c2d6e387cd38b8d26534ed895069dc3135093605501` |
| ITI_Batch039_2026-12-30_research.zip | 1345417 | `89066fcca73975dab097bac1b0e8b60838450b7a717d3d978744cb76e4a12345` |

## Remaining evidence

For Dec 13, two unavailable revision attachments: `ITI_2026-12-13_v1.1_research.zip` and `ITI_2026-12-13_v1.1_lesson.zip`. For Dec 16, `ITI_Batch025_2026-12-16_captions_sources.txt` was recorded in earlier chat metadata but not recovered from current Library search or read. Restore or provide the exact originals if available; preserve version distinctions. Earlier batches 009–021 and their platform receipts remain outside the demonstrated ZIP scope.
