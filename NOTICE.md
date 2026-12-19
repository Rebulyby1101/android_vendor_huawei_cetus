# Attribution and original notices / 归属及原始声明

## English

Codex maintains this integration. Generated build text retains The LineageOS Project's Apache-2.0 attribution. Original factory NOTICE sections explicitly name 186 payload source paths in 39 groups. The tables below retain 17 embedded attribution entries from four payload files, with decimal, zero-based offsets. [Per-file map](BLOB-SOURCES.md) · [Source register](PROVENANCE.md)

The 2026-12-18 local audit leaves 39 exact payload-path mappings open. Ten have same-basename notice entries under other paths and 29 have zero basename occurrences in the 91 captured originals. The per-path register records the missing factory inventories, APEX-internal mappings, and ICU data materials. [Factory NOTICE path audit](PROVENANCE.md#factory-notice-path-audit)

## 中文

本集成由 Codex 维护，生成构建文字保留 The LineageOS Project 的 Apache-2.0 归属。原厂 NOTICE 的 39 组声明明确列出 186 个提取来源路径。下表保留四个文件中的 17 处嵌入归属，偏移量采用从零开始的十进制数。[逐文件对应](BLOB-SOURCES.md) · [来源记录](PROVENANCE.md)

2026-12-18 本地核查后，39 项提取路径与原厂声明的准确对应仍待补齐。其中 10 项在其他路径下有同名声明条目，29 项在 91 份捕获原文中连文件名也未命中。逐项表已登记所缺原厂清单、APEX 内部映射及 ICU 数据材料。[原厂 NOTICE 路径核查](PROVENANCE.md#factory-notice-path-audit)

## Included originals / 随附原文

| Material / 材料 | Original text / 原文 | Evidence scope / 对应范围 |
| --- | --- | --- |
| Factory notices / 原厂声明 | [42 complete sections / 42 个完整章节](NOTICE-FACTORY-SYSTEM.txt) | F01–F39 name 186 payload source paths. S-ANDROIDICU and S-ICU name recovery libraries, and P-I18N names the i18n APEX container. / F01–F39 列出 186 个提取来源路径，S-ANDROIDICU 与 S-ICU 列出 recovery 库，P-I18N 列出 i18n APEX 容器。 |
| BoringSSL | [Complete historical license / 历史许可全文](LICENSE-BORINGSSL) | The factory `F32` section includes this exact text for both `libcrypto.so` paths. Factory source revision and changes remain unresolved. / 原厂 `F32` 章节为两个 `libcrypto.so` 路径收录了逐字节相同的许可，原厂源码版本及修改仍待对应。 |
| ICU 68 / Unicode | [Complete ICU 68.2 license / ICU 68.2 许可全文](LICENSE-ICU-68.2) | Identical license text appears in recovery ICU notices. The specific notice mapping for the three i18n APEX libraries and `icudt68l.dat` remains unresolved. / recovery ICU 声明含相同许可全文，三个 i18n APEX 库及 `icudt68l.dat` 的具体声明对应仍待补齐。 |
| CRYPTOGAMS | [12 upstream source headers / 12 份上游源码声明](NOTICE-CRYPTOGAMS-BORINGSSL.txt) · [Original project license / 原项目许可](LICENSE-CRYPTOGAMS) | The 14 crypto attribution entries match identifier text in 12 pinned BoringSSL assembly templates. The original headers retain their OpenSSL and CRYPTOGAMS origin-dependent terms. / 14 处加密归属与 12 份固定版本 BoringSSL 汇编模板的标识文字对应，原始头部保留按获取来源适用的 OpenSSL 及 CRYPTOGAMS 条款。 |

Original copyright and permission text accompanies each retained notice. The license map records component scope and open source-identification items. / 随附声明保留原始版权及许可文字，许可映射记录组件范围与待补齐的来源对应。[License scope / 许可范围](LICENSE.md)

## Generated build text / 生成构建文字

```text
SPDX-FileCopyrightText: The LineageOS Project
SPDX-License-Identifier: Apache-2.0
```

The attribution appears in the generating Python modules. The full Apache text is included locally. / 该归属来自生成器 Python 模块，仓库随附 Apache 许可全文。[Apache License 2.0](LICENSE-APACHE-2.0)

## N1 · system_ext/lib/cetus/system/libcrypto.so

The factory `F32` section contains the original copyright list and complete BoringSSL license text for both source paths. / 原厂 `F32` 章节保留两个来源路径的原始版权列表及 BoringSSL 许可全文。[Factory notices / 原厂声明](NOTICE-FACTORY-SYSTEM.txt) · [BoringSSL license / BoringSSL 许可](LICENSE-BORINGSSL)

| Byte offset / 字节偏移 | Original text / 原始文字 |
| --- | --- |
| 790412 | `Montgomery multiplication for ARMv4/NEON, CRYPTOGAMS by <appro@openssl.org>` |
| 792448 | `Bit-sliced AES for NEON, CRYPTOGAMS by <appro@openssl.org>` |
| 796160 | `GHASH for ARMv4/NEON, CRYPTOGAMS by <appro@openssl.org>` |
| 796848 | `GHASH for ARMv8, CRYPTOGAMS by <appro@openssl.org>` |
| 798164 | `SHA1 block transform for ARMv4/NEON/ARMv8, CRYPTOGAMS by <appro@openssl.org>` |
| 808138 | `SHA256 block transform for ARMv4/NEON/ARMv8, CRYPTOGAMS by <appro@openssl.org>` |
| 814426 | `SHA512 block transform for ARMv4/NEON, CRYPTOGAMS by <appro@openssl.org>` |

## N2 · system_ext/lib64/cetus/system/libcrypto.so

| Byte offset / 字节偏移 | Original text / 原始文字 |
| --- | --- |
| 220272 | `GHASH for ARMv8, derived from ARMv4 version by <appro@openssl.org>` |
| 220416 | `SHA1 block transform for ARMv8, CRYPTOGAMS by <appro@openssl.org>` |
| 220804 | `SHA256 block transform for ARMv8, CRYPTOGAMS by <appro@openssl.org>` |
| 221576 | `SHA512 block transform for ARMv8, CRYPTOGAMS by <appro@openssl.org>` |
| 227008 | `ChaCha20 for ARMv8, CRYPTOGAMS by <appro@openssl.org>` |
| 1116316 | `Montgomery Multiplication for ARMv8, CRYPTOGAMS by <appro@openssl.org>` |
| 1117804 | `GHASH for ARMv8, CRYPTOGAMS by <appro@openssl.org>` |

## N3 · system_ext/lib64/cetus/system/libz.so

The embedded strings identify zlib 1.2.11. Its complete upstream header license block is included locally. / 嵌入字符串标识 zlib 1.2.11，仓库收录其上游头文件中的完整许可块。[zlib 1.2.11 notice / zlib 1.2.11 声明](LICENSE-ZLIB-1.2.11)

| Byte offset / 字节偏移 | Original text / 原始文字 |
| --- | --- |
| 16079 | `deflate 1.2.11 Copyright 1995-2017 Jean-loup Gailly and Mark Adler` |
| 18489 | `inflate 1.2.11 Copyright 1995-2017 Mark Adler` |

## N4 · system/usr/icu/icudt68l.dat

The ICU 68 package contains 3,857 members, including six dictionary members. The point release and dictionary source contents remain to be identified. / ICU 68 数据包包含 3,857 个成员，其中六个为词典，具体发行版及词典源码内容仍待对应。[ICU data provenance / ICU 数据来源](PROVENANCE.md#icu-68-data--icu-68-数据)

| Byte offset / 字节偏移 | Original text / 原始文字 |
| --- | --- |
| 25 | `Copyright (C) 2016 and later: Unicode, Inc. and others. License & terms of use: http://www.unicode.org/copyright.html` |
