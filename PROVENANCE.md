# Provenance / 来源记录

Source snapshot / 来源快照 **2026-12-18**

## English

### Factory files

The saved capture identifies Huawei Mate 50 CET-AL00 with factory display version `CET-AL00 4.0.0.128(C00E116)`. Capture metadata is timestamped `2026-12-11T04:12:54.884560+00:00`, and the runtime report is timestamped `2026-12-12T00:03:29.353998+00:00`. The collector checks the saved vendor fingerprint before and after collection. The property table retains the actual factory values, including the `Taro for arm64` model property and `HWCET` device property. The project device name is `cetus`.

All 225 payload files match the device manifest's SHA-1 pins, the capture report's SHA-256 values and sizes, and the captured and preparation-tree bytes. The runtime collector records running vendor/ODM services and their mapped ELF libraries. Inactive services and future dynamic loads remain outside its recorded coverage. The evidence register identifies the saved local captures and their collection scripts. [Per-file inventory](BLOB-SOURCES.md)

Two graphics libraries have capture paths beginning `/system/system_ext/lib64/` and manifest source paths beginning `/system_ext/lib64/`. The inventory preserves both spellings and their matching hashes. ICU data moves from `/system/usr/ohos_icu/icudt68l.dat` to `proprietary/system/usr/icu/icudt68l.dat`.

### Generated build definitions

The device's `extract-files.py` creates `ExtractUtilsModule("cetus", "huawei")` and invokes LineageOS extract-utils. The local generator's 35 regular Python, invocation-template, license, and REUSE files match the upstream Git object hashes at commit `cb1891793d55bc15f1b5b0ee9a2490c819f60d0f`. Using the checked-in manifest and payload, the generator reproduces all four build definitions byte-for-byte with output captured in memory. The definitions table records the output hashes. [Pinned extract-utils source](https://github.com/LineageOS/android_tools_extract-utils/tree/cb1891793d55bc15f1b5b0ee9a2490c819f60d0f)

`ExtractUtilsModule.write_makefiles` selects the four output paths and invokes the writers. The actual `.bp` and `.mk` template fragments are Python strings in `extract_utils/makefiles.py`. `BpBuilder` and `BpJSONEncoder` format Blueprint modules. These sources retain `SPDX-FileCopyrightText: The LineageOS Project` and `SPDX-License-Identifier: Apache-2.0`. The `templates/single-device/` files provide invocation examples. Original upstream attribution is preserved in the notice register. [Generator implementation](https://github.com/LineageOS/android_tools_extract-utils/blob/cb1891793d55bc15f1b5b0ee9a2490c819f60d0f/extract_utils/makefiles.py) · [Upstream Apache license](https://github.com/LineageOS/android_tools_extract-utils/blob/cb1891793d55bc15f1b5b0ee9a2490c819f60d0f/LICENSES/Apache-2.0.txt) · [NOTICE.md](NOTICE.md)

## 中文

### 原厂文件

保存的捕获记录标识设备为 Huawei Mate 50 CET-AL00，原厂显示版本为 `CET-AL00 4.0.0.128(C00E116)`。捕获元数据时间为 `2026-12-11T04:12:54.884560+00:00`，运行库报告时间为 `2026-12-12T00:03:29.353998+00:00`。采集器在采集前后核对保存的厂商指纹。属性表保留真实原厂值，包含 `Taro for arm64` 型号属性及 `HWCET` 设备属性，项目设备名为 `cetus`。

全部 225 个文件均与设备清单的固定 SHA-1、捕获报告中的 SHA-256 及大小、捕获文件和准备树文件内容一致。运行库采集器记录运行中的 vendor/ODM 服务及其映射 ELF 库，非活动服务和后续动态加载路径超出已记录覆盖范围。证据表登记保存的本地捕获及采集脚本。[逐文件清单](BLOB-SOURCES.md)

两个图形库的捕获路径以 `/system/system_ext/lib64/` 开头，清单来源路径以 `/system_ext/lib64/` 开头，逐文件表保留两种路径及其匹配哈希。ICU 数据由 `/system/usr/ohos_icu/icudt68l.dat` 映射到 `proprietary/system/usr/icu/icudt68l.dat`。

### 自动生成构建定义

设备的 `extract-files.py` 创建 `ExtractUtilsModule("cetus", "huawei")` 并调用 LineageOS extract-utils。本地生成器中 35 个 Python、调用模板、许可及 REUSE 普通文件的 Git 对象哈希均与上游提交 `cb1891793d55bc15f1b5b0ee9a2490c819f60d0f` 一致。使用仓库中的清单及文件、在内存中接收生成输出，可逐字节重现全部四份构建定义，输出哈希记录于下表。[固定版本 extract-utils 源码](https://github.com/LineageOS/android_tools_extract-utils/tree/cb1891793d55bc15f1b5b0ee9a2490c819f60d0f)

`ExtractUtilsModule.write_makefiles` 选择四个输出路径并调用写入函数。`.bp` 与 `.mk` 的实际模板片段位于 `extract_utils/makefiles.py` 的 Python 字符串中，`BpBuilder` 和 `BpJSONEncoder` 格式化 Blueprint 模块。这些源码保留 `SPDX-FileCopyrightText: The LineageOS Project` 和 `SPDX-License-Identifier: Apache-2.0`。`templates/single-device/` 提供调用示例，原始上游归属收录于声明文档。[生成器实现](https://github.com/LineageOS/android_tools_extract-utils/blob/cb1891793d55bc15f1b5b0ee9a2490c819f60d0f/extract_utils/makefiles.py) · [上游 Apache 许可](https://github.com/LineageOS/android_tools_extract-utils/blob/cb1891793d55bc15f1b5b0ee9a2490c819f60d0f/LICENSES/Apache-2.0.txt) · [NOTICE.md](NOTICE.md)

## Factory properties / 原厂属性

| Property / 属性 | Captured value / 捕获值 |
| --- | --- |
| `ro.build.display.id` | `CET-AL00 4.0.0.128(C00E116)` |
| `ro.build.version.release` | `12` |
| `ro.build.version.sdk` | `31` |
| `ro.vendor.build.version.sdk` | `31` |
| `ro.build.version.incremental` | `104.0.0.128C00` |
| `ro.build.fingerprint` | `HUAWEI//HWCET:12/SKQ1.220804.001/104.0.0.128C00:user/release-keys` |
| `ro.vendor.build.fingerprint` | `qti/taro/taro:12/SKQ1.220804.001/root12270942:user/dev-keys` |
| `ro.product.device` | `HWCET` |
| `ro.product.model` | `Taro for arm64` |
| `ro.board.platform` | `taro` |

## Capture inputs / 捕获输入

The evidence paths below identify audit inputs kept outside this repository in the local integration workspace containing `mate50-port/` and `lineageos-github/`. They are local audit paths rather than repository links. Byte counts and SHA-256 values are included for verification when that workspace is available. / 下列证据路径指向本仓库之外、保存在包含 `mate50-port/` 与 `lineageos-github/` 的本地集成工作区中的审计材料。这些是本地审计路径，并非仓库链接。列出字节数与 SHA-256 供取得该工作区时核验。

| Evidence path / 证据路径 | Bytes / 字节数 | SHA-256 |
| --- | --- | --- |
| `mate50-port/captures/cet-4.0.0.128/capture.json` | 5028 | `3db6984716f41119d0ffef96671f3e62d0545d20ea2ee8486bd1c6de92f87407` |
| `mate50-port/captures/cet-4.0.0.128/properties.json` | 58633 | `04db7f62f2ccda3c72c98d5be081db585a4160e745a57eae1e3db915f0c2ea96` |
| `mate50-port/tools/collect_vendor_runtime.py` | 8323 | `fe7a602c88675c04e58fc4fa7cc4617ed1bb2c7a6d53b9c35e736dd30a886761` |
| `mate50-port/tools/prepare_system.py` | 17351 | `a71d292b5b451800466332207d8acf414298a9c87b22f35fd6eae8ba5c33bc67` |
| `mate50-port/out/verification/vendor-runtime-all/stock-runtime.json` | 1017245 | `288b89b097b309ece8bc7838ca5bfb6b92d6613b5b63d6181de5e54b44653cfc` |
| `lineageos-github/android_device_huawei_cetus/proprietary-files.txt` | 39192 | `f938c524d57e00b14ed19f14171bdd342cba10f8c15183e8463859c3fbe31860` |
| `lineageos-github/android_device_huawei_cetus/extract-files.py` | 478 | `36634ece0f3e9af10d2a03108cfc92f861668179eabd3dcbca8c7ef6c1a93b1e` |

## Generated definitions / 生成构建定义

These files also match the corresponding files in the local preparation tree `mate50-port/vendor/huawei/cetus/`, which is not included in this repository. / 这些文件同时与本地准备树 `mate50-port/vendor/huawei/cetus/` 中的对应文件一致，该准备树未包含在本仓库中。

| File / 文件 | Writer / 生成函数 | SHA-256 |
| --- | --- | --- |
| `Android.bp` | `write_bp_header`, `write_bp_soong_namespaces`, `write_product_packages`, `BpJSONEncoder` | `3c15ee8ab8831218e21d75b28cce88d77e40e55cf0a40a77a442549a1e4fe260` |
| `Android.mk` | `write_mk_header`, `write_mk_local_path` | `7a5e9b2a048ce3b454ca66d2be7775eaf808c0cdac69b680a5deeb072ca08eb0` |
| `BoardConfigVendor.mk` | `write_mk_header` | `31932b8ede523a06046fb6287bdaf6495bf50508dd849cb619aec7ea7d61bdec` |
| `cetus-vendor.mk` | `write_mk_header`, `write_mk_soong_namespace`, `write_product_copy_files`, `write_product_packages` | `d869ee2dfecb3d37232f9f04439b320b6532307fe90a40705a055409d5a52661` |

## Generator sources / 生成器源码

Paths are relative to `tools/extract-utils/` at the pinned commit. / 路径相对于固定提交中的 `tools/extract-utils/`。

| File / 文件 | SHA-256 |
| --- | --- |
| `extract_utils/main.py` | `491827c9c502d624d23f3abe6074572995d3030f4cd34cd880081bef27563db2` |
| `extract_utils/module.py` | `662e194a001489aa3acd194de43da553ba0f3121acfcb9083f86829393fa64a6` |
| `extract_utils/makefiles.py` | `77bf71b96f21ac58d32e9489f168f613ef6f8a26b362d6cbf0991f2d43cf3514` |
| `extract_utils/bp_builder.py` | `4f3bece4e1489eb12b878042a66ebdbbd5d2066093dad854e30e398605d5e467` |
| `extract_utils/bp_encoder.py` | `fc49736abcb10f61ecc5e0fa5857a13109e799c71f7b0b181b87b9f30bf5349b` |
| `extract_utils/fixups_lib.py` | `5bf086b04c57c2937f0d689ed11780980fc8d424627c9cb09cdb6aa1be6a8e17` |

## Upstream license and documentation sources / 上游许可及文档来源

| Source / 来源 | Evidence and use / 依据及用途 |
| --- | --- |
| [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0.txt) | Full local text `LICENSE-APACHE-2.0`, 11,358 bytes, SHA-256 `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`. / 本地保存许可全文。 |
| [zlib 1.2.11 header](https://github.com/madler/zlib/blob/cacf7f1d4e3d44d871b605da3b647f07d718623f/zlib.h) | Commit `cacf7f1d4e3d44d871b605da3b647f07d718623f`, blob `f09cdaf1e0543de911d8220befdb51fa8632a9e6`. The complete opening license block is preserved as `LICENSE-ZLIB-1.2.11`, 1,329 bytes, SHA-256 `5b305a8fcbfac28f3238dfe6db82016dbc72b986be3034e843648f89ffc2bfb5`. / 完整保留开头许可块，与嵌入版本标识对应。 |
| [ICU 68.2 license](https://github.com/unicode-org/icu/blob/84e1f26ea77152936e70d53178a816dbfbf69989/icu4c/LICENSE) | Blob `5d664a083b986f3ea5b5b300bf9e465d0035e752`. Complete local text `LICENSE-ICU-68.2`, 21,025 bytes, SHA-256 `7915b19db903070778581ae05d8bf4ea241b34a05deb51ca4f5cbb15ea1cbba3`, also present verbatim in the original recovery ICU notices. / 许可全文逐字节见于原厂 recovery ICU 声明。 |
| [Historical BoringSSL license](https://github.com/google/boringssl/blob/7f02881e96e51f1873afcf384d02f782b48967ca/LICENSE) | Blob `49c41fa7afc25208346efe1dd1db7e7431478965`. Complete local text `LICENSE-BORINGSSL`, 12,517 bytes, SHA-256 `60bd7c54856bf9387221bde5ab55d516d7cea15870d0fed69406bcd1c8ec7c9d`, also present verbatim in the original crypto notice. / 许可全文逐字节见于原厂加密库声明。 |
| [CRYPTOGAMS original license](https://raw.githubusercontent.com/dot-asm/cryptogams/4acc4a308eab6049d1cf1c7ba61b353a36ce0e2d/LICENSE) | Commit `4acc4a308eab6049d1cf1c7ba61b353a36ce0e2d`, blob `a9335c22f3c692b60482014b3209f212ffa8f28f`. Complete original text `LICENSE-CRYPTOGAMS`. / 完整保留原项目许可，具体原厂来源版本仍待对应。 |
| [BoringSSL assembly sources](https://github.com/google/boringssl/tree/7f02881e96e51f1873afcf384d02f782b48967ca/crypto) | `NOTICE-CRYPTOGAMS-BORINGSSL.txt` preserves 12 complete opening copyright and licensing headers with pinned per-file URLs. / 保留 12 份完整开头版权及许可声明，并逐文件列出固定版本链接。 |
| [LineageOS vendor README](https://github.com/LineageOS/android_vendor_lineage/blob/lineage-24.0/README.mkdn) | Blob `524d15d64a7eef3f2a2f4f7d73ed358dd45547d3`. README organization and integration links. / 参考 README 组织及集成链接。 |
| [LineageOS Xiaomi SM8250 device README](https://github.com/LineageOS/android_device_xiaomi_sm8250-common/blob/lineage-24.0/README.md) | Blob `195d15d169676ec22d7c53b9454af3a9b7fcf4db`. File-level attribution presentation. / 参考文件级归属展示。 |

## Original factory notices / 原厂原始声明

The notice snapshot is dated 2026-12-18. Both system and vendor fingerprints equal the factory values recorded above. The saved set contains 91 files totaling 23,719,598 bytes, including 85 application HTML notices under `/system/etc/noticeFile/`. Raw captures, their SHA-256 inventory, section offsets, and per-payload mappings are recorded under `mate50-port/out/verification/vendor-notices-20261218/` in `device-notice-files.json`, `factory-notice-sections.json`, and `payload-notice-mapping.json`.

声明快照日期为 2026-12-18，system 及 vendor 指纹均与上表原厂值相同。保存材料共 91 个文件、23,719,598 字节，包含 `/system/etc/noticeFile/` 下的 85 份应用 HTML 声明。原始文件、SHA-256 清单、章节偏移及逐文件对应关系保存于 `mate50-port/out/verification/vendor-notices-20261218/`，索引文件为 `device-notice-files.json`、`factory-notice-sections.json` 及 `payload-notice-mapping.json`。

| Factory path / 原厂路径 | Bytes / 字节 | SHA-256 |
| --- | --- | --- |
| `/product/etc/NOTICE.xml.gz` | 75 | `5b3ff7e5f6de19871485b44f883e3fc3a90f630d63492cb5ee354a970c95af72` |
| `/system/etc/NOTICE.txt` | 12,271,105 | `5d5e02ddcf1504a60018b705acf74662b2dcc8b9c31cb61178c9fdb889fdcaff` |
| `/system/etc/NOTICE.xml.gz` | 1,071,169 | `4009cd028baf09cfe97342f605f3e2ed6e19660cdc709542709f497e076cab8b` |
| `/system_ext/etc/NOTICE.xml.gz` | 75 | `5b3ff7e5f6de19871485b44f883e3fc3a90f630d63492cb5ee354a970c95af72` |
| `/vendor/etc/NOTICE.txt` | 2,132,269 | `6734d5b96d6e952055a34f2054ebb0b0bdd0edf3bb749ae611ca8745bd0b7def` |
| `/vendor/etc/NOTICE.xml.gz` | 393,593 | `59c3a0f5f41066af34c09520588d3047313f00c3aa141078d2608e98c40995a0` |

The system XML contains 3,829 file-name entries and 420 content blocks. The vendor XML contains 430 file-name entries and 82 content blocks. The product and system_ext XML documents have empty license lists.

system XML 含 3,829 条文件名及 420 个内容块，vendor XML 含 430 条文件名及 82 个内容块，product 与 system_ext XML 的许可列表为空。

`NOTICE-FACTORY-SYSTEM.txt` preserves 42 complete sections from `/system/etc/NOTICE.txt` in original order. F01–F39 explicitly name 186 payload source paths and agree with the XML path-to-contentId entries. Each retained body equals the entity-decoded XML content plus the TXT separator newline, and its XML content MD5 equals the recorded contentId, including leading-zero normalization. S-ANDROIDICU and S-ICU supply same-system recovery-library context. P-I18N identifies the i18n APEX container.

`NOTICE-FACTORY-SYSTEM.txt` 按原顺序保留 `/system/etc/NOTICE.txt` 的 42 个完整章节。F01–F39 明确列出 186 个提取来源路径，并与 XML 的路径及 contentId 对应一致。保留正文与 XML 实体解码后的内容及 TXT 分隔换行逐字节一致，XML 内容 MD5 与所列 contentId 一致，涵盖前导零规范化。S-ANDROIDICU 与 S-ICU 提供同系统 recovery 库依据，P-I18N 标识 i18n APEX 容器。

| ID / 标识 | Factory XML contentId / 原厂内容标识 | Payload paths / 提取路径数 | Original TXT byte offset / 原 TXT 字节偏移 |
| --- | --- | --- | --- |
| F01 | `0075b11e766dcb9a18400f622a7f5b9d` | 2 | 78 |
| F02 | `043de41c5009c362aaa3d9deb9dc9228` | 1 | 164383 |
| F03 | `101f6595ece99c57aefdec7c4fdab25d` | 2 | 1335058 |
| F04 | `16457bd98877c1418d96a115de98220e` | 2 | 1472069 |
| F05 | `21f1e041fb66d331b0399537ce3cbd87` | 2 | 1701969 |
| F06 | `264f98f88ef814fcc6fe72290d61b553` | 1 | 1734032 |
| F07 | `2754aa537525e0fed3d297e8379b6d81` | 2 | 1745173 |
| F08 | `2ea60cdcf644ffd658f20b9849e07f0c` | 2 | 2255576 |
| F09 | `314c3638b89de17b79b097dcd0683b16` | 1 | 2305665 |
| F10 | `31e86c9e0ef483773a8c5d5479072987` | 2 | 2317154 |
| F11 | `43b167eeaa045f0f2b2fbae18a76d798` | 1 | 3146169 |
| F12 | `49e855b6f9d1364b3ded57d7a27a53bf` | 2 | 3308146 |
| F13 | `50ace526876c1bd1676cad78a9fd98c0` | 2 | 4307485 |
| F14 | `555b3038bb03d9e061169cc7c3bdd54b` | 1 | 4391189 |
| F15 | `59ac732bf7fd6d0852f05306da5412f6` | 1 | 4535840 |
| F16 | `658fb4c3ec232cd30aa6bc287480d6bc` | 5 | 5116899 |
| F17 | `778adac35a2a49710bbeb884b0c23ea2` | 2 | 5811455 |
| F18 | `8580aaf35b9fdaee725c0251cc33c243` | 2 | 6673856 |
| F19 | `8d726b5fde926926f4c9de411404d6b1` | 10 | 7870237 |
| F20 | `a130f674c918b513e6ca6e86cf2e6817` | 1 | 8164538 |
| F21 | `a38bd9267628f4933365b3c445ffeeb1` | 1 | 8213652 |
| F22 | `add526cc137419fb438f92569baf17a6` | 2 | 8925197 |
| F23 | `aed64ab139744f922817979bc4e0460d` | 25 | 8951812 |
| F24 | `b2e0b3c895e4679f3bdd10937d20c10f` | 1 | 9017032 |
| F25 | `b50edc559c0c33a9f1cb0f63e3f8497c` | 2 | 9059485 |
| F26 | `b683d671b6193f3da9cd7b5caee9a5a5` | 1 | 9071753 |
| F27 | `bc2c82d5bb60c009c8c6257646263a86` | 41 | 9404178 |
| F28 | `c52402ba3a0a534b0b59bc741aac999c` | 31 | 9600507 |
| F29 | `c981bab52eff8bc7c5f91ac9ac415640` | 2 | 10064076 |
| F30 | `cce8c2fe4bd1fc48338182b6c41010cd` | 2 | 10418214 |
| F31 | `e10c08acc507bfe0d65695c7c093426b` | 13 | 11664190 |
| F32 | `e4e493f1a3c4d058cc3118877185adb4` | 2 | 11734374 |
| F33 | `e832036c59491b20e1665b084eaee6cf` | 2 | 11808096 |
| F34 | `ef1037c92c5c20ffd17202b2c80c3d5e` | 4 | 11925107 |
| F35 | `f1374b7dbebd1f2b52bde9acb8cf4ecf` | 1 | 11961345 |
| F36 | `f13fc1b257754ebfbc556b52e019684e` | 2 | 11964828 |
| F37 | `f667b06156cc5e62da6f4a3c77dd1498` | 2 | 12017522 |
| F38 | `f770052fc70cce562e666c12c2497e81` | 4 | 12048482 |
| F39 | `fc5d8af4ff1fa768f7a398984636eb70` | 4 | 12097307 |
| P-I18N | `4bff1bf73cfa720fdd7e26c404d3ee0b` | Context / 关联 | 3954793 |
| S-ANDROIDICU | `df189490b13c82013ea833e03e201b5c` | Context / 关联 | 11546552 |
| S-ICU | `34c950c4c4edcc8c0df3f11067beb7c4` | Context / 关联 | 2346947 |

### BoringSSL and CRYPTOGAMS / BoringSSL 及 CRYPTOGAMS

Factory section `F32` explicitly names `/system/lib/libcrypto.so` and `/system/lib64/libcrypto.so`. Its original 18,200-byte body retains the copyright list and the complete 12,517-byte historical BoringSSL `LICENSE` at zero-based byte offset 5,682. The 14 embedded crypto attribution entries correspond to identifier text in 12 pinned upstream assembly generators, with `SHA$BITS` expanded to SHA256 and SHA512. Their complete opening headers preserve OpenSSL copyright, Andy Polyakov attribution, and the origin-dependent OpenSSL and CRYPTOGAMS licensing language. The standalone CRYPTOGAMS license retains all of its original conditions and alternative-license text. Exact factory source revisions and changes remain unresolved. [Original factory text](NOTICE-FACTORY-SYSTEM.txt) · [Assembly notices and source URLs](NOTICE-CRYPTOGAMS-BORINGSSL.txt) · [BoringSSL license](LICENSE-BORINGSSL) · [CRYPTOGAMS license](LICENSE-CRYPTOGAMS)

原厂 `F32` 章节明确列出 `/system/lib/libcrypto.so` 及 `/system/lib64/libcrypto.so`。其 18,200 字节原始正文保留版权列表，并在从零开始的 5,682 字节偏移处完整包含 12,517 字节历史 BoringSSL `LICENSE`。14 处嵌入加密归属与 12 份固定版本上游汇编生成器的标识文字对应，其中 `SHA$BITS` 展开为 SHA256 及 SHA512。完整开头声明保留 OpenSSL 版权、Andy Polyakov 归属及按获取来源适用的 OpenSSL 与 CRYPTOGAMS 许可文字。独立 CRYPTOGAMS 许可完整保留原始条件及替代许可文字，准确原厂源码版本及修改仍待对应。[原厂原文](NOTICE-FACTORY-SYSTEM.txt) · [汇编声明及源码链接](NOTICE-CRYPTOGAMS-BORINGSSL.txt) · [BoringSSL 许可](LICENSE-BORINGSSL) · [CRYPTOGAMS 许可](LICENSE-CRYPTOGAMS)

### ICU 68 data / ICU 68 数据

The complete 21,025-byte ICU 68.2 `icu4c/LICENSE` occurs verbatim at the start of S-ICU, which names `/recovery/root/system/lib64/libicui18n.so`, `/recovery/root/system/lib64/libicuuc.so`, and recovery stub data. S-ANDROIDICU names the recovery `libandroidicu.so` and associated recovery archives. P-I18N names `/system/apex/com.android.i18n.apex`. The exact original notice mapping for the three extracted `/apex/com.android.i18n/lib64/` libraries and `/system/usr/ohos_icu/icudt68l.dat` remains open. The extracted `libicuuc.so` and `libicui18n.so` carry `_68` symbol suffixes. The data package has 3,857 table-of-contents entries and the six dictionary members listed below. Member names identify the packaged dictionaries, while point release, source contents, and factory changes remain unresolved. [Complete Unicode and third-party license text](LICENSE-ICU-68.2)

S-ICU 正文开头逐字节包含 21,025 字节的 ICU 68.2 `icu4c/LICENSE` 全文，该章节列出 `/recovery/root/system/lib64/libicui18n.so`、`/recovery/root/system/lib64/libicuuc.so` 及 recovery 桩数据。S-ANDROIDICU 列出 recovery `libandroidicu.so` 及相关 recovery 静态库，P-I18N 列出 `/system/apex/com.android.i18n.apex`。三个提取的 `/apex/com.android.i18n/lib64/` 库及 `/system/usr/ohos_icu/icudt68l.dat` 与原始声明的准确对应仍待补齐。提取的 `libicuuc.so` 与 `libicui18n.so` 含 `_68` 符号后缀，数据包目录表共 3,857 项，包含下列六个词典成员。成员名称标识所含词典，具体发行版、源码内容及原厂修改仍待对应。[完整 Unicode 及第三方许可](LICENSE-ICU-68.2)

| Dictionary package member / 词典包成员 |
| --- |
| `icudt68l/brkitr/burmesedict.dict` |
| `icudt68l/brkitr/cjdict.dict` |
| `icudt68l/brkitr/khmerdict.dict` |
| `icudt68l/brkitr/laodict.dict` |
| `icudt68l/brkitr/thaidict.dict` |
| `icudt68l/brkitr/zawgyidict.dict` |

### Included notice text hashes / 随附声明原文哈希

| File / 文件 | Bytes / 字节 | SHA-256 |
| --- | --- | --- |
| [NOTICE-FACTORY-SYSTEM.txt](NOTICE-FACTORY-SYSTEM.txt) | 893,386 | `05940a6be9932288de68f4a7f093f28666d10a6fc17eaa2ccbdb98889cd24b1b` |
| [LICENSE-BORINGSSL](LICENSE-BORINGSSL) | 12,517 | `60bd7c54856bf9387221bde5ab55d516d7cea15870d0fed69406bcd1c8ec7c9d` |
| [LICENSE-ICU-68.2](LICENSE-ICU-68.2) | 21,025 | `7915b19db903070778581ae05d8bf4ea241b34a05deb51ca4f5cbb15ea1cbba3` |
| [LICENSE-CRYPTOGAMS](LICENSE-CRYPTOGAMS) | 1,758 | `c2e940a0b67954b8e9284d34adb38ae55ffa38219bc879f0d8dd96cd06318526` |
| [NOTICE-CRYPTOGAMS-BORINGSSL.txt](NOTICE-CRYPTOGAMS-BORINGSSL.txt) | 12,117 | `6edc2017191bd9aa501e0302b84974b031b2392b14db8e8a8aa2f8cb318c4014` |

<a id="factory-notice-path-audit"></a>

## Factory NOTICE path audit / 原厂 NOTICE 路径核查

Audit date / 核查日期 **2026-12-18**

The local audit independently reread all 91 captured factory notice files, verified their recorded sizes and SHA-256 values, parsed all four XML files and 517 TXT sections, and compared both manifest and capture path spellings. XML and TXT agree on 186 exact payload-path matches out of 225 entries. The 39 paths listed below have zero literal source-path or capture-path occurrences across the 91 originals, including decompressed XML and the 85 HTML notices. Of these 39, ten have same-basename notice entries under other paths and 29 have zero basename occurrences. Their exact factory notice mappings remain open. [Per-file inventory](BLOB-SOURCES.md)

本地核查独立重读全部 91 份原厂声明，核对所登记大小及 SHA-256，解析四份 XML 与 517 个 TXT 章节，并同时比较清单路径及捕获路径两种写法。XML 与 TXT 对 225 项中的 186 项给出一致的精确路径匹配。下列 39 项在全部 91 份原文中均无来源路径或捕获路径的字面命中，扫描范围包含解压后的 XML 及 85 份 HTML 声明。其中 10 项仅在其他路径下出现同名声明条目，29 项连文件名也未命中，39 项的准确原厂声明对应均待补齐。[逐文件清单](BLOB-SOURCES.md)

All 225 repository payloads, totaling 69,899,760 bytes, were rechecked against manifest SHA-1 pins, runtime-report sizes and SHA-256 values, saved stock-root bytes, and preparation-tree bytes. All passed. The 225 saved mapping records agree with the inventory, and all 42 retained original notice sections match their captured TXT slices and recorded SHA-256 values. Comparing the 39 unresolved payload hashes against the runtime report's 1,394 library entries and one data entry yielded zero equal-hash aliases under other paths.

全部 225 个仓库文件共 69,899,760 字节，已重新核对清单 SHA-1 固定值、运行库报告中的大小及 SHA-256、保存的 stock-root 文件及准备树文件，全部通过。225 条已存映射记录与逐文件清单一致，42 个随附原始声明章节均与捕获 TXT 的对应切片及登记 SHA-256 一致。将 39 项待补文件的哈希与运行库报告的 1,394 条库记录及 1 条数据记录比较，其他路径下的同哈希别名为 0 项。

### Audit inputs / 核查输入

These paths identify local audit inputs outside this repository and are relative to the integration workspace. The original TXT/XML hashes and the runtime-report, capture-metadata, and manifest hashes also appear in the evidence registers above. The following additional inputs identify the saved notice indexes and archive used for this audit.

路径相对于集成工作目录。原始 TXT/XML、运行库报告、设备捕获元数据及清单的哈希同时见上方证据表。下表固定本轮使用的声明索引及归档输入。

| Evidence path / 证据路径 | Bytes / 字节 | SHA-256 |
| --- | --- | --- |
| `mate50-port/out/verification/vendor-notices-20261218/capture-metadata.json` | 1,000 | `4a0a7c36f503f5c245f915338925578662a84e3d9241b733a445a9d57a81ab1a` |
| `mate50-port/out/verification/vendor-notices-20261218/device-notice-files.json` | 16,778 | `d5511469cb6994db18c35252fe74aece939189c4025a3b4cb2549d53aa1334d9` |
| `mate50-port/out/verification/vendor-notices-20261218/payload-notice-mapping.json` | 1,856,040 | `58c6e4463ffb5a29a6d9d8a7da08425f3972629661d4c5b7c81e06afc59e4817` |
| `mate50-port/out/verification/vendor-notices-20261218/factory-notice-sections.json` | 114,106 | `75c4b455ed6a6a917265cd95420c4c40a0676b5e37b0ccca90f7d4925e63b3f6` |
| `mate50-port/captures/cet-4.0.0.128/vendor-configs.tar` | 998,938,624 | `6ea14cf834a66f0233682948ef08bbedc0ea9115ab8552debeec4747b78804b1` |

The 998,938,624-byte `vendor-configs.tar` matches its saved capture.json size and SHA-256. Read-only listing found 3,346 archive members and two notice files, `vendor/etc/NOTICE.txt` and `vendor/etc/NOTICE.xml.gz`. Both have the same hashes as the vendor originals registered above, and both yield zero unresolved-path and basename hits. The archive contains zero APEX/CAPEX packages and zero unresolved payload filenames. A filename scan of saved captures and verification directories also yielded zero APEX/CAPEX packages. The captured images directory contains boot/recovery-related images, vbmeta variants, and vendor_dlkm. The saved set leaves the factory build-generated path-to-notice inventories and original APEX-internal mappings below outstanding. Same-build filesystem or APEX contents with their original notice and file inventories would provide material for checking these associations.

998,938,624 字节的 `vendor-configs.tar` 与保存的 capture.json 中大小及 SHA-256 一致。只读枚举得到 3,346 个成员及两份声明 `vendor/etc/NOTICE.txt`、`vendor/etc/NOTICE.xml.gz`，两者哈希均与上表 vendor 原文相同，待补路径及文件名命中均为 0。归档内 APEX/CAPEX 包及待补文件名均为 0 项，对已存 captures 与 verification 目录的文件名扫描也未发现 APEX/CAPEX 包。已捕获镜像目录包含 boot/recovery 相关镜像、vbmeta 变体及 vendor_dlkm。下列原厂构建生成的路径到声明清单及 APEX 内部原始映射仍待补齐。同版本文件系统或 APEX 内容及其原始声明、文件清单可用于核对这些关联。

### Same-basename notice context / 同名声明线索

These entries are present in the original system TXT/XML and the retained sections identified below. Each listed notice path differs from the corresponding unresolved manifest path. The contentId values identify original notice text. The full SHA-256 values in the pending-path tables identify the captured payloads.

下列条目来自原始 system TXT/XML 及所列随附章节，各声明路径均与对应待补清单路径有别。contentId 标识原厂声明正文，待补路径表中的完整 SHA-256 标识所捕获文件。

| Unresolved inventory # / 待补清单序号 | Retained section / 随附章节 | Other-path notice entries / 其他路径声明条目 | XML contentId |
| --- | --- | --- | --- |
| 212 | `S-ANDROIDICU` | `/recovery/root/system/lib64/libandroidicu.so` | `df189490b13c82013ea833e03e201b5c` |
| 213, 214 | `S-ICU` | `/recovery/root/system/lib64/libicui18n.so`<br>`/recovery/root/system/lib64/libicuuc.so` | `34c950c4c4edcc8c0df3f11067beb7c4` |
| 215, 221 | `F10` | `/recovery/root/system/lib64/libc_secshared.so`<br>`/system/lib/libc_secshared.so`<br>`/system/lib64/libc_secshared.so` | `31e86c9e0ef483773a8c5d5479072987` |
| 216, 222 | `F35` | `/system/lib/libhilog.so`<br>`/system/lib64/libhilog.so` | `f1374b7dbebd1f2b52bde9acb8cf4ecf` |
| 219, 224 | `F39` | `/system/lib/vendor.huawei.hardware.graphics.common@1.0.so`<br>`/system/lib64/vendor.huawei.hardware.graphics.common@1.0.so` | `fc5d8af4ff1fa768f7a398984636eb70` |
| 220 | `F27` | `/system/lib/android.hardware.biometrics.fingerprint@2.1.so`<br>`/system/lib64/android.hardware.biometrics.fingerprint@2.1.so` | `bc2c82d5bb60c009c8c6257646263a86` |

For the five notice-listed paths below, the saved stock-root bytes match the runtime-report SHA-256 values. All five hashes differ from the unresolved payload hashes. The runtime report has no entry for the recovery paths, the 32-bit system libhilog.so, or either system fingerprint-library path shown above. Those comparisons therefore remain unverified in that report.

下列五个声明路径的 stock-root 实存文件与运行库报告 SHA-256 一致，五个哈希均与待补文件哈希有别。运行库报告未收录上表 recovery 路径、32 位 system libhilog.so 及两个 system 指纹库路径，这些路径的文件身份比较在该报告中仍缺依据。

| Notice-listed capture path / 声明所列捕获路径 | Bytes / 字节 | Verified SHA-256 / 已核对 SHA-256 |
| --- | --- | --- |
| `/system/lib/libc_secshared.so` | 40,088 | `c450eda0a7ec8cc01bbddd30f0037699d312bf11619de3b702e4362a39ab6100` |
| `/system/lib64/libc_secshared.so` | 60,816 | `f4a3fbb4b570f593a722487a71c3dc9832888c72ef32f0602a565edcf19612a8` |
| `/system/lib64/libhilog.so` | 109,888 | `d1bc6086c1300cc56a86be413dcff4a3e4eb909512b70948ded34339cf80d8d0` |
| `/system/lib/vendor.huawei.hardware.graphics.common@1.0.so` | 2,580 | `1250d11e2519d7237bdb1638966a8f32fb188452eaf5e7c222a7ee454d09675f` |
| `/system/lib64/vendor.huawei.hardware.graphics.common@1.0.so` | 10,520 | `1fc636a6d5558a98824d56dda1bcc4ba45e240d53b5fffcf8b285e9cac5a6688` |

### System and system_ext paths / system 及 system_ext 路径

These 25 paths have zero basename occurrences in the captured notices. Completing each mapping requires a same-build factory file-to-notice inventory naming the full path and identifying its original notice text. The two graphics capture paths for inventory entries 210 and 211 are `/system/system_ext/lib64/libgralloc.system.qti.so` and `/system/system_ext/lib64/libqdMetaData.system.so`. Both capture spellings were included in the scan.

这 25 项在已捕获声明中均无文件名命中。每项仍需同一原厂版本的文件到声明映射，明确完整路径及对应的原始声明正文。清单第 210、211 项图形库的捕获路径分别为 `/system/system_ext/lib64/libgralloc.system.qti.so` 及 `/system/system_ext/lib64/libqdMetaData.system.so`，两种捕获写法均已纳入扫描。

| Inventory # / 清单序号 | Unresolved manifest source / 待补清单来源 | Captured SHA-256 / 捕获 SHA-256 |
| --- | --- | --- |
| 1 | `/system/lib/android.hardware.common-V2-ndk_platform.so` | `bda24d83e2fd4c1458495bb3d240ee36f589716d90c58b5256d33e2e6b7607df` |
| 8 | `/system/lib/android.hardware.graphics.common-V2-ndk_platform.so` | `5d0f45c346972c97d984143ae391c07d43f6d43a4160e555f01682c72ea0c8a5` |
| 27 | `/system/lib/libGameCollect.so` | `773585bdbc1258f67bf0e6c79642973341a755052ceb65171e9a2b9738247423` |
| 28 | `/system/lib/libGameGraphicsOpt.so` | `57714b10c379b4f848c5a8449863922be94723955bc77f74219e3b7fa4d52f0b` |
| 32 | `/system/lib/libhwaps.so` | `3efd1394c148687c2084f5c86ce447faed7c65aa3de073ec46fd8cd53602cc06` |
| 33 | `/system/lib/libiAwareSdkAdapter.so` | `2bf612c3cc4748dd8144ba16f9cd481362b3f77d35c5572a28d7cf3c1b41d3c9` |
| 34 | `/system/lib/libiAwareSdkCore.so` | `6e879708f99bbfaee0bb8ca68280ee2f4a3572839d5f783fbf41de25fc7440c7` |
| 54 | `/system/lib64/android.hardware.common-V2-ndk_platform.so` | `a938c0293886006d3dd239ce28acd2547f7a8133e309a1815d6efe2ee531a04a` |
| 68 | `/system/lib64/android.hardware.graphics.common-V2-ndk_platform.so` | `e4b293072709a3dc5b4664e4d63911066ac1a38186fb2f8337aea0bd4e4cb52b` |
| 126 | `/system/lib64/libdisplayengine-aipq.so` | `bd51467a08a038b8a104603557e425ebbf6337c2a31c2ac1857c76f02f8d3746` |
| 127 | `/system/lib64/libdisplayengine-intf-cpp.so` | `4716287addb12669ef85cbcf2f0a02c170c0800ae4f7f9259499bc38db7d3604` |
| 132 | `/system/lib64/libGameCollect.so` | `0773e2ae2e90d52d92d58ddf1e653d2f46e8d384f5c37014cc82dc64c5e591a4` |
| 133 | `/system/lib64/libGameGraphicsOpt.so` | `94db3daa6d5fd518a38a8c93c3c1d807e3b9065aed04ee1fca6ff96a6ff47e66` |
| 141 | `/system/lib64/libhdr_vivi.so` | `ab7e8e3de324f3cd78985b9cab883c14427f0b2cd61886aac7317613ff0eeb4c` |
| 146 | `/system/lib64/libhitrace.so` | `77acda190f8a70dd113941b4136ac397f89f74160c59c3c3a08e269dd2519137` |
| 147 | `/system/lib64/libhwaps.so` | `45efb48929bc15ea68fe4017c28b66530340a4439c05f46d41fbeb1dfe50cfd0` |
| 148 | `/system/lib64/libhwlog.so` | `89e591be488a1b5c95c090d7d8bfc35e665c59f31f1a46a2d188d4e99e6bc896` |
| 149 | `/system/lib64/libhwmediamonitor_client.so` | `0d8041fdfe9124973c42aa9c880d1cb20cddd84fefa2c00a286c4eccc84c57ec` |
| 150 | `/system/lib64/libhwrme_client.so` | `12b6e2f65553e34ebcccfb00bcffb7ced4355467f09b824909ed6189a47bdcae` |
| 151 | `/system/lib64/libiAwareSdkAdapter.so` | `efbea185fa8a462a12a24c66815c3f165fc5ebee7f0661f82cf4da584bb72647` |
| 152 | `/system/lib64/libiAwareSdkCore.so` | `987ae4133914e864043f8fb13fd9e824b4c06c8214312e6f71c49aa5ce84cb8b` |
| 154 | `/system/lib64/libion.so` | `0a5c617a941d4724883f3618e12c1136e6227ef8f9d9f7c0ce3345c7adcbed41` |
| 179 | `/system/lib64/libpowerlog.so` | `db55f09dd898de9d02239deb0a4088567eecf14bb340dcf515897161a17208b2` |
| 210 | `/system_ext/lib64/libgralloc.system.qti.so` | `6ded82834b002d99a1d4086673c491b01e6dd759da5b6ea7625a718ab776874f` |
| 211 | `/system_ext/lib64/libqdMetaData.system.so` | `eae04596af78a09843f120624903ef3e88ebbe1474be69037e5923627c51c29f` |

### i18n APEX paths / i18n APEX 路径

Completing these three mappings needs same-build evidence naming each internal path and tying its captured hash to original notice text. The factory com.android.i18n APEX/CAPEX with internal notices and a member inventory, or an equivalent factory build-generated notice and digest inventory, would provide those records. P-I18N names `/system/apex/com.android.i18n.apex`. The recovery-library contexts and ICU 68.2 license text are recorded above, and the internal-library mappings remain open.

这三项仍需同一原厂版本的证据，明确每个内部路径，并将捕获哈希与原始声明正文关联。包含包内声明及成员清单的原厂 com.android.i18n APEX/CAPEX，或等效的原厂构建声明与摘要清单，均可提供此类记录。P-I18N 列出 `/system/apex/com.android.i18n.apex`，recovery 库线索及 ICU 68.2 许可原文已在上方登记，内部三个库的准确对应仍待补齐。

| Inventory # / 清单序号 | Unresolved manifest source / 待补清单来源 | Captured SHA-256 / 捕获 SHA-256 |
| --- | --- | --- |
| 212 | `/apex/com.android.i18n/lib64/libandroidicu.so` | `9d60db540b9d4e405662735f6c855b90c965f295e34bfa9bdd50fb2ab3205c54` |
| 213 | `/apex/com.android.i18n/lib64/libicui18n.so` | `02f8b83ddf005ac943aeb7307f7ef3a74ca48e2adf49b42054396f7f426bf434` |
| 214 | `/apex/com.android.i18n/lib64/libicuuc.so` | `cb6ea56cb89fb09bb6678bf3cececb24dc72d3e61b67be6eccaf9175dc6763c2` |

### VNDK v31 APEX paths / VNDK v31 APEX 路径

Completing these ten mappings needs same-build original notices and path mappings for each 32-bit and 64-bit member, tied to the captured hashes. The factory com.android.vndk.v31 APEX/CAPEX with its notice and member inventories, or an equivalent factory build-generated notice and digest inventory, would provide those records. The same-basename system/recovery contexts above cover seven entries. Entries 217, 218, and 223 have zero basename occurrences across the captured notices.

这十项仍需同一原厂版本的原始声明及逐个 32/64 位成员的路径映射，并与所捕获哈希关联。包含声明及成员清单的原厂 com.android.vndk.v31 APEX/CAPEX，或等效的原厂构建声明与摘要清单，均可提供此类记录。上方同名 system/recovery 线索涉及七项，第 217、218、223 项在已捕获声明中均无文件名命中。

| Inventory # / 清单序号 | Unresolved manifest source / 待补清单来源 | Captured SHA-256 / 捕获 SHA-256 |
| --- | --- | --- |
| 215 | `/apex/com.android.vndk.v31/lib/libc_secshared.so` | `958224bcd7b4b110295616c5cca2364e681d11340831aa1c158284b61d9a2b58` |
| 216 | `/apex/com.android.vndk.v31/lib/libhilog.so` | `f7535afff16f7d28466058b101f835c04a7ad3c6d2f20532181fbe9bb4756ed6` |
| 217 | `/apex/com.android.vndk.v31/lib/libhitrace.so` | `6bfc6c7ff0a3ccee7c617e978b210fb58ffe67cec36df847a21e8e980c7286df` |
| 218 | `/apex/com.android.vndk.v31/lib/libhwlog.so` | `db5785e3b4bf1a30e3646c18bdc3f2b06ff3608d605b56490d8632f9754f26c7` |
| 219 | `/apex/com.android.vndk.v31/lib/vendor.huawei.hardware.graphics.common@1.0.so` | `6cdce99aba7e8cf423f5cb30099d4a12115eda84ffab089b0f45f87496a748a7` |
| 220 | `/apex/com.android.vndk.v31/lib64/android.hardware.biometrics.fingerprint@2.1.so` | `bcc5319858afce497d15d55d87795b7ff793bef6fae20d8cc3e70658df1acde1` |
| 221 | `/apex/com.android.vndk.v31/lib64/libc_secshared.so` | `6af29d289ad56cd04b249f62a0f45007dfca0a34d3941075565da18ec8f64a03` |
| 222 | `/apex/com.android.vndk.v31/lib64/libhilog.so` | `eb34221b16393a474a28ce3911e82763544af090c11c73aa0580df2f1cc5532e` |
| 223 | `/apex/com.android.vndk.v31/lib64/libhitrace.so` | `1919b131c7e58dba084f22d88ad92fcbb3687f5a952dba44116a89c6033cc17d` |
| 224 | `/apex/com.android.vndk.v31/lib64/vendor.huawei.hardware.graphics.common@1.0.so` | `936a6c66c87b3d46bbff002a17133aa2f1c1f6a8f5236a715c8f6dea2809b5e6` |

### OHOS ICU data path / OHOS ICU 数据路径

This data path has zero basename occurrences in the captured notices. Completing its exact-path mapping needs a same-build original notice entry naming this path and identifying the captured data file. The exact ICU data source revision, generation inputs tied to this SHA-256, and original source notices for the six packaged dictionaries remain the source-identification items recorded above. The recorded ICU 68 header and 3,857-member package directory provide the available data-identification evidence.

该数据路径在已捕获声明中无文件名命中。准确路径对应仍需同版本的原始声明条目，明确该路径及所捕获数据文件。与下列 SHA-256 关联的准确 ICU 数据源码版本、生成输入及包内六个词典的源码原始声明，继续作为上方已登记的来源待核实项。现有数据身份依据为已登记的 ICU 68 头部及含 3,857 项的包目录。

| Inventory # / 清单序号 | Unresolved manifest source / 待补清单来源 | Captured SHA-256 / 捕获 SHA-256 |
| --- | --- | --- |
| 225 | `/system/usr/ohos_icu/icudt68l.dat` | `ca2556644de2cefe1daf8d34c69ba6645830b4a0b4f75e75dfbff2b6bc81aa4e` |

## Remaining source mapping / 待补充的来源对应

- Complete original path-to-notice mapping for the 39 payload paths without an exact factory NOTICE path entry, including the three i18n APEX libraries and ICU data. / 补齐尚无原厂 NOTICE 准确路径条目的 39 个提取路径，包含三个 i18n APEX 库及 ICU 数据。
- Identify exact factory source revisions, changes, and applicable component-specific terms for the retained files, including BoringSSL and CRYPTOGAMS assembly. / 确定保留文件的准确原厂源码版本、修改及适用组件条款，涵盖 BoringSSL 与 CRYPTOGAMS 汇编。
- Identify the ICU 68 point release, the source contents of the six packaged dictionaries, factory data changes, and their complete applicable notices. / 确定 ICU 68 具体发行版、六个包内词典的源码内容、原厂数据修改及完整适用声明。
