# UWNH Overhaul — Test63a and Studio Beta 6.0 Rev AK
Public beta release, 2 December 2026. Owner-approved Test63a; Rev AK retargeted to Test63a. No game ROM included.

## Downloads
- [Easy Offline Upgrader](../releases/UWNH_Test63a_Easy_Offline_Upgrader_ROM_FREE.zip)
- [Cumulative IPS](../releases/UWNH_Test63a_Cumulative_IPS_ROM_FREE.zip)
- [Overhaul Studio Beta 6.0 Rev AK](../releases/UWNH_Overhaul_Studio_Beta_6_0_Rev_AK_Test63a_ROM_FREE.zip)

## Installation
- Easy Upgrader: extract ZIP, open the HTML in Chrome or Edge, choose your own unmodified, unheadered US SNES ROM and click Verify and Create Test63a. Start a New Game in your emulator.
- IPS: extract ZIP and apply the cumulative IPS directly to the exact clean original, using an IPS patcher supporting RLE records, ordered overlapping records and 4 MiB expansion. Do not apply to Test62s or another modified ROM. Verify final SHA-256.
- Studio: extract ZIP and open the standalone HTML in Chrome or Edge. Use its verified clean-ROM upgrade or Choose Test63a with the exact approved 4 MiB image. Save separate projects. Existing Test62s projects require the previous editor; no automatic migration. Gameplay-test all customized exports.

## Verification
Clean US original: 2,097,152 bytes; SHA-256 `64bc4707f422661a66618088887e2363a5f896ea683c58984fffd96dd21ab5f0`.
Intermediate Test56q: SHA-256 `a8e72f2b9c8db2be7e6f5c10852cd0282cc13b0eea681cc450e398ebaa5aff9b`.
Test63a: 4,194,304 bytes; SHA-256 `ef40581807bfc3e67e02bbf83907ccb5c3011a225afbd776ba62c3e2bff4cbfc`.
Cumulative IPS: 403,753 bytes; SHA-256 `5c3505d34dca1c774515ec41d1f30a61a656e99624434a8e601f8a39b5f06801`.
The public editor HTML is the exact approved retargeted file; its embedded private ROM fields are empty. The upgrade stages match its locked hashes. The cumulative IPS is the ordered combination of these stages. Equivalence checked with three synthetic inputs, not a substitute for a verified clean-ROM end-to-end test.

## Changes since Rev AI / Test59e
- Café dismissal of eligible unassigned navigators with confirmation, protected story characters and active appointments; rehiring preserves training.
- Corrected minimap and starting charts (5×5 sectors centred on each protagonist's capital).
- Approved autosail improvements; Rev AK regenerates the navigation network when supported terrain or port edits change it. Retains prior editor safeguards. Routes may be indirect; extreme custom maps are not guaranteed.
- Test63a updates navigator names and attributes to the approved 2 December roster, including single-name display fixes. No changes to the previously approved autosail network.

## QA limits
Prior QA: all 120 navigator records, identical unedited export, stat edits, rejection of Test62s as current source, bridge replay, and custom Jepara regeneration passed. Owner approved Test63a names/stats/dialogue and previously tested Rev AK autosail and save/load. Clean original was not available for fresh end-to-end upgrade verification; native gameplay was not repeated for this packaging task. Refer to QA_Report.md in the studio package. Owner subsequently confirmed that New ROM creation/export produced Test63a correctly and the game works. The separate Easy Upgrader and IPS routes were not independently replayed in the packaging environment.

## Credits
Ken Chee / Realbrowncow; erich121 (manual fleet control and editor); Gilmok (UWNHRando and minimap fix). See THIRD_PARTY_NOTICES.txt. No commercial ROM included.