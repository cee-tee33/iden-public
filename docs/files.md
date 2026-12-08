# Collected files

An inventory of the source material this project works from: vendor software, firmware and update
packages, device images, configuration files, documentation, patents, and Motorola's open-source
releases. Each entry gives the file name, size in bytes, and MD5 hash, so anyone holding a copy of
the same file can confirm it's identical.

**Where these came from.** Some of these files are from my personal collection, much of it
gathered around 2017–2018. Others came from public sources: patent databases, published standards,
Motorola's open-source releases, manufacturer driver downloads, and iDEN community archives and
forums. Being listed here doesn't mean I created a file or was its original source, and all rights
remain with their respective owners.

**None of these files are distributed by this repository.** The list only identifies them.

- **Total:** 1,614 files, 7.3 GB; 1,518 distinct by MD5 (96 are duplicate copies).
- **Hashed:** December 2026.
- **Not listed:**
  - **Captures:** RF and IQ recordings, audio, and USB traffic recordings.
  - **The project's own output:** analysis results, logs, bench session records, carved fragments,
    and files derived from the material below.
  - **General-purpose tools:** a Ghidra install.
- Large extracted folders are collapsed. Click **Show all files** to expand them.
- MD5 is used for identification only, not as a security guarantee.

## Firmware, update packages, and device images

734 files, 2.0 GB. Location: `evidence/firmware`.

| File | Size | MD5 |
|---|---:|---|
| `AP_DB7.00.43_BP_DB6.00.27-LAB_ATHENS_FLASH_DUMP.7z` | 56,303,504 (53.7 MB) | `a82d22bf9b33b9e9fd6d52aa49b8d7b9` |
| `BLACKBERRY-8350iAMEA_PBr5.0.0_rel1706_PL3.2.0.34_A5.0.0.1051_Nextel_Communications_Inc.exe` | 97,214,576 (92.7 MB) | `10987d813639d5564aa281ba97352767` |
| `iDEN_i355_R4A.01.04_UU-R01.01.03.exe` | 34,434,808 (32.8 MB) | `f5c71bbd1bd90db0be2a618369e54b4e` |
| `iDEN_i365_i365IS_R01.00.04_UU.exe.crdownload` | 70,553,336 (67.3 MB) | `06c074fffcda76eabc8a86e7dbdf10e0` |
| `iDEN_i365_i365IS_R01.00.05_UU.exe` | 46,457,945 (44.3 MB) | `caf8bc2878592af5f7339e71dc94c205` |
| `iDEN_i9_Ferrari_R01.00.05_UU.exe` | 94,269,310 (89.9 MB) | `6beff24c5e9bda9095ac6966c389ab7f` |
| `iDEN_i9_Miollo_R01.00.05_UU.exe` | 134,800,620 (128.6 MB) | `a0e1fa88a5761d2335f02e5ac16c1d70` |
| `iDEN_i9_R01.00.05_UU.exe` | 242,481,042 (231.2 MB) | `c685380be68cf54c938d248487d1c186` |
| `iDEN_i9_R01.01.02_CAR_UU.exe` | 84,225,253 (80.3 MB) | `0a1622c35c7d7d823812e82bb62bb1fc` |
| `iDENi325ISUU_R1A0110_R040100.exe` | 45,117,386 (43.0 MB) | `d11310bb09e9b826cf1fd86d0b8118cc` |
| `iDENi930MR_UpgradeUtility.zip` | 48,707,348 (46.5 MB) | `85b72f0329f0fcef63d06e154e5c037c` |
| `iDENi930MRUpgradeUtility.7z` | 26,748,085 (25.5 MB) | `c66b44b69c69285f8ad85ab17d1956bf` |
| `Moto_ic902_Sprint_NAND_Dump_128MiB_ATHNS2_00.20.S3R_XS4SPR01ENC1NA09.00R.zip` | 66,103,698 (63.0 MB) | `7b95c43dff817a916986305098bf6828` |
| `P8_r29-2_racr_x_01.36.00r_boot_01.18_flex_00.1b_pri_ic502_efs_exclude.pcf` | 21,573,246 (20.6 MB) | `c927b2397c7e298b962852d6ac6277a8` |
| `Setup-i890-FDR-R01.00.02.exe` | 162,790,158 (155.2 MB) | `8b4b189023dcb478678bb6ede0bb40f3` |
| `Setup-i890-FDR-R01.01.00.exe` | 72,595,890 (69.2 MB) | `66fe396102b272278137750bc1d73ada` |
| `Setup-i890-UU-R01.00.02.exe` | 100,205,170 (95.6 MB) | `77c1873673bf8ea0adfc961a8a4717ab` |
| `Setup-i890-UU-R01.01.00.exe` | 70,899,648 (67.6 MB) | `65922b3b3f040a80b2d503562b7f2c8e` |
| `Setup_i576.msi` | 85,241,344 (81.3 MB) | `5416df741acafae68b3bf6f1201a4da7` |
| `UU_R01.02.00.exe` | 68,256,168 (65.1 MB) | `6b62db525dd860d438e0d11d698ec031` |

### `athens_out/` (10 files, 74.1 MB)

| File | Size | MD5 |
|---|---:|---|
| `BACKUP_CP.s19` | 3,145,764 (3.0 MB) | `cf6d94686740dd287918b417c27a8216` |
| `BP_IMAGE.s19` | 12,582,948 (12.0 MB) | `968e33b09714044bf2bcfe8b5aa1c9c6` |
| `bp_image.sqsh` | 4,194,304 (4.0 MB) | `249cad2de94bc81c0145827d46a6a1bc` |
| `CDT.s19` | 393,252 (384.0 KB) | `0f3a3c4e3c8458748ca69a04de8ae189` |
| `CODEPLUG.s19` | 3,145,764 (3.0 MB) | `14859121d89266ef493068ff4f73e36b` |
| `CSD.s19` | 393,252 (384.0 KB) | `05085eaad775345bc1e3a7d50e92105c` |
| `FLASHPACK.s19` | 25,165,860 (24.0 MB) | `89b2905b2f1312e03427123fb024352c` |
| `RESOURCES.s19` | 15,728,676 (15.0 MB) | `5d6cc5a693dbd387ef3f5d7aac77ac29` |
| `SHARED_NVM.s19` | 393,252 (384.0 KB) | `850d651ba271cc9c8916ac0fd8ebeee0` |
| `SYS_CONFIG.s19` | 12,582,948 (12.0 MB) | `07e19e1cb062b517e20730bfcc47fa69` |

### `BLACKBERRY-8350iAMEA_v5.0.0.1051_P3.2.0.34/` (632 files, 87.7 MB)

<details><summary>Show all files</summary>

| File | Size | MD5 |
|---|---:|---|
| `aim.alx` | 9,450 (9.2 KB) | `6a24ce16488815ec927d2c3d2d182541` |
| `BBD2_v50_360x480td.alx` | 36 (36 B) | `aef932bf1cc4e1deefe924f95fc4c6ee` |
| `BejeweledTwist.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `BISThickClient.alx` | 12,369 (12.1 KB) | `27159115e05f7849a03f5ae9815f1569` |
| `BlackBerry.alx` | 667,499 (651.9 KB) | `658d719b915f3b7c18ffcee7dece7ec4` |
| `BrickBreaker.alx` | 5,944 (5.8 KB) | `9e67ce11b46908cb364f38e62b5f4955` |
| `Browser.alx` | 10,619 (10.4 KB) | `6594b4c0823a42523dcfc7e9e6ad54de` |
| `CityID.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `CJK.alx` | 219,954 (214.8 KB) | `710f5970991c15165da1e2ecf319bd6b` |
| `DocumentsToGo47.alx` | 14,558 (14.2 KB) | `7c071359b9f459908e6528c142e2276f` |
| `Fetion_v50_480x360.alx` | 676 (676 B) | `b177ccf1965a1523ddcf742b8126fb14` |
| `GoogleTalk.alx` | 8,912 (8.7 KB) | `2a60ebc84d5eea0d077efc0e9b8d3b59` |
| `Help.alx` | 7,437 (7.3 KB) | `502109fe2e46e7ffaeaaa8255239aaa7` |
| `icq.alx` | 8,298 (8.1 KB) | `3aa6d2d108b9d9c0a02ce05602aa3fda` |
| `IDEN/rim0x84000F05.sfi` | 18,735,680 (17.9 MB) | `ebc6b66e7fc00cb1dffa58800a72bbca` |
| `Java/DocsToGoCommon47.cod` | 1,381,848 (1.3 MB) | `2eefa756402ca04fe11131680b27cc55` |
| `Java/DocsToGoCommon47Resource.cod` | 2,192 (2.1 KB) | `8fc17b95725411377033259638f516d3` |
| `Java/DocsToGoCommon47Resource__en.cod` | 16,936 (16.5 KB) | `100bdade34027444654b7aca8019260f` |
| `Java/DocsToGoCommon47Resource__en_GB.cod` | 16,536 (16.1 KB) | `6250fc62b4e6a55ab7ac16a5781af1b3` |
| `Java/DocsToGoCommon47Resource__es.cod` | 18,052 (17.6 KB) | `e8d705615d6bb3d6e4e3237489c8c9ce` |
| `Java/DocsToGoCommon47Resource__fr.cod` | 18,472 (18.0 KB) | `751e722c6410b25898ac60bff8d86525` |
| `Java/DocsToGoCommon47Resource__pt_BR.cod` | 17,516 (17.1 KB) | `a9528dde052cdd30fd1166744aa800f4` |
| `Java/DocsToGoCommon47Resource__pt_PT.cod` | 17,880 (17.5 KB) | `2f4cdcd2b4267811df64308ccd811581` |
| `Java/Fetion_v50_480x360.cod` | 442,522 (432.2 KB) | `b6b00a1b902af6465ff5a38754564c98` |
| `Java/Klondike_v42_320x240.cod` | 121,254 (118.4 KB) | `ca1825aba48b920e859a1c5a34e16847` |
| `Java/MobileStock_v50_480x360.cod` | 211,928 (207.0 KB) | `a12b1620ec36fd183a68ee8d7c19ca4c` |
| `Java/Music_v50_480x360.cod` | 775,306 (757.1 KB) | `c382b371866ea087dbf5774f9a7ed932` |
| `Java/net_rim_amms.cod` | 11,164 (10.9 KB) | `63cc7ff9d0df78895e6a480ba3a74aa3` |
| `Java/net_rim_api_wlan_hotspot.cod` | 5,908 (5.8 KB) | `8b01504edb6cfe0e23f2ade08d98e309` |
| `Java/net_rim_app_manager.cod` | 2,152 (2.1 KB) | `8099c2c9338d5802e3441fd90565cb54` |
| `Java/net_rim_app_manager_console.cod` | 10,616 (10.4 KB) | `9ef2352fcfdf242d5f10e2a48771ba3f` |
| `Java/net_rim_apps_internal_browser_smil.cod` | 7,780 (7.6 KB) | `75a2d0d4b21b542e06c9c1e2836bceb0` |
| `Java/net_rim_bb_activation.cod` | 88,846 (86.8 KB) | `f7866cfcd886fa58f8a317605251a8d0` |
| `Java/net_rim_bb_addressbook.cod` | 36,912 (36.0 KB) | `6e70f3ef62ca746fd2922120b60e2227` |
| `Java/net_rim_bb_addressbook_app.cod` | 203,186 (198.4 KB) | `d59bf6f958f96a5f1404bbae91141e97` |
| `Java/net_rim_bb_addressbook_gal.cod` | 32,304 (31.5 KB) | `2d113c8f2a3213cc339c933d710af113` |
| `Java/net_rim_bb_addressbook_groupaddress.cod` | 23,792 (23.2 KB) | `21488221847540cf07f34b6868282f0d` |
| `Java/net_rim_bb_addressbook_idensimapp.cod` | 73,802 (72.1 KB) | `2b016f9b8ccacb218dde494f0cab5c10` |
| `Java/net_rim_bb_addressbook_models.cod` | 26,676 (26.1 KB) | `f377601a4a63a80a3d5ecfd49d0ebcdf` |
| `Java/net_rim_bb_addressbook_sdgc.cod` | 21,272 (20.8 KB) | `07f58d54ab8d680ab9efcd03b568890b` |
| `Java/net_rim_bb_addressbook_vcard.cod` | 13,976 (13.6 KB) | `f20cbc8f3e55482575829840ff94c050` |
| `Java/net_rim_bb_app_center.cod` | 78,570 (76.7 KB) | `c757ea687c43594a0e3b39178b4ad99b` |
| `Java/net_rim_bb_application_permissions_proxy.cod` | 4,184 (4.1 KB) | `3bc42e294a9a6a9b4c6379fc7b165b4a` |
| `Java/net_rim_bb_application_updater.cod` | 92,126 (90.0 KB) | `b86753aae2a3b5341fab6caf5749b01d` |
| `Java/net_rim_bb_applicationdelivery.cod` | 12,716 (12.4 KB) | `b7c4b0d04423afbcbf3c8777cacbd578` |
| `Java/net_rim_bb_appremoval.cod` | 3,952 (3.9 KB) | `28f2f6a18a047a12d48ba0852ca396fc` |
| `Java/net_rim_bb_appremoval_app.cod` | 8,712 (8.5 KB) | `3652993791685535ed97b309aac63223` |
| `Java/net_rim_bb_apps_framework.cod` | 364,684 (356.1 KB) | `c889a3af410154db4f89e18cad20711c` |
| `Java/net_rim_bb_appworld.cod` | 706,326 (689.8 KB) | `ca7ccd6820dea05cb01ca735f49e52b5` |
| `Java/net_rim_bb_appworld_resource_en.cod` | 40,868 (39.9 KB) | `090aee05ae8efe94f001b3d84349274a` |
| `Java/net_rim_bb_appworld_resource_es.cod` | 47,072 (46.0 KB) | `759d6863bda3860abbccf832516d9bf3` |
| `Java/net_rim_bb_appworld_resource_fr.cod` | 47,600 (46.5 KB) | `baf048b4761ba350e357519a7d44c219` |
| `Java/net_rim_bb_appworld_resource_pt_BR.cod` | 88,486 (86.4 KB) | `30b8b2b68915ec7c86ba262a55976051` |
| `Java/net_rim_bb_attachment.cod` | 5,392 (5.3 KB) | `a1e6ccdee6e2037ffd9cd979408f2b48` |
| `Java/net_rim_bb_autotz.cod` | 8,848 (8.6 KB) | `fd28feb1fb568f9a43880503c703a9ec` |
| `Java/net_rim_bb_banner.cod` | 3,696 (3.6 KB) | `f3539edbcc4c04fcaeb9e6b47a4d2eb9` |
| `Java/net_rim_bb_browser.cod` | 2,328 (2.3 KB) | `adb7e5d753885a79983d61ca0fc11058` |
| `Java/net_rim_bb_browser_cookiejar.cod` | 8,328 (8.1 KB) | `79abb8b4347d57c4c2b847ec34929424` |
| `Java/net_rim_bb_browser_daemon.cod` | 86,946 (84.9 KB) | `1daa28e364e3f73259220da180a38ba6` |
| `Java/net_rim_bb_browser_field2_api.cod` | 32,696 (31.9 KB) | `fe3b45478114f2d7e2d2e14662c6b63f` |
| `Java/net_rim_bb_browser_field_api.cod` | 11,400 (11.1 KB) | `730b914697c79554709a4fa7a8256080` |
| `Java/net_rim_bb_browser_gears.cod` | 97,874 (95.6 KB) | `4c33e553562496f3d56bcb5e923e213e` |
| `Java/net_rim_bb_browser_lib.cod` | 536,166 (523.6 KB) | `d7d64cd65c0ffc8c05a5d4dd3c335e93` |
| `Java/net_rim_bb_browser_mango.cod` | 1,056,670 (1.0 MB) | `dcf230cece0c31946e9a436c0b5a4bc7` |
| `Java/net_rim_bb_browser_mango_wrapper.cod` | 49,032 (47.9 KB) | `c9861e38221aee580a50ded039bff309` |
| `Java/net_rim_bb_browser_ninjainterface.cod` | 4,608 (4.5 KB) | `4f7ab74e3dd27e228dbcc24bbb7b8062` |
| `Java/net_rim_bb_browser_plugin_docview.cod` | 13,392 (13.1 KB) | `0830f39053946c1b0458ecfac559234f` |
| `Java/net_rim_bb_browser_plugin_security.cod` | 6,604 (6.4 KB) | `2b011b9fc8a92db31800fce4faaa7ea8` |
| `Java/net_rim_bb_browser_push.cod` | 34,764 (33.9 KB) | `e2bc7a579215a732cfea4b8009a3e3c4` |
| `Java/net_rim_bb_browser_rendering_lib.cod` | 633,518 (618.7 KB) | `dd478ed706f9f137ab26633090a1aabb` |
| `Java/net_rim_bb_browser_script_ext.cod` | 13,048 (12.7 KB) | `1e4d5381569a3260263f22789cc8d19a` |
| `Java/net_rim_bb_browser_wap_provisioning.cod` | 9,980 (9.7 KB) | `61d2274a774bd08451b9be1a01c05aee` |
| `Java/net_rim_bb_calendar_app.cod` | 168,172 (164.2 KB) | `47e070393b270aedb418fe04a2fb2ec8` |
| `Java/net_rim_bb_calendar_lib.cod` | 146,232 (142.8 KB) | `c9910f51c063e4d8ad659135d99883e2` |
| `Java/net_rim_bb_calendar_ota.cod` | 42,236 (41.2 KB) | `ddc61c439e4b27d90b47079e6c900f47` |
| `Java/net_rim_bb_call_control.cod` | 1,824 (1.8 KB) | `a65fddd708a36b83af115746724bbe69` |
| `Java/net_rim_bb_camera.cod` | 180,348 (176.1 KB) | `5c5e9a7fffd5999e80cd6d74549ceeb7` |
| `Java/net_rim_bb_caprofilesmanager.cod` | 48,152 (47.0 KB) | `78b3086f798c2ad2feb477bfcc294b71` |
| `Java/net_rim_bb_captiveportaldetector.cod` | 14,136 (13.8 KB) | `bcf0f9e8aea61819b057fdc9c1ba3dba` |
| `Java/net_rim_bb_clock.cod` | 3,896 (3.8 KB) | `ebad7393ddfce6dc29f8e96a5dced920` |
| `Java/net_rim_bb_clock_faces.cod` | 171,746 (167.7 KB) | `fea7d6bfcf11fb1c25fdd9582f4434cf` |
| `Java/net_rim_bb_clock_lib.cod` | 226,734 (221.4 KB) | `87c2041243ce2f0cf6ae259866d95fe2` |
| `Java/net_rim_bb_crypto_api.cod` | 7,604 (7.4 KB) | `c3bcd9ef8ef6793ff3f74f1399f899a0` |
| `Java/net_rim_bb_crypto_resource.cod` | 2,180 (2.1 KB) | `83fb93aeb52a8500bbfbe50c1ddab6a0` |
| `Java/net_rim_bb_crypto_resource__en.cod` | 6,804 (6.6 KB) | `bed3cee42a56b930631119d87b339d31` |
| `Java/net_rim_bb_crypto_resource__es.cod` | 7,120 (7.0 KB) | `b404341557488c49e6492ee1bdc01d6a` |
| `Java/net_rim_bb_crypto_resource__fr.cod` | 7,300 (7.1 KB) | `f9369df697ee061dc1c3e517987d410a` |
| `Java/net_rim_bb_crypto_resource__pt.cod` | 7,052 (6.9 KB) | `6663d57dac6f6e96cfa25938ad121f4f` |
| `Java/net_rim_bb_crypto_resource__pt_BR.cod` | 7,048 (6.9 KB) | `c8e4dc9231e648c29bd84cccd9538a7f` |
| `Java/net_rim_bb_device_selftest.cod` | 232,378 (226.9 KB) | `04a095235d0fea4f38c8cf0ccec896c8` |
| `Java/net_rim_bb_diagnostic.cod` | 44,684 (43.6 KB) | `eaef4e64ae1834b934073997990463e2` |
| `Java/net_rim_bb_diagnostic_resource__en.cod` | 5,004 (4.9 KB) | `0ec72d5ee8c46a00910b664fa31f8a66` |
| `Java/net_rim_bb_diagnostic_resource__es.cod` | 4,724 (4.6 KB) | `71c02e31e129d39a5ae95d89ba031147` |
| `Java/net_rim_bb_diagnostic_resource__fr.cod` | 4,792 (4.7 KB) | `c4f58201bf4761aeb3c333fd99657378` |
| `Java/net_rim_bb_diagnostic_resource__pt.cod` | 4,740 (4.6 KB) | `17ed19cc871004895c0363608302cb92` |
| `Java/net_rim_bb_diagnostic_resource__pt_BR.cod` | 4,720 (4.6 KB) | `7773c90611d2e157dfa0944a06ef8cbf` |
| `Java/net_rim_bb_diagnostic_subsystem.cod` | 9,712 (9.5 KB) | `f4bc544e067b17d4b9bbd4a9884ada08` |
| `Java/net_rim_bb_diagnostics_ui.cod` | 20,000 (19.5 KB) | `59bec7758c36fa174da310c0f63307c6` |
| `Java/net_rim_bb_dnslookup_app.cod` | 10,652 (10.4 KB) | `ff5bf49443200a13a27fd982b01512b3` |
| `Java/net_rim_bb_docview.cod` | 548,310 (535.5 KB) | `d846e2f3662bcf348ddbf3ca743a7fe0` |
| `Java/net_rim_bb_docviewimage.cod` | 16,320 (15.9 KB) | `8a3fe07676dd27e4cc26704b5f02a790` |
| `Java/net_rim_bb_drm_agent.cod` | 24,668 (24.1 KB) | `56b541061e87cca0ce56ac8e02f2666a` |
| `Java/net_rim_bb_elt.cod` | 16,336 (16.0 KB) | `d437cfa8b1b059aa7f4d276a8ae8c535` |
| `Java/net_rim_bb_elt_resource__en.cod` | 2,192 (2.1 KB) | `b5c62e35d6c34397a5c0952bbe094ec9` |
| `Java/net_rim_bb_elt_resource__es.cod` | 2,200 (2.1 KB) | `861df689752d46e286d2c349cbcb5a8e` |
| `Java/net_rim_bb_elt_resource__fr.cod` | 2,216 (2.2 KB) | `2a7df43afdacc42c6897fbd44500c38f` |
| `Java/net_rim_bb_elt_resource__pt.cod` | 2,196 (2.1 KB) | `b19d22987562d72898f0a20298d5d0a8` |
| `Java/net_rim_bb_elt_resource__pt_BR.cod` | 2,212 (2.2 KB) | `841e05445743aea1eb5109cd96e8be75` |
| `Java/net_rim_bb_email.cod` | 552,434 (539.5 KB) | `874d280eb488b346a0a72e3b60f72fd0` |
| `Java/net_rim_bb_email_compression.cod` | 15,888 (15.5 KB) | `271f02ea447fc3fa91d46b5b47eb5d74` |
| `Java/net_rim_bb_enterpriseconfig.cod` | 5,472 (5.3 KB) | `5c16b6919d4cea965bffdb2b0d199434` |
| `Java/net_rim_bb_file_explorer.cod` | 377,962 (369.1 KB) | `8fe5d341fda2310721c5192f7b97a1b5` |
| `Java/net_rim_bb_fileindexservice.cod` | 70,436 (68.8 KB) | `2d49afa5f91631934f6ff139fd679149` |
| `Java/net_rim_bb_framework_api.cod` | 313,002 (305.7 KB) | `c97122f8cbd087125fec0e3710a7e62f` |
| `Java/net_rim_bb_free_busy_lib.cod` | 51,536 (50.3 KB) | `70e309f6a943a486d9bda5a8d5f14373` |
| `Java/net_rim_bb_fumoPokeLib.cod` | 2,052 (2.0 KB) | `b050ab6f8fe9bdb33ac414deb7038be5` |
| `Java/net_rim_bb_games_app.cod` | 55,024 (53.7 KB) | `a44ebe247129044b4d0b8761c8c890b2` |
| `Java/net_rim_bb_gas.cod` | 73,362 (71.6 KB) | `8f726b4305c6b7e8a52015fbc23ab029` |
| `Java/net_rim_bb_globalsearch_app.cod` | 21,460 (21.0 KB) | `5a6c8f1fc1709cee7552d439e3f50f4f` |
| `Java/net_rim_bb_gmail.cod` | 572,454 (559.0 KB) | `02b5f852e277e12481cc300539b54fa9` |
| `Java/net_rim_bb_gmail_help_en.cod` | 14,160 (13.8 KB) | `0f700d68ea781c6bae650ba6a4069ff7` |
| `Java/net_rim_bb_gmail_help_es.cod` | 14,620 (14.3 KB) | `e39410ea0bf3183f90e27218a8d4e650` |
| `Java/net_rim_bb_gmail_help_fr.cod` | 15,092 (14.7 KB) | `638e7bc050661fdd06031f8240aaeb2e` |
| `Java/net_rim_bb_gmail_help_pt.cod` | 14,524 (14.2 KB) | `7400fb0ea5bb473b0bd4001ea2e0319a` |
| `Java/net_rim_bb_gmail_help_pt_BR.cod` | 14,696 (14.4 KB) | `595a9a1c529a2cfac9f2d628ae6f9355` |
| `Java/net_rim_bb_gmail_resource__en.cod` | 7,032 (6.9 KB) | `8de274c9eaec4e30b08c7a623f52eb25` |
| `Java/net_rim_bb_gmail_resource__es.cod` | 7,860 (7.7 KB) | `faf234012f8fdb3818cd638e82d38af0` |
| `Java/net_rim_bb_gmail_resource__fr.cod` | 7,992 (7.8 KB) | `cadc12b6c6023879b9267ed5f82e9e7d` |
| `Java/net_rim_bb_gmail_resource__pt.cod` | 7,532 (7.4 KB) | `7ed6ec64f030c36a6d59728ec5d982fd` |
| `Java/net_rim_bb_gmail_resource__pt_BR.cod` | 7,388 (7.2 KB) | `db5b5d7cb886409864b430fac7ac2d9a` |
| `Java/net_rim_bb_help.cod` | 29,412 (28.7 KB) | `f8b21e14d5327b5149007e438596e7fe` |
| `Java/net_rim_bb_help_8350_series__en.cod` | 282,516 (275.9 KB) | `156cc3b82be63e94bc64c72308cb8ced` |
| `Java/net_rim_bb_help_8350_series__es.cod` | 290,328 (283.5 KB) | `1138844c6ed8c51575c6c4567fa0ef68` |
| `Java/net_rim_bb_help_8350_series__fr.cod` | 293,364 (286.5 KB) | `36a1aefa50c26b2978a1814b6f48dfdc` |
| `Java/net_rim_bb_help_8350_series__pt_BR.cod` | 291,342 (284.5 KB) | `17a35055596f3537c40c77821c29db20` |
| `Java/net_rim_bb_implus_app.cod` | 28,344 (27.7 KB) | `474695df41e669bd193e0953494ca4a9` |
| `Java/net_rim_bb_lbs.cod` | 19,840 (19.4 KB) | `9350f00d58d6e13bf77e1c00e3026433` |
| `Java/net_rim_bb_lbs_api.cod` | 57,476 (56.1 KB) | `981b0305e384bd9c4fc09a56caf310a7` |
| `Java/net_rim_bb_lbs_api_2.cod` | 10,800 (10.5 KB) | `a02692df40181e842fcd830140c4e76f` |
| `Java/net_rim_bb_lbs_api_3.cod` | 23,632 (23.1 KB) | `569b469f8d3bca3fc29a7e31fd50e9b2` |
| `Java/net_rim_bb_lbs_api_3_resources__en.cod` | 2,456 (2.4 KB) | `1e53b38e881d2508e98a8cda1012da53` |
| `Java/net_rim_bb_lbs_api_3_resources__en_GB.cod` | 2,348 (2.3 KB) | `665e8323c432488c51e7dc50527ce148` |
| `Java/net_rim_bb_lbs_api_3_resources__es.cod` | 2,360 (2.3 KB) | `4e33b2665f9cc04b7b9a3afb3f8821d1` |
| `Java/net_rim_bb_lbs_api_3_resources__fr.cod` | 2,388 (2.3 KB) | `9a99b83340140697bfd959bf613a9a91` |
| `Java/net_rim_bb_lbs_api_3_resources__pt.cod` | 2,356 (2.3 KB) | `071a12248c4144c4a43b3bd2c6cedfa7` |
| `Java/net_rim_bb_lbs_api_3_resources__pt_BR.cod` | 2,376 (2.3 KB) | `24bc5acafd10e8b1cc414072bd786196` |
| `Java/net_rim_bb_lbs_lib.cod` | 732,306 (715.1 KB) | `67b70707a5feb2ccc3e28fa8db5f04bd` |
| `Java/net_rim_bb_lbs_resource__en.cod` | 12,728 (12.4 KB) | `a9bfd278020b3c2ec6f1d4a21521b706` |
| `Java/net_rim_bb_lbs_resource__en_GB.cod` | 11,912 (11.6 KB) | `48cee58070bcdeb7c429e095c4b2e3b9` |
| `Java/net_rim_bb_lbs_resource__es.cod` | 13,524 (13.2 KB) | `7a6600bf08a3b64c5a11d1beea5173ce` |
| `Java/net_rim_bb_lbs_resource__fr.cod` | 13,676 (13.4 KB) | `b7b157a98c97abee29cb7308656fa542` |
| `Java/net_rim_bb_lbs_resource__pt.cod` | 13,444 (13.1 KB) | `9929027a3ddb28e9add974e56b3e34c4` |
| `Java/net_rim_bb_lbs_resource__pt_BR.cod` | 13,252 (12.9 KB) | `4e2e3cf7cf432c590841b720c3b35860` |
| `Java/net_rim_bb_ldap_browser.cod` | 22,360 (21.8 KB) | `b9df86ccacbae855bcc81dd3e5188b1a` |
| `Java/net_rim_bb_ldap_browser_pgp.cod` | 10,000 (9.8 KB) | `2ae90a455366801cf6936ed1ac73f78b` |
| `Java/net_rim_bb_ldap_browser_x509.cod` | 12,652 (12.4 KB) | `4eee4562489e5f1da49f65e72ef8a7f3` |
| `Java/net_rim_bb_ldap_resource.cod` | 1,816 (1.8 KB) | `77a18bfee2e23cc22d52d7dff9a886fa` |
| `Java/net_rim_bb_ldap_resource__en.cod` | 3,312 (3.2 KB) | `0b7f45bc9a947744a16f3457930e017e` |
| `Java/net_rim_bb_ldap_resource__es.cod` | 3,364 (3.3 KB) | `14a7ac4fbf180497cc76171d897859c0` |
| `Java/net_rim_bb_ldap_resource__fr.cod` | 3,432 (3.4 KB) | `824fa66945a92cf8dc27e86ecf906414` |
| `Java/net_rim_bb_ldap_resource__pt.cod` | 3,300 (3.2 KB) | `03e7ca36cc88cd6b972fc21b1d4a608c` |
| `Java/net_rim_bb_ldap_resource__pt_BR.cod` | 3,368 (3.3 KB) | `683f476de8770d29642dec8d3eef944e` |
| `Java/net_rim_bb_localeremoval.cod` | 9,020 (8.8 KB) | `e0c62f68dbed893a9f4e93c46d240925` |
| `Java/net_rim_bb_manage_connections.cod` | 26,244 (25.6 KB) | `f0f4b54394c5fb951d4adc06defb8c3c` |
| `Java/net_rim_bb_mc_app.cod` | 12,248 (12.0 KB) | `5c76768bfcbfbd9562ca6a06a383a79f` |
| `Java/net_rim_bb_media_plugin.cod` | 147,790 (144.3 KB) | `0639ebe5866caf968a09da28243564b1` |
| `Java/net_rim_bb_mediaapp_launcher_app.cod` | 3,892 (3.8 KB) | `88a28da2b0fe164c6c3dff7c7becb3f4` |
| `Java/net_rim_bb_mediacontenthandler.cod` | 9,244 (9.0 KB) | `e59adb6a77cd9dfd0ee6e020189334d7` |
| `Java/net_rim_bb_medialibrary.cod` | 175,980 (171.9 KB) | `c13927427465088e54292a79975f65e7` |
| `Java/net_rim_bb_medialibraryplayer.cod` | 10,404 (10.2 KB) | `a9b0ccbb091dc28803071aad96649f37` |
| `Java/net_rim_bb_medialoader_8350.cod` | 381,350 (372.4 KB) | `a8b80f4fc2e4fe59c5295fb6e8cf57e5` |
| `Java/net_rim_bb_medialoader_accessibility.cod` | 336,174 (328.3 KB) | `42ba1d3673e1af3cba5a11ad3635f059` |
| `Java/net_rim_bb_medialoader_backgrounds_8350_320x240_b.cod` | 784,742 (766.3 KB) | `9480b60eac06cc36a935f38da02bcf57` |
| `Java/net_rim_bb_medialoader_ringtones_8350.cod` | 1,735,670 (1.7 MB) | `21a2cf93513360693782ceb94f7f5c02` |
| `Java/net_rim_bb_mediarecorder.cod` | 116,598 (113.9 KB) | `ccd5b26cd681bad2134dc825e7e9cde8` |
| `Java/net_rim_bb_memo_app.cod` | 26,304 (25.7 KB) | `9eadcbead7ef15baf962fb58a0e2e6f2` |
| `Java/net_rim_bb_messagesearch_lib.cod` | 129,870 (126.8 KB) | `f9a1851c921d479c36ad33ead407cfcf` |
| `Java/net_rim_bb_messaging.cod` | 138,902 (135.6 KB) | `440ff5a438bd0d3a96af34120ce1dde4` |
| `Java/net_rim_bb_messaging_app.cod` | 26,900 (26.3 KB) | `9ecd4f8e927f0c96752294e2e744fc51` |
| `Java/net_rim_bb_mms.cod` | 242,738 (237.0 KB) | `b1cb64bf68276ee8c67d9f1aa4890d65` |
| `Java/net_rim_bb_models.cod` | 43,288 (42.3 KB) | `579a18367d2ca9cc7cf9c5a4efb4baad` |
| `Java/net_rim_bb_oldcodcleanup.cod` | 5,700 (5.6 KB) | `6b96d5bbefde804e5886a67fedf852f7` |
| `Java/net_rim_bb_options.cod` | 11,656 (11.4 KB) | `9dc283d022f27f43aa6c9192abd77783` |
| `Java/net_rim_bb_options_app.cod` | 362,494 (354.0 KB) | `e74438166d1fb303a9350c4a8f3c9b29` |
| `Java/net_rim_bb_options_chinese.cod` | 22,704 (22.2 KB) | `08ab34f8d832385cb2e5a9c75cab07c2` |
| `Java/net_rim_bb_options_customwordlistscreen.cod` | 22,644 (22.1 KB) | `cf9099c312b48f77e07b6cbe04c3b685` |
| `Java/net_rim_bb_options_fastEuropean.cod` | 24,840 (24.3 KB) | `8390f16656a05f2a5730b5fa7ccf81a3` |
| `Java/net_rim_bb_options_SpellcheckableOptions.cod` | 3,184 (3.1 KB) | `f4e80400d9a1b2b9238bc0fb767cd92b` |
| `Java/net_rim_bb_otasl_app.cod` | 26,900 (26.3 KB) | `8e6492cd58b078c786192a9050abf93b` |
| `Java/net_rim_bb_otasl_channel.cod` | 15,464 (15.1 KB) | `bacd6560e887ca8b5d4a1e44aa9e6281` |
| `Java/net_rim_bb_otaupgrade.cod` | 265,802 (259.6 KB) | `54dec4cb5fa72d35019af8515c9ec9ea` |
| `Java/net_rim_bb_password_wizard.cod` | 4,660 (4.6 KB) | `a5e4dde6fc2ef677f026262c2047a423` |
| `Java/net_rim_bb_passwordkeeper.cod` | 33,020 (32.2 KB) | `040a426bf0d76cb5ef4267c36085e9ce` |
| `Java/net_rim_bb_passwordkeeper_resource.cod` | 1,864 (1.8 KB) | `21d863971b1758d8e902fa8d50c4ac3b` |
| `Java/net_rim_bb_passwordkeeper_resource__en.cod` | 2,944 (2.9 KB) | `73ef43c4669403d80b87de75140e0b59` |
| `Java/net_rim_bb_passwordkeeper_resource__es.cod` | 3,060 (3.0 KB) | `8c2472fa2160b575f58fc01d414e0bc2` |
| `Java/net_rim_bb_passwordkeeper_resource__fr.cod` | 3,068 (3.0 KB) | `1ad0803e75a24658e49fd23acc567ca1` |
| `Java/net_rim_bb_passwordkeeper_resource__pt.cod` | 3,036 (3.0 KB) | `34edc190b930e9177f44c631ffad1016` |
| `Java/net_rim_bb_passwordkeeper_resource__pt_BR.cod` | 3,036 (3.0 KB) | `62502561ba7fc5cae2236ca6410dc5ec` |
| `Java/net_rim_bb_pgp_lib.cod` | 83,378 (81.4 KB) | `9f0cb03694e28319a567370a9711a3ce` |
| `Java/net_rim_bb_phone_api.cod` | 339,294 (331.3 KB) | `75b3d81476c90b257491b0bb978d0902` |
| `Java/net_rim_bb_phone_app.cod` | 209,458 (204.5 KB) | `f1e2a47a1f2647653215f7acd9b9a3d5` |
| `Java/net_rim_bb_phone_auto_redialer.cod` | 13,108 (12.8 KB) | `bcfd384cfecfe1cf619cd076704dd4a7` |
| `Java/net_rim_bb_phone_dc.cod` | 60,156 (58.7 KB) | `cd5c240063ec6300ac513beb03fe2555` |
| `Java/net_rim_bb_phone_dc_resources.cod` | 128,428 (125.4 KB) | `ac0363be444fe885c2e344a22b676678` |
| `Java/net_rim_bb_phone_model.cod` | 79,964 (78.1 KB) | `052545970f66cb273d6639f08dd63ee2` |
| `Java/net_rim_bb_phone_resource.cod` | 106,542 (104.0 KB) | `49fc9775d7ef063428867b57ba946163` |
| `Java/net_rim_bb_ping_app.cod` | 16,676 (16.3 KB) | `acefa734fa64884adeac0e439027511d` |
| `Java/net_rim_bb_preloaded_media_crawler.cod` | 4,888 (4.8 KB) | `b8e516ed78c84ac1f366873511442e21` |
| `Java/net_rim_bb_profiles_alertengine_app.cod` | 3,528 (3.4 KB) | `91dae30801ba0e89d4ab3aa9d2ba26cf` |
| `Java/net_rim_bb_profiles_app.cod` | 6,400 (6.2 KB) | `815588718db64c40fb66e63f15499717` |
| `Java/net_rim_bb_profiles_app_new.cod` | 78,630 (76.8 KB) | `f71df40815b9154044bcce553dd16aa2` |
| `Java/net_rim_bb_profiles_lib.cod` | 51,860 (50.6 KB) | `0c3a01c7ec0e36fc90fc4997ec160d63` |
| `Java/net_rim_bb_profiles_tunes.cod` | 17,080 (16.7 KB) | `b173dd698c96441dc6bc0d6dc88abd14` |
| `Java/net_rim_bb_ptx_app_library.cod` | 19,684 (19.2 KB) | `b93af7eed9182c9a8772cb8fbb8989ad` |
| `Java/net_rim_bb_ptx_daemon.cod` | 5,724 (5.6 KB) | `12580875497a9cc9d52a6800320b00eb` |
| `Java/net_rim_bb_ptx_ptc.cod` | 10,540 (10.3 KB) | `39e11f0a12cb74e95f8e7790358bbf52` |
| `Java/net_rim_bb_ptx_ptsmi.cod` | 9,392 (9.2 KB) | `1fad4b66f913ffd5b8ac92c74c26fce8` |
| `Java/net_rim_bb_qm_aim.cod` | 620,282 (605.7 KB) | `16f1a5e335067cf8bb8b40f0831569ba` |
| `Java/net_rim_bb_qm_aim_resource_en.cod` | 38,928 (38.0 KB) | `6e4016b7c4527f1083561ab5da821562` |
| `Java/net_rim_bb_qm_aim_resource_en_GB.cod` | 39,040 (38.1 KB) | `870b3776a50ac852c32a60d49ba37b3b` |
| `Java/net_rim_bb_qm_aim_resource_es.cod` | 42,736 (41.7 KB) | `2f8fe79a7220da5be990d16eae0f2f5e` |
| `Java/net_rim_bb_qm_aim_resource_fr.cod` | 43,652 (42.6 KB) | `987770e88770445e1a839347b980b66a` |
| `Java/net_rim_bb_qm_aim_resource_pt.cod` | 42,808 (41.8 KB) | `53a4b5ff48967d21c81262fab42e21f5` |
| `Java/net_rim_bb_qm_aim_resource_pt_BR.cod` | 42,100 (41.1 KB) | `ae38c1987f58c35dc90dda5c68306783` |
| `Java/net_rim_bb_qm_api.cod` | 10,312 (10.1 KB) | `cef421090c6c1c71d1086da06c961e2a` |
| `Java/net_rim_bb_qm_google.cod` | 646,330 (631.2 KB) | `e7e9a2ca014a354bbc62396a8d4e0951` |
| `Java/net_rim_bb_qm_google_resource_en.cod` | 39,700 (38.8 KB) | `e422a23552889e1d16f92adcef4a85bc` |
| `Java/net_rim_bb_qm_google_resource_en_GB.cod` | 39,516 (38.6 KB) | `6c0c8c3d1187927801f5b9c6bdea080e` |
| `Java/net_rim_bb_qm_google_resource_es.cod` | 42,960 (42.0 KB) | `47cbeb8a5c43ec2a10266e4972ae6910` |
| `Java/net_rim_bb_qm_google_resource_fr.cod` | 43,964 (42.9 KB) | `215032e97912c95023ec8e92516b3d35` |
| `Java/net_rim_bb_qm_google_resource_pt.cod` | 43,000 (42.0 KB) | `d1204aafa7bfb863caa3384842a4a99e` |
| `Java/net_rim_bb_qm_google_resource_pt_BR.cod` | 42,548 (41.6 KB) | `e2e1f24e11d1439ff9e2e783131ac3a4` |
| `Java/net_rim_bb_qm_icq.cod` | 670,836 (655.1 KB) | `42420e8f7c70c883cd8f4ad86cb2dff9` |
| `Java/net_rim_bb_qm_icq_resource_en.cod` | 38,056 (37.2 KB) | `6d01cfb1f6f8422223cd0850f1deb9cc` |
| `Java/net_rim_bb_qm_icq_resource_en_GB.cod` | 38,152 (37.3 KB) | `9bd671db8730e27c3ab25b8f63523d62` |
| `Java/net_rim_bb_qm_icq_resource_es.cod` | 41,808 (40.8 KB) | `5a75780dfc8cdb0be4ec528aef85d6c0` |
| `Java/net_rim_bb_qm_icq_resource_fr.cod` | 42,300 (41.3 KB) | `76fb4744cb18e9747f783aa0205057e6` |
| `Java/net_rim_bb_qm_icq_resource_pt.cod` | 41,448 (40.5 KB) | `c358a4bf20e655d19f7b94e080007952` |
| `Java/net_rim_bb_qm_icq_resource_pt_BR.cod` | 41,216 (40.2 KB) | `f955ce7acec396fc9ded1bd5784d152b` |
| `Java/net_rim_bb_qm_lib_barcode.cod` | 69,820 (68.2 KB) | `fefb71c10abb902da2b3e6ac701b1c61` |
| `Java/net_rim_bb_qm_msn.cod` | 890,294 (869.4 KB) | `871b3edae2ae3482e9f34f6c59d5178b` |
| `Java/net_rim_bb_qm_msn_resource_en.cod` | 41,472 (40.5 KB) | `71d739a51917342cba09d064d5377bb1` |
| `Java/net_rim_bb_qm_msn_resource_en_GB.cod` | 41,320 (40.4 KB) | `72c49d71ed99854ab5944e8fe70eaa86` |
| `Java/net_rim_bb_qm_msn_resource_es.cod` | 44,616 (43.6 KB) | `bec987be9d525e5a48cb1c2fe3c09dd1` |
| `Java/net_rim_bb_qm_msn_resource_fr.cod` | 45,404 (44.3 KB) | `5bb42e2682538b69b5be273b2b2d46e2` |
| `Java/net_rim_bb_qm_msn_resource_pt.cod` | 44,540 (43.5 KB) | `31f401fc7c2a19ff7a738a552dfedc77` |
| `Java/net_rim_bb_qm_msn_resource_pt_BR.cod` | 44,104 (43.1 KB) | `a2c2eb8160bb255bad74bafac3b36cd1` |
| `Java/net_rim_bb_qm_peer.cod` | 13,028 (12.7 KB) | `342f52a0a85a852a8c3cf0dbf31f697c` |
| `Java/net_rim_bb_qm_peer_lib.cod` | 2,379,292 (2.3 MB) | `a0f7487bb16335208ef50a6133713d1e` |
| `Java/net_rim_bb_qm_peer_resource_en.cod` | 95,266 (93.0 KB) | `ef537ea9daaf1e77a0c3c3dd3cad6699` |
| `Java/net_rim_bb_qm_peer_resource_es.cod` | 95,494 (93.3 KB) | `d7fa94e105aa83112a78a349af6bcd2f` |
| `Java/net_rim_bb_qm_peer_resource_fr.cod` | 98,002 (95.7 KB) | `fa509f78db88ed53afcea543361c96d9` |
| `Java/net_rim_bb_qm_peer_resource_pt.cod` | 96,322 (94.1 KB) | `35771d45cb90cb5fcf052c2d5a88b2db` |
| `Java/net_rim_bb_qm_peer_resource_pt_BR.cod` | 95,314 (93.1 KB) | `49891933871f2bf62830d229b438d356` |
| `Java/net_rim_bb_qm_yahoo.cod` | 875,590 (855.1 KB) | `886b6513ca28c0044a4ddf7a909bdfd3` |
| `Java/net_rim_bb_qm_yahoo_resource_en.cod` | 44,328 (43.3 KB) | `86fcec67eb6e6fe0704fb8ce17fde6c7` |
| `Java/net_rim_bb_qm_yahoo_resource_en_GB.cod` | 44,284 (43.2 KB) | `30d45580a5888b465a0aa74cf089abdd` |
| `Java/net_rim_bb_qm_yahoo_resource_es.cod` | 47,800 (46.7 KB) | `399db52c5afae78648ac6cde222ef9e3` |
| `Java/net_rim_bb_qm_yahoo_resource_fr.cod` | 48,692 (47.6 KB) | `59af44cbcb6e21645a3377da290aa1ac` |
| `Java/net_rim_bb_qm_yahoo_resource_pt.cod` | 47,912 (46.8 KB) | `818536e8821670d62f2cd57f003259f6` |
| `Java/net_rim_bb_qm_yahoo_resource_pt_BR.cod` | 47,484 (46.4 KB) | `a3c64ef8651b3a4243210bcb3add2069` |
| `Java/net_rim_bb_quickcontact.cod` | 21,160 (20.7 KB) | `d7f97bd470c0584c50a218eb7a77cfa7` |
| `Java/net_rim_bb_recentcontacts.cod` | 4,076 (4.0 KB) | `c4fc274944abf239a1c15fda588b53c1` |
| `Java/net_rim_bb_recentcontacts_lib.cod` | 35,708 (34.9 KB) | `a884ce0dd2e6fb984f2640ddc0f5ccf1` |
| `Java/net_rim_bb_remindermanager.cod` | 5,896 (5.8 KB) | `17a61483f818f73740d5a8714729fedd` |
| `Java/net_rim_bb_resource.cod` | 9,120 (8.9 KB) | `a7006dd6332a366ee78c01fb6d3c0301` |
| `Java/net_rim_bb_resource__en.cod` | 75,346 (73.6 KB) | `c14dd9c869c965ad87ce5496f455a90c` |
| `Java/net_rim_bb_resource__en_GB.cod` | 50,956 (49.8 KB) | `83ccfcf7be560a65c123b4796ec02ebc` |
| `Java/net_rim_bb_resource__es.cod` | 79,590 (77.7 KB) | `31fa06712223bc541223edfb5029c077` |
| `Java/net_rim_bb_resource__fr.cod` | 81,218 (79.3 KB) | `e731f5eb006c85dd17177f9aee59323c` |
| `Java/net_rim_bb_resource__pt.cod` | 78,422 (76.6 KB) | `919a2d3c1feedc35bf8ffa72454701c1` |
| `Java/net_rim_bb_resource__pt_BR.cod` | 78,750 (76.9 KB) | `1eb00783ca562817fd0191cc3156f7d0` |
| `Java/net_rim_bb_ribbon_app.cod` | 328,168 (320.5 KB) | `9b0557a1157ce303703d6fe7900384cd` |
| `Java/net_rim_bb_ribbon_lib.cod` | 38,496 (37.6 KB) | `d9699b0a8b7d9ffd3b2c900a95e0977c` |
| `Java/net_rim_bb_ribbon_skin_svg.cod` | 109,214 (106.7 KB) | `38a2d82ad821b3ce0f73eccbe821d16e` |
| `Java/net_rim_bb_ribbon_skin_svg_DelayedInitializer.cod` | 2,160 (2.1 KB) | `db9a2bcddc66085eab45c10b1c019a43` |
| `Java/net_rim_bb_rich_email.cod` | 41,396 (40.4 KB) | `f0aed0179b457976ae00b005288108b5` |
| `Java/net_rim_bb_safe_mode.cod` | 4,592 (4.5 KB) | `fc602b6b4c19d53b3912df22a41b12b4` |
| `Java/net_rim_bb_sbinjector_lib.cod` | 1,070,414 (1.0 MB) | `8967e4f5720ee28cef6b163a7a27dd50` |
| `Java/net_rim_bb_search.cod` | 12,608 (12.3 KB) | `91c32e93763a920f6ce9915b2f840d2e` |
| `Java/net_rim_bb_securitymonitor.cod` | 6,764 (6.6 KB) | `264eda33f1b4164efc901dee09730583` |
| `Java/net_rim_bb_sendasemailapp.cod` | 2,528 (2.5 KB) | `99623c8cebc0675fc02d0aa58df1eedb` |
| `Java/net_rim_bb_sendasmmsapp.cod` | 3,048 (3.0 KB) | `1426efe7329edb9d35f350192c2a1f33` |
| `Java/net_rim_bb_sendtomessengercontactapp.cod` | 2,704 (2.6 KB) | `26f6f8146db6c4246df769ca764dcfa6` |
| `Java/net_rim_bb_sendusingbluetoothapp.cod` | 2,520 (2.5 KB) | `bd9855f2d5a0afba4ae6312924003294` |
| `Java/net_rim_bb_setupwizard.cod` | 78,606 (76.8 KB) | `cb0e5609c7e6b10b8fe36a35cefcb616` |
| `Java/net_rim_bb_setupwizard_app.cod` | 84,230 (82.3 KB) | `cf03db5cae8fa5c4684fce893df280bd` |
| `Java/net_rim_bb_setupwizard_images_orion.cod` | 87,090 (85.0 KB) | `de8ba4b82c8f992734be0f08022d951a` |
| `Java/net_rim_bb_simphonebook.cod` | 10,516 (10.3 KB) | `1ffce70034809937c6e427cf17a245e4` |
| `Java/net_rim_bb_sitesurvey.cod` | 16,724 (16.3 KB) | `067c9ae0adb9703c767efd8070829afb` |
| `Java/net_rim_bb_smartcardreader_microSD.cod` | 5,824 (5.7 KB) | `7684a3a1c9375f9eb14740749f2f22b2` |
| `Java/net_rim_bb_smime.cod` | 1,904 (1.9 KB) | `ad5d03f4b1ca097bf730d3e9cb7936e6` |
| `Java/net_rim_bb_smime_lib.cod` | 55,036 (53.7 KB) | `fd7dbad092e277a813487d860b096a78` |
| `Java/net_rim_bb_sms.cod` | 76,416 (74.6 KB) | `acab6a2585530a14bc5dfb9bc2484387` |
| `Java/net_rim_bb_sms_compose.cod` | 285,006 (278.3 KB) | `6909b45cbf7efe4e0ea7bf0c7a397110` |
| `Java/net_rim_bb_spellcheck.cod` | 14,048 (13.7 KB) | `a3252018be3318a8d9c5135664e73999` |
| `Java/net_rim_bb_standardcalculator_app.cod` | 24,252 (23.7 KB) | `9c0595dd7ebf244e078596dfcf0f41f2` |
| `Java/net_rim_bb_startup.cod` | 2,496 (2.4 KB) | `b3150f1c5d3416ac9dbe9e5675d7744f` |
| `Java/net_rim_bb_supl_app.cod` | 52,336 (51.1 KB) | `6d74b3607d131666f6934cade78e925e` |
| `Java/net_rim_bb_task_app.cod` | 48,752 (47.6 KB) | `d4d12dc7159fc021bf208d791c295cd5` |
| `Java/net_rim_bb_timeddialog.cod` | 24,132 (23.6 KB) | `28eceb05fc7204670e60d64a28101eac` |
| `Java/net_rim_bb_timeddialogapp.cod` | 2,332 (2.3 KB) | `45abe0fc668be683f1efa56a8a8ebd6f` |
| `Java/net_rim_bb_timezonedynupdater.cod` | 19,636 (19.2 KB) | `628b169852682acbc42826b6d54b9d0a` |
| `Java/net_rim_bb_timezones.cod` | 5,040 (4.9 KB) | `b6cd8c3894fe7ca38c7d57c2a75db18d` |
| `Java/net_rim_bb_trust_application_manager.cod` | 4,200 (4.1 KB) | `fa6cfeb9e377243729e6f0054f0b2592` |
| `Java/net_rim_bb_videorecorder.cod` | 63,720 (62.2 KB) | `7441976e0cf74286177b53a69c3bb86c` |
| `Java/net_rim_bb_voice.cod` | 18,448 (18.0 KB) | `ac39a07dee5ab29e75667ea846cb0840` |
| `Java/net_rim_bb_voicenotesrecorder.cod` | 113,758 (111.1 KB) | `e313d678dfacd069cb90e56f63b06507` |
| `Java/net_rim_bb_web_jse_api.cod` | 127,418 (124.4 KB) | `968de1d295c6e11049975ec0b1286be3` |
| `Java/net_rim_bbapi_blackberrymessenger.cod` | 3,640 (3.6 KB) | `8ab35a38c2ede20a48fcc5b9e8869939` |
| `Java/net_rim_bbapi_browser.cod` | 5,580 (5.4 KB) | `23577b747196f824980d7e0350f6ecf5` |
| `Java/net_rim_bbapi_contactlinking.cod` | 12,856 (12.6 KB) | `8ad989db84609fdabe2408adf5e5ba1a` |
| `Java/net_rim_bbapi_invoke.cod` | 16,404 (16.0 KB) | `e98a072bbc3154c40e515828014843e1` |
| `Java/net_rim_bbapi_mail.cod` | 1,840 (1.8 KB) | `1384890449e7fefb66edccddd8501590` |
| `Java/net_rim_bbapi_mailv2.cod` | 58,384 (57.0 KB) | `3d600feb439e974be6af4a5f861a1462` |
| `Java/net_rim_bbapi_maps.cod` | 2,416 (2.4 KB) | `6da4f93c1fcab80023b9ade4e90c8dfb` |
| `Java/net_rim_bbapi_menuitem.cod` | 10,660 (10.4 KB) | `28b847246487d3a0df9284a89f8945af` |
| `Java/net_rim_bbapi_messagelist.cod` | 29,672 (29.0 KB) | `394fa75968e9321c2329f95caf7eb632` |
| `Java/net_rim_bbapi_messagelist_res.cod` | 1,840 (1.8 KB) | `b3848252220fc53a47902f08eb70b0b2` |
| `Java/net_rim_bbapi_messagelist_res__en.cod` | 1,912 (1.9 KB) | `5bae6c1d62d13b50b869c4121a059822` |
| `Java/net_rim_bbapi_messagelist_resources.cod` | 1,640 (1.6 KB) | `22d56037ff8666d6aeadc2e5d2aca530` |
| `Java/net_rim_bbapi_options.cod` | 2,752 (2.7 KB) | `1c1cd91d7de7632a2b05228fe46cf3fc` |
| `Java/net_rim_bbapi_phone.cod` | 27,132 (26.5 KB) | `40be0a86e89413e2b0724f70216a5434` |
| `Java/net_rim_bbapi_pim.cod` | 71,316 (69.6 KB) | `0f87fc1a4dc605fe3b10a235c9a2ee48` |
| `Java/net_rim_bbapi_pim_res.cod` | 1,800 (1.8 KB) | `aaac5b6f068ebc145ba8eec633afef68` |
| `Java/net_rim_bbapi_pim_res__en.cod` | 2,688 (2.6 KB) | `63f7d8123946896082ec824a5f151735` |
| `Java/net_rim_bbapi_pim_res__es.cod` | 2,780 (2.7 KB) | `9724d8ab91a7f21f61c80419227abe89` |
| `Java/net_rim_bbapi_pim_res__fr.cod` | 2,760 (2.7 KB) | `50752f1d0c371284608a4116ba5ca831` |
| `Java/net_rim_bbapi_pim_res__pt.cod` | 2,792 (2.7 KB) | `2956b089de17aa97d7d05994888bde82` |
| `Java/net_rim_bbapi_pim_res__pt_BR.cod` | 2,792 (2.7 KB) | `56b09f02aa6ab3286412ec25077ad2e2` |
| `Java/net_rim_bbapi_push.cod` | 41,128 (40.2 KB) | `0bd64b8ca33cb9d772dc706bdc749dee` |
| `Java/net_rim_bbapi_sharing.cod` | 16,992 (16.6 KB) | `2420ab9e7befbed2550007fab0a90e43` |
| `Java/net_rim_bbapi_stringpattern.cod` | 6,544 (6.4 KB) | `7c2d0e312e4c9d3257619996907bcaa0` |
| `Java/net_rim_bbgroup_calendar.cod` | 66,754 (65.2 KB) | `a6646810878a957537a7270381979b23` |
| `Java/net_rim_bbgroup_database.cod` | 102,746 (100.3 KB) | `1d0c133184b270d697658d6a4bbce6e3` |
| `Java/net_rim_bbgroup_inbox.cod` | 13,616 (13.3 KB) | `848ca7f8bc735bd97d39295e4621759e` |
| `Java/net_rim_bbgroup_lists.cod` | 105,762 (103.3 KB) | `8d6d9edff41f0643aa7e9987e225eb05` |
| `Java/net_rim_bbgroup_messaging.cod` | 66,138 (64.6 KB) | `2dea48a06c4e0415901e67f956a06c02` |
| `Java/net_rim_bbgroup_photos.cod` | 68,166 (66.6 KB) | `ba28cc01063ef1edbdb8dcd3f4018e22` |
| `Java/net_rim_bis_client.cod` | 220,902 (215.7 KB) | `32bd237dbafa70802141146fa29f4268` |
| `Java/net_rim_bis_client__en.cod` | 79,062 (77.2 KB) | `85f7cad5211aec452fdbd6bcdd21dcfc` |
| `Java/net_rim_bis_client__es.cod` | 86,486 (84.5 KB) | `5c5d5a675ea492b913c67acd45a44dd1` |
| `Java/net_rim_bis_client__fr.cod` | 87,614 (85.6 KB) | `af13a124d574f4d8b5e7b747e89a73ef` |
| `Java/net_rim_bis_client__pt.cod` | 86,074 (84.1 KB) | `8aa3d58e6f91cae7c473a0b0eb52f1db` |
| `Java/net_rim_bis_client__pt_BR.cod` | 85,974 (84.0 KB) | `696d56c08ab7a1d56570b0662b1a27a9` |
| `Java/net_rim_bis_client_res.cod` | 1,512 (1.5 KB) | `c5ef9ae3473db4f35c661647c8ac8069` |
| `Java/net_rim_bis_client_resources.cod` | 1,632 (1.6 KB) | `a67373fbdd71f195b46c07fdc7930c7e` |
| `Java/net_rim_bis_lib.cod` | 5,228 (5.1 KB) | `6b861b7544d792ef3948f44c38b7f52e` |
| `Java/net_rim_bluetooth.cod` | 204,268 (199.5 KB) | `dda820c7a1a8bf0a15e2766b15c0793c` |
| `Java/net_rim_cldc.cod` | 2,280,664 (2.2 MB) | `600ad2ac13ebd8a5b06769127052e316` |
| `Java/net_rim_cldc_impl_api.cod` | 17,292 (16.9 KB) | `821e1c4e95db53ae1d95311c9fdcdebb` |
| `Java/net_rim_cldc_impl_softtoken.cod` | 14,144 (13.8 KB) | `ed6446552ece9c6a270072b06fbdcf22` |
| `Java/net_rim_cldc_impl_vpn.cod` | 47,044 (45.9 KB) | `bb9423b8b26f467c497eebb963eed523` |
| `Java/net_rim_cldc_impl_wlan.cod` | 180,718 (176.5 KB) | `960ca3052d37cc81592e5fa90e91aa76` |
| `Java/net_rim_cldc_io_remotefile.cod` | 29,256 (28.6 KB) | `9ad2fb7df385aeca8b8922af83cf0955` |
| `Java/net_rim_cldc_io_rim_impl.cod` | 80,588 (78.7 KB) | `ffd62c09bd07adc8e25efb0cda7594bc` |
| `Java/net_rim_cldc_srp_diagnostics.cod` | 2,496 (2.4 KB) | `c3e05dfcfcd54c68573db277d23e559b` |
| `Java/net_rim_cldc_vpn_diagnostics.cod` | 2,688 (2.6 KB) | `4c49f5099f4bee9888bdbbf703367eea` |
| `Java/net_rim_cldc_wlan_diagnostics.cod` | 2,964 (2.9 KB) | `3744b7a52a594e05a2285a28f93d900e` |
| `Java/net_rim_crypto_1.cod` | 311,914 (304.6 KB) | `3abb15a42738e0406beed51926f747d1` |
| `Java/net_rim_crypto_2.cod` | 261,162 (255.0 KB) | `05796d41d373933256576aa96eb70817` |
| `Java/net_rim_crypto_3.cod` | 224,566 (219.3 KB) | `42d489e2d86e62ec348b73cc8bd6ad64` |
| `Java/net_rim_crypto_cms.cod` | 58,408 (57.0 KB) | `236c9f3c98838c8c035c451d664160ac` |
| `Java/net_rim_crypto_keystore_browser.cod` | 64,148 (62.6 KB) | `d64c95635164e774f194efec20e2b3cf` |
| `Java/net_rim_crypto_keystore_browser_certificate.cod` | 7,700 (7.5 KB) | `4b5f55b05fe4e5be1094fd7426062fe8` |
| `Java/net_rim_crypto_keystore_browser_pgp.cod` | 6,764 (6.6 KB) | `2a4686ce1f59e5d26c2c4810d5ce1eb4` |
| `Java/net_rim_crypto_pgp.cod` | 89,426 (87.3 KB) | `024bc050ae60fe64b2e06062491b721e` |
| `Java/net_rim_crypto_resource.cod` | 2,536 (2.5 KB) | `12e8b9e354b843e0f03b3d9d5ec002f8` |
| `Java/net_rim_crypto_resource__en.cod` | 9,824 (9.6 KB) | `524426940a8e0bc9335fb85cc1b49223` |
| `Java/net_rim_crypto_resource__en_GB.cod` | 9,772 (9.5 KB) | `6873c27874980e09f7e580d5d72bfc72` |
| `Java/net_rim_crypto_resource__es.cod` | 10,416 (10.2 KB) | `215bff26b4e533999d4b6d8b08620ed6` |
| `Java/net_rim_crypto_resource__fr.cod` | 10,660 (10.4 KB) | `7dd7231b1976ce3f433e25f360e962b2` |
| `Java/net_rim_crypto_resource__pt.cod` | 10,244 (10.0 KB) | `b0af043fedc93a98c215baafa0e1fd21` |
| `Java/net_rim_crypto_resource__pt_BR.cod` | 10,416 (10.2 KB) | `92b5817f7a2deee41ae071161f62dae4` |
| `Java/net_rim_data_provider.cod` | 14,272 (13.9 KB) | `5efc5c4794d8d277fa8c270e6289f92e` |
| `Java/net_rim_data_provider_resources__en.cod` | 2,824 (2.8 KB) | `8d21dcbb3245b130f81190867792c1a3` |
| `Java/net_rim_database.cod` | 29,680 (29.0 KB) | `48399d8c555642c12584010a41cd1f3d` |
| `Java/net_rim_device_api_games.cod` | 99,166 (96.8 KB) | `98528a14b260f8306ba3986de773465b` |
| `Java/net_rim_device_apps_games_brickbreaker.cod` | 95,710 (93.5 KB) | `b22b7e74de087df4a14d6b35e379cc30` |
| `Java/net_rim_device_apps_games_brickbreaker320x240Resources.cod` | 202,438 (197.7 KB) | `8b7ac2f7949c6b02a8ed444b9868dbac` |
| `Java/net_rim_device_apps_games_wordmole.cod` | 179,426 (175.2 KB) | `b0366f9fdf4822cd8ddee882bda00dd4` |
| `Java/net_rim_device_apps_games_wordmole_graphics_320x240.cod` | 351,868 (343.6 KB) | `733b04cfa02edb6270f075272d0c41db` |
| `Java/net_rim_device_apps_games_wordmole_resources.cod` | 1,876 (1.8 KB) | `4f79b0bff1c85f5c0e6142ed9b938160` |
| `Java/net_rim_device_apps_games_wordmole_resources__en.cod` | 27,068 (26.4 KB) | `659fd39f18787ccaa4ee7da013a1cf1d` |
| `Java/net_rim_device_apps_games_wordmole_resources__es.cod` | 29,812 (29.1 KB) | `f229890c487104328ea00cc980485166` |
| `Java/net_rim_device_apps_games_wordmole_resources__fr.cod` | 29,360 (28.7 KB) | `4217e3b03941a819ed567fc082759479` |
| `Java/net_rim_device_apps_games_wordmole_sounds.cod` | 368,676 (360.0 KB) | `70b4e0f1184862d9d1b4cd88310a2092` |
| `Java/net_rim_DoDRootCerts.cod` | 77,470 (75.7 KB) | `3106f0af7aa9640eaa825ccfe979cf7c` |
| `Java/net_rim_drm.cod` | 32,040 (31.3 KB) | `a5a8ad4675f9aa840dbaaecde5127185` |
| `Java/net_rim_ecmascript.cod` | 220,606 (215.4 KB) | `f63f4129110b2067323bdf9bbd21c875` |
| `Java/net_rim_ecmascript_resource.cod` | 1,952 (1.9 KB) | `a3b38350c308fb932af30d66468a5c5d` |
| `Java/net_rim_ecmascript_resource__en.cod` | 3,648 (3.6 KB) | `353c1f435e6b073d3a75c576b4426870` |
| `Java/net_rim_ecmascript_resource__es.cod` | 1,872 (1.8 KB) | `bc5edd12372dcfeea836c8e1f31a268e` |
| `Java/net_rim_ecmascript_resource__fr.cod` | 1,872 (1.8 KB) | `be56ee01c3d0943074912d859ab46534` |
| `Java/net_rim_ecmascript_resource__pt.cod` | 1,872 (1.8 KB) | `1bd1e4a2ef73c10bfe31106d394a9304` |
| `Java/net_rim_escreen.cod` | 44,364 (43.3 KB) | `fd5e2c185988c50d082c25019014c03b` |
| `Java/net_rim_escreen_app.cod` | 10,180 (9.9 KB) | `017bfb45c23588ef3370a8567023e093` |
| `Java/net_rim_event_log_viewer_app.cod` | 14,416 (14.1 KB) | `11130abfe043c6a2f5a9d78464c7a33f` |
| `Java/net_rim_font_european_sff.cod` | 105,774 (103.3 KB) | `ee3bde54b3d11efd72b387e36542c1a8` |
| `Java/net_rim_font_global_type.cod` | 3,349,048 (3.2 MB) | `0267b86f099b1e1cae0a50a09edb0e34` |
| `Java/net_rim_font_japanese.cod` | 3,036,178 (2.9 MB) | `d943419658cdbcdc3b0982fd4f4f8cfa` |
| `Java/net_rim_font_japanese_droid.cod` | 1,322,830 (1.3 MB) | `70180e17e5874ce2c71d0be5217046ff` |
| `Java/net_rim_font_latin_truetype.cod` | 2,040,206 (1.9 MB) | `4498897c17138ad43cbd432214ecb964` |
| `Java/net_rim_io_impl.cod` | 34,868 (34.1 KB) | `bbfead128dcfffc80ee26515b77216e5` |
| `Java/net_rim_jaxrpc.cod` | 23,208 (22.7 KB) | `1164ae4af4c904d3b7d8dbd40f999fd4` |
| `Java/net_rim_loader.cod` | 217,702 (212.6 KB) | `0106e39a5090c2cba76fa737234a2a60` |
| `Java/net_rim_locationapi.cod` | 46,756 (45.7 KB) | `b37071cb3f49eecf6c3b960d11e9a852` |
| `Java/net_rim_m2g.cod` | 6,340 (6.2 KB) | `6b9951e8833f7cdfbe53dd572226def7` |
| `Java/net_rim_m2g_internal.cod` | 327,690 (320.0 KB) | `e083bbfe99eed77235e044594cd244ff` |
| `Java/net_rim_media.cod` | 134,282 (131.1 KB) | `a717910109fb721d0f65dd913e4b4840` |
| `Java/net_rim_media_actions.cod` | 29,784 (29.1 KB) | `d6ae8ea162f4d151454f5b809cf4cc74` |
| `Java/net_rim_media_actions_daemon.cod` | 2,728 (2.7 KB) | `93f7c4d3ea9838c741afdf83bf4d51f8` |
| `Java/net_rim_media_api.cod` | 39,748 (38.8 KB) | `a267caa26837857f9ab35059e2d1d124` |
| `Java/net_rim_MIDPRootCerts.cod` | 52,344 (51.1 KB) | `ed1f2cda74c5b3b0f678e77c7c7d55e5` |
| `Java/net_rim_networkapi.cod` | 14,592 (14.2 KB) | `9fc7064419e1b4e877d35dcd2172f4f6` |
| `Java/net_rim_options_profiles_api.cod` | 17,044 (16.6 KB) | `7773c038f347dd840f0075b296810706` |
| `Java/net_rim_os.cod` | 884,846 (864.1 KB) | `014081980a06967a3131ee472ce654a9` |
| `Java/net_rim_pdap.cod` | 128,534 (125.5 KB) | `b3c2dadffd7f8372b5769c6878498752` |
| `Java/net_rim_pdap_resources.cod` | 1,540 (1.5 KB) | `258509d742cc76d11cc7a8a7238f2467` |
| `Java/net_rim_phone_tty_enabler.cod` | 3,852 (3.8 KB) | `2bf98eba7840800e605bb903d4c2b259` |
| `Java/net_rim_platform_im_resource.cod` | 6,216 (6.1 KB) | `89099182bfcbb900198e6923cb838bf4` |
| `Java/net_rim_platform_im_resource__en.cod` | 3,348 (3.3 KB) | `dbbcf50ca712bab2aabc789a058a7e0a` |
| `Java/net_rim_platform_im_resource__en_GB.cod` | 3,144 (3.1 KB) | `d158a5faf32ae38a0e0c78f087c5d9b8` |
| `Java/net_rim_platform_im_resource__en_US.cod` | 1,884 (1.8 KB) | `c44e9fcd4c087225e919dbd46d24ecaf` |
| `Java/net_rim_platform_im_resource__es.cod` | 3,524 (3.4 KB) | `28f713624dcaaa222ece93936e1f7f64` |
| `Java/net_rim_platform_im_resource__fr.cod` | 4,420 (4.3 KB) | `8f61df6a7d600d0234c5c1d400ffb60b` |
| `Java/net_rim_platform_im_resource__pt.cod` | 4,404 (4.3 KB) | `72fb1c4aad66a9f0217fe6f688238e34` |
| `Java/net_rim_platform_im_resource__pt_BR.cod` | 5,024 (4.9 KB) | `f7029a36f6199ca734a78f4b7aa67543` |
| `Java/net_rim_platform_resource.cod` | 12,960 (12.7 KB) | `9e20862ae5f2dda4d7841f694a6dc517` |
| `Java/net_rim_platform_resource__en.cod` | 24,992 (24.4 KB) | `495e13166e9ed04ddb61cef4e81664b4` |
| `Java/net_rim_platform_resource__en_US.cod` | 1,992 (1.9 KB) | `9b19fc63eccfca64c27a95528f71e7d6` |
| `Java/net_rim_platform_resource__es.cod` | 26,360 (25.7 KB) | `6996ada99b85c2a4b0a4ff59e49108fb` |
| `Java/net_rim_platform_resource__fr.cod` | 27,092 (26.5 KB) | `287bc92267b178808b7e9fe3c083acc1` |
| `Java/net_rim_platform_resource__pt.cod` | 26,548 (25.9 KB) | `6407424a2fa540aee114e091987731b9` |
| `Java/net_rim_platform_resource__pt_BR.cod` | 26,440 (25.8 KB) | `dd4dc12e4cc0020473e3c0825107ad6a` |
| `Java/net_rim_platform_resource__zh.cod` | 4,724 (4.6 KB) | `f977e4e607ec2cb8db01ceb1f0493a60` |
| `Java/net_rim_platformapps_resource.cod` | 5,364 (5.2 KB) | `ebe9fe51b547a5d5f07021bade6ce404` |
| `Java/net_rim_platformapps_resource__en.cod` | 49,624 (48.5 KB) | `0bf622fd67606af9642e896f3221cdde` |
| `Java/net_rim_platformapps_resource__en_US.cod` | 2,216 (2.2 KB) | `15ff64a89a364f55f390e5fcfa3686d4` |
| `Java/net_rim_platformapps_resource__es.cod` | 53,464 (52.2 KB) | `5a5242680cac63a6d8ae51180d5253ce` |
| `Java/net_rim_platformapps_resource__fr.cod` | 54,704 (53.4 KB) | `628906c5a9852160acf832dc5624cca9` |
| `Java/net_rim_platformapps_resource__pt.cod` | 52,728 (51.5 KB) | `ef43cc087e36c693181d76304ecb4c70` |
| `Java/net_rim_platformapps_resource__pt_BR.cod` | 52,312 (51.1 KB) | `55d876e81b21803ecf025d09656d0afd` |
| `Java/net_rim_plazmic_mediaengine.cod` | 269,818 (263.5 KB) | `b17c9815637336590b4aa1ff488d6b61` |
| `Java/net_rim_plazmic_mediaengine_smil_00.cod` | 32,800 (32.0 KB) | `07657f573060eb1a18d5971ce51a0862` |
| `Java/net_rim_plazmic_mediaengine_smil_format.cod` | 1,672 (1.6 KB) | `655c6d8b29540b27703d9368aa2956f1` |
| `Java/net_rim_plazmic_mediaengine_smil_mms.cod` | 11,860 (11.6 KB) | `68b973f79b93caa8dc52d40eb2ff3690` |
| `Java/net_rim_plazmic_pushactivator.cod` | 10,232 (10.0 KB) | `65659c4759c7ffa9346372be13d6221a` |
| `Java/net_rim_plazmic_themereader.cod` | 83,134 (81.2 KB) | `dd315c4b9bf385adce51cb8181184f29` |
| `Java/net_rim_process_launcher.cod` | 2,864 (2.8 KB) | `d5e0d16598d923fb38267a9cc9fcf9a4` |
| `Java/net_rim_rimsecuridlib.cod` | 4,044 (3.9 KB) | `9091656ed0af4533e102cc9b4852118d` |
| `Java/net_rim_runtime_resource.cod` | 2,784 (2.7 KB) | `b0760c0ec083773b33c1b8a557acc0f4` |
| `Java/net_rim_runtime_resource__en.cod` | 10,168 (9.9 KB) | `4312bb94bca7c9236364a3dda920a443` |
| `Java/net_rim_runtime_resource__es.cod` | 9,932 (9.7 KB) | `f670bfce31536ff98e1d35ceb6eabbf6` |
| `Java/net_rim_runtime_resource__fr.cod` | 10,532 (10.3 KB) | `addc0de49023e2b8dc65c43547d3918e` |
| `Java/net_rim_runtime_resource__pt.cod` | 10,336 (10.1 KB) | `a4d0a401a739ce5704b0a0041faedf48` |
| `Java/net_rim_runtime_resource__pt_BR.cod` | 10,248 (10.0 KB) | `7e0a7430fea13a7015c65b0bb8c5dc16` |
| `Java/net_rim_satsa.cod` | 15,520 (15.2 KB) | `841bd6e955df6a7b1986542ff3ae3407` |
| `Java/net_rim_se13nettable.cod` | 52,536 (51.3 KB) | `4d33f8202612a294ba1169a908adf59b` |
| `Java/net_rim_secureemail.cod` | 141,390 (138.1 KB) | `96abb3efbe65adb811ce38018b995308` |
| `Java/net_rim_secureemail_resource.cod` | 2,260 (2.2 KB) | `0a8904fc1b2974594000aecbeaedbc3e` |
| `Java/net_rim_secureemail_resource__en.cod` | 9,364 (9.1 KB) | `ddc077f57ad2687c313d434b4f43327e` |
| `Java/net_rim_secureemail_resource__en_GB.cod` | 9,260 (9.0 KB) | `c81570444b246e8fa34b99c6e90234b1` |
| `Java/net_rim_secureemail_resource__es.cod` | 9,588 (9.4 KB) | `a557894e07593364446ad5f42219fcb5` |
| `Java/net_rim_secureemail_resource__fr.cod` | 10,140 (9.9 KB) | `7a35cb6db327cdb9df388144e20e6917` |
| `Java/net_rim_secureemail_resource__pt.cod` | 9,704 (9.5 KB) | `a39b3952f35159ba458121399136e703` |
| `Java/net_rim_secureemail_resource__pt_BR.cod` | 9,700 (9.5 KB) | `40d3f11b4ab011e41461ca746da9ac2f` |
| `Java/net_rim_serialformats.cod` | 53,852 (52.6 KB) | `a8a8b563d66f5de1ee72f508bfa8a199` |
| `Java/net_rim_services_impl.cod` | 37,956 (37.1 KB) | `8a1c617e16d39de3202085e11ca11c61` |
| `Java/net_rim_smartcard.cod` | 34,764 (33.9 KB) | `148d621529da07a2e17df2851786571d` |
| `Java/net_rim_smartcard_datakey.cod` | 16,544 (16.2 KB) | `9aa2685a363b3b769d8d011beb04a487` |
| `Java/net_rim_smartcard_gsacac.cod` | 12,396 (12.1 KB) | `c7ec1cadaabbca458ece9213b6468e87` |
| `Java/net_rim_smartcard_piv.cod` | 15,680 (15.3 KB) | `56d2341287cd106ed9a5c5b3486a638b` |
| `Java/net_rim_smartcard_piv_lib.cod` | 7,168 (7.0 KB) | `9fb35effb32cf82e757dbe23b9b94e89` |
| `Java/net_rim_softtokens_options.cod` | 9,132 (8.9 KB) | `a7e41b5a57901ed9e7c055f9545c581e` |
| `Java/net_rim_sql.cod` | 7,564 (7.4 KB) | `72f4083de49a3eb5dd3d032df9bd5b74` |
| `Java/net_rim_tcp_options.cod` | 6,200 (6.1 KB) | `f960c91397b3a4ec8c7ac0c4dbe9fb5e` |
| `Java/net_rim_theme_precision_zen_320x240_b.cod` | 1,687,070 (1.6 MB) | `a18a9daa13805f37564e4bbc2a942f31` |
| `Java/net_rim_theme_sprint_precision_320x240_b.cod` | 70,362 (68.7 KB) | `1b7c4aebce774d1b981bd58648bcb29d` |
| `Java/net_rim_tid.cod` | 455,052 (444.4 KB) | `d9653635208d5068bc6b95f8ba4d0172` |
| `Java/net_rim_tid_AddrBookRep.cod` | 1,868 (1.8 KB) | `20635900039f263985e62a890710d42c` |
| `Java/net_rim_tid_basicFastEuropean.cod` | 66,044 (64.5 KB) | `c72845c32779328cd28af737077001bf` |
| `Java/net_rim_tid_chinese_char_pin_conv.cod` | 267,912 (261.6 KB) | `6253d225b65d61b657981f19d2264be7` |
| `Java/net_rim_tid_chinese_cj_core.cod` | 11,204 (10.9 KB) | `fae2aa1287c6b7632938b2ad1e43654a` |
| `Java/net_rim_tid_chinese_common.cod` | 48,144 (47.0 KB) | `9885d706e6bc40a542d8adcb167ed3c5` |
| `Java/net_rim_tid_chinese_jni_core.cod` | 131,398 (128.3 KB) | `e12309504cd13ce29ea444bfa9f5913b` |
| `Java/net_rim_tid_core.cod` | 47,380 (46.3 KB) | `22e93a59b2c9cb7206eafd058e549439` |
| `Java/net_rim_tid_dynamic_ling_data_domain_names.cod` | 7,224 (7.1 KB) | `63f0ba97039332bbd85d09a663a725b1` |
| `Java/net_rim_tid_dynamic_ling_data_english_gb_45k_2.cod` | 294,910 (288.0 KB) | `8238182535d935d1d33b221d8c8a8cd7` |
| `Java/net_rim_tid_dynamic_ling_data_english_gb_ltr.cod` | 27,532 (26.9 KB) | `9b17ab7f6623a9bb215f61dfc2863492` |
| `Java/net_rim_tid_dynamic_ling_data_english_us_45k_2.cod` | 333,970 (326.1 KB) | `3cb67ccfa30e44962325c98d37930472` |
| `Java/net_rim_tid_dynamic_ling_data_english_us_ltr.cod` | 25,668 (25.1 KB) | `1c089d95063cb91d4b94c71b8e7e3daf` |
| `Java/net_rim_tid_dynamic_ling_data_financial_english_10k_2.cod` | 28,424 (27.8 KB) | `294d2f595e59ca87e517a168684ca946` |
| `Java/net_rim_tid_dynamic_ling_data_financial_french_10k_2.cod` | 26,728 (26.1 KB) | `be03b1c5f57635dc62316409f0e10138` |
| `Java/net_rim_tid_dynamic_ling_data_financial_spanish_10k_2.cod` | 50,096 (48.9 KB) | `e894e23ee476695c49bdc3da90cb7a69` |
| `Java/net_rim_tid_dynamic_ling_data_french_45k_2.cod` | 443,842 (433.4 KB) | `9a14f380982eb6f88e3d1070de94841e` |
| `Java/net_rim_tid_dynamic_ling_data_french_ltr.cod` | 126,238 (123.3 KB) | `7a421f32ff356fc8148e3e4a2422f86f` |
| `Java/net_rim_tid_dynamic_ling_data_legal_english_10k_2.cod` | 29,340 (28.7 KB) | `5d9dbefd677102cbde0ac36c21ba0596` |
| `Java/net_rim_tid_dynamic_ling_data_legal_french_10k_2.cod` | 30,448 (29.7 KB) | `ed944e7799f83fd4170f24faae2ff1ee` |
| `Java/net_rim_tid_dynamic_ling_data_legal_spanish_10k_2.cod` | 51,896 (50.7 KB) | `84d9b70eab3b99c3e5b43de1824396b5` |
| `Java/net_rim_tid_dynamic_ling_data_medical_english_35k_2.cod` | 226,034 (220.7 KB) | `f250cb1becf91739bae4ba81c5667209` |
| `Java/net_rim_tid_dynamic_ling_data_medical_french_35k_2.cod` | 157,958 (154.3 KB) | `6e96dfb7b0faf30f75ad6dce44321c15` |
| `Java/net_rim_tid_dynamic_ling_data_medical_spanish_35k_2.cod` | 72,402 (70.7 KB) | `0e3338a8e1d05c3b350b3cbc7827b8db` |
| `Java/net_rim_tid_dynamic_ling_data_portuguese_45k_2.cod` | 316,558 (309.1 KB) | `9046877852b821138b50dad9891cd750` |
| `Java/net_rim_tid_dynamic_ling_data_portuguese_br_45k_2.cod` | 295,864 (288.9 KB) | `2b0bf9988fd4b9d526d01edcbebcf79f` |
| `Java/net_rim_tid_dynamic_ling_data_portuguese_br_ltr.cod` | 26,356 (25.7 KB) | `77388e19cc82f525beedbd6a51960acd` |
| `Java/net_rim_tid_dynamic_ling_data_portuguese_ltr.cod` | 28,196 (27.5 KB) | `19f54254ae1e342a3a7c5c98bc44e53d` |
| `Java/net_rim_tid_dynamic_ling_data_spanish_45k_2.cod` | 359,338 (350.9 KB) | `853d293b9364a88e6d7eacd47ea9c817` |
| `Java/net_rim_tid_dynamic_ling_data_spanish_ltr.cod` | 79,682 (77.8 KB) | `63e8c5b0cd6b8771f9c02dc13a90263f` |
| `Java/net_rim_tid_dynamic_transcoding_data_Big5_HKSCS.cod` | 44,964 (43.9 KB) | `38e6eca48b95f03d2cd5f7f17e817b97` |
| `Java/net_rim_tid_dynamic_transcoding_data_CP1250.cod` | 2,496 (2.4 KB) | `a5d720567897f82944145855a263097c` |
| `Java/net_rim_tid_dynamic_transcoding_data_EUC_CN.cod` | 26,840 (26.2 KB) | `9613d38cfa8c35c20123214b7cb24b20` |
| `Java/net_rim_tid_dynamic_transcoding_data_EUC_JP.cod` | 28,900 (28.2 KB) | `71e9535dc2e1eb66a774811418ec0a4a` |
| `Java/net_rim_tid_dynamic_transcoding_data_EUC_KR.cod` | 27,920 (27.3 KB) | `5feb5c912530fc3b3220bd4c70151451` |
| `Java/net_rim_tid_dynamic_transcoding_data_ISO_2022_JP.cod` | 21,980 (21.5 KB) | `ed1012f8da942a642800a3839342c1f8` |
| `Java/net_rim_tid_dynamic_transcoding_data_KSC5601.cod` | 37,772 (36.9 KB) | `3e7facbbd708c582228e0f39ea826e07` |
| `Java/net_rim_tid_dynamic_transcoding_data_Shift_JIS.cod` | 24,160 (23.6 KB) | `dff3653455a4c8ac2d0b57bad469b809` |
| `Java/net_rim_tid_dynamic_transcoding_data_x_Johab.cod` | 38,600 (37.7 KB) | `663a0fedf0db1fc9cb81e51244e641e2` |
| `Java/net_rim_tid_fastEuropean.cod` | 83,330 (81.4 KB) | `cdcb0f52a84e00da065ffa2503dc1c09` |
| `Java/net_rim_tid_fullPredictive.cod` | 13,136 (12.8 KB) | `534be268b994ba81d1a69d06ed452834` |
| `Java/net_rim_tid_im_alph_core.cod` | 87,188 (85.1 KB) | `fbd2dd77e0879c520450604f32238376` |
| `Java/net_rim_tid_newWordsExtractor.cod` | 8,968 (8.8 KB) | `c90c018256f091562603fe02dd5e05d8` |
| `Java/net_rim_tid_repositoryBasedEuropean.cod` | 13,020 (12.7 KB) | `1eed6acf875c1fbd66b2d594c5f7c998` |
| `Java/net_rim_tid_spell_check.cod` | 122,654 (119.8 KB) | `12f10e67fbb57ac4a6ecc9af69a8e893` |
| `Java/net_rim_tid_suretypeT12.cod` | 10,716 (10.5 KB) | `2e3dc4ac9180573ed83758c62c44a0c5` |
| `Java/net_rim_tid_words_injector.cod` | 4,336 (4.2 KB) | `f9ea276ec8024e9249eb26f1678604ea` |
| `Java/net_rim_ui_alpha.cod` | 76,544 (74.8 KB) | `3c69726fb16247c3e3bc7d8572bc84fb` |
| `Java/net_rim_ui_api.cod` | 9,712 (9.5 KB) | `52f461de180c0eeb6656b4ed4a8ee319` |
| `Java/net_rim_ui_extension.cod` | 22,324 (21.8 KB) | `a570912d5117818067eb45f41ce83b3b` |
| `Java/net_rim_ui_impl.cod` | 41,840 (40.9 KB) | `c2d42624e576182664374df3cb3de8d1` |
| `Java/net_rim_vad.cod` | 49,508 (48.3 KB) | `c32738b336c06d8a3cd9f61476f2aab4` |
| `Java/net_rim_vad_engine_resource__en_GB.cod` | 760,480 (742.7 KB) | `3d47fefcfc21cae28b8537bf7a9182e4` |
| `Java/net_rim_vad_engine_resource__en_US.cod` | 752,868 (735.2 KB) | `a312732ba4488c934288105187735d06` |
| `Java/net_rim_vad_engine_resource__es.cod` | 762,282 (744.4 KB) | `c7384451b04f421cb9c7a2bd1e6d0c79` |
| `Java/net_rim_vad_engine_resource__es_MX.cod` | 736,098 (718.8 KB) | `d735a2af271c0339cdc457d72a9f53dc` |
| `Java/net_rim_vad_engine_resource__fr.cod` | 701,170 (684.7 KB) | `442fb5ff9552fcdddcb72fe6db811d44` |
| `Java/net_rim_vad_engine_resource__fr_CA.cod` | 763,224 (745.3 KB) | `c419d4c65c5df0f1cdab64a31dc7bfba` |
| `Java/net_rim_vad_engine_resource__pt.cod` | 739,146 (721.8 KB) | `0d2c8fb5e153f46b3c0da5b992a717a6` |
| `Java/net_rim_vad_engine_resource__pt_BR.cod` | 700,114 (683.7 KB) | `cbebda389d7892ef2b17db2d13284e0d` |
| `Java/net_rim_vad_resource.cod` | 1,876 (1.8 KB) | `fd2b88c313525605fca46f17531c326b` |
| `Java/net_rim_vad_resource__en.cod` | 2,460 (2.4 KB) | `918776cfdc4aea5d64b17fa9538f22df` |
| `Java/net_rim_vad_resource__en_GB.cod` | 2,440 (2.4 KB) | `1f553b722eff16a754d2ef418b80cbaa` |
| `Java/net_rim_vad_resource__es.cod` | 2,524 (2.5 KB) | `eefc5737e59ff22fa2ac20f0e83fe4ab` |
| `Java/net_rim_vad_resource__fr.cod` | 2,560 (2.5 KB) | `8d24f7971022bc6b8cb6e5187e6eb712` |
| `Java/net_rim_vad_resource__pt.cod` | 2,508 (2.4 KB) | `90ed25d3633f1f7a4e0a53791a50f118` |
| `Java/net_rim_vad_resource__pt_BR.cod` | 2,524 (2.5 KB) | `1e5bde2e3fa80e8ad3c7719f7afb0953` |
| `Java/net_rim_vpn_options.cod` | 17,868 (17.4 KB) | `845a892861a22dc2d5a47675451cda63` |
| `Java/net_rim_wap.cod` | 73,256 (71.5 KB) | `ebf2cc1d1e3483e915d5decfd16f65c2` |
| `Java/net_rim_wap_provisioning.cod` | 10,248 (10.0 KB) | `3746ce7fa813bb8423d2130ab6738bf3` |
| `Java/net_rim_wlan_apps_api.cod` | 3,004 (2.9 KB) | `de53e0ba08c3dbfb512fccbe610cf944` |
| `Java/net_rim_wlan_bb_resource.cod` | 3,072 (3.0 KB) | `48fa2c27b5dd69e33ca1ce13118708da` |
| `Java/net_rim_wlan_bb_resource__en.cod` | 13,920 (13.6 KB) | `e3c713cc83c4287ded5119c6f61f7960` |
| `Java/net_rim_wlan_bb_resource__en_GB.cod` | 13,924 (13.6 KB) | `63858017930228cdc84c1f729114376f` |
| `Java/net_rim_wlan_bb_resource__es.cod` | 14,520 (14.2 KB) | `41926df9e47ed57588a21a9947643df7` |
| `Java/net_rim_wlan_bb_resource__fr.cod` | 14,788 (14.4 KB) | `d8caea64df2bdefbda7670f993cce00d` |
| `Java/net_rim_wlan_bb_resource__pt.cod` | 14,780 (14.4 KB) | `714f55444d80d92c0f9fae5a55886323` |
| `Java/net_rim_wlan_bb_resource__pt_BR.cod` | 14,740 (14.4 KB) | `659d504ee70081d1264c1e07dcee81ea` |
| `Java/net_rim_wlan_bb_resources.cod` | 2,348 (2.3 KB) | `8deb9a46d4ca172d5ae382ab18597e0f` |
| `Java/net_rim_wlan_options.cod` | 52,284 (51.1 KB) | `05da5a6afb8506e584d5c15387281cdd` |
| `Java/net_rim_wlan_runtime_resource.cod` | 2,412 (2.4 KB) | `2cdfa5f59d6fe363b7a74b1d20651168` |
| `Java/net_rim_wlan_runtime_resource__en.cod` | 7,588 (7.4 KB) | `b74f0a9198df19595f2165b389f76a0c` |
| `Java/net_rim_wlan_runtime_resource__en_GB.cod` | 7,616 (7.4 KB) | `ab80d14cd95b35c8b448646001cea750` |
| `Java/net_rim_wlan_runtime_resource__es.cod` | 8,008 (7.8 KB) | `9d8921f2a7272f71c37a4e510e87b340` |
| `Java/net_rim_wlan_runtime_resource__fr.cod` | 8,104 (7.9 KB) | `a7369c27c62732f01cc517423580625b` |
| `Java/net_rim_wlan_runtime_resource__pt.cod` | 7,944 (7.8 KB) | `b2c3a31c6f8347fdd8e4adbbfcc2b75f` |
| `Java/net_rim_wlan_runtime_resource__pt_BR.cod` | 7,988 (7.8 KB) | `4bf9492175c3a6f0bc177a29bd6d716e` |
| `Java/net_rim_wlan_runtime_resources.cod` | 1,948 (1.9 KB) | `f371ed83a8413c0f127fc0ef2acb716f` |
| `Java/net_rim_wlan_wizard.cod` | 92,510 (90.3 KB) | `e523b8b8f5708ae0cb0499fe208e0e61` |
| `Java/net_rim_xml.cod` | 85,784 (83.8 KB) | `d1688a545671c736f1488cd488676218` |
| `Java/net_rim_xml_org.cod` | 44,596 (43.6 KB) | `33ca6dbea5ec47859c8c81c0309bb18c` |
| `Java/SecurIDLib.cod` | 94,148 (91.9 KB) | `735c50ae28336fd4c3e8f9ada2ad33ed` |
| `Java/SheetToGo47.cod` | 627,194 (612.5 KB) | `5e9aa18fa1e50139ca3f9797c7a476f3` |
| `Java/SheetToGo47Resource.cod` | 1,340 (1.3 KB) | `cfd18857ec78daee0119ff7f0521f5e5` |
| `Java/SheetToGo47Resource__en.cod` | 18,776 (18.3 KB) | `4890aa86fd464c2d73c09d61d4621350` |
| `Java/SheetToGo47Resource__en_GB.cod` | 18,612 (18.2 KB) | `0d0c323f463c992e8e65fbe9731e400a` |
| `Java/SheetToGo47Resource__es.cod` | 11,172 (10.9 KB) | `16c7e7214019436e77f7a8347fb1007f` |
| `Java/SheetToGo47Resource__fr.cod` | 11,200 (10.9 KB) | `c72179362d0380e752721889e09d4a2d` |
| `Java/SheetToGo47Resource__pt_BR.cod` | 11,044 (10.8 KB) | `4534f56072d17dfbe641890def0c4a1a` |
| `Java/SheetToGo47Resource__pt_PT.cod` | 11,108 (10.8 KB) | `81125aeff1878ae9b7c155a38d0e2919` |
| `Java/SlideshowToGo47.cod` | 461,300 (450.5 KB) | `bb6e41a43cf3f8175b085411aef41711` |
| `Java/SlideshowToGo47Resource.cod` | 1,368 (1.3 KB) | `337a1c993f8c68f09810445e01bf617e` |
| `Java/SlideshowToGo47Resource__en.cod` | 3,160 (3.1 KB) | `1cf20cf494a5bda4215f451d50adf889` |
| `Java/SlideshowToGo47Resource__en_GB.cod` | 3,168 (3.1 KB) | `4245c8335ae8a12e51cb7a9a5d6d85c6` |
| `Java/SlideshowToGo47Resource__es.cod` | 3,508 (3.4 KB) | `2a2194f31e27d6960c1aad28316460b6` |
| `Java/SlideshowToGo47Resource__fr.cod` | 3,688 (3.6 KB) | `3d81c2a9266aadb767e83b3d2e08582d` |
| `Java/SlideshowToGo47Resource__pt_BR.cod` | 3,392 (3.3 KB) | `c859d5727027005a4eb50753ee2e22cf` |
| `Java/SlideshowToGo47Resource__pt_PT.cod` | 3,532 (3.4 KB) | `a53ff7364efbec1750ca21c6a24844b9` |
| `Java/Sudoku_v42_320x240.cod` | 215,390 (210.3 KB) | `1703b4dfa21bfab4b7c80adf1648480a` |
| `Java/Telenav_v50_480x360.cod` | 13,532 (13.2 KB) | `df65e07555f84f1e4b2908920fe00009` |
| `Java/Telenav_v50_480x360Lib.cod` | 1,798,952 (1.7 MB) | `c10683c01dd5e5943b57bc609cd1c42d` |
| `Java/THK2_v42_320x240.cod` | 396,354 (387.1 KB) | `9676e0e7797aee28405a43cdf314dfde` |
| `Java/WordToGo47.cod` | 628,738 (614.0 KB) | `bcabb23d73ab8f7c544138d808c2e9eb` |
| `Java/WordToGo47Resource.cod` | 1,336 (1.3 KB) | `5e7c2b34cd3ef6ccb8ae0e235fbe314e` |
| `Java/WordToGo47Resource__en.cod` | 6,744 (6.6 KB) | `6ea8eb6ff53fb9a90411a4effd65ab00` |
| `Java/WordToGo47Resource__en_GB.cod` | 6,744 (6.6 KB) | `b8725da5557650b342a0c25bac7438c7` |
| `Java/WordToGo47Resource__es.cod` | 7,296 (7.1 KB) | `6a703fc84cf481aafb3d9c11de9c369a` |
| `Java/WordToGo47Resource__fr.cod` | 7,724 (7.5 KB) | `0bc9302ae099c2a50623d896c252cb64` |
| `Java/WordToGo47Resource__pt_BR.cod` | 7,320 (7.1 KB) | `00b060701f230e9dbef34dfa6b78f2d1` |
| `Java/WordToGo47Resource__pt_PT.cod` | 7,448 (7.3 KB) | `bb20cd59a9b3b0e564724b356556b61f` |
| `Klondike.alx` | 11,273 (11.0 KB) | `045be20449b3301fc12fedc4730dab68` |
| `LBS.alx` | 9,470 (9.2 KB) | `5a05a5e8b03808ffc904310d84e4792b` |
| `MemoPad-Java.alx` | 5,923 (5.8 KB) | `952a994389f4484d6a7c95ce2c96785e` |
| `MobileStock_v50_480x360.alx` | 616 (616 B) | `975558cf5852b259cd618577ae076932` |
| `MonopolyWW.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `Music_v50_480x360.alx` | 627 (627 B) | `fa1ae85692ab7847085406452c12a645` |
| `net_rim_bb_appworld.alx` | 3,480 (3.4 KB) | `5a06b7c80cccc2cf7a5c4c1ecc61046b` |
| `net_rim_bb_gmail.alx` | 12,111 (11.8 KB) | `3c66e719ea059423fb854bd48df0f030` |
| `net_rim_bb_vvm.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `PasswordKeeper.alx` | 14,958 (14.6 KB) | `653c0151b73abd445a1bbe60753a2727` |
| `Peggle.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `Phone.alx` | 7,799 (7.6 KB) | `07faf172679e3e6d36fba91aa87f2a4a` |
| `PkgDBCache.xml` | 471,356 (460.3 KB) | `a67e3772534f15746b3d4e7ac2135e8a` |
| `Platform.alx` | 57,924 (56.6 KB) | `defdbeea667297a4d1f1d5ea742dde95` |
| `RootCertificates.alx` | 8,889 (8.7 KB) | `81f67f8f23daa0b41adcb6a8a868220e` |
| `SMIME.alx` | 9,706 (9.5 KB) | `b432c0c8320d10148544e282bd4ca3e9` |
| `specification.pkg` | 35,554 (34.7 KB) | `1326ba52ca90261dc95b7fe10fcff703` |
| `Sudoku.alx` | 12,259 (12.0 KB) | `859b46111197413d309f90525e06d14b` |
| `Tasks-Java.alx` | 6,107 (6.0 KB) | `5a5fc3545ca16e47114186d4854fb359` |
| `Telenav_v50_480x360.alx` | 1,016 (1016 B) | `9b1e97207d818c7515f0457ea26e6005` |
| `Tetris.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `TexasPoker_v50_360x480td.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `TheSims3.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `THK2.alx` | 9,695 (9.5 KB) | `4d3af40e284a374dd5cadb6cc007c218` |
| `TrooperTyping.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `userguide_series_04.pdf` | 1,822,395 (1.7 MB) | `22dcd45e7cabc54036d2c395dd6ee86e` |
| `VCastMusic.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `VodafoneMusic.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `VZNavigator.alx` | 35 (35 B) | `0a591faaf82d8bc6d9452a13e49974f7` |
| `WindowsLiveMessenger.alx` | 9,514 (9.3 KB) | `2578adee3cd6022c5015f0aad3f762e2` |
| `WordMole.alx` | 6,125 (6.0 KB) | `f29210cabe9b926875db24440038ba8d` |
| `YahooMessenger.alx` | 9,134 (8.9 KB) | `f2779b8b397948440a3fbe1cb0a96bfe` |

</details>

### `msi_out/` (66 files, 152.2 MB)

<details><summary>Show all files</summary>

| File | Size | MD5 |
|---|---:|---|
| `dat/02acp` | 14,521,268 (13.8 MB) | `6e6211e0806e708d3ff92080b46af67b` |
| `dat/03acp` | 15,885,869 (15.1 MB) | `439bf40e712376f636ba948be36e5a02` |
| `dat/05acp` | 15,959,084 (15.2 MB) | `993c82abeb81b43826f3fe0decf8a3df` |
| `dat/11acp` | 17,184,066 (16.4 MB) | `3c378251cd92863464924fc7402092c6` |
| `dat/12acp` | 15,081,288 (14.4 MB) | `c8598a5022611f332fbd457aa11d7627` |
| `dat/a` | 40,995,966 (39.1 MB) | `0c065c90b66602a4447d6b08e3018bac` |
| `fdi.dll` | 49,152 (48.0 KB) | `6e785e754cc0ee7d37edf840bb59c9fb` |
| `iDEN_PST.DLL` | 65,536 (64.0 KB) | `98477bb96ac10dd6bb92c2df312d9f0d` |
| `InstallerMSI.dll` | 5,120 (5.0 KB) | `0511e5c33a87072eda85c2cce6723808` |
| `iplcomm.dll` | 86,016 (84.0 KB) | `c56dbce5e593305607f51378f16e6891` |
| `irl.dll` | 1,566,720 (1.5 MB) | `982a866f9b738b93cfa72512075e2f82` |
| `iulcomm.dll` | 45,056 (44.0 KB) | `4e2511971fcc3f0960ab900cb69d4842` |
| `iUSBMon.dll` | 81,920 (80.0 KB) | `304b3b7b9e26ea926a3a538e19a38163` |
| `Motorola_End_User_Driver_Installation_4.7.1_32bit.msi` | 1,795,072 (1.7 MB) | `034bacf950f77bff56b4ce719e19cd18` |
| `Motorola_End_User_Driver_Installation_4.7.1_64bit.msi` | 2,433,536 (2.3 MB) | `5d66dc261886d9def0f662be833ad61d` |
| `MRUU.exe` | 92,672 (90.5 KB) | `9740fefa2f111a04dc5fd6971d3bfcc0` |
| `msvcp60.dll` | 413,696 (404.0 KB) | `1f57eb5b92b2ac7f9d71a77d184d8c13` |
| `MSVCRTD.DLL` | 434,252 (424.1 KB) | `01c72cfcaaed3a7564e5b893b7712d28` |
| `p6801ke0.bin` | 24,512 (23.9 KB) | `20f35c80122fd4e5a844c0cec744abb4` |
| `p6801ke0.s19` | 67,804 (66.2 KB) | `d406f2896308051fac1fd1a6cf36f326` |
| `ReadMe.txt` | 6,588 (6.4 KB) | `06e29f5b0bbe6909eb8a7e60cbb34f28` |
| `rss01.cfg` | 22,743 (22.2 KB) | `43b9f54a7cde23d1d070469d082a5948` |
| `rss09.cfg` | 4,763,387 (4.5 MB) | `3368bad3ebe9a27d32feb5041c7fec38` |
| `scomm.dll` | 45,056 (44.0 KB) | `ae36be6056261e6458c443a007120170` |
| `SharedUI.dll` | 163,840 (160.0 KB) | `60120640b42a8320726dd869807c9e50` |
| `sirfflashm.dll` | 102,400 (100.0 KB) | `470a15f48fafb12d725e431adee1b653` |
| `System Folder/msiexec.exe` | 78,848 (77.0 KB) | `f5f0146580e7023adb963879840777f8` |
| `USBCheck.dll` | 24,576 (24.0 KB) | `7627605b0f0cd934ae78874031dd3ac5` |
| `Windows/system32/mfc90.dll` | 3,768,312 (3.6 MB) | `361a47591fd31ec99a9794b6541360a6` |
| `Windows/system32/mfc90u.dll` | 3,783,672 (3.6 MB) | `a76104d8d9aba3670fd3cea603d70ada` |
| `Windows/system32/mfcm90.dll` | 59,904 (58.5 KB) | `c38774421c7b64d2c23129a200c60f47` |
| `Windows/system32/mfcm90u.dll` | 59,904 (58.5 KB) | `db59cce916665d8c9a8a87198daede34` |
| `Windows/system32/msvcm90.dll` | 225,280 (220.0 KB) | `7b37f8ec25c9ad853e8126c1d0992201` |
| `Windows/system32/msvcp90.dll` | 572,928 (559.5 KB) | `871f979d70414c900b35e56222932daf` |
| `Windows/system32/msvcr90.dll` | 655,872 (640.5 KB) | `4d03ca609e68f4c90cf66515218017f8` |
| `Windows/winsxs/Manifests/x86_Microsoft.VC90.CRT_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_6f74963e.cat` | 10,736 (10.5 KB) | `ebde33da7a45279efb57896e2b65dd78` |
| `Windows/winsxs/Manifests/x86_Microsoft.VC90.CRT_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_6f74963e.manifest` | 1,857 (1.8 KB) | `c1eda860810e6299f690459006e4c655` |
| `Windows/winsxs/Manifests/x86_Microsoft.VC90.MFC_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_405b0943.cat` | 10,736 (10.5 KB) | `9147a7442d8f105f5686f78436bb07d1` |
| `Windows/winsxs/Manifests/x86_Microsoft.VC90.MFC_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_405b0943.manifest` | 2,354 (2.3 KB) | `5ab0dfaf0a5a7d292b0aa07332bd3b13` |
| `Windows/winsxs/Policies/x86_policy.9.0.Microsoft.VC90.CRT_1fc8b3b9a1e18e3b_x-ww_b7353f75:xuwh2lqk\|dlpCRTx86/9.0.30729.1.cat` | 10,785 (10.5 KB) | `4cc390848d276a30f77aeb9426f51888` |
| `Windows/winsxs/Policies/x86_policy.9.0.Microsoft.VC90.CRT_1fc8b3b9a1e18e3b_x-ww_b7353f75:xuwh2lqk\|dlpCRTx86/9.0.30729.1.policy` | 752 (752 B) | `cd7851c71796d284f746b12cba5c43a8` |
| `Windows/winsxs/Policies/x86_policy.9.0.Microsoft.VC90.MFC_1fc8b3b9a1e18e3b_x-ww_4ee8bb30:7w2ymqym\|dlpMFCx86/9.0.30729.1.cat` | 10,785 (10.5 KB) | `cb0e0f1d3a5b2f7ca587a8cb8cbaf001` |
| `Windows/winsxs/Policies/x86_policy.9.0.Microsoft.VC90.MFC_1fc8b3b9a1e18e3b_x-ww_4ee8bb30:7w2ymqym\|dlpMFCx86/9.0.30729.1.policy` | 752 (752 B) | `f02ba6922aa03c1225103851b026c157` |
| `Windows/winsxs/x86_microsoft.vc90.crt_1fc8b3b9a1e18e3b_9.0.30729.1_none_e163563597edeada:ulCRTx86/msvcm90.dll` | 225,280 (220.0 KB) | `7b37f8ec25c9ad853e8126c1d0992201` |
| `Windows/winsxs/x86_microsoft.vc90.crt_1fc8b3b9a1e18e3b_9.0.30729.1_none_e163563597edeada:ulCRTx86/msvcp90.dll` | 572,928 (559.5 KB) | `871f979d70414c900b35e56222932daf` |
| `Windows/winsxs/x86_microsoft.vc90.crt_1fc8b3b9a1e18e3b_9.0.30729.1_none_e163563597edeada:ulCRTx86/msvcr90.dll` | 655,872 (640.5 KB) | `4d03ca609e68f4c90cf66515218017f8` |
| `Windows/winsxs/x86_microsoft.vc90.crt_1fc8b3b9a1e18e3b_9.0.30729.1_none_e163563597edeada:ulCRTx86/x86_Microsoft.VC90.CRT_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_6f74963e.cat` | 10,736 (10.5 KB) | `ebde33da7a45279efb57896e2b65dd78` |
| `Windows/winsxs/x86_microsoft.vc90.crt_1fc8b3b9a1e18e3b_9.0.30729.1_none_e163563597edeada:ulCRTx86/x86_Microsoft.VC90.CRT_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_6f74963e.manifest` | 1,857 (1.8 KB) | `c1eda860810e6299f690459006e4c655` |
| `Windows/winsxs/x86_Microsoft.VC90.CRT_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_6f74963e:dlCRTx86/msvcm90.dll` | 225,280 (220.0 KB) | `7b37f8ec25c9ad853e8126c1d0992201` |
| `Windows/winsxs/x86_Microsoft.VC90.CRT_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_6f74963e:dlCRTx86/msvcp90.dll` | 572,928 (559.5 KB) | `871f979d70414c900b35e56222932daf` |
| `Windows/winsxs/x86_Microsoft.VC90.CRT_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_6f74963e:dlCRTx86/msvcr90.dll` | 655,872 (640.5 KB) | `4d03ca609e68f4c90cf66515218017f8` |
| `Windows/winsxs/x86_microsoft.vc90.mfc_1fc8b3b9a1e18e3b_9.0.30729.1_none_dcc7eae99ad0d9cf:ulMFCx86/mfc90.dll` | 3,768,312 (3.6 MB) | `361a47591fd31ec99a9794b6541360a6` |
| `Windows/winsxs/x86_microsoft.vc90.mfc_1fc8b3b9a1e18e3b_9.0.30729.1_none_dcc7eae99ad0d9cf:ulMFCx86/mfc90u.dll` | 3,783,672 (3.6 MB) | `a76104d8d9aba3670fd3cea603d70ada` |
| `Windows/winsxs/x86_microsoft.vc90.mfc_1fc8b3b9a1e18e3b_9.0.30729.1_none_dcc7eae99ad0d9cf:ulMFCx86/mfcm90.dll` | 59,904 (58.5 KB) | `c38774421c7b64d2c23129a200c60f47` |
| `Windows/winsxs/x86_microsoft.vc90.mfc_1fc8b3b9a1e18e3b_9.0.30729.1_none_dcc7eae99ad0d9cf:ulMFCx86/mfcm90u.dll` | 59,904 (58.5 KB) | `db59cce916665d8c9a8a87198daede34` |
| `Windows/winsxs/x86_microsoft.vc90.mfc_1fc8b3b9a1e18e3b_9.0.30729.1_none_dcc7eae99ad0d9cf:ulMFCx86/x86_Microsoft.VC90.MFC_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_405b0943.cat` | 10,736 (10.5 KB) | `9147a7442d8f105f5686f78436bb07d1` |
| `Windows/winsxs/x86_microsoft.vc90.mfc_1fc8b3b9a1e18e3b_9.0.30729.1_none_dcc7eae99ad0d9cf:ulMFCx86/x86_Microsoft.VC90.MFC_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_405b0943.manifest` | 2,354 (2.3 KB) | `5ab0dfaf0a5a7d292b0aa07332bd3b13` |
| `Windows/winsxs/x86_Microsoft.VC90.MFC_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_405b0943:dlMFCx86/mfc90.dll` | 3,768,312 (3.6 MB) | `361a47591fd31ec99a9794b6541360a6` |
| `Windows/winsxs/x86_Microsoft.VC90.MFC_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_405b0943:dlMFCx86/mfc90u.dll` | 3,783,672 (3.6 MB) | `a76104d8d9aba3670fd3cea603d70ada` |
| `Windows/winsxs/x86_Microsoft.VC90.MFC_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_405b0943:dlMFCx86/mfcm90.dll` | 59,904 (58.5 KB) | `c38774421c7b64d2c23129a200c60f47` |
| `Windows/winsxs/x86_Microsoft.VC90.MFC_1fc8b3b9a1e18e3b_9.0.30729.1_x-ww_405b0943:dlMFCx86/mfcm90u.dll` | 59,904 (58.5 KB) | `db59cce916665d8c9a8a87198daede34` |
| `Windows/winsxs/x86_policy.9.0.microsoft.vc90.crt_1fc8b3b9a1e18e3b_9.0.30729.1_none_8550c6b5d18a9128:w909o6os\|ulpCRTx86/9.0.30729.1.cat` | 10,785 (10.5 KB) | `4cc390848d276a30f77aeb9426f51888` |
| `Windows/winsxs/x86_policy.9.0.microsoft.vc90.crt_1fc8b3b9a1e18e3b_9.0.30729.1_none_8550c6b5d18a9128:w909o6os\|ulpCRTx86/9.0.30729.1.policy` | 752 (752 B) | `cd7851c71796d284f746b12cba5c43a8` |
| `Windows/winsxs/x86_policy.9.0.microsoft.vc90.mfc_1fc8b3b9a1e18e3b_9.0.30729.1_none_7dd1e0ebd6590e0b:ylqwiwaj\|ulpMFCx86/9.0.30729.1.cat` | 10,785 (10.5 KB) | `cb0e0f1d3a5b2f7ca587a8cb8cbaf001` |
| `Windows/winsxs/x86_policy.9.0.microsoft.vc90.mfc_1fc8b3b9a1e18e3b_9.0.30729.1_none_7dd1e0ebd6590e0b:ylqwiwaj\|ulpMFCx86/9.0.30729.1.policy` | 752 (752 B) | `f02ba6922aa03c1225103851b026c157` |
| `zlib1.dll` | 81,920 (80.0 KB) | `8cbeda0e42e5d682a8d4c33b55c0519f` |

</details>

### `nand/` (2 files, 132.0 MB)

| File | Size | MD5 |
|---|---:|---|
| `ic902_NAND_Dump.bin` | 134,217,728 (128.0 MB) | `73f43c1ee58ef6aa18f0d636cbd80396` |
| `ic902_NAND_Dump_spare_area.bin` | 4,194,304 (4.0 MB) | `3dd0dcaf7fbc9365ae1c1b467aad787b` |

### `ybt250_1-710_y400_archive/` (4 files, 11.6 MB)

| File | Size | MD5 |
|---|---:|---|
| `readme.txt` | 2,391 (2.3 KB) | `cce208c38ebe81e4c9f70022681f4a77` |
| `RF Scout QSUM.pdf` | 1,478,129 (1.4 MB) | `8b4440e4aa9f354befddd77858298a07` |
| `YBT250.pdf` | 2,421,347 (2.3 MB) | `54979d721e3ffdcdc2932922ded57f22` |
| `YBT250K_upgrade_v1-710.arq` | 8,273,773 (7.9 MB) | `0b2b4e39bc0797d4608d2410bdf8e6fc` |

## Firmware, update packages, and device images (July 2026 batch)

283 files, 3.1 GB. Location: `new 7.21.2026`.

### `iDEN Files/` (280 files, 3.1 GB)

<details><summary>Show all files</summary>

| File | Size | MD5 |
|---|---:|---|
| `Blur_Version.55.12.25.XT626.SOLINC.en.US.zip` | 6,032,571 (5.8 MB) | `1a9431d469393b641dc88f5bf54fd672` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/iwhistler_update.zip` | 2,078,429 (2.0 MB) | `16585c86b6f12934b2ffa7713159e12c` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/META-INF/CERT.RSA` | 1,432 (1.4 KB) | `54c306fc134e3c9f0b806a4fdf944fdd` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/META-INF/CERT.SF` | 21,458 (21.0 KB) | `8bf33eb5749be752a19ff3e00110d4b9` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/META-INF/com/android/metadata` | 233 (233 B) | `28f8696932400d04be2df76b146b17ce` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/META-INF/com/google/android/update-binary` | 244,960 (239.2 KB) | `0c5bca861d8da34259734d8140bab1a7` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/META-INF/com/google/android/updater-script` | 131,258 (128.2 KB) | `4a5099a38648f44f251cfc0868d3f6d3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/META-INF/MANIFEST.MF` | 21,405 (20.9 KB) | `fc8dc7036e9d516e974cf5673fd1088c` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/metadata.gpb` | 149 (149 B) | `cbfe95e75af269e46cdaeaa734f6c3ed` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/boot.img.p` | 3,159,527 (3.0 MB) | `a283fff719e160c10563e381a0452fc2` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/AcousticWarning.apk.p` | 209 (209 B) | `05678345a0935469e4933b5c460da300` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/AdminFeedNotifier.apk.p` | 1,932 (1.9 KB) | `2b43de6c334da4e3fb4ba0a33d205c41` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/ApplicationsProvider.apk.p` | 1,892 (1.8 KB) | `85d98f815cf983b4a2e807ea85f49c9a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/AtCmd.apk.p` | 201 (201 B) | `433874962e7682d4104101fef251b528` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/AudioEffects.apk.p` | 1,933 (1.9 KB) | `eaeaf2b719a55a2d0ea42a96a13f9352` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/BackupRestoreConfirmation.apk.p` | 1,923 (1.9 KB) | `4016436d6f0b6359b680c721e6810918` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/BatteryReport.apk.p` | 203 (203 B) | `3449200863e168c41c06fe166317cb22` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Bluetooth.apk.p` | 1,937 (1.9 KB) | `ac654cab2ca264c08cea1dea421539a4` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/blur-services.apk.p` | 1,919 (1.9 KB) | `272b691f5edd02449788efb0aa21249d` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/blur-services.odex.p` | 3,373 (3.3 KB) | `c19713fcc0a4e4098222053376be93b2` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/BlurUpdater.apk.p` | 1,917 (1.9 KB) | `2d045cb6adb57401a4b8a8fdab9d1a61` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Browser.apk.p` | 1,976 (1.9 KB) | `d3a8846af2ddda171c7d3ece0794951a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Calculator.apk.p` | 1,929 (1.9 KB) | `73c477ba504aec2dc7c1f98f4bd60625` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/CalendarProvider.apk.p` | 1,929 (1.9 KB) | `0a74b2fda671c1254ad77bfb0a498371` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/CertInstaller.apk.p` | 1,903 (1.9 KB) | `31179d79b9199d227e30bd13fbf3d133` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/ChargeOnlyMode.apk.p` | 208 (208 B) | `1d6179b997b89a2d452c3f920e7d1cb6` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/CircleConfig.apk.p` | 206 (206 B) | `d100dc813fc7b2169c9b7b7efe767d4d` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Cmas.apk.p` | 1,943 (1.9 KB) | `a2e61fb706ad4531eb76ae5525b1f1ca` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Contacts.apk.p` | 1,932 (1.9 KB) | `35930b4a2cea8fd64a9fec377e969726` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/ContactsProvider.apk.p` | 1,926 (1.9 KB) | `5a56b831b62a0a2e83702ac8d8f5497b` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/ContextEngine.apk.p` | 2,083 (2.0 KB) | `e9559b93d568ffef80ed772a21180e54` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/DefaultContainerService.apk.p` | 1,901 (1.9 KB) | `b66025e4ce443b51c75e4e37bf2a543a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/DemoMode.apk.p` | 1,981 (1.9 KB) | `96cacab2c18218e18b74f78e3c45104e` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Dispatch.apk.p` | 1,922 (1.9 KB) | `ba80db4e1fe1bad6032437489b5640ea` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/DMService.apk.p` | 210 (210 B) | `d2701418e5ca410c12ef6d6bb7a4028f` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/DockService.apk.p` | 208 (208 B) | `81fa57624214b797b4403684da996248` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/DownloadProvider.apk.p` | 1,905 (1.9 KB) | `d0aa72d9c2f2fb23e56ff6286f60aac7` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/DownloadProviderUi.apk.p` | 1,945 (1.9 KB) | `9c233013639f987dc2f6d1ef2255ce14` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/DrmProvider.apk.p` | 1,898 (1.9 KB) | `7f03abdbce33c552831ddda5cd209b55` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/DupAccountCheck.apk.p` | 206 (206 B) | `ea72abd44ae68f2f49705d1232591f0a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/FileServices.apk.p` | 210 (210 B) | `52c5ec9ac81c9e8e501e87cdb02f66c9` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/FMRadioService.apk.p` | 1,899 (1.9 KB) | `01f121e452ebd56490927e0d859165e4` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Fota.apk.p` | 1,962 (1.9 KB) | `1ff836d0e9588d53b200081a64401b5f` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/GlobalUnplug.apk.p` | 206 (206 B) | `9110ee99de5a8e208d03168f6ac37c47` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/GoogleBackupTransport.apk.p` | 207 (207 B) | `f510cb53f1182cf3848527919b620c1c` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/HoloSpiralWallpaper.apk.p` | 1,925 (1.9 KB) | `81cd5bede6db6051300c5f16586289e8` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/HomeConfig.apk.p` | 216 (216 B) | `c654fc814eada021605b5009a41493bf` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/HostDeviceAgent.apk.p` | 205 (205 B) | `dfcf91d54be718462f284326b89c3cc3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/HTMLViewer.apk.p` | 1,926 (1.9 KB) | `988e003ee0f700d326693aa77145c2a3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/HttpPush.apk.p` | 205 (205 B) | `1d753e2c8e87a52c051c404edd8cc825` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/IdenRFControl.apk.p` | 1,944 (1.9 KB) | `217c003157f1e262d75b5251570c6b24` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/KeyChain.apk.p` | 1,932 (1.9 KB) | `a53c29d57489a2e9553bc72d2378ac16` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Lamina.apk.p` | 209 (209 B) | `e4ce07305c20a50b3c88faf7f9c9e25f` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/LatinIME.apk.p` | 2,899 (2.8 KB) | `4da9032771e64bce278e5665342a82df` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Launcher2.apk.p` | 2,236 (2.2 KB) | `80c4d30616bf8e7f2307eab4aedfac4c` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/LiveWallpapers.apk.p` | 1,983 (1.9 KB) | `f02fa00a6d0f7201407dbda40b87e3f2` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/LiveWallpapersPicker.apk.p` | 1,971 (1.9 KB) | `f544434182bcd99bae7ab6e49c663566` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MagicSmokeWallpapers.apk.p` | 1,917 (1.9 KB) | `4008f118fda317575e14c29fbd86e34a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MassStorageUnavailable.apk.p` | 1,926 (1.9 KB) | `27ff4517cc3d71f72ace4d71b47bc407` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MediaProvider.apk.p` | 1,940 (1.9 KB) | `1519566ea1dbc39c13908b550f65197e` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Messaging.apk.p` | 219 (219 B) | `e47fafafd5bf2c4722a75e8fd6915a25` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotCamera.apk.p` | 217 (217 B) | `22afe5170e61b14891310b6c47ee90d6` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotGallery2.apk.p` | 220 (220 B) | `538389dfe1a44bfca2110e64c1146db9` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotoAtCmdPlugin.apk.p` | 1,913 (1.9 KB) | `8d191d8372348aa80df7e137edf2e265` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotoAtCmdQcPlugin.apk.p` | 1,913 (1.9 KB) | `8428331c8bcc695e393f9432c6d085ba` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotoAtLauncher.apk.p` | 1,905 (1.9 KB) | `36906ef351980d663e3bdbc4daefcf69` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotoCalendar.apk.p` | 215 (215 B) | `244435cd2f543d41c061a94080959444` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotoDeskClock.apk.p` | 215 (215 B) | `44cbe7e636d204be226905739a7216d0` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotoEmail.apk.p` | 217 (217 B) | `688a1c1fcb0b34825ff212a3a222bf58` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotoEmailConfig.apk.p` | 201 (201 B) | `466ceeafd82327b74c430ba1a683b606` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotorolaSettingsProvider.apk.p` | 1,926 (1.9 KB) | `9c4a2155e26b66a6ffabf3eee303a9ea` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotoSignatureApp.apk.p` | 203 (203 B) | `0dfb7de716eb0e3987fb220e45224ccc` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/MotVpnService.apk.p` | 198 (198 B) | `78f9a0fadb8e6cf20f91b7035d648a27` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/oma1motService.apk.p` | 1,955 (1.9 KB) | `75d0cef607c9d2b4e3a9859b01e63821` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/OMADownload.apk.p` | 1,944 (1.9 KB) | `0a6143b54732834f77d4f290fccb8264` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/OMAProvisioning.apk.p` | 208 (208 B) | `88f3943d056449caa76ac40fbad9763e` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/OmegaPTT.apk.p` | 218 (218 B) | `73c87fbd7b91488f575c5269f5140552` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/OverlaySettingsProvider.apk.p` | 1,929 (1.9 KB) | `df5f93bb36e34d6251cd822f5a436152` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/PackageInstaller.apk.p` | 1,928 (1.9 KB) | `62a72cb46340699a0d566e9080febc35` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/PartnerBookmarksProvider.apk.p` | 1,955 (1.9 KB) | `94bb24f8325a2555599c97e32df25f3a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/PGPSDownloader.apk.p` | 206 (206 B) | `5f6d63e70e8923a532a15c8fb7408131` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Phone.apk.p` | 1,968 (1.9 KB) | `3b7be45b0d99d45f53c29b236d64f6c0` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Phone.odex.p` | 22,893 (22.4 KB) | `491c5f3204f3dd9454dc5168de6d90d5` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/PhoneAddons.apk.p` | 1,932 (1.9 KB) | `33e923b543b2d01f60cec979e2ae1671` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/PhoneConfig.apk.p` | 1,904 (1.9 KB) | `804bffaccbed109e4dad67a5efbe5937` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/PhotoEditor.apk.p` | 221 (221 B) | `b4e237d9478ef6432c7053978d156894` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/PreferredStorage.apk.p` | 204 (204 B) | `2bceec618373f4ad4b549297668c17c1` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/PreloadContacts.apk.p` | 205 (205 B) | `cbf7dc959b4a224a54c558b00ee69341` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/PrivInit.apk.p` | 198 (198 B) | `30dd49acb31905f05b978445039dcdf7` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Protips.apk.p` | 210 (210 B) | `4abefd616b3e706cbae66aafcd690afa` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/PushToTalk.apk.p` | 212 (212 B) | `b15ec8cbfb3d2a2ec31980963c444ebf` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Settings.apk.p` | 2,473 (2.4 KB) | `2b3e590ec59d7bc4665022078e440aba` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Setup.apk.p` | 1,959 (1.9 KB) | `3bc4c508c8a8ff11f0b80f8c3dd1379a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/SetupProvider.apk.p` | 1,935 (1.9 KB) | `5c0402e22f67f4586b4897490021fb14` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/SetupSettings.apk.p` | 1,936 (1.9 KB) | `a8728b197926b2338b1a644f95e4c78d` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/SharedStorageBackup.apk.p` | 1,932 (1.9 KB) | `13898374bd4fde3a131395f67a6dc5e2` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/SimManager.apk.p` | 208 (208 B) | `81aa0a682b83ba682c06ea1b05240c3a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/SmartActionFW.apk.p` | 203 (203 B) | `8243fd77e4b1b53d53776fd0296631b6` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/SmartActionMFW.apk.p` | 211 (211 B) | `8b7b0287311ff90fac0f489ded9a7a3b` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/SoundRecorder.apk.p` | 1,910 (1.9 KB) | `2ffbe0912cb5619819a990d9bc1716eb` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Stk.apk.p` | 1,935 (1.9 KB) | `f5a0a9d65ac66f40bd010319c60a757b` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/SystemUI.apk.p` | 2,814 (2.7 KB) | `850b74167b7f6153b7a6e5ced91437a1` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/TelephonyProvider.apk.p` | 1,940 (1.9 KB) | `30d325de1a4cbcac7a1e4bb40369ee26` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/TraceMode.apk.p` | 211 (211 B) | `c172f97e578b4e78d4d8225da9da77ab` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Upgrader.apk.p` | 204 (204 B) | `05994bb341457dcbaf640826393602ee` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/UserDictionaryProvider.apk.p` | 1,905 (1.9 KB) | `dafc2687479c651cab562a48876767ca` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/VisualizationWallpapers.apk.p` | 1,916 (1.9 KB) | `ac8968bfcb3dced1d0feff06ea041449` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/VpnClient.apk.p` | 215 (215 B) | `9eb574a094590996104fce1a86767f1b` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/VpnDialogs.apk.p` | 1,915 (1.9 KB) | `c2689d0e32262fd3873a3e5aee6a71f3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/WAPPushManager.apk.p` | 1,929 (1.9 KB) | `71c0db9a0b884440021829bfc751299d` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/Wiper.apk.p` | 1,896 (1.9 KB) | `6d6347aef406b70e1c0b6ed258944d8b` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/app/WiSLMeters.apk.p` | 206 (206 B) | `6d5c7fa2e2bd72d8f9164c94138aa67f` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/bin/debuggerd.p` | 159 (159 B) | `a00b68bb5c443492ed4b52d1ebcb52d5` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/bin/loc_api_app.p` | 158 (158 B) | `04845e26cb27905b856ba6954b8a4678` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/build.prop.p` | 196 (196 B) | `b51e05f8daaee30ae4a0ae7e324c1793` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/default.prop.p` | 148 (148 B) | `99d21d4b512644f178627fc42fc6e0b4` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/etc/qewl.jar.p` | 2,649 (2.6 KB) | `a3ef3b1035d97342da3b5ef964d19103` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/etc/security/otacerts.zip.p` | 189 (189 B) | `86d181cfadf7e4a0259acb5cdd604e7c` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/etc/security/suplcerts.bks.p` | 264 (264 B) | `91b7c89b635e46a15aaf9b9160b914ec` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/am.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/am.odex.p` | 171 (171 B) | `373e62b24af1fd386ebb86d960f83ad3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/android.policy.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/android.policy.odex.p` | 174 (174 B) | `40b1d746dc54216ee95fc8ab0bb9c664` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/android.test.runner.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/android.test.runner.odex.p` | 173 (173 B) | `bd70a22ae0fb92e6b874ac3caefd7891` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/apache-xml.jar.p` | 266 (266 B) | `1d931de6c0dc9f38d226e42309417f59` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/apache-xml.odex.p` | 179 (179 B) | `fd91023fd0429df8d5ea93cb92cb9670` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/blur-res.apk.p` | 1,925 (1.9 KB) | `3c4ba2ab54454646fa6f24b7a77cd08b` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/bmgr.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/bmgr.odex.p` | 169 (169 B) | `d9bff6e117fe1a7166f31438530ec739` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/bouncycastle.jar.p` | 197 (197 B) | `da92ad61dd9fc23ef760fd22eb2c8358` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/bouncycastle.odex.p` | 179 (179 B) | `03ee20fa536f42bee23392e74a5a08dc` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/bu.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/bu.odex.p` | 170 (170 B) | `85f6928489a2919e114520fd1c94dba6` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.android.location.provider.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.android.location.provider.odex.p` | 167 (167 B) | `eb2ba91fc1283083fd9fb5f7c0f04972` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.google.widevine.software.drm.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.google.widevine.software.drm.odex.p` | 166 (166 B) | `a98b11a91f12e525173b89065b8d2cc8` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.addressingwidget.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.addressingwidget.odex.p` | 174 (174 B) | `b39f3b492a0728a4ee4be6570a3804ee` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.customization.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.customization.odex.p` | 170 (170 B) | `4936b2314efe28183bd05980228d7c99` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.drm1.jar.p` | 197 (197 B) | `b015947dab01babaf1adc8135634cd26` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.drm1.odex.p` | 171 (171 B) | `cf57d9ad7e72795007b7c8571b34965b` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.encryption.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.encryption.odex.p` | 171 (171 B) | `3d583a302c038f670e29b6159d9bc93e` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.frameworks.jar.p` | 197 (197 B) | `9da5cbe7fe4ce97b743ceeada0b00ff2` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.frameworks.odex.p` | 179 (179 B) | `2e33ce8900be64d0f9b8ca9d272107ef` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.mdtaudio.jar.p` | 197 (197 B) | `4cd5159b5930a810a385d46b8dcca8f3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.mdtaudio.odex.p` | 176 (176 B) | `b8a6f3eba89b544c882bab453a843194` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.mime.jar.p` | 197 (197 B) | `b015947dab01babaf1adc8135634cd26` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.mime.odex.p` | 181 (181 B) | `c811812028603a1f8b4fda5dc2b310c0` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.ptt.common.jar.p` | 197 (197 B) | `4cd5159b5930a810a385d46b8dcca8f3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.ptt.common.odex.p` | 175 (175 B) | `8043aa08d0ec0aa4a59db3feaf5f6ffa` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.storage.jar.p` | 197 (197 B) | `4cd5159b5930a810a385d46b8dcca8f3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.storage.odex.p` | 167 (167 B) | `1e573994f026d9602de82a9f33bffb08` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.telephony.jar.p` | 197 (197 B) | `3db037388d1dfb711a545a612146beec` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.telephony.odex.p` | 174 (174 B) | `260ad59bb34c59400e556b442379d79f` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.widget.jar.p` | 197 (197 B) | `3db037388d1dfb711a545a612146beec` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.widget.odex.p` | 163 (163 B) | `2b94665d1eea4a0979c3e4d235caa801` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.xmp.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.android.xmp.odex.p` | 173 (173 B) | `a9c13805524d45d8217f5044076f20eb` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.app.admin.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.app.admin.odex.p` | 167 (167 B) | `547ae41d1512b1de3a8e010ca7738666` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.app.epm.jar.p` | 197 (197 B) | `b015947dab01babaf1adc8135634cd26` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.app.epm.odex.p` | 173 (173 B) | `4a00c72ea267449138e379d4e8525ce7` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.atcmd.base.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.atcmd.base.odex.p` | 176 (176 B) | `4f53760800007af3a21aa4412bc6b58c` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.atcmd.pluginMgr.jar.p` | 197 (197 B) | `2a202bd6e573e94089a7fe2111046d39` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.atcmd.pluginMgr.odex.p` | 168 (168 B) | `22f41d1c448c2f168a299673078c073b` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.blur.library.app.service.jar.p` | 216 (216 B) | `d82cd7aa5f1e3f99bb9a7c54ed562e82` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.blur.library.apputils.jar.p` | 217 (217 B) | `e79caf8d44f81c9bfbc52ff36b2d98cf` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.blur.library.mother.service.jar.p` | 211 (211 B) | `5b8206cf3ec8243060f791c7796d64c9` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.blur.library.serviceutils.jar.p` | 197 (197 B) | `4cd5159b5930a810a385d46b8dcca8f3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.blur.library.serviceutils.odex.p` | 175 (175 B) | `b71b0d0a1d6cf09d82ba76903845ee7e` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.calendarcommon.jar.p` | 197 (197 B) | `b015947dab01babaf1adc8135634cd26` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.calendarcommon.odex.p` | 180 (180 B) | `62be13f3a54a2251788ffa5120695b7e` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.frameworks.core.addon.jar.p` | 197 (197 B) | `18dc9284fbaf9f253d51bc1af98187e6` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.frameworks.core.addon.odex.p` | 175 (175 B) | `d0d6cd89afa4f712acd8b9a05286c69c` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.frameworks.core.checkin.jar.p` | 197 (197 B) | `b015947dab01babaf1adc8135634cd26` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.frameworks.core.checkin.odex.p` | 171 (171 B) | `78ce0bf1a61241f10627d5b9d2c10f76` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.motosignature.jar.p` | 197 (197 B) | `3db037388d1dfb711a545a612146beec` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.motosignature.odex.p` | 166 (166 B) | `38ad95a8050244733dc103d38f0d7002` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.qchat.library.utilities.jar.p` | 197 (197 B) | `4cd5159b5930a810a385d46b8dcca8f3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.qchat.library.utilities.odex.p` | 170 (170 B) | `687c65a566cb37fac2a3dfe632f037fd` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.ui3dv2.jar.p` | 197 (197 B) | `b015947dab01babaf1adc8135634cd26` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.ui3dv2.odex.p` | 175 (175 B) | `ca7826a06d07783a9abba0325b90628a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.vpn.ext.jar.p` | 197 (197 B) | `b015947dab01babaf1adc8135634cd26` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.motorola.vpn.ext.odex.p` | 163 (163 B) | `28d1d01fe2f4d2d77f877f5b81bbc6e3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.qualcomm.location.vzw_library.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/com.qualcomm.location.vzw_library.odex.p` | 174 (174 B) | `f4d85cadf9effae82c9c09996527d4a1` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/core-junit.jar.p` | 197 (197 B) | `1d9d1742e708dc69768cc3f7f32f3302` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/core-junit.odex.p` | 174 (174 B) | `598977934a1ced485630ae85e4c70c2f` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/core.jar.p` | 235 (235 B) | `6d2379b2b13552a9b358c7feb720a198` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/core.odex.p` | 185 (185 B) | `c56408d23707a6c76eeb8cf0b2af4254` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/ext.jar.p` | 1,304 (1.3 KB) | `f07531cb076638c72220cc7954cf9d08` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/ext.odex.p` | 181 (181 B) | `f14ec40cfc81933545222480471f237c` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/filterfw.jar.p` | 197 (197 B) | `4fd96a11c955701c46b0fbe617009b89` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/filterfw.odex.p` | 176 (176 B) | `17c4ceb0ec2e72fbed9e4b0dedf0aa88` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/framework-ext.jar.p` | 215 (215 B) | `3174bef495a67c8f40ffa06eb7f90e96` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/framework-ext.odex.p` | 183 (183 B) | `4df583e95dc8407b9b9410480c1a78f0` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/framework-res.apk.p` | 1,953 (1.9 KB) | `e50d20eed3949b0076872c615102c703` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/framework.jar.p` | 206 (206 B) | `94054dfb9d6ed64c33bfea5e5c88fbc9` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/framework.odex.p` | 178 (178 B) | `cf17f09cdbe5a5d690c6b01ab73926c0` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/ime.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/ime.odex.p` | 167 (167 B) | `0885f6c52123d9933eb26a03f6bbaeb0` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/input.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/input.odex.p` | 163 (163 B) | `9a33e8e28a1c53b70ba264f4c8ba7a5f` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/javax.obex.jar.p` | 197 (197 B) | `3db037388d1dfb711a545a612146beec` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/javax.obex.odex.p` | 174 (174 B) | `6f1eff45db12ead93e1792984a9798d5` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/jcifs-1.3.16.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/jcifs-1.3.16.odex.p` | 177 (177 B) | `5502c4b22cf2ff0cd16961745148187e` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/monkey.jar.p` | 197 (197 B) | `b015947dab01babaf1adc8135634cd26` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/monkey.odex.p` | 180 (180 B) | `c07486845b0f552dc3f0d2407dff548a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/moto-res.apk.p` | 1,940 (1.9 KB) | `5f634231c7ecc4f64a01e39cdf8901e2` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/pm.jar.p` | 197 (197 B) | `a18ea37ffdbba28cc3378fa7e42e4453` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/pm.odex.p` | 170 (170 B) | `1535c2cfb21777fca33faba70a950f80` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/services.jar.p` | 197 (197 B) | `4cd5159b5930a810a385d46b8dcca8f3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/services.odex.p` | 180 (180 B) | `32546f42bb265c0fc8aa530039073e49` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/svc.jar.p` | 197 (197 B) | `b015947dab01babaf1adc8135634cd26` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/framework/svc.odex.p` | 169 (169 B) | `8dd516eac274ca3140d034d4a6e70739` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/lib/libbcc.so.p` | 237 (237 B) | `8294c12d58e7bc1927556d1d97b0f8fb` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/lib/libchromium_net.so.p` | 175 (175 B) | `87563149df9e22dbfbc6014b4d861911` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/lib/libContextEnginejni.so.p` | 162 (162 B) | `7b7962291a1023b0cb7e92c876e20beb` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/lib/libjni_nwp.so.p` | 165 (165 B) | `e7724abd76095ed908c41c533d6319ba` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/lib/libquicksec.so.p` | 174 (174 B) | `37a5a1cc9264b22ede215cca50892da3` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/patch/system/lib/libwebrtc_audio_preprocessing.so.p` | 163 (163 B) | `6a46b8bd9d309eede71027ea4b9f925a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/recovery/etc/install-recovery.cfg` | 322 (322 B) | `649b1ccab536a9c53d5b194be4c4cc9a` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/recovery/recovery-from-boot.p` | 420,323 (410.5 KB) | `666891c62bb4517be7e5eee7720aabb9` |
| `Blur_Version.55.12.25.XT626.SOLINC.en.US/system/lib/libbcc.so.sha1` | 20 (20 B) | `ae2154b06dc7c1da8542e124df2d71fa` |
| `i1x/update.zip` | 18,102,451 (17.3 MB) | `6d030f21b1e2401da404f1f576d50d76` |
| `i465_rA40003_c020616_USR(A4_02_6)_Q844CXY_southern_linc_united_states_English.s19.gz` | 17,572,943 (16.8 MB) | `1327a4f42c69aad390f2cfe690667e0a` |
| `i465_rA40003_c020616_USR(A4_02_6)_Q844CXY_southern_linc_united_states_English.s19/i465_rA40003_c020616_USR(A4_02_6)_Q844CXY_southern_linc_united_states_English.s19` | 56,844,533 (54.2 MB) | `0f64e170ed8b9f304713f68308d85434` |
| `i576_r8E0004_c020616_USR(8E_02_11)_Q844CZK_southern_linc_united_states_English.s19.gz` | 17,319,568 (16.5 MB) | `b259eac3c05fb06c15cc7dfd84815e88` |
| `i576_r8E0004_c020616_USR(8E_02_11)_Q844CZK_southern_linc_united_states_English.s19/i576_r8E0004_c020616_USR(8E_02_11)_Q844CZK_southern_linc_united_states_English.s19` | 55,744,772 (53.2 MB) | `ba51798dd78d270ffe26f164bf4d5619` |
| `i680_rAA0002-rAB0002MS_c020616_USR(AA_02_9)_Q844DCF_southern_linc_united_states.s19.gz` | 59,806,248 (57.0 MB) | `5a3b580581f8d669c9458d09cf7dfa24` |
| `i680_rAA0002-rAB0002MS_c020616_USR(AA_02_9)_Q844DCF_southern_linc_united_states.s19/i680_rAA0002-rAB0002MS_c020616_USR(AA_02_9)_Q844DCF_southern_linc_united_states.s19` | 133,516,509 (127.3 MB) | `2b2a6a4e067e0e52917e9e98181dbe1b` |
| `i776_r8E0004_c020616_USR(8E_02_7)_Q844CYW_southern_linc_united_states_English.s19.gz` | 17,309,392 (16.5 MB) | `b144a95af067afa583f617582c4e2ee7` |
| `i776_r8E0004_c020616_USR(8E_02_7)_Q844CYW_southern_linc_united_states_English.s19/i776_r8E0004_c020616_USR(8E_02_7)_Q844CYW_southern_linc_united_states_English.s19` | 55,630,992 (53.1 MB) | `330d03e0353ebee7fe8856d334236f8c` |
| `i776w_r8E0004_c020616_USR(8E_02_4)_Q844CZL_southern_linc_united_states_English.s19.gz` | 17,295,949 (16.5 MB) | `abc5d9400d69b437a01a13696b529483` |
| `i856_rA60006-rA50002MS_c020616_USR(A6_02_6)_Q844CYF_southern_linc_united_states.s19.gz` | 59,632,544 (56.9 MB) | `b3d84a6f8fd9d766ab61b9af806fc691` |
| `i856w_rA60006-rA50002MS_c020616_USR(A6_02_4)_Q844DEH_southern_linc_united_states.s19.gz` | 59,850,683 (57.1 MB) | `3a9121e49740f33c452a84faf0a98782` |
| `i856w_rA60006-rA50002MS_c020616_USR(A6_02_4)_Q844DEH_southern_linc_united_states.s19/i856w_rA60006-rA50002MS_c020616_USR(A6_02_4)_Q844DEH_southern_linc_united_states.s19` | 132,722,522 (126.6 MB) | `3ea5f4d93e6f78d144a2bb42fc3c9408` |
| `iDENPhonebookManager.exe` | 27,727,919 (26.4 MB) | `07d1c760e08b416073bf6dfe9bf0d782` |
| `XT626_TA-24_SOLINC_fastboot.zip` | 374,977,853 (357.6 MB) | `632c19f06de9a4b5eb0da589a88d59bf` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/7x30_msimage.mbn` | 2,306,088 (2.2 MB) | `528f99fac1315ca3ae6d5052065c918f` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/7x30_recovery_bl.mbn` | 1,785,664 (1.7 MB) | `d312d5dc78c93cea200b013d69ccc6fe` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/adsp.mbn` | 6,292,776 (6.0 MB) | `a00567d13cfdd3bc9deec6bf9eb5db85` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/amss.mbn` | 23,056,384 (22.0 MB) | `3f539ea820faf5a68025909f4a5e2671` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/boot.img` | 4,719,912 (4.5 MB) | `7547ff72509eec753bdb9bdca7c626fa` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/cache.img.ext4` | 267,386,880 (255.0 MB) | `69a4715dc8d17e0fccb12d92552d8fbe` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/cdrom` | 62,915,880 (60.0 MB) | `f24723910fad65c9587fc0d189cda297` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/Darwin/fastboot` | 93,092 (90.9 KB) | `9ad0bc7167110c14f500b35d21182457` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/dbl.mbn` | 230,700 (225.3 KB) | `2fabfd1af3f9a7610538727deea6ebdd` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/device_tree.bin` | 8 (8 B) | `947d2d21386fcafb1bb17f517eb8bcb0` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/emmc_appsboot.mbn` | 66,856 (65.3 KB) | `84484f16ddf4f4941a73728e0317b674` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/emmc_appsboot.mbn.orignal` | 191,928 (187.4 KB) | `9d1fc27476b52804521812d0576e53f4` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/emmcbld.mbn` | 161,304 (157.5 KB) | `0c62aacf9149e773f038b7f5fa1b74e5` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/fastboot` | 159,876 (156.1 KB) | `fcfbdb1097f68f318d9997a932babc41` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/fat.bin` | 23,282,688 (22.2 MB) | `5d49f6963ede1c18783db75390ff4148` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/flashall.bat` | 7,388 (7.2 KB) | `33e474863f7b53b2ce898aabe21ffc09` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/flashall.sh` | 5,618 (5.5 KB) | `3437a1dce2c8c311a8e8beca9f7fe73b` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/Linux/fastboot` | 151,078 (147.5 KB) | `785d1aecc23be3efac0392174c1f46ed` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/logo.bin` | 1,048,576 (1.0 MB) | `0196d6d73ecc616c9d328fd87d4bde53` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/MPRG7x30.hex` | 453,759 (443.1 KB) | `52eebced620a60e7ca56aeb7ce6c8c0d` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/NV_RBU_plus_bp_flex_modem_bkp.bin` | 3,145,728 (3.0 MB) | `a9c49a10e4a7ea0f68de97a60eef7596` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/osbl.mbn` | 1,273,664 (1.2 MB) | `fc0ab5d9c9782865c793c556de794f5e` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/ota/fs_config` | 12,338 (12.0 KB) | `e9fc3a42450368ee9f37010f8d60dd13` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/ota/updater` | 244,960 (239.2 KB) | `0c5bca861d8da34259734d8140bab1a7` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/partition.bin` | 34,088 (33.3 KB) | `84f9354b18b52255ad544cd60bc4abda` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/partition_mbr_only.bin` | 512 (512 B) | `59874489520031f4b82461d3c9ff6b8b` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/persist.img.ext4` | 20,971,520 (20.0 MB) | `f8684c0861fd5e12a7178493411c2f8c` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/recovery.img` | 5,768,488 (5.5 MB) | `c0ff600e1d88718116606bd73fdd3ebb` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/svn.bin` | 524,288 (512.0 KB) | `ffaa5fe813850cc60d3dd97de757d939` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/system_part1.img.ext4` | 535,823,660 (511.0 MB) | `b6459483f0c14ad98f50bbc97e05fb2f` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/system_part2.img.ext4` | 160,433,452 (153.0 MB) | `56e0df7c56bb11413a1856943f4d8da9` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/tombstones.img.ext4` | 4,096,000 (3.9 MB) | `2d738f3a7deaa2cb489fedbdf1c0601c` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/userdata.img.ext4` | 1,081,081,856 (1.0 GB) | `2b7b41f5465f1dd51cf14fcb9d78425e` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/Windows/AdbWinApi.dll` | 96,256 (94.0 KB) | `47a6ee3f186b2c2f5057028906bac0c6` |
| `XT626_TA-24_SOLINC_fastboot/XT626_TA-24_SOLINC_fastboot/Windows/fastboot.exe` | 194,531 (190.0 KB) | `28f44bc1095f98f8b58ed40afff24f8c` |

</details>

### `iDEN Radio/` (3 files, 31.2 MB)

| File | Size | MD5 |
|---|---:|---|
| `adsp.mbn` | 6,292,776 (6.0 MB) | `a00567d13cfdd3bc9deec6bf9eb5db85` |
| `fat.bin` | 23,282,688 (22.2 MB) | `5d49f6963ede1c18783db75390ff4148` |
| `NV_RBU_plus_bp_flex_modem_bkp.bin` | 3,145,728 (3.0 MB) | `a9c49a10e4a7ea0f68de97a60eef7596` |

## Codeplugs

8 files, 3.3 MB. Location: `evidence/codeplugs`.

| File | Size | MD5 |
|---|---:|---|
| `i355-modified.dbf` | 564,998 (551.8 KB) | `ec09cfbc1f4d7de006dd4adb25a04b0c` |
| `i355-original.dbf` | 564,998 (551.8 KB) | `512a00776055f388a626e05beeb4450e` |
| `i415-modified.dbf` | 564,158 (550.9 KB) | `820acc78b920a14132fb9e268d955762` |
| `i415-original.dbf` | 564,158 (550.9 KB) | `a4d739ae1eea1d20637dbcc771e78764` |
| `i686-modified.dbf` | 570,962 (557.6 KB) | `6ebfde7fc2193cb4e2e58061f985d8da` |
| `i686-original.dbf` | 570,962 (557.6 KB) | `3932ec49192833ef2b390a7cba048d79` |
| `i930-modified-OMAP.dbf` | 7,196 (7.0 KB) | `cff80026f396850cbdc6cb06289a2740` |
| `i930-original-OMAP.dbf` | 7,196 (7.0 KB) | `cff80026f396850cbdc6cb06289a2740` |

## Vendor software and drivers

197 files, 1.1 GB. Location: `vendor/apps`.

| File | Size | MD5 |
|---|---:|---|
| `Carrier 20+Depot 20.7z` | 118,487,028 (113.0 MB) | `72517e1a1651d8a46ef6c117205d4cc3` |
| `IDEN Lab Rss 23.7z` | 13,650,299 (13.0 MB) | `3e7f0e48e92cf2f6c078d216ce45250d` |
| `iDEN_i355_R4A.01.04_UU-R01.01.03.exe` | 34,434,808 (32.8 MB) | `f5c71bbd1bd90db0be2a618369e54b4e` |
| `iDEN_i365_i365IS_R01.00.04_UU.exe.crdownload` | 70,553,336 (67.3 MB) | `06c074fffcda76eabc8a86e7dbdf10e0` |
| `iDEN_i365_i365IS_R01.00.05_UU.exe` | 46,457,945 (44.3 MB) | `caf8bc2878592af5f7339e71dc94c205` |
| `iDEN_i9_Ferrari_R01.00.05_UU.exe` | 94,269,310 (89.9 MB) | `6beff24c5e9bda9095ac6966c389ab7f` |
| `iDEN_i9_Miollo_R01.00.05_UU.exe` | 134,800,620 (128.6 MB) | `a0e1fa88a5761d2335f02e5ac16c1d70` |
| `iDEN_i9_R01.00.05_UU.exe` | 242,481,042 (231.2 MB) | `c685380be68cf54c938d248487d1c186` |
| `iDEN_i9_R01.01.02_CAR_UU.exe` | 84,225,253 (80.3 MB) | `0a1622c35c7d7d823812e82bb62bb1fc` |
| `iDENi325ISUU_R1A0110_R040100.exe` | 45,117,386 (43.0 MB) | `d11310bb09e9b826cf1fd86d0b8118cc` |
| `iDENi930MR_UpgradeUtility.zip` | 48,707,348 (46.5 MB) | `85b72f0329f0fcef63d06e154e5c037c` |
| `iDENi930MRUpgradeUtility.7z` | 26,748,085 (25.5 MB) | `c66b44b69c69285f8ad85ab17d1956bf` |
| `iDENPhonebookManager.exe` | 27,727,919 (26.4 MB) | `07d1c760e08b416073bf6dfe9bf0d782` |
| `Motorola_Mobile_Drivers_v6.4.0.zip` | 6,224,087 (5.9 MB) | `f1c70ee4c4ecc82264525d85c50bbc42` |
| `Winusb_D3XX_Release_1.4.0.1 (1).zip` | 14,613,658 (13.9 MB) | `d21291b4ab213549c3d5304be61cf343` |
| `Winusb_D3XX_Release_1.4.0.1 (2).zip` | 14,613,658 (13.9 MB) | `d21291b4ab213549c3d5304be61cf343` |
| `Winusb_D3XX_Release_1.4.0.1.zip` | 14,613,658 (13.9 MB) | `d21291b4ab213549c3d5304be61cf343` |
| `zadig-2.9.exe` | 5,334,088 (5.1 MB) | `780c870c02706aa64ab00d3fc0bfef43` |

### `Carrier 20+Depot 20/` (53 files, 122.0 MB)

<details><summary>Show all files</summary>

| File | Size | MD5 |
|---|---:|---|
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/_INST32I.EX_` | 297,989 (291.0 KB) | `e69e71765d982275679ea0cba6dd332c` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/_ISDel.exe` | 27,648 (27.0 KB) | `17b2090fb102634bd1324342933856d3` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/_Setup.dll` | 34,816 (34.0 KB) | `ecacc9ab09d7e8898799fe5c4ebbbdd2` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/_sys1.cab` | 181,565 (177.3 KB) | `b2fecefa9144920a87f0128bf2254be9` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/_sys1.hdr` | 3,905 (3.8 KB) | `07d00be8e0328f93328a3dbdabaf0a6d` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/_user1.cab` | 394,375 (385.1 KB) | `22994b1c082a67fbb79e75513be2847b` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/_user1.hdr` | 5,044 (4.9 KB) | `76260b38c50b9f7a07986c08d009a74a` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/Carrier Readme.txt` | 13,930 (13.6 KB) | `aa7164cc02055e75c9132ae91e69f16f` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/DATA.TAG` | 103 (103 B) | `b93d28fb239df2c11bee9405c497dde2` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data1.cab` | 2,665,778 (2.5 MB) | `8a07d8137f228117774078ee0400b9a0` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data1.hdr` | 53,611 (52.4 KB) | `0949e164440034ca709eb35a35d14676` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data10.cab` | 3,985,790 (3.8 MB) | `0c97bcf2224fc90f175c5888d3dd1de0` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data11.cab` | 3,989,290 (3.8 MB) | `81df26c43a0e82edbc50430d8c479da2` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data12.cab` | 3,988,571 (3.8 MB) | `27335bf6ef44510d2d75d2a90671c368` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data13.cab` | 3,989,585 (3.8 MB) | `fe767b5a62ecb88bc208c273791cad3c` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data14.cab` | 3,986,923 (3.8 MB) | `135d1afd5f4e9ec6b8971413833d79ff` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data15.cab` | 3,986,595 (3.8 MB) | `39fc254bad7ed4dc631814dcb85a7236` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data16.cab` | 3,990,466 (3.8 MB) | `5c5778a651e8def922066bd543cda28c` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data17.cab` | 3,990,736 (3.8 MB) | `afb92e334fbca0a3522e3674d3a0a089` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data18.cab` | 3,986,595 (3.8 MB) | `3503111a868e6973e6ed75073825a8f5` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data19.cab` | 3,986,595 (3.8 MB) | `c77496acc211e324d4167570ae79574e` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data2.cab` | 3,991,016 (3.8 MB) | `0a683e473e04cd16f4c1263baec876cb` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data20.cab` | 3,986,595 (3.8 MB) | `3be2fb4d9ba22f97611be670998d39a1` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data21.cab` | 3,986,595 (3.8 MB) | `57d84d63c77df75f8c28f71c0ca97007` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data22.cab` | 3,986,595 (3.8 MB) | `46368abb39d34fc75e3f63d1fc42bf2a` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data23.cab` | 3,986,595 (3.8 MB) | `d4077a3d233468de571d650106e006ac` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data24.cab` | 3,986,595 (3.8 MB) | `5aaa28177f601564925e58d50f08d5ed` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data25.cab` | 3,986,426 (3.8 MB) | `82cdd9d187f315a75e2120d50247b7d6` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data26.cab` | 3,994,606 (3.8 MB) | `d64e5bf86d19ca52e88adf98097c4564` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data27.cab` | 3,985,483 (3.8 MB) | `d63f3f183b25d3d1cc1b996cb31d158c` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data28.cab` | 3,985,077 (3.8 MB) | `e3b7f2af1fd6d779d5c7a3419798f773` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data29.cab` | 3,991,309 (3.8 MB) | `277115f789028dc347d2c58c87f8bd6f` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data3.cab` | 3,992,469 (3.8 MB) | `eecafbbcd9aadffa2f65c850be7a2039` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data30.cab` | 3,990,944 (3.8 MB) | `d96d00f6225eacc1a8ddc6765f9998dc` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data31.cab` | 3,987,162 (3.8 MB) | `e50b25779fb704535459cf0fa488cd54` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data32.cab` | 3,985,640 (3.8 MB) | `d4709711a65c68408305f672a6767f01` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data33.cab` | 143,655 (140.3 KB) | `3bf0c12fed37b5dd6faee69a3891edf4` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data4.cab` | 3,984,402 (3.8 MB) | `8c40e44c3bda22cc1c759c4732fd6fd7` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data5.cab` | 3,988,848 (3.8 MB) | `c36e8f6adc13f04b3d7c1d9ad630e55c` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data6.cab` | 3,992,420 (3.8 MB) | `17460b5d904b91f45e3a67032ff326ca` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data7.cab` | 3,988,010 (3.8 MB) | `aaf970d8ce4feba6c192665440526aa8` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data8.cab` | 3,987,487 (3.8 MB) | `9e431b908df32660ce9b8785920bf2cf` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/data9.cab` | 3,988,132 (3.8 MB) | `7d3b6d1755d1ba064e92935d7bc225e1` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/lang.dat` | 4,679 (4.6 KB) | `cccaae5c8a23eae65df80531a235f6e8` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/layout.bin` | 1,973 (1.9 KB) | `859bb1552f901439249c90a08fa81df5` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/os.dat` | 450 (450 B) | `478f65a0b922b6ba0a6ce99e1d15c336` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/setup.bmp` | 143,526 (140.2 KB) | `cfbfe22c495fcf6a54a88894880ad81b` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/Setup.exe` | 71,680 (70.0 KB) | `1e013f8d89f59ce39c7fa9bc8bd3a166` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/SETUP.INI` | 115 (115 B) | `18f5165b9c8792e1504ec71dbbbd08dd` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/setup.ins` | 81,763 (79.8 KB) | `7fcbb66c9e57b05bce8e2e71a0de3a02` |
| `Carrier 20+Depot 20 by jgangsta/Carrier_R01_16_20/setup.lid` | 49 (49 B) | `1b79748e93a541cc1590505b6c72828a` |
| `Carrier 20+Depot 20 by jgangsta/Super Depot Patch 20.zip` | 88,540 (86.5 KB) | `e264db6a94d0128d23fedd3ce2334ef4` |
| `Carrier 20+Depot 20 by jgangsta/Super Depot Patch 20/Super Depot Patch 20.exe` | 93,184 (91.0 KB) | `fb529fc1704a325d508fb383b6cbd40a` |

</details>

### `FTD3XX_Driver/` (3 files, 175.4 KB)

| File | Size | MD5 |
|---|---:|---|
| `FTD3XX.dll` | 144,768 (141.4 KB) | `3a17442511d8ff7477a97f4bd252d3e5` |
| `FTD3XXWU.cat` | 11,076 (10.8 KB) | `8b13aad9b2d5994484e9b6da2c15dbbf` |
| `FTD3XXWU.Inf` | 23,724 (23.2 KB) | `ae444ed16d2f5b954016ecabb9a174c2` |

### `IDEN Lab Rss 23/` (116 files, 21.6 MB)

<details><summary>Show all files</summary>

| File | Size | MD5 |
|---|---:|---|
| `.vs/iDEN M3 RSS/v14/.suo` | 3,584 (3.5 KB) | `230193fc904f92cda247fa5f16590148` |
| `102264812` | 7,168 (7.0 KB) | `173b18cb7e1eb7c9439a7be5953e76d0` |
| `ap.cfg` | 84,564 (82.6 KB) | `b438143e4977ba45e28f2085d1067809` |
| `Backup.dbf` | 570,962 (557.6 KB) | `ebc95ebdcb1349807f7803c6c1c5ab08` |
| `bdm.cfg` | 27,811 (27.2 KB) | `6780380a58fbfb9a77732306824dcae5` |
| `bdm1.cfg` | 2,532 (2.5 KB) | `261dd8c91acbdcb5f7924b8fd825f93b` |
| `ceutil.dll` | 24,654 (24.1 KB) | `5008e2564f58848a167259883be617c8` |
| `Codeplug2.dbf` | 564,998 (551.8 KB) | `827b92719f0bafce5c60135e986d8c9c` |
| `cond1003.cfg` | 524,428 (512.1 KB) | `3fd48e3a707b0989dc5803cac3df71cd` |
| `CSD/Avantel Colombia/csd070228.s19` | 26,888 (26.3 KB) | `e2c02ad1fda52e8d13934ba3bee950c4` |
| `CSD/Avantel Colombia/csd070609.s19` | 26,692 (26.1 KB) | `0960826caacbcc4ed2b443ba9ea66149` |
| `CSD/Boost/csd270228.s19` | 26,888 (26.3 KB) | `0d323bf76e4a7b95f67ef07942f2cf6c` |
| `CSD/Boost/csd270609.s19` | 26,692 (26.1 KB) | `1364000b1ae7e25f006a2f99cf6de4a2` |
| `CSD/Default/csd000228.s19` | 26,888 (26.3 KB) | `8bf08a426cd6f9dbe7555ebcff2e8144` |
| `CSD/Default/csd000609.s19` | 26,692 (26.1 KB) | `8c267ca47f1ea68ae3caf2400c6f238a` |
| `CSD/DNA Comms/csd200228.s19` | 26,888 (26.3 KB) | `c18a9a881772969085f527671dcae5b8` |
| `CSD/DNA Comms/csd200609.s19` | 26,692 (26.1 KB) | `28012ab4d35346a6d6350e9025b75e27` |
| `CSD/IMX Philippines/csd130228.s19` | 26,888 (26.3 KB) | `ba24d7fb49e83b4861dca865271c1cd3` |
| `CSD/IMX Philippines/csd130609.s19` | 26,692 (26.1 KB) | `38aa74e37154a53ed3c58ead87ac2b45` |
| `CSD/Jordan Xpress/csd300228.s19` | 26,888 (26.3 KB) | `3ac5b8afdd3d46e5011d00dee2584d81` |
| `CSD/Jordan Xpress/csd300609.s19` | 26,692 (26.1 KB) | `4862171ae232154c2c72a3ac227abcc9` |
| `CSD/KSA Saudi Arabia/csd170228.s19` | 26,888 (26.3 KB) | `175a52d1f1ab671b9f693649f8e5a022` |
| `CSD/KSA Saudi Arabia/csd170609.s19` | 26,692 (26.1 KB) | `acb68b6f7bfcc06a477e85eae394b90e` |
| `CSD/KTP Korea/csd090228.s19` | 26,888 (26.3 KB) | `50023471bb6888f964a96df5b7d5dfad` |
| `CSD/KTP Korea/csd090609.s19` | 26,692 (26.1 KB) | `91ec643b812cd39fb08e22e086d81adc` |
| `CSD/MIRS Israel/csd100228.s19` | 26,888 (26.3 KB) | `1b0f4ad9ada245b3c10473ba0b5aba2e` |
| `CSD/MIRS Israel/csd100609.s19` | 26,692 (26.1 KB) | `98729dbeb3aa42a515ad86d0b2ca0d29` |
| `CSD/Motorola 900MHz United States/csd960228.s19` | 26,888 (26.3 KB) | `47b7eefefdf182dd1639b30b1179c04f` |
| `CSD/Motorola 900MHz United States/csd960609.s19` | 26,692 (26.1 KB) | `2918190adcc4ea37f3d3785d5370fb82` |
| `CSD/Motorola MM 900 United States/csd950228.s19` | 26,888 (26.3 KB) | `7f99c727930f2484e69831d88bbf4344` |
| `CSD/Motorola MM 900 United States/csd950609.s19` | 26,692 (26.1 KB) | `ce5541e21dcfc3bbc5968c49f773649c` |
| `CSD/Motorola MM United States/csd980228.s19` | 26,880 (26.2 KB) | `311109f68a62a741d755be31db89a693` |
| `CSD/Motorola MM United States/csd980609.s19` | 26,684 (26.1 KB) | `64de78f861fa4231e889937aa06d27d8` |
| `CSD/Motorola NEXTEL United States/csd970228.s19` | 26,888 (26.3 KB) | `67c76cc7d565853bbd3a3880e7843241` |
| `CSD/Motorola NEXTEL United States/csd970609.s19` | 26,692 (26.1 KB) | `fa695b0d8057f9fc9248f4cba63d55b0` |
| `CSD/Motorola Test United States/csd990228.s19` | 26,888 (26.3 KB) | `fc6d84ec6fc9fa19f2056c84ece0a7c2` |
| `CSD/Motorola Test United States/csd990609.s19` | 26,692 (26.1 KB) | `03f1892c39dcf8ba3db50002d4c7e3ae` |
| `CSD/Movilink Argentina/csd040228.s19` | 26,888 (26.3 KB) | `d0ff088219eaa947f73600989ccd6376` |
| `CSD/Movilink Argentina/csd040609.s19` | 26,692 (26.1 KB) | `6267c033d86a216a0bae2f015811db25` |
| `CSD/NeoWorld United States/csd210228.s19` | 26,888 (26.3 KB) | `6d76e1c61e83270ec2452914ea85ac6c` |
| `CSD/NeoWorld United States/csd210609.s19` | 26,692 (26.1 KB) | `a86e68db80bb96c5568df4041b3f0ae0` |
| `CSD/NexNet/csd190228.s19` | 26,888 (26.3 KB) | `b32c246ccac1c9dcd7c76f5f141448a6` |
| `CSD/NexNet/csd190609.s19` | 26,692 (26.1 KB) | `805fc2e2c69ec8e10c1c14699d19637d` |
| `CSD/NEXTEL Argentina/csd030228.s19` | 26,888 (26.3 KB) | `3439764a9679fdd0688f418927c18fb6` |
| `CSD/NEXTEL Argentina/csd030609.s19` | 26,692 (26.1 KB) | `38b35434b545110db172addf57b67336` |
| `CSD/NEXTEL Brazil/csd050228.s19` | 26,888 (26.3 KB) | `90e5dd7e55c968f6e1d8e0cc8cd177a4` |
| `CSD/NEXTEL Brazil/csd050609.s19` | 26,692 (26.1 KB) | `5bf56ac7fea640f71b70a958747d2be6` |
| `CSD/NEXTEL Mexico/csd110228.s19` | 26,888 (26.3 KB) | `ef460453d012e9b23efdee7be0f6a589` |
| `CSD/NEXTEL Mexico/csd110609.s19` | 26,692 (26.1 KB) | `341ab63aa00431e8c096f67415a6087d` |
| `CSD/NEXTEL Peru/csd120228.s19` | 26,888 (26.3 KB) | `904f52448ab389beefcbdea0c0c85083` |
| `CSD/NEXTEL Peru/csd120609.s19` | 26,692 (26.1 KB) | `7704aa017607b913be6a8c069f8973e6` |
| `CSD/NEXTEL United States/csd010228.s19` | 26,888 (26.3 KB) | `bc2487344ca14ac2cc1d008c414bba58` |
| `CSD/NEXTEL United States/csd010609.s19` | 26,692 (26.1 KB) | `ef14161b5327a8a145cfefc56df3e95a` |
| `CSD/Ozitel Australia/csd160228.s19` | 26,888 (26.3 KB) | `66dd853f418e4660b42a7068b6c5a957` |
| `CSD/Ozitel Australia/csd160609.s19` | 26,692 (26.1 KB) | `f7435a698245a159e991d78729c5816e` |
| `CSD/Pacific Wireless United States/csd180228.s19` | 26,888 (26.3 KB) | `5a9af60766e1a710c2bad614e984ab14` |
| `CSD/Pacific Wireless United States/csd180609.s19` | 26,692 (26.1 KB) | `c0fac94831a28adcb2a9d7ad7c41f901` |
| `CSD/PTC Saudi Arabia/csd330228.s19` | 26,888 (26.3 KB) | `abd1297b319e26b38934b414d62d4ef6` |
| `CSD/PTC Saudi Arabia/csd330609.s19` | 26,692 (26.1 KB) | `b1f18316c13aa80400351b809140521a` |
| `CSD/Singtel Singapore/csd140228.s19` | 26,888 (26.3 KB) | `b6e054a47721513754699e48a1602c63` |
| `CSD/Singtel Singapore/csd140609.s19` | 26,692 (26.1 KB) | `a8fa3af547c41d6e2e64620ef563207c` |
| `CSD/Sinolink China/csd080228.s19` | 26,888 (26.3 KB) | `4caaa59b83edd5aaf3f125936f760bc7` |
| `CSD/Sinolink China/csd080609.s19` | 26,692 (26.1 KB) | `130f84863c5eec57f2f090bb9dde8be4` |
| `CSD/Southern Linc United States/csd020228.s19` | 26,888 (26.3 KB) | `802c077681fb89db6e63c7cb44a09b85` |
| `CSD/Southern Linc United States/csd020609.s19` | 26,692 (26.1 KB) | `0844db0423fe5fdc393c2dae64944670` |
| `CSD/Star Singapore/csd150228.s19` | 26,888 (26.3 KB) | `5d5b3b513d0323a0cc77dee5790cee01` |
| `CSD/Star Singapore/csd150609.s19` | 26,692 (26.1 KB) | `dfc3fa29e2a50a80a9ddb158b0d17438` |
| `CSD/Telus/csd060228.s19` | 26,888 (26.3 KB) | `6674b36e6252a264cfb639038f4fb3ec` |
| `CSD/Telus/csd060609.s19` | 26,692 (26.1 KB) | `a38038524dda6b40a86390de21305197` |
| `CSD/Tricom Panama/csd220228.s19` | 26,888 (26.3 KB) | `0435425d33adfa2dff6ace8959938933` |
| `CSD/Tricom Panama/csd220609.s19` | 26,692 (26.1 KB) | `dfe16d25e9fe830b8c21a091cb751bc0` |
| `fdi.dll` | 49,152 (48.0 KB) | `6e785e754cc0ee7d37edf840bb59c9fb` |
| `G2OT60as.dll` | 81,920 (80.0 KB) | `19c25881d6e2f255e9b91efdc485bdfd` |
| `i686-backup.dbf` | 570,962 (557.6 KB) | `dff15f56e483512c73aa053068ea0bbc` |
| `i860-mom-phone-backup.dbf` | 562,766 (549.6 KB) | `b17967a57b05ebd239b4c762ed87863d` |
| `iCL.dll` | 120,320 (117.5 KB) | `430700c6bbc22ca02484b6f7c1bbcb60` |
| `iDEN Lab RSS.hlp` | 595,723 (581.8 KB) | `2738d1ee5678d9c98e49abf250db7cef` |
| `iDEN M3 RSS.exe` | 368,640 (360.0 KB) | `0ef0abb590a19a4951e24f3d061fe492` |
| `iDEN M3 RSS.GID` | 53,744 (52.5 KB) | `b3e8c26bd60196e52a2b01c5b71aee11` |
| `iDEN M3 RSS.hlp` | 595,723 (581.8 KB) | `2738d1ee5678d9c98e49abf250db7cef` |
| `iDEN_PST.DLL` | 65,536 (64.0 KB) | `98477bb96ac10dd6bb92c2df312d9f0d` |
| `iplcomm.dll` | 86,016 (84.0 KB) | `c56dbce5e593305607f51378f16e6891` |
| `irl.dll` | 1,526,272 (1.5 MB) | `9d032374f90d62132e733e85cebbd8d3` |
| `iulcomm.dll` | 45,056 (44.0 KB) | `4e2511971fcc3f0960ab900cb69d4842` |
| `iUSBMon.dll` | 81,920 (80.0 KB) | `304b3b7b9e26ea926a3a538e19a38163` |
| `mfc42.dll` | 995,383 (972.1 KB) | `32e8e1ea0e66e276e0366d5b5d258600` |
| `Msvcrt.dll` | 271,632 (265.3 KB) | `2ed73c4f9be8e3866693ec6aff06f26a` |
| `odbc32.dll` | 200,704 (196.0 KB) | `71f04dbb791e27719bacbbd4ab6f2d9d` |
| `odbcint.dll` | 90,112 (88.0 KB) | `562f780f852d60aa1b11a5fbea6a6695` |
| `og70as.dll` | 1,642,496 (1.6 MB) | `571009a9540b697c8d209735d5f78ed2` |
| `opl.dll` | 86,016 (84.0 KB) | `7cc3b29ad59eb5323568a81e8443f0e9` |
| `OSC60as.dll` | 172,032 (168.0 KB) | `a3ba3ee7fb2454458b2fb6553b6214e6` |
| `p4901ke0.s19` | 63,244 (61.8 KB) | `38844c9a45c10d5c306ddf4152be5ede` |
| `p6801ke0.s19` | 67,804 (66.2 KB) | `d406f2896308051fac1fd1a6cf36f326` |
| `p6901ke0.s19` | 48,140 (47.0 KB) | `354b1afdd00f1af852da3c49245ef516` |
| `rapi.dll` | 77,900 (76.1 KB) | `028fb75c7d7ca7585d758797982ba198` |
| `RCEMKRNL.S19` | 610 (610 B) | `37cfdb9a7e28cd9e9b1bcb36f71f45bb` |
| `Readme.txt` | 15,491 (15.1 KB) | `a9140fbadb8752889e32cc269a1e4b7f` |
| `Res.dll` | 32,768 (32.0 KB) | `05e1f5d2d7537165717163a5b991615c` |
| `rss01.cfg` | 24,040 (23.5 KB) | `dd2c4edd9246cd09596436448bb55c3e` |
| `rss02.cfg` | 138,540 (135.3 KB) | `26098bd952e32be6cd7bce82c60571fd` |
| `rss03.cfg` | 52,033 (50.8 KB) | `473b99fa852b42033458d6c6d75fa32d` |
| `rss04.cfg` | 289,978 (283.2 KB) | `0046973e085bb00c746b764e727b63a6` |
| `rss05.cfg` | 183,184 (178.9 KB) | `8d9a84e29b0991ee49226178884de794` |
| `rss07.cfg` | 64,412 (62.9 KB) | `9f02ccce8737c125523288c2f16ffa89` |
| `rss08.cfg` | 644,395 (629.3 KB) | `316936917b16619cf1d779e003120da4` |
| `rss09.cfg` | 5,223,420 (5.0 MB) | `a81d8170e2f188a45006a1147995af08` |
| `rss0A.cfg` | 2,920,251 (2.8 MB) | `dbaf49d62a2d9c2ffb8de27e8240b559` |
| `RSSClient.exe` | 5,976 (5.8 KB) | `65d327a493049a805176c4aec6e4c5f1` |
| `RSSResC.dll` | 565,248 (552.0 KB) | `6cedf645ba286e849af2dc1b99b4df05` |
| `SharedUI.dll` | 163,840 (160.0 KB) | `60120640b42a8320726dd869807c9e50` |
| `sirfflashm.dll` | 102,400 (100.0 KB) | `470a15f48fafb12d725e431adee1b653` |
| `USBCheck.dll` | 24,576 (24.0 KB) | `7627605b0f0cd934ae78874031dd3ac5` |
| `WINFINAL.S19` | 5,628 (5.5 KB) | `920532f3d57447f630355efbde7e7702` |
| `zeuskrnl.s19` | 144,477 (141.1 KB) | `6a26bafab7dba088471ce13ba3b39b28` |
| `zlib1.dll` | 81,920 (80.0 KB) | `8cbeda0e42e5d682a8d4c33b55c0519f` |

</details>

### `iDEN USB Driver/` (7 files, 711.1 KB)

| File | Size | MD5 |
|---|---:|---|
| `DrvInstLog.txt` | 0 (0 B) | `d41d8cd98f00b204e9800998ecf8427e` |
| `mdmiden.inf` | 26,988 (26.4 KB) | `905f99bd20bb407edfaaadd904f011a9` |
| `p2k.sys` | 38,912 (38.0 KB) | `137e20f75102ed639b11417c9f779ee6` |
| `p2k_iden.inf` | 2,587 (2.5 KB) | `4b4b429eb05b2ae8d65e6fc13484ea4d` |
| `Q816843_WXP_SP2_x86_ENU.exe` | 286,056 (279.4 KB) | `e182fa50b1ed80b3497ae75a126e407c` |
| `usbser.sys` | 24,192 (23.6 KB) | `569ecf031c32ae099f2dc0cc3d3eb334` |
| `WindowsXP-KB822603-x86-ENU.exe` | 349,472 (341.3 KB) | `e0d5c5176bf114666139c3f6c94519ee` |

## Documentation

304 files, 378.4 MB. Location: `vendor/documentation`.

### `7-8-2026/` (10 files, 5.3 MB)

| File | Size | MD5 |
|---|---:|---|
| `Firmware manipulation guide_Motorola - Legacy Portable Computing Wiki.html` | 81,857 (79.9 KB) | `668f1511e38f4291a7f516d0d5f038b9` |
| `Firmware manipulation guide_Motorola - Legacy Portable Computing Wiki_files/cc-by-sa.png` | 1,377 (1.3 KB) | `4e6a15046d32b401fccda95380b131c0` |
| `Firmware manipulation guide_Motorola - Legacy Portable Computing Wiki_files/load(1).php` | 46,128 (45.0 KB) | `1661aaebfd4b24b6cc74ac7f8e79e7a5` |
| `Firmware manipulation guide_Motorola - Legacy Portable Computing Wiki_files/load(2).php` | 9,788 (9.6 KB) | `11f36b17c0bc750d778b48f3ef1e0c3a` |
| `Firmware manipulation guide_Motorola - Legacy Portable Computing Wiki_files/load.php` | 254,651 (248.7 KB) | `21529e35c4a537d7b0bd7af93b3fc129` |
| `Firmware manipulation guide_Motorola - Legacy Portable Computing Wiki_files/LPCwiki_wordmark.svg` | 594 (594 B) | `fab1c33fe8f80f58f958b575c3d557ce` |
| `Firmware manipulation guide_Motorola - Legacy Portable Computing Wiki_files/matomo.js` | 67,976 (66.4 KB) | `b032bad4d0d4a7048ffb383d9ecca10c` |
| `Firmware manipulation guide_Motorola - Legacy Portable Computing Wiki_files/mediawiki_compact.svg` | 3,517 (3.4 KB) | `cef1d777642ed7bce0f47fd3e91fe681` |
| `Firmware manipulation guide_Motorola - Legacy Portable Computing Wiki_files/Powered_by_Miraheze_(no_box).svg` | 35,406 (34.6 KB) | `899f18bdbb2bb0febab28c1f5db950b7` |
| `motorolaidencellularacc.pdf` | 5,080,821 (4.8 MB) | `bbaff19c4cbc4a30da8fe67183d97dce` |

### `ARIB_STD-32A/` (67 files, 59.6 MB)

<details><summary>Show all files</summary>

| File | Size | MD5 |
|---|---:|---|
| `key_pages_png/F1_p001.png` | 101,033 (98.7 KB) | `a3bcb1804ac0476d24408edf3514d854` |
| `key_pages_png/F1_p003.png` | 362,296 (353.8 KB) | `34b6dd734c54364c1e9f421a2aca8cec` |
| `key_pages_png/F1_p004.png` | 239,820 (234.2 KB) | `ef89cbd584b4ea4c124b1d160c78681e` |
| `key_pages_png/F1_p005.png` | 229,075 (223.7 KB) | `353b7d01a807e3cdc18201ff6cc07412` |
| `key_pages_png/F1_p006.png` | 287,421 (280.7 KB) | `ddce985a90cf817618d134954b0a5df6` |
| `key_pages_png/F1_p007.png` | 44,686 (43.6 KB) | `731f3099c331723ae73870eb3d8eb93b` |
| `key_pages_png/F1_p030_body20.png` | 279,872 (273.3 KB) | `534b4dce694e2b58a0136ed9bf6c67eb` |
| `key_pages_png/F1_p031_body21.png` | 180,459 (176.2 KB) | `967df5f9d86b11c547d68c00b723aa48` |
| `key_pages_png/F1_p032_body22.png` | 366,452 (357.9 KB) | `252cbc4d4329c4952a39e50864f0a599` |
| `key_pages_png/F2_p001_body-7.png` | 104,740 (102.3 KB) | `8ec86a264bcad6c57fa4f88f1761c838` |
| `key_pages_png/F2_p003_body-5.png` | 252,195 (246.3 KB) | `b9dec169375aef5c6386b49a24926bc6` |
| `key_pages_png/F2_p004_body-4.png` | 317,490 (310.0 KB) | `dc80fedaa821eaabf09b92fcb0f006e6` |
| `key_pages_png/F2_p005_body-3.png` | 47,430 (46.3 KB) | `3dd5590d2b7b166077715ffc641ab506` |
| `key_pages_png/F2_p025_body17.png` | 197,500 (192.9 KB) | `66339746c9205ae210bd35c195ceecac` |
| `key_pages_png/F2_p026_body18.png` | 201,016 (196.3 KB) | `ba6d29c3eaae70d04273ce1270d7b9a0` |
| `key_pages_png/F2_p027_body19.png` | 253,578 (247.6 KB) | `c6f47ac214d3c6a4476dbf5c037f5401` |
| `key_pages_png/F2_p028_body20.png` | 303,285 (296.2 KB) | `a3eab576b47f5b317a2fc6849f38a908` |
| `key_pages_png/F2_p029_body21.png` | 218,144 (213.0 KB) | `732602ce197d980300d66408753f58ca` |
| `key_pages_png/F2_p030_body22.png` | 257,284 (251.3 KB) | `d2bc04ce09020ca06497eaed3ff0e074` |
| `key_pages_png/F2_p031_body23.png` | 166,499 (162.6 KB) | `8b1df303781fda6057cf1d198ffd3fd5` |
| `key_pages_png/F2_p032_body24.png` | 359,950 (351.5 KB) | `187b2caaec5c8e9df2e44194d09c7e02` |
| `key_pages_png/F2_p033_body25.png` | 216,013 (211.0 KB) | `f202f52ddc172792388f3e1bfef2d678` |
| `key_pages_png/F2_p034_body26.png` | 197,669 (193.0 KB) | `1ad89d9c8487b995bd5a646f19a947f9` |
| `key_pages_png/F2_p035_body27.png` | 207,321 (202.5 KB) | `b030eb9ea014219f3b0e9c1a8287c9d9` |
| `key_pages_png/F2_p036_body28.png` | 221,009 (215.8 KB) | `110011f4443032e274587a26270984d4` |
| `key_pages_png/F2_p044_body36.png` | 243,505 (237.8 KB) | `dc30d140115d94868cb963e2c9d30fba` |
| `key_pages_png/F2_p045_body37.png` | 174,039 (170.0 KB) | `c2c644dcfbc847e1e36fb59f9d76a77c` |
| `key_pages_png/F2_p046_body38.png` | 243,921 (238.2 KB) | `bd89708a5dc0512dad8b054816bbd818` |
| `key_pages_png/F2_p047_body39.png` | 234,595 (229.1 KB) | `a01bf70da85480060543bddcf305217b` |
| `key_pages_png/F2_p048_body40.png` | 235,552 (230.0 KB) | `4f180b677c24f79dde907c93c572b5c6` |
| `key_pages_png/F2_p049_body41.png` | 258,936 (252.9 KB) | `26cb2c042a3e863a4f63c58a3ace1f45` |
| `key_pages_png/F2_p050_body42.png` | 240,813 (235.2 KB) | `0cc393c0a52a2f42d1912fca24a3f82f` |
| `key_pages_png/F2_p053_body45.png` | 269,500 (263.2 KB) | `caff44fbe06c86c65a4624669997dd4b` |
| `key_pages_png/F2_p054_body46.png` | 180,693 (176.5 KB) | `032eb0eaa6a9d5d8e070c2a71c381bd1` |
| `key_pages_png/F2_p055_body47.png` | 181,571 (177.3 KB) | `1f6cb4908705a0ac062b6ecf08606e56` |
| `key_pages_png/F2_p056_body48.png` | 226,389 (221.1 KB) | `b2337336550e9ecc6e90ff120eeb3b13` |
| `key_pages_png/F2_p057_body49.png` | 205,662 (200.8 KB) | `a6f4d0c2fcb4e00acc4c50b32419d5e1` |
| `key_pages_png/F2_p058_body50.png` | 215,827 (210.8 KB) | `5faaf404c0d54c4b4ea75cb4c00dffd7` |
| `key_pages_png/F2_p059_body51.png` | 233,066 (227.6 KB) | `45c41ddabf565786b6fec3c5c12b6b3e` |
| `key_pages_png/F2_p060_body52.png` | 249,452 (243.6 KB) | `87ab1f1607229e5f0352505f5c2b94b4` |
| `key_pages_png/F2_p061_body53.png` | 155,832 (152.2 KB) | `91866b0e2a1a9ad5ca4b319ed7aa3a92` |
| `key_pages_png/F2_p062_body54.png` | 196,435 (191.8 KB) | `1404c5fb0ad21fac384961c392d99328` |
| `key_pages_png/F2_p063_body55.png` | 206,595 (201.8 KB) | `5489a66fde61becdeaadf0998b768995` |
| `key_pages_png/F2_p064_body56.png` | 220,611 (215.4 KB) | `280284bd4af88481cafe0ce9456f7da6` |
| `key_pages_png/F2_p065_body57.png` | 181,184 (176.9 KB) | `3680ad0232c02c74c892a65d225726df` |
| `key_pages_png/F2_p066_body58.png` | 184,399 (180.1 KB) | `d1bfffe2f277721243db7f26365b7f8f` |
| `key_pages_png/F2_p067_body59.png` | 181,072 (176.8 KB) | `0845f5f9b90655f8c8d2d101062aa694` |
| `key_pages_png/F2_p068_body60.png` | 185,436 (181.1 KB) | `11e769f11eb43ed1f751093654f3c278` |
| `key_pages_png/F2_p069_body61.png` | 152,604 (149.0 KB) | `a90673558d43d04fa274c8b10bc889bd` |
| `key_pages_png/F2_p070_body62.png` | 215,301 (210.3 KB) | `8ec010b0685d9cded2866dae5f276587` |
| `key_pages_png/F2_p071_body63.png` | 275,406 (269.0 KB) | `b9a489999d1164e2329b1d569bf31d33` |
| `key_pages_png/F2_p072_body64.png` | 340,225 (332.3 KB) | `e969e204c75d75944572f5fdf395cec0` |
| `key_pages_png/F2_p073_body65.png` | 292,233 (285.4 KB) | `3a14c294ffbb1abaa0bfc5ec4a6f4de5` |
| `key_pages_png/F2_p074_body66.png` | 234,500 (229.0 KB) | `3e129f23b4f25728321abc8517e9db74` |
| `key_pages_png/F2_p075_body67.png` | 197,723 (193.1 KB) | `ec57fcd55dcc87f9a08bc967347ee6bc` |
| `key_pages_png/F2_p076_body68.png` | 209,103 (204.2 KB) | `f47cf729e96a9b6bb6d475a1624a02a6` |
| `key_pages_png/F2_p077_body69.png` | 166,060 (162.2 KB) | `55fe7c9b416cc366d57abfcd293e5b38` |
| `key_pages_png/F2_p078_body70.png` | 228,140 (222.8 KB) | `873a408dd644c941e3e28e6c2be6c1e9` |
| `Keysight_5990-3598EN_N6149A_TechnicalOverview.pdf` | 759,752 (741.9 KB) | `932d4c30e13cb31d39e4ec26ce4ea754` |
| `Keysight_N6149-90001_9018-02447_UsersProgrammersReference.pdf` | 8,831,835 (8.4 MB) | `2130b8b15d5fea2a7610a31fa4eb98cc` |
| `Keysight_N6149-90002_MeasurementGuide_Aug2014.pdf` | 1,458,480 (1.4 MB) | `170059a689c783edb92ef8bd326a4839` |
| `RCR-STD-32A_Fascicle1_PART1_DigitalMCA_EN_1995_decrypted.pdf` | 23,005,868 (21.9 MB) | `4518d4e8e8c74dd14ea961749b97e207` |
| `RCR-STD-32A_Fascicle1_winOCR.txt` | 529,897 (517.5 KB) | `583cde53470bcd841562ffbd27b4b28c` |
| `RCR-STD-32A_Fascicle2_PART2_DigitalJSMR_EN_1995_decrypted.pdf` | 14,657,439 (14.0 MB) | `02fa611f9d4162d2bcbfdca6889281e1` |
| `RCR-STD-32A_Fascicle2_winOCR.txt` | 356,026 (347.7 KB) | `bea940bbdebc5e4b9bbfbcb9e2ae8a1e` |
| `research_report_2026-09-18.md` | 27,698 (27.0 KB) | `ba88c6c1e1ea0a2faf19f5ad9a1750ec` |
| `std32_sync_check_result_2026-09-18.json` | 49,603 (48.4 KB) | `5e68d19e6f27baf8a611fb36fc55a518` |

</details>

| File | Size | MD5 |
|---|---:|---|
| `bandmaps_decoded.txt` | 112,663 (110.0 KB) | `735cf2652a18c70156c259ee65f81792` |
| `FSM_iDEN_i530_A4_BW_68P80400P65-O.pdf` | 1,423,362 (1.4 MB) | `fa0c12abc613fe32d0a13b26c90ba149` |
| `FSM_iDEN_i930_A4_BW_68P80401P03-O.pdf` | 2,849,236 (2.7 MB) | `d35fb0a4442c85c32083c83174026d23` |
| `gen-3-site-controller.pdf` | 2,040,501 (1.9 MB) | `2bf17e7fa359f65be0e7d4ab46a16c73` |
| `Gen2 Base Radio Manual.pdf` | 1,837,420 (1.8 MB) | `cb7dccf3aecee79f8ae181015da091bc` |
| `Gen2 Base Radio Pictures.pdf` | 537,804 (525.2 KB) | `b436250364f00d9d05d03e8af4e77308` |
| `i580-field-service-manual.pdf` | 3,435,508 (3.3 MB) | `f70c8ae1f0c0202e8db282050d7cb3a9` |
| `i920-i930_FSM_6880401P04-A.pdf` | 2,640,379 (2.5 MB) | `d97199603a0db9fde0cf2bada65163e0` |
| `iDEN EBTS MM.pdf` | 75,849 (74.1 KB) | `e61668b44115d18329d75287cf758f6d` |
| `iDEN EBTS SC.pdf` | 2,813,925 (2.7 MB) | `e35cedaf3a5571dd391d0ab6a228733a` |
| `iDEN EBTS TG.pdf` | 2,014,062 (1.9 MB) | `d9ad0bd12868ce7513945fe2b64becb0` |
| `iDEN EBTS Vol1.pdf` | 7,679,381 (7.3 MB) | `984f7b355e737c4eb73aa05b30c86f73` |
| `iDEN EBTS Vol2.pdf` | 7,094,996 (6.8 MB) | `6e05112eb0b12b11179d02e1644d39a2` |
| `iDEN EBTS Vol3.pdf` | 11,988,646 (11.4 MB) | `e41d5e9557671e60112ac2a29ae4bc86` |
| `iDEN EBTS.pdf` | 3,979,275 (3.8 MB) | `ea957bcd59c1d75aaccb6963c302c2b5` |
| `iDEN TO.pdf` | 2,741,787 (2.6 MB) | `adb50d844665766e8579a6cd7005e8b7` |
| `iDEN_EBTS_Vol1.txt` | 1,057,976 (1.0 MB) | `167ef4f5d83810f9780d3e1b88a61a12` |
| `iDEN_EBTS_Vol2.txt` | 665,616 (650.0 KB) | `b0434c4618a4203f8372db609b311129` |
| `iDEN_EBTS_Vol3.txt` | 1,411,875 (1.3 MB) | `47385fc547c2ef3545dc8c99d0a68e4f` |
| `iden_lawsuit.docx` | 207,043 (202.2 KB) | `e82220dce1a16b461ad6c4e33bd8bf54` |
| `iden_TO.txt` | 356,407 (348.1 KB) | `5c6e483426e3966ef76715ecd4b8826f` |
| `Lands_ROW_Motorola_R56_2005_manual.pdf` | 10,116,552 (9.6 MB) | `1efef854f210563e2781abe793ed35f0` |
| `MNSC140CORE.pdf` | 11,831,561 (11.3 MB) | `6ac7428347c00602bf62b49800d6c3a9` |
| `RadioFrame-BTS-Users-Manual-773308.pdf` | 2,597,464 (2.5 MB) | `583fc3cf195df92fdb7658d586d3f7c1` |
| `SM_i897_A4_C.pdf` | 4,357,633 (4.2 MB) | `d313c6d736829b217c3c797b93eb2843` |
| `SYS01_MotorolaGSM_Mobis_Info.pdf` | 1,082,096 (1.0 MB) | `51dc8a3f9ba8adc2a9d48343cc9daac8` |

### `patents/` (197 files, 217.0 MB)

<details><summary>Show all files</summary>

| File | Size | MD5 |
|---|---:|---|
| `sweep_2026-07-23/ADJACENT/CA2459874_Motorola_Method_and_apparatus_for_sharing_a_slot.pdf` | 1,038,053 (1013.7 KB) | `f395cbbb3eb072adaa5d9193c02b37b3` |
| `sweep_2026-07-23/ADJACENT/CA2509458_Motorola_Digital_communication_system_having_impr.pdf` | 2,234,531 (2.1 MB) | `4f388155b778356cf0fcea9b1e4b6175` |
| `sweep_2026-07-23/ADJACENT/EP0663737A2_mobile_to_mobile_radio.pdf` | 374,818 (366.0 KB) | `64ef58e5dc117fbe574be56c3a3b97d2` |
| `sweep_2026-07-23/ADJACENT/JP2004282750A_Motorola_iDEN_split3to1_SDB_subslot_sharing.pdf` | 111,691 (109.1 KB) | `ca0db31821f632b553150378332a3e78` |
| `sweep_2026-07-23/ADJACENT/JP4185003B2_Motorola_SDB_split3to1_slotformat.pdf` | 94,641 (92.4 KB) | `1df93c35fb4bfea995ff53b32b571706` |
| `sweep_2026-07-23/ADJACENT/JP4185132B2_Motorola_iDEN_split3to1_shared_SDB_handover.pdf` | 97,331 (95.0 KB) | `fee14245f3f64a80f4920574d8987928` |
| `sweep_2026-07-23/ADJACENT/JP4485684B2_Motorola_iDEN_SDB_packetdata_generation_ARQ.pdf` | 72,581 (70.9 KB) | `84a8e601f71be443dfd014486d16ed6a` |
| `sweep_2026-07-23/ADJACENT/KR100764530B1_Motorola_Digital_communication_system_having_impr.pdf` | 758,241 (740.5 KB) | `c1be7c6a6f3b27ac8782e471669f1c37` |
| `sweep_2026-07-23/ADJACENT/KR100833810B1_Motorola_Digital_communication_system_having_impr.pdf` | 884,936 (864.2 KB) | `dbc17209c61b8047c7c0db573da2b24f` |
| `sweep_2026-07-23/ADJACENT/KR20040111460A_Motorola_Data_channel_procedure_for_systems_emplo.pdf` | 67,790 (66.2 KB) | `99300d890931f881f28667674200d487` |
| `sweep_2026-07-23/ADJACENT/US20020186678A1_halfduplex_message_collision.pdf` | 1,189,099 (1.1 MB) | `0e344bdec58b10760ad5dab905368773` |
| `sweep_2026-07-23/ADJACENT/US20030105625_Motorola_VSELP_I6-I12_classABC_bitcounts_PREGRANT-DUP-of-US6671518.pdf` | 765,371 (747.4 KB) | `2f6a18a66ba5266c8473d0db0699aabc` |
| `sweep_2026-07-23/ADJACENT/US20030123400_Motorola_iDEN_uplink_training_cellsiteID.pdf` | 1,336,045 (1.3 MB) | `daa162a1dfc6229694b028ba6a1671c6` |
| `sweep_2026-07-23/ADJACENT/US20030236093_Motorola_interurban_dispatch_private_call.pdf` | 728,993 (711.9 KB) | `a7dec072b6dbdc07a982f451227737de` |
| `sweep_2026-07-23/ADJACENT/US20040120303_Motorola_iDEN_colorcode_A1pub_DUP_of_US6873614.pdf` | 1,867,618 (1.8 MB) | `5fcc3392d18ab387a19288b8da3310fc` |
| `sweep_2026-07-23/ADJACENT/US20040127173_Motorola_iDEN-talkaround-dualmode-envelope-tracking-PA.pdf` | 484,050 (472.7 KB) | `edff29bb567670d0b6c4088e0f4d6847` |
| `sweep_2026-07-23/ADJACENT/US20040146009A1_Motorola_iDEN_subslot_evenodd_frame_measurement_window.pdf` | 817,596 (798.4 KB) | `8f523b9bbca4e1c9ec12d8b112837094` |
| `sweep_2026-07-23/ADJACENT/US20040165560_Motorola_iDEN_I6_I12_vocoder_VD_frame_cadence.pdf` | 775,975 (757.8 KB) | `c5681e8f2f2044a21bcac9a1c97c3575` |
| `sweep_2026-07-23/ADJACENT/US20040179501_Motorola_iDEN_slot_descriptor_block_sharing.pdf` | 963,232 (940.7 KB) | `074b358b174407fa5d019d02dc01dbc9` |
| `sweep_2026-07-23/ADJACENT/US20040190663A1_Motorola_iDEN_talkaround_FSK_sync_acquisition.pdf` | 1,204,307 (1.1 MB) | `fd96b485b47752b2621393b751d5dfd7` |
| `sweep_2026-07-23/ADJACENT/US20040203811_Motorola_inbound-channel-grant-diversity.pdf` | 1,013,184 (989.4 KB) | `49f81bfd65483330643a9eed45fb1883` |
| `sweep_2026-07-23/ADJACENT/US20040218685_Motorola_deinterleave-diversity-combine-memory-opt.pdf` | 741,608 (724.2 KB) | `3c4ae394d98de45bb04108ca58db0897` |
| `sweep_2026-07-23/ADJACENT/US20040218699_Motorola_directmode_preamble_acquisition.pdf` | 1,653,800 (1.6 MB) | `9833ed168c89cc16b5779b975939bbbb` |
| `sweep_2026-07-23/ADJACENT/US20040242248A1_Motorola_wideband-parallel-scan-acquisition-registration.pdf` | 1,269,646 (1.2 MB) | `eceac3ac7697330a27bf8fdcd010835b` |
| `sweep_2026-07-23/ADJACENT/US20040246938_Motorola_iDEN_SDB_comfort-noise-fill-slots.pdf` | 695,413 (679.1 KB) | `3b4100e2b16c004f26bcad521c9f8e27` |
| `sweep_2026-07-23/ADJACENT/US20040264586A1_Motorola_WiDEN_multicarrier_time_offset_PAPR.pdf` | 827,189 (807.8 KB) | `7f5e311f3ba7bbc432cb2422b9a4acfa` |
| `sweep_2026-07-23/ADJACENT/US20050026582_Motorola_stopwaveform_8FSK_teardown.pdf` | 1,024,677 (1000.7 KB) | `4ab6f62fcb21d10281785545a1f72dad` |
| `sweep_2026-07-23/ADJACENT/US20050026598_Motorola_SDB_5byte_temp_control_channel.pdf` | 1,043,794 (1019.3 KB) | `25e36acfa008a23a4184ba90e51d16f7` |
| `sweep_2026-07-23/ADJACENT/US20050054375A1_receiver_management.pdf` | 1,363,704 (1.3 MB) | `08263aa8e38f1c6a68d46f7cf5ccbff1` |
| `sweep_2026-07-23/ADJACENT/US20050125176_Motorola_freq-timing-error-est-pilot-channel-characterization.pdf` | 1,587,005 (1.5 MB) | `bca606c9aa294e05e671411179a7af37` |
| `sweep_2026-07-23/ADJACENT/US20050268201_Motorola_WiDEN_EBSN_sequence_number_tracking.pdf` | 1,336,625 (1.3 MB) | `94436b54f267219a08b12edcbfb15461` |
| `sweep_2026-07-23/ADJACENT/US20060062319_Motorola_iDEN_phy_symbol_encryption.pdf` | 1,504,406 (1.4 MB) | `9ddf6378d7cd0b77fd6f8b1175f70e25` |
| `sweep_2026-07-23/ADJACENT/US20060141961_Motorola_slot-control-block-inventory.pdf` | 1,299,001 (1.2 MB) | `49032a44410a8ae9490d4a5df25c9163` |
| `sweep_2026-07-23/ADJACENT/US20060269065_Motorola_securePTT_cryptosync_AMBE2_VCPframing.pdf` | 1,225,205 (1.2 MB) | `712b897fb8ddccd665306a7c83fcd85e` |
| `sweep_2026-07-23/ADJACENT/US20060281480_Motorola_iDEN_AMBE2_VCP_frame_cryptosync.pdf` | 1,343,647 (1.3 MB) | `6355f22ad43b9fba493c5f3d50f0dafa` |
| `sweep_2026-07-23/ADJACENT/US20080108358A1_Motorola_SDB_4bit_colorcode_bestserver.pdf` | 1,177,830 (1.1 MB) | `13c8fbdc1bfc3c08c7115f4c86cddd02` |
| `sweep_2026-07-23/ADJACENT/US20080132297_Motorola_paging-slot-SDB-pilot-powersave.pdf` | 961,564 (939.0 KB) | `20e0087258da90d7f25fe044ebe0ca0e` |
| `sweep_2026-07-23/ADJACENT/US20090214035_Motorola_MOTOtalk_PID_FHseed_sync_slot_encryption.pdf` | 982,650 (959.6 KB) | `9e9942dd9ac5a3a3690f27b52769a1e1` |
| `sweep_2026-07-23/ADJACENT/US20100136988_MotorolaSolutions_directmode_callsetup_PRE_SYNC_ACK.pdf` | 811,179 (792.2 KB) | `d81bb04ec08d268426e52cb22eb17348` |
| `sweep_2026-07-23/ADJACENT/US20110128894A1_Motorola_directmode_callsetup_ACK_PID_dup_of_US8228826.pdf` | 1,377,861 (1.3 MB) | `3c930a5119a2887db3cf2f1414c6a54e` |
| `sweep_2026-07-23/ADJACENT/US20120135725A1_MotorolaSolutions_directmode_latejoin_frame_taxonomy.pdf` | 1,715,810 (1.6 MB) | `005849e14b8131b08afa284f06fa5438` |
| `sweep_2026-07-23/ADJACENT/US20120155566_MotorolaSolutions_MOTOtalk_repeater_wakeup_DUPE-of-US8565145.pdf` | 1,208,308 (1.2 MB) | `2f432728e93a89b4ae405386a011177e` |
| `sweep_2026-07-23/ADJACENT/US20150071329_MotorolaSolutions_FHSS_random_permutation_late_entry.pdf` | 1,403,560 (1.3 MB) | `6df957fb6a338bdeff7846eee4706ad7` |
| `sweep_2026-07-23/ADJACENT/US4672601_Motorola_dispatch-interconnect-trunking-ISW-OSW.pdf` | 1,747,941 (1.7 MB) | `77c1dd47c2295758832c29572dd09e5f` |
| `sweep_2026-07-23/ADJACENT/US4817157_Motorola_VSELP_vector_excitation_codebook.pdf` | 2,003,476 (1.9 MB) | `1db79e4edd4fab3b30c8080ce9b8cff1` |
| `sweep_2026-07-23/ADJACENT/US4896361_Motorola_VSELP_vector-sum_codebook.pdf` | 1,697,247 (1.6 MB) | `2bea44a7acbebde1e4f716b61fec4e77` |
| `sweep_2026-07-23/ADJACENT/US4977589_Motorola_trunked-access-callrequest-grant-busy-queue.pdf` | 1,056,809 (1.0 MB) | `a8f60b42abcc902d857771ed95a54359` |
| `sweep_2026-07-23/ADJACENT/US4979188_Motorola_preMIRS_dispatch_TDM_slot_protocol.pdf` | 2,118,831 (2.0 MB) | `106a64abae85c0e6fd69ac77c1617c8d` |
| `sweep_2026-07-23/ADJACENT/US5103465_Motorola_MSBC_symbol_clock_recovery.pdf` | 693,641 (677.4 KB) | `40128b413ca8554ce7051e8979cadd50` |
| `sweep_2026-07-23/ADJACENT/US5111483_Motorola_pilot-aided-TCM-viterbi-metric.pdf` | 842,646 (822.9 KB) | `b504329e31730aee9439491f803b08b2` |
| `sweep_2026-07-23/ADJACENT/US5113394_Motorola_TDMA_repeater_slot_regeneration.pdf` | 854,760 (834.7 KB) | `5e326c275761ed0de80a1c040a5605c0` |
| `sweep_2026-07-23/ADJACENT/US5134635_Motorola_16QAM_softdecision_bitmetrics_CSI.pdf` | 677,352 (661.5 KB) | `c08c9f9a4ed49b919b7224ece95e130f` |
| `sweep_2026-07-23/ADJACENT/US5140615_Motorola_pilot_symbol_MRC_16QAM_demod.pdf` | 459,831 (449.1 KB) | `90c8c1106aa765f1168b8aa74a060ae5` |
| `sweep_2026-07-23/ADJACENT/US5170413_Motorola_QUAD16QAM_pilot_sync_linkmargin_handoff.pdf` | 1,317,201 (1.3 MB) | `793f9849834f288bdea2d9432730a86d` |
| `sweep_2026-07-23/ADJACENT/US5241545_Motorola_DAMPS_multisample_DSSW_CDVCC_correlation.pdf` | 1,457,415 (1.4 MB) | `ea4977d09c37b00a2694b838e5aa8933` |
| `sweep_2026-07-23/ADJACENT/US5272724_Motorola_multicarrier_sync_matched_filter_bank.pdf` | 899,792 (878.7 KB) | `e027c42ce9be691417926a14340527ae` |
| `sweep_2026-07-23/ADJACENT/US5287387_Motorola_windowed-clipping-PAPR-Quad16QAM-TX.pdf` | 451,321 (440.7 KB) | `69d801a4e757216ca803e8a7879cbb00` |
| `sweep_2026-07-23/ADJACENT/US5381449_Motorola_QAM_PAPR_reduction.pdf` | 4,016,928 (3.8 MB) | `b510e92276fe8d3e8b3db3fb924e3e73` |
| `sweep_2026-07-23/ADJACENT/US5396656_Motorola_RX_conjugate_imbalance_estimator.pdf` | 974,113 (951.3 KB) | `8042b1b7eaf072d7d06412f23a737b5b` |
| `sweep_2026-07-23/ADJACENT/US5406588_Motorola_SQE_distortion_mitigation.pdf` | 1,154,879 (1.1 MB) | `c79ca9fdb911a782f7ec5aa50343ae05` |
| `sweep_2026-07-23/ADJACENT/US5416770_Motorola_MIRS_dispatch_framerelay_backhaul.pdf` | 760,683 (742.9 KB) | `0c0e2954aed58d0a1767d928ea6c9e21` |
| `sweep_2026-07-23/ADJACENT/US5428647_Motorola_FHTDMA_sync_acquisition.pdf` | 1,480,876 (1.4 MB) | `6136d67821a49ba36de16a2b7b48ce31` |
| `sweep_2026-07-23/ADJACENT/US5430743_Motorola_VSELP_3class_UEP_adaptive_BCH_CRC_decode.pdf` | 681,123 (665.2 KB) | `9041bc33181158b932461a56d2f6c4a2` |
| `sweep_2026-07-23/ADJACENT/US5440582_Motorola_signal-usability-CINR.pdf` | 767,312 (749.3 KB) | `3502dabcf30410cfabbb0d5c77faa5a6` |
| `sweep_2026-07-23/ADJACENT/US5448759_Motorola_varying_bandwidth_message_routing.pdf` | 867,558 (847.2 KB) | `4d822c0d5f2ba733dad4eebae7afe08e` |
| `sweep_2026-07-23/ADJACENT/US5469465_Motorola_signal-usability-distortion-mitigation.pdf` | 1,087,493 (1.0 MB) | `4cc8ecc95e0e9d77c93c5180391dd8b5` |
| `sweep_2026-07-23/ADJACENT/US5473605_Motorola_MIRS_hierarchical_group_semiprivate_executive_call.pdf` | 887,194 (866.4 KB) | `d1b344ed37b5954a7ddac69551437f49` |
| `sweep_2026-07-23/ADJACENT/US5487091_Motorola_diversity-CI-signal-usability.pdf` | 772,818 (754.7 KB) | `67dbed2af83856fcf5d1f0f9aa9bbcd8` |
| `sweep_2026-07-23/ADJACENT/US5509031_Motorola_VSELP_stealflag_trellis.pdf` | 492,653 (481.1 KB) | `0cae70fec5c7ecfb161eb8d70386287d` |
| `sweep_2026-07-23/ADJACENT/US5533004_Motorola_multirate_QAM_15ms_slot_SDB.pdf` | 994,162 (970.9 KB) | `6e2c98118011209f2ef92b50e28e074b` |
| `sweep_2026-07-23/ADJACENT/US5553102_Motorola_diversity_MRC_reception.pdf` | 772,820 (754.7 KB) | `26785018ccbfdc3b81ef7a862a5569b6` |
| `sweep_2026-07-23/ADJACENT/US5557605_Motorola_iDEN_dispatch_callerdata.pdf` | 754,341 (736.7 KB) | `17144ae212e4dc1303bed5eb19c1f20c` |
| `sweep_2026-07-23/ADJACENT/US5566181_Motorola_iDEN_DAP_packet_duplicator_group_call_infra.pdf` | 1,680,555 (1.6 MB) | `c7d51f0c67a9f0094cbae58abfe48dc1` |
| `sweep_2026-07-23/ADJACENT/US5583869_Motorola_MIRS_dynamic_multislot_allocation.pdf` | 1,156,060 (1.1 MB) | `01aae7f1b44ed4385882e6eb55791ef6` |
| `sweep_2026-07-23/ADJACENT/US5594738_Motorola_TDMA_slot_reservation_SDB.pdf` | 1,202,613 (1.1 MB) | `514579d5a5718f2d511a6a87bb7c6e66` |
| `sweep_2026-07-23/ADJACENT/US5598417_Motorola_TDM-data-channel-slot-allocation.pdf` | 1,409,212 (1.3 MB) | `4845d3ecfe87f2c941e772cce2845349` |
| `sweep_2026-07-23/ADJACENT/US5638403_Motorola_PAPR_windowed_clipping_interpolation.pdf` | 1,229,618 (1.2 MB) | `d2bcd8bd029a44493a5b3212422bc9d5` |
| `sweep_2026-07-23/ADJACENT/US5715240_Motorola_SQE-timing-phase-search-no-sync.pdf` | 913,426 (892.0 KB) | `ff3c18cc07ae916950ce132fe2acee2f` |
| `sweep_2026-07-23/ADJACENT/US5717722_Anritsu_RCRSTD32_envelope_sync_acquisition.pdf` | 3,856,004 (3.7 MB) | `6e900c71eca9980a445dd3aeabf8da65` |
| `sweep_2026-07-23/ADJACENT/US5721732_Motorola_ACP_flag_slot_overhead_budget.pdf` | 1,378,710 (1.3 MB) | `0f5ffa91b2fef1958b39e3a48fe1ca27` |
| `sweep_2026-07-23/ADJACENT/US5745535_Anritsu_M16QAM_symbol_timing_recovery_RCRSTD32_slotmap.pdf` | 1,542,304 (1.5 MB) | `772b41ddfe0aa79f0c98b6a13bb1a472` |
| `sweep_2026-07-23/ADJACENT/US5748620_Motorola_iDEN_location-area_registration_paging.pdf` | 2,002,671 (1.9 MB) | `e85627e6cfcdd4bc536017cdcd590018` |
| `sweep_2026-07-23/ADJACENT/US5758291_Motorola_MIRS_talkgroup_scan_list.pdf` | 1,070,828 (1.0 MB) | `6e59737b333273c690052c20ac2da330` |
| `sweep_2026-07-23/ADJACENT/US5764699_Motorola_MIRS_adaptive_modulation.pdf` | 830,009 (810.6 KB) | `40db98376800af1a4df56db6159d0159` |
| `sweep_2026-07-23/ADJACENT/US5812600_Motorola_iDEN_SQE_distortion_scaling.pdf` | 1,247,987 (1.2 MB) | `ec6d81e1b088cd44809dede9f7dfd591` |
| `sweep_2026-07-23/ADJACENT/US5850611_Motorola_dispatch_hangtime.pdf` | 1,149,892 (1.1 MB) | `dcbe386a03686f77aa3cd9da60819919` |
| `sweep_2026-07-23/ADJACENT/US5901142_Motorola_iDEN_packetdata_paging_location_area.pdf` | 1,389,880 (1.3 MB) | `623f2c90f1f0abcb08c25cf7420dff59` |
| `sweep_2026-07-23/ADJACENT/US5953661_Nextel_inner-outer_cell_frequency_reuse.pdf` | 1,160,439 (1.1 MB) | `1311354e9ac3adf747545c2644c06577` |
| `sweep_2026-07-23/ADJACENT/US5963589_Advantest_M16QAM_modulation_analyzer.pdf` | 1,830,293 (1.7 MB) | `21a313e02d2f9045acd7c744d5ba292a` |
| `sweep_2026-07-23/ADJACENT/US6055437_Motorola_PCCH_slot_allocation.pdf` | 686,720 (670.6 KB) | `28095b3320d6b48dab83ef96cd1ab236` |
| `sweep_2026-07-23/ADJACENT/US6111892_Motorola_iDEN_SDB_slot_type_and_timerless_ARQ.pdf` | 1,127,807 (1.1 MB) | `27b08d6dc6b7d3ea73e52009a15cd524` |
| `sweep_2026-07-23/ADJACENT/US6111892_Motorola_SDB_uplink_type_semantics_packetdata_generation_announcement.pdf` | 1,127,807 (1.1 MB) | `27b08d6dc6b7d3ea73e52009a15cd524` |
| `sweep_2026-07-23/ADJACENT/US6131049_Motorola_iDEN_outbound_channel_quality_metrics.pdf` | 1,246,046 (1.2 MB) | `8323400da0ef5e4cfb7c622ac4f119e2` |
| `sweep_2026-07-23/ADJACENT/US6138018_Motorola_cell_registration_enable_threshold.pdf` | 746,903 (729.4 KB) | `82e4e0baca437b6877e3af6d06ec553b` |
| `sweep_2026-07-23/ADJACENT/US6148203_Motorola_bandmap-scan-registration.pdf` | 717,028 (700.2 KB) | `cdb522c1b5822e4096ac1c2d926bace6` |
| `sweep_2026-07-23/ADJACENT/US6151501_Motorola_iDEN_dispatch-interconnect-service-alert.pdf` | 836,357 (816.8 KB) | `51c1d3cd0042716b2825f47762e3043b` |
| `sweep_2026-07-23/ADJACENT/US6161015_Motorola_neighbor-cell-list-location-handoff.pdf` | 953,431 (931.1 KB) | `e3233122062ab2f026eee872f29df6f1` |
| `sweep_2026-07-23/ADJACENT/US6185429_Motorola_EBTS_GPS_slot_timesync.pdf` | 1,106,340 (1.1 MB) | `8692321e520334ce3b1dbc34634fc764` |
| `sweep_2026-07-23/ADJACENT/US6192029_Motorola_DCAP_packet_data_flow_control.pdf` | 1,970,801 (1.9 MB) | `5c8b9f80228cc57930c83f4952befb46` |
| `sweep_2026-07-23/ADJACENT/US6201955_Motorola_two-antenna_complex_weight_search_SNR.pdf` | 1,135,726 (1.1 MB) | `c6c2d13dbbd13e1b843333fe486ac474` |
| `sweep_2026-07-23/ADJACENT/US6249678_Motorola_iDEN_neighbor_site_measurement_SQE_scheduling.pdf` | 683,026 (667.0 KB) | `adbc36e59b082a48423a90cf6190b968` |
| `sweep_2026-07-23/ADJACENT/US6332072_Motorola_EBTS_rx_antenna_diversity_fault_detect.pdf` | 1,202,425 (1.1 MB) | `9f8c756adf883f2a9fe6ae8eba2ea9bc` |
| `sweep_2026-07-23/ADJACENT/US6424678_Motorola_700MHz-scalable-sync-pilot-slot-pattern.pdf` | 1,113,585 (1.1 MB) | `2efe4106332b8d89c4dc829a02916239` |
| `sweep_2026-07-23/ADJACENT/US6487181_Motorola_iDEN_truncated_slot_DTX.pdf` | 1,119,414 (1.1 MB) | `6927dde49cdc2031e962f99d23a9dbb9` |
| `sweep_2026-07-23/ADJACENT/US6564068_Motorola_neighborlist_colorcode.pdf` | 804,769 (785.9 KB) | `f5de9a06891a78bb3c09ae93d30aee08` |
| `sweep_2026-07-23/ADJACENT/US6600928_Motorola_temp-talkgroup-provisioning.pdf` | 590,644 (576.8 KB) | `3e71b1a5e34300b32ee1d45b9a34313e` |
| `sweep_2026-07-23/ADJACENT/US6625233_Motorola_CPFSK_SSMF-MSMF_demod_select.pdf` | 928,840 (907.1 KB) | `971f593aeea325f7f98432e0dc370884` |
| `sweep_2026-07-23/ADJACENT/US6640109_Motorola_interurban_dispatch_group_call_DAP.pdf` | 814,698 (795.6 KB) | `2f497c8b25f26e3f55dd7b599ce992a8` |
| `sweep_2026-07-23/ADJACENT/US6671518_Motorola_I6-I12_VSELP_bitclasses_over_CDMA.pdf` | 758,071 (740.3 KB) | `24c3906099faf9194e26702dc54dd6ea` |
| `sweep_2026-07-23/ADJACENT/US6859490_Motorola_iDEN_burstlayout_SDB_guardtime.pdf` | 501,804 (490.0 KB) | `5cedb4a7cab108a1353b1d3035bfdebf` |
| `sweep_2026-07-23/ADJACENT/US6889049_Motorola_iDEN_GSM_intersystem_reselection_footprint_db.pdf` | 701,844 (685.4 KB) | `2eb0e329c8c2d9b9feac32c379c6f0c4` |
| `sweep_2026-07-23/ADJACENT/US6904285_Motorola_interurban_dispatch_private_calling.pdf` | 755,134 (737.4 KB) | `bf6281735e21d36b548a26c904547abb` |
| `sweep_2026-07-23/ADJACENT/US6937873_Motorola_iDEN_ACCH_dispatch_drop_reacquire.pdf` | 660,583 (645.1 KB) | `33042b6bb07cc8611a143b38563b75d4` |
| `sweep_2026-07-23/ADJACENT/US6954432_Motorola_iDEN_transcoder_BTS_sync_timing.pdf` | 2,079,755 (2.0 MB) | `4dd6754da6f4673905d094ae339cb5af` |
| `sweep_2026-07-23/ADJACENT/US6983160_Motorola_EBTS_GPS_regional_time_sync.pdf` | 670,665 (654.9 KB) | `1d8d71105809fda775448989742382b5` |
| `sweep_2026-07-23/ADJACENT/US7006491_Motorola_iDEN_ACP_ACCH_L3_service_integration.pdf` | 994,398 (971.1 KB) | `8ae66941d93c12b79058e8ea65d16012` |
| `sweep_2026-07-23/ADJACENT/US7072783_Motorola_freq-timing-error-est-multicarrierQAM-pilotchanest.pdf` | 1,504,392 (1.4 MB) | `77f0e128d7ebad748f3965716c683d6f` |
| `sweep_2026-07-23/ADJACENT/US7088734_Motorola_randomaccess_subslot_slotformat.pdf` | 1,646,175 (1.6 MB) | `8d4fa6f2ea45549e4df5e7d6f1649592` |
| `sweep_2026-07-23/ADJACENT/US7123672_Motorola_deinterleave_diversity_combining.pdf` | 744,776 (727.3 KB) | `f6c975c69f30814f2e669e16faa44d60` |
| `sweep_2026-07-23/ADJACENT/US7139573_Nextel_iDEN_IMEI_registration_backoff.pdf` | 933,066 (911.2 KB) | `b22d6ba1a84229abbdebca8a563e44b3` |
| `sweep_2026-07-23/ADJACENT/US7277405_Motorola_uplink-cellsiteID-in-training-period.pdf` | 1,331,044 (1.3 MB) | `4900814e8398056dce87171292307259` |
| `sweep_2026-07-23/ADJACENT/US7313188_Motorola_WiDEN_subcarrier_time_offsets.pdf` | 822,861 (803.6 KB) | `fd49015c97d4253c213f2fccc36b6c91` |
| `sweep_2026-07-23/ADJACENT/US7334177_Motorola_WiDEN_SDB_implicit_EBSN_CRC.pdf` | 1,342,502 (1.3 MB) | `f1b1c1e93ad6d9b548f740e3cb3777e5` |
| `sweep_2026-07-23/ADJACENT/US7366532_Motorola_MOTOtalk_systemless_group_sync_hangtime.pdf` | 653,162 (637.9 KB) | `c0f45d1480b76480753af3aecbfa4e35` |
| `sweep_2026-07-23/ADJACENT/US7379473_Motorola_iDEN_SDB_header_fields.pdf` | 717,550 (700.7 KB) | `037ee92907c991f8971e5154cf698bb0` |
| `sweep_2026-07-23/ADJACENT/US7389120_Nextel_interarea_private_dispatch_routing.pdf` | 1,571,192 (1.5 MB) | `8c4557766596ac105e6cd375c2a28f8d` |
| `sweep_2026-07-23/ADJACENT/US7397821_Motorola_tiered-CRC-speech-frame-error-mitigation.pdf` | 913,068 (891.7 KB) | `32b04e1cefd3e941547d7c0e7f50042d` |
| `sweep_2026-07-23/ADJACENT/US7418040_Motorola_iDEN_subcarrier_sync_timing_offset.pdf` | 927,771 (906.0 KB) | `e166a7e274e107271d1b1c89de4d67af` |
| `sweep_2026-07-23/ADJACENT/US7509137_Nextel_UFMI_address_translation.pdf` | 975,098 (952.2 KB) | `55d4597c669ebbad8fdd38da7a6a1d51` |
| `sweep_2026-07-23/ADJACENT/US7564908_Motorola_OTA_encryption_phase_shift_keyderivation.pdf` | 1,797,190 (1.7 MB) | `839a72611c767762e7a7108728c0da5d` |
| `sweep_2026-07-23/ADJACENT/US7596224_Motorola_secure_call_alert_RACH_paging.pdf` | 1,151,884 (1.1 MB) | `eb15bd3459e22012eedf0e7be2c98cf5` |
| `sweep_2026-07-23/ADJACENT/US7643817_GeneralDynamics-Motorola_secure-PTT-key-caching-iDEN-MOTOtalk-mention.pdf` | 3,113,060 (3.0 MB) | `619b773b55baf0cea585535f823a9099` |
| `sweep_2026-07-23/ADJACENT/US7693284_Motorola_L1-symbol-encryption-iDEN-slotmap.pdf` | 1,495,442 (1.4 MB) | `8a2e2f899f38f46bb613f020e5802e67` |
| `sweep_2026-07-23/ADJACENT/US7720131_PCTel_pilot-aided-freq-offset-CI-DCC-detection.pdf` | 708,636 (692.0 KB) | `068eaa004ef551a8e4c4026dc26560fb` |
| `sweep_2026-07-23/ADJACENT/US7760827_Motorola_windowed-pilot-channel-estimation.pdf` | 1,040,993 (1016.6 KB) | `454dc0ffcf388396c6e3c17e692035d1` |
| `sweep_2026-07-23/ADJACENT/US7920862_Nextel_IMEI_registration_backoff.pdf` | 886,094 (865.3 KB) | `cd9582f6d08002a36b0423ff21df2f5b` |
| `sweep_2026-07-23/ADJACENT/US7933623_Nextel_UFMI_dispatch_addressing.pdf` | 385,316 (376.3 KB) | `752547cb7c70cf40b4600987043afc3c` |
| `sweep_2026-07-23/ADJACENT/US8060106_Nextel_controlchannel_scanlist_acquisition.pdf` | 598,264 (584.2 KB) | `3d70f5a00dac13efd8d85d466a282f89` |
| `sweep_2026-07-23/ADJACENT/US8090378_MotorolaMobility_iDEN_colorcode_reuse_distance.pdf` | 1,229,344 (1.2 MB) | `6957c7f8f823bff159553153033a478c` |
| `sweep_2026-07-23/ADJACENT/US8139694_Motorola_SDB_pilot_colorcode_grid_idle_paging.pdf` | 884,413 (863.7 KB) | `567d40738f01ba9183847aac1b7b5879` |
| `sweep_2026-07-23/ADJACENT/US8150437_Nextel_PTT-interwork-monetization-CIP.pdf` | 1,707,653 (1.6 MB) | `244c17080bc939b5dd4b09db9e1e116b` |
| `sweep_2026-07-23/ADJACENT/US8228826_MotorolaSolutions_FHSS-directmode-callsetup-ACK.pdf` | 1,377,589 (1.3 MB) | `20089e203fecbd89d5191ecc6d33070e` |
| `sweep_2026-07-23/ADJACENT/US8432880_MotorolaSolutions_FHSS_groupcall_ACKslot_hopseed.pdf` | 1,094,051 (1.0 MB) | `3d528c6358027bcce3643f0f2e54d0a0` |
| `sweep_2026-07-23/ADJACENT/US8559380_MotorolaSolutions_directtalkaround_callsetup_ACK.pdf` | 859,743 (839.6 KB) | `6ca4603da46de87ca7d93622fe76569a` |
| `sweep_2026-07-23/ADJACENT/US9077444_MotorolaSolutions_directmode_FHSS_lateentry_SYNC_PID_ACK.pdf` | 1,541,204 (1.5 MB) | `586203ece51a928a11dd7bd2413e1081` |
| `sweep_2026-07-23/ADJACENT/US9326135_GoogleTechHoldings_MOTOtalk_PID_FHseed_encryption.pdf` | 1,064,828 (1.0 MB) | `2c1abd94e66b35eae9645bcdb93c7008` |
| `sweep_2026-07-23/ADJACENT/WO1993009622A1_Motorola_time_domain_pilot_DUP_US5519730.pdf` | 1,238,097 (1.2 MB) | `5158cf6686486572ae96c0f19eb80d2d` |
| `sweep_2026-07-23/ADJACENT/WO1994027390A1_Motorola_varrate_trellis_UEP.pdf` | 912,961 (891.6 KB) | `7b1a7f0ae9f0689546083bb63d2bfbaf` |
| `sweep_2026-07-23/ADJACENT/WO2004062086A1_Motorola_iDEN_pilot_encoding_ISR.pdf` | 2,218,760 (2.1 MB) | `8febf2b6fa1b210e0641ec14b8276f81` |
| `sweep_2026-07-23/ADJACENT/WO2004062162A2_Motorola_iDEN_colorcode_sync_pilot_PCT_sibling_of_US6873614.pdf` | 1,906,343 (1.8 MB) | `f8ac342843fecea279d29b574f4f89e4` |
| `sweep_2026-07-23/ADJACENT/WO2005057943A2_Motorola_freq_timing_error_channel_characterization.pdf` | 1,509,779 (1.4 MB) | `667d24fe0dcc3ef5dae8d1c6bb48bb44` |
| `sweep_2026-07-23/CORE/US20040152479_Motorola_MOTOtalk_directmode_FHSS_datachannel.pdf` | 919,095 (897.6 KB) | `b6785a9914ff4d1e897a750bcf64c7c8` |
| `sweep_2026-07-23/CORE/US20040240575_Motorola_MOTOtalk_voice_UEP_freqdiversity.pdf` | 1,237,935 (1.2 MB) | `a9dd1e7555bd0354155f1a01a6a4c226` |
| `sweep_2026-07-23/CORE/US20040258136_Motorola_directmode_FHSS_hangtime_resync_ACK.pdf` | 1,063,055 (1.0 MB) | `55758c686cdcdba39d1717e648501ccf` |
| `sweep_2026-07-23/CORE/US20050037712_Motorola_TalkAround_VCP_softmetrics.pdf` | 1,276,063 (1.2 MB) | `4e93a8a38b57e56ba9f92e8d88aba0c5` |
| `sweep_2026-07-23/CORE/US20050207383_Motorola_directmode_preamble_calltype_receiverID.pdf` | 1,505,753 (1.4 MB) | `1e0bb0c91be25c9d9db127bd8786c84f` |
| `sweep_2026-07-23/CORE/US20060104333_Motorola_MOTOtalk_directmode_ACK_callsetup.pdf` | 1,782,573 (1.7 MB) | `e22b68590ea484c0f6dbf283b2b1aef3` |
| `sweep_2026-07-23/CORE/US20060251107_Motorola_systemless_frame_sequence_ACK.pdf` | 1,267,546 (1.2 MB) | `34409dbc728fb912ce756b75be623553` |
| `sweep_2026-07-23/CORE/US20110028140_MotorolaSolutions_MOTOtalk_direct_PRE_SYNC_ACK_gating.pdf` | 934,909 (913.0 KB) | `984696d1d2c23bd7fc7da3db02a8e97f` |
| `sweep_2026-07-23/CORE/US5241544_Motorola_slot-phase-correction-subchannel-derotation.pdf` | 715,294 (698.5 KB) | `e500fdee3266d59f8949a91c780369db` |
| `sweep_2026-07-23/CORE/US6970519_Motorola_MOTOtalk_directmode_voice_UEP_repeat_diversity.pdf` | 1,241,307 (1.2 MB) | `4a7be4ba55d934d9aaeb5f1b78956ecd` |
| `sweep_2026-07-23/CORE/US7050514_Motorola_iDEN_TalkAround_VCP_8FSK_voice_L1.pdf` | 1,265,041 (1.2 MB) | `44c3236dbf912cdcbc655ed1804d0a9d` |
| `sweep_2026-07-23/CORE/US7106814_Motorola_directmode_preamble_acquisition.pdf` | 1,645,681 (1.6 MB) | `6194d9c6562249dc1e2cf1a43db29c12` |
| `sweep_2026-07-23/CORE/US7106814_Motorola_MOTOtalk_directmode_wakeup_preamble_forWO2004100423A3.pdf` | 1,644,663 (1.6 MB) | `574a2e001bf951571d824bfef4af2b59` |
| `sweep_2026-07-23/CORE/US7203254_Motorola_iDEN_talkaround_FSK_sync_acquisition.pdf` | 1,121,993 (1.1 MB) | `a9fdb5da54a4db813531bc987ceac074` |
| `sweep_2026-07-23/CORE/US7231190_Motorola_MOTOtalk_stop_waveform_postamble.pdf` | 1,038,976 (1014.6 KB) | `5ba8c745b277dc558802592442ed1d74` |
| `sweep_2026-07-23/CORE/US7382754_Motorola_SDB_split31_outbound_slot_format.pdf` | 843,427 (823.7 KB) | `e687171e960a671c39408627f2102b28` |
| `sweep_2026-07-23/CORE/US7460624_Motorola_MOTOtalk_preamble_calltype_PID.pdf` | 1,553,295 (1.5 MB) | `cd04785509d9fe8280df545f0a1af777` |
| `sweep_2026-07-23/CORE/US8295825_MotorolaSolutions_directmode_FHSS_latejoin_syncPNseed_PID_ACK.pdf` | 1,755,222 (1.7 MB) | `49711ca8d2908a19505748724efa93cf` |
| `sweep_2026-07-23/CORE/WO2004070992A2_Motorola_MOTOtalk_directmode_FHSS_datachannel.pdf` | 915,625 (894.2 KB) | `20a9a6ebde65b6b6b04afc375297d538` |
| `sweep_2026-07-23/CORE/WO2004107696_Motorola_MOTOtalk_voice_UEP_repeat_diversity.pdf` | 1,340,918 (1.3 MB) | `7eb514bdef0358d736f9662924de0044` |
| `sweep_2026-07-23/CORE/WO2005020493_Motorola_iDEN_TalkAround_VCP_UEP_metrics.pdf` | 1,250,981 (1.2 MB) | `14c50825f1b8c1a9fbb1c79c05db1c87` |
| `sweep_2026-07-23/CORE/WO2012074644A1_MotorolaSolutions_directmode_latejoin_syncframe_PID_ACK.pdf` | 1,718,441 (1.6 MB) | `af1bbc6878eed0a94c86e707fd2dd095` |
| `sweep_2026-07-23/MANIFEST.md` | 168,034 (164.1 KB) | `61f44e5441daf6d7f0a6054e0e11818e` |
| `sweep_2026-07-23/README.md` | 1,532 (1.5 KB) | `10e05286660180f6ff9599e4a2a4daa0` |
| `US20090156223_Motorola_iDEN_colorcode_reuse.pdf` | 1,231,141 (1.2 MB) | `93b194d94bd458d2ccf1c46dd6188556` |
| `US5343499_Motorola_QAM_sync.pdf` | 1,315,173 (1.3 MB) | `41e4e976bb2dc97403ee36da78c311ab` |
| `US5519730_Motorola_iDEN_16QAM.pdf` | 1,057,768 (1.0 MB) | `d336adad365f0dc6345d44dd75e465a8` |
| `US5548631_Motorola_iDEN.pdf` | 995,476 (972.1 KB) | `f580a2f6f80ff0858c80a443cc4bfac9` |
| `US5724388_Advantest_M16QAM_iDRA.pdf` | 1,772,011 (1.7 MB) | `16b155db408b8ee4cff5c7cbc7e7daee` |
| `US5754734_Motorola_iDEN_VSELP_UEP_CRC.pdf` | 1,139,366 (1.1 MB) | `72b7349c6598f3f49531414f75c6ff06` |
| `US5822682_Nokia_TETRA_directmode_NOT_iDEN.pdf` | 1,070,394 (1.0 MB) | `9f8b9af64151e52274258c03a4958454` |
| `US5887022_TRLabs_peerpeer_FHSS_NOT_iDEN.pdf` | 1,192,779 (1.1 MB) | `78dae47e12a64375d3ba0bc88b25172a` |
| `US6185424_Nortel_IS136_VSELP_bypass_NOT_iDEN.pdf` | 1,892,283 (1.8 MB) | `9c33e5a6d95dd3e04c112feafe4a53b8` |
| `US6256304_Nokia_IS136_syncwordorder.pdf` | 683,331 (667.3 KB) | `5494301dbdc17a2ac19c21d7faec5008` |
| `US6311306_Motorola_iDEN_interleave_UEP.pdf` | 1,575,813 (1.5 MB) | `bf554ba32dd7c6bf40571411e30d42e1` |
| `US6396825_Motorola_iDEN_idlePN_location.pdf` | 672,966 (657.2 KB) | `e7d8dbed61050f04cf2263c78242e581` |
| `US6873614_Motorola_iDEN_colorcode.pdf` | 1,355,375 (1.3 MB) | `0eb5f9b5f997ff1fc798e11dbe2507ce` |
| `US6882663_Motorola_P25_ctrl_working_sync_NOT_iDEN.pdf` | 735,078 (717.8 KB) | `8e938b9f22d46d79d1b159e7c6a5c6d1` |
| `US6909761_Motorola_iDEN_slotstructure_pilot.pdf` | 2,356,944 (2.2 MB) | `9b32f9349f5dde69c445905dfbafa580` |
| `US7206326_Nokia_GSM_UEP_NOT_iDEN.pdf` | 2,700,759 (2.6 MB) | `82ebeb3a7a37fa2e1db1d8e9cacb5d4e` |
| `US7359731_Motorola_iDEN_PTT_interworking.pdf` | 2,260,260 (2.2 MB) | `ab15f296c29e294167b76c4a958d9a3e` |
| `US7813737_Motorola_iDEN_UFMI_mapping.pdf` | 659,138 (643.7 KB) | `534f35c80e605bf4a56c8670ee50abce` |
| `US8457104_Motorola_DMR_directmode_sync_NOT_iDEN.pdf` | 1,584,165 (1.5 MB) | `de7ff92b3aa1d5307183688f5112cfb4` |
| `US8565145_Motorola_repeater_wakeup_MOTOtalk.pdf` | 1,198,719 (1.1 MB) | `6ef988530a1fb93115038cb92408f373` |
| `WO1997016910A1_Motorola_16QAM_setpartition.pdf` | 993,468 (970.2 KB) | `9c29f84636314ea33037d31161b787f6` |
| `WO2004002005A1_Motorola_iDEN_group_calling.pdf` | 773,062 (754.9 KB) | `63b72750df856e6821325ca3e84856f8` |

</details>

### `starcore/` (4 files, 13.6 MB)

| File | Size | MD5 |
|---|---:|---|
| `AN2441.pdf` | 2,262,283 (2.2 MB) | `3f72e310f51d2e578d966f2c5d69decb` |
| `MNSC140CORE.pdf` | 11,836,481 (11.3 MB) | `937bfe8e061d55ddc7de1675970c37f1` |
| `sc140_summary_report.pdf` | 88,465 (86.4 KB) | `e99355eadb421d18d896f2d186b3b860` |
| `SC140BG.pdf` | 27,693 (27.0 KB) | `d40b53bba009898a5236859234853dd3` |

## Documentation (July 2026 batch)

1 files, 941.8 KB. Location: `iden docs new - 7.14.2026`.

| File | Size | MD5 |
|---|---:|---|
| `iden-radioframe.pdf` | 964,452 (941.8 KB) | `38d0a77ab8141b74b8171188d508dd3a` |

## Motorola open-source (GPL/LGPL) releases

84 files, 616.7 MB. Location: `vendor/sourceforge-motorola-oss`.

### `_inventory/` (12 files, 530.5 KB)

| File | Size | MD5 |
|---|---:|---|
| `download-manifest.tsv` | 4,296 (4.2 KB) | `7965acd670b3e44ef260911a6c1941ca` |
| `rss_htm1000.xml` | 931 (931 B) | `d4e76e27e74394022bdb87179dcf9f86` |
| `rss_i1x.xml` | 36,507 (35.7 KB) | `ef734698e45105f7c26afe7db404be46` |
| `rss_i856.xml` | 29,670 (29.0 KB) | `d077a30f70a0534ca7314339df6e2f81` |
| `rss_i876.xml` | 104,100 (101.7 KB) | `31a3ec7521b4fa96eb2ccf81ae2ceb1d` |
| `rss_i886.xml` | 47,594 (46.5 KB) | `8996bd7f45ebf6f86846454cfc497e58` |
| `rss_motoi867.xml` | 37,189 (36.3 KB) | `17a6f6b017d0a3600dfc3eb82e0da07e` |
| `rss_motoi940.xml` | 55,330 (54.0 KB) | `0d4f2f8ed3e13e37f7adaf20acb8af9f` |
| `rss_motorola-i1.xml` | 24,087 (23.5 KB) | `bf0c13b685cc296bdd2d512c3e841680` |
| `rss_motorola-i9.xml` | 36,551 (35.7 KB) | `7fbc113b953dbd766c0523f55b0fab73` |
| `rss_ttin.xml` | 57,690 (56.3 KB) | `b4728db14cf689d66fa1656b572ed881` |
| `wiki-Projects.html` | 109,269 (106.7 KB) | `43a946ee66f9cb20cc85df3b16cc356a` |

### `i1x/` (5 files, 78.1 MB)

| File | Size | MD5 |
|---|---:|---|
| `kernel.tgz` | 78,430,868 (74.8 MB) | `8bd2b8c6c7569e44ed7624e27c418ea6` |
| `motorola-bsp-busybox.tgz` | 3,289,241 (3.1 MB) | `0bef14bceb65d1c77051bdbde33a6e02` |
| `motorola-bsp-lbl.tgz` | 34,570 (33.8 KB) | `216b471ad61ae5ed1f93ad9c218a1497` |
| `motorola-bsp-yaffs2.tgz` | 118,708 (115.9 KB) | `7206c78dfdca4cd5486f56de8875bc2e` |
| `motorola-hal-libsipc.tgz` | 17,046 (16.6 KB) | `296e22d24010e2e76929ee25a32e7791` |

### `i856/` (12 files, 48.7 MB)

| File | Size | MD5 |
|---|---:|---|
| `app_dump-RA6.00.02.tgz` | 29,948 (29.2 KB) | `9a7d1ed0768232e2371b0c86f85a87ae` |
| `atags-RA6.00.02.tgz` | 24,675 (24.1 KB) | `6be352862272ad3a9419639e08fff7da` |
| `gpiodev-RA6.00.02.tgz` | 21,028 (20.5 KB) | `45e9c62bbe1312d6ee3dfc207ea6ab74` |
| `hardhat-RA6.00.02.tgz` | 50,212,854 (47.9 MB) | `6abf09da1ebc0c2fde99c6a2264f0b09` |
| `lbl-RA6.00.02.tgz` | 24,473 (23.9 KB) | `9933cf2610a6c83df1b7e3cb0c23f1fb` |
| `logger-RA6.00.02.tgz` | 78,729 (76.9 KB) | `4980105dbc461eb58dbed6b4330a13d6` |
| `mpm-RA6.00.02.tgz` | 28,295 (27.6 KB) | `cea97ac57134618e80425598cccb4e8b` |
| `mu_driver-1.4.3.tar.gz` | 22,882 (22.3 KB) | `562bc6c22d2e3d05a8231629d46d5b1c` |
| `nand_watchdog-RA6.00.02.tgz` | 18,548 (18.1 KB) | `2d724469bbcbaf45bdbca5362cf20bcd` |
| `platform-RA6.00.02.tgz` | 22,086 (21.6 KB) | `ddda54df2222fb359e74e430e29e0eb0` |
| `sipcdrv-1.38.04.tar.gz` | 242,138 (236.5 KB) | `eda5636ce6835a72b37a6caefeef09f0` |
| `sipclib-1.38.04.tar.gz` | 336,452 (328.6 KB) | `3fbd1c53e9d8564243e9cddf19e0f3ce` |

### `i867/` (5 files, 78.1 MB)

| File | Size | MD5 |
|---|---:|---|
| `kernel.tgz` | 78,429,095 (74.8 MB) | `ef363b8ab6d25ea9c9a554e83b34641c` |
| `motorola-bsp-busybox.tgz` | 3,288,644 (3.1 MB) | `956bfc3ef0ddaa3ce5c44dde865ef320` |
| `motorola-bsp-lbl.tgz` | 34,312 (33.5 KB) | `e427bce37002d4c73215bfab28cff12b` |
| `motorola-bsp-yaffs2.tgz` | 118,635 (115.9 KB) | `31f06f6a9cb6db7512d80e3ec314acb7` |
| `motorola-hal-libsipc.tgz` | 17,034 (16.6 KB) | `d6f36fc834984899853a961cce12f450` |

### `i876_i877/` (15 files, 96.3 MB)

| File | Size | MD5 |
|---|---:|---|
| `app_dump-RB2.01.03.tgz` | 29,653 (29.0 KB) | `fc8a10c0b343a0de87167c6be552436a` |
| `atags-RB2.01.03.tgz` | 24,478 (23.9 KB) | `06724ab5dd054438015fba16936f913a` |
| `gpiodev-RB2.01.03.tgz` | 20,836 (20.3 KB) | `e3c2229a0d68cda7db0a2a496c7fea74` |
| `hardhat-RB2.00.04.tgz` | 50,049,664 (47.7 MB) | `922663aa6f51ea425ce535d64b10a4d1` |
| `hardhat-RB2.01.03.tgz` | 50,049,699 (47.7 MB) | `bf9b09d48a20eeca1a8ba07ad0cf9ae5` |
| `lbl-RB2.01.03.tgz` | 24,284 (23.7 KB) | `ce7ea52c5b24acbe2da8a34cf4effc45` |
| `logger-RB2.01.03.tgz` | 78,487 (76.6 KB) | `b3e8ad5775a619eb1d019383aa281595` |
| `mpm-RB2.01.03.tgz` | 27,921 (27.3 KB) | `23b72498e2e23f1e83af24900f9caf0b` |
| `mu_driver-1.4.3.tar.gz` | 22,875 (22.3 KB) | `a688a4bfb134b8ff43b58724fc3b65ec` |
| `nand_watchdog-RB2.01.03.tgz` | 18,721 (18.3 KB) | `5943aa7c4ad760316e667527958a434e` |
| `platform-RB2.00.04.tgz` | 22,086 (21.6 KB) | `7dd767b13af3731b4fab851c1ee7e5b3` |
| `platform-RB2.01.03.tgz` | 22,086 (21.6 KB) | `f8d6c5c2cb29baf91e0fd346500dc0eb` |
| `sipc_tty-1.5.2.tar.gz` | 26,487 (25.9 KB) | `fbe89bbf7cdddb5a03f40e7313d87a7d` |
| `sipcdrv-1.38.04.tar.gz` | 242,134 (236.5 KB) | `015543b8a3783a8f8065aaba1c54e0cf` |
| `sipclib-1.38.04.tar.gz` | 336,431 (328.5 KB) | `deb413f497253e37c3d1d220c29f6b80` |

### `i886/` (7 files, 113.5 MB)

| File | Size | MD5 |
|---|---:|---|
| `kernel.tgz` | 115,148,677 (109.8 MB) | `b638c97995c26535db6b6038ee7c6ae4` |
| `motorola-bsp-busybox.tgz` | 3,327,281 (3.2 MB) | `af02f8e8f7f00ca0878ce8dba4aa4110` |
| `motorola-bsp-codeplug.tgz` | 16,270 (15.9 KB) | `c0ad275d4f517ef254423c3556214bf7` |
| `motorola-bsp-lbl.tgz` | 34,312 (33.5 KB) | `faf13e816c21ae8907c03b1f275c451a` |
| `motorola-bsp-yaffs2.tgz` | 117,059 (114.3 KB) | `e8c01fb5fc772c3123282fa0c4197e3b` |
| `motorola-hal-legacy_hdr.tgz` | 397,689 (388.4 KB) | `8465480adad22680dc834fb0921294ee` |
| `motorola-hal-libsipc.tgz` | 17,039 (16.6 KB) | `f40a43fca14d0f14c64dedfb2c41a0e7` |

### `i9/` (14 files, 48.7 MB)

| File | Size | MD5 |
|---|---:|---|
| `app_dump-RB7.00.01.tgz` | 29,849 (29.1 KB) | `a7f299eee123d660da1062556955c693` |
| `atags-RB7.00.01.tgz` | 24,667 (24.1 KB) | `c20ad59eab5767d5178439fef3cb65a4` |
| `bploader-1.1.1.tar.gz` | 19,235 (18.8 KB) | `9e8abf2085656b40e0d40de721b40138` |
| `gpiodev-RB7.00.01.tgz` | 21,019 (20.5 KB) | `5aac2e0dfd5dad0d38d6f5bb88664cfd` |
| `hardhat-RB7.00.01.tgz` | 50,129,716 (47.8 MB) | `ead7fb373d5e1bdbd8577799f430372c` |
| `lbl-RB7.00.01.tgz` | 24,466 (23.9 KB) | `dbad4ac5bc0ea4940faccac5deff2cc0` |
| `logger-RB7.00.01.tgz` | 78,722 (76.9 KB) | `f48ba86ee174905d48fd5dcca849812d` |
| `mpm-RB7.00.01.tgz` | 28,110 (27.5 KB) | `b972ebef8bb7be918cf6d21d6a31954b` |
| `mu_driver-1.4.3.tar.gz` | 22,878 (22.3 KB) | `432abbbca2ed9605783928f9bbeb654a` |
| `nand_watchdog-RB7.00.01.tgz` | 18,539 (18.1 KB) | `7b79f1c9a38f592f07aca8e2dbc2bc54` |
| `platform-RB7.00.01.tgz` | 22,086 (21.6 KB) | `2ac8b805285056a6a180ef33f0f6b972` |
| `sipc_tty-1.5.3.tar.gz` | 26,697 (26.1 KB) | `75d85683661600f332661c62e94f0c31` |
| `sipcdrv-1.38.04.tar.gz` | 242,195 (236.5 KB) | `d5215203fa379464241991cd8456d28c` |
| `sipclib-1.38.04.tar.gz` | 336,458 (328.6 KB) | `fe3b52a53db9bbd1afe0a7b7f961e988` |

### `i940/` (5 files, 78.1 MB)

| File | Size | MD5 |
|---|---:|---|
| `kernel.tgz` | 78,436,829 (74.8 MB) | `7a53da968819a28fa166857b5f96c85b` |
| `motorola-bsp-busybox.tgz` | 3,288,646 (3.1 MB) | `23275b742ce2c16566cb41955d3d00ca` |
| `motorola-bsp-lbl.tgz` | 34,309 (33.5 KB) | `f3f75d44760b644cb3d71e7ffd214101` |
| `motorola-bsp-yaffs2.tgz` | 118,637 (115.9 KB) | `e84c1ecc467cad0d3628c42de1a6fd53` |
| `motorola-hal-libsipc.tgz` | 17,038 (16.6 KB) | `10506a46c9412c09ea9e6cdee7a251ac` |

| File | Size | MD5 |
|---|---:|---|
| `README.md` | 8,712 (8.5 KB) | `0e6000cc1d7b9e3f2e92b6a5903f7b26` |
| `SHA256SUMS.txt` | 8,088 (7.9 KB) | `4f27edc791962f299c58e84474633c2e` |

### `titanium-india_CDMA-not-iDEN/` (7 files, 74.6 MB)

| File | Size | MD5 |
|---|---:|---|
| `hardware_motorola_modem.tgz` | 241,897 (236.2 KB) | `b0c6ae5eed5c5da120e7e9215e2bb210` |
| `kernel.tgz` | 77,604,032 (74.0 MB) | `c622cfb524474966c25f96721385b31d` |
| `motorola_bsp_lbl.tgz` | 40,980 (40.0 KB) | `2debff6075bd1da56a33d7eb9b442cc6` |
| `motorola_bsp_mot_pupd.tgz` | 293,407 (286.5 KB) | `2c82c9f66bce4e7044d197c256ff3b68` |
| `motorola_bsp_motobox.tgz` | 20,389 (19.9 KB) | `7317c9f106065421b92b35d4b351b1b1` |
| `motorola_external_bthelp.tgz` | 8,478 (8.3 KB) | `7df122f17013965832f0308e2f1833f3` |
| `motorola_hal_cdma_gps.tgz` | 66,829 (65.3 KB) | `5bfa0843e63707526d249176ddb1884e` |

## Copies held only in the working repository

3 files, 120.9 MB. Location: `working repository`.

### `documentation/` (2 files, 28.5 MB)

| File | Size | MD5 |
|---|---:|---|
| `Motorola-R2660-Specifications-79DD2.pdf` | 377,805 (369.0 KB) | `c2e2cbcd9b40a3a67fb361856b1b1c33` |
| `r2600-maintenance-RLN5237A.pdf` | 29,497,812 (28.1 MB) | `c0c9ab242d6f5ca7e7fd222b01b2aaae` |

### `firmware/` (1 files, 92.4 MB)

| File | Size | MD5 |
|---|---:|---|
| `blackberry_8350i_extract/[0]` | 96,897,816 (92.4 MB) | `43a0104d336b333360ef02ad48ddbfe3` |
