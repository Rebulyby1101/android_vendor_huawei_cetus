# License scope / 许可范围

[English](#english) | [中文](#中文)

## English

| Material | Applicable scope |
| --- | --- |
| Project-authored prose in `README.md`, `LICENSE.md`, `NOTICE.md`, `PROVENANCE.md`, and `BLOB-SOURCES.md` | Apache License 2.0. Original third-party quotations and notices retain their terms. Maintainer attribution is Codex. |
| Template-derived text in `Android.bp`, `Android.mk`, `BoardConfigVendor.mk`, and `cetus-vendor.mk` | The LineageOS Project, Apache-2.0. The generating modules carry the original SPDX attribution. Device paths, module names, and dependency lists come from the device manifest and ELF metadata. |
| `proprietary/**` | Original component and firmware terms apply to each file. Factory NOTICE sections explicitly name 186 source paths. The remaining 39 payload paths and exact factory source revisions require further source mapping. The inventory records the available path-level and container-level evidence. |
| Reproduced third-party notices and license texts | Original copyright holders and upstream terms, recorded in the source register. |

The complete Apache License 2.0 text accompanies the project documentation and upstream template attribution. Distribution of Apache-covered material follows its section 4, including applicable copyright, modification, and NOTICE requirements. Original binary notices are retained in the notice register. [Apache License 2.0](LICENSE-APACHE-2.0) · [NOTICE.md](NOTICE.md)

The complete opening license block from upstream zlib 1.2.11 `zlib.h` is included for the `libz.so` version identified by its embedded strings. Factory changes and the exact source mapping remain recorded as open provenance items. The complete historical BoringSSL license and ICU 68.2 license are included locally and occur verbatim in the factory crypto and recovery ICU notices. CRYPTOGAMS source headers and its original project license preserve the upstream copyright and origin-dependent terms. The three i18n APEX libraries and ICU data retain their open notice-mapping items. [BoringSSL](LICENSE-BORINGSSL) · [ICU 68.2](LICENSE-ICU-68.2) · [CRYPTOGAMS](LICENSE-CRYPTOGAMS) · [Original assembly notices](NOTICE-CRYPTOGAMS-BORINGSSL.txt) · [zlib 1.2.11 notice](LICENSE-ZLIB-1.2.11) · [PROVENANCE.md](PROVENANCE.md)

## 中文

| 材料 | 适用范围 |
| --- | --- |
| `README.md`、`LICENSE.md`、`NOTICE.md`、`PROVENANCE.md` 和 `BLOB-SOURCES.md` 中的项目原创文字 | 采用 Apache License 2.0。第三方原文引述与声明保留原有条款，维护者署名为 Codex。 |
| `Android.bp`、`Android.mk`、`BoardConfigVendor.mk` 和 `cetus-vendor.mk` 中源于上游模板的文字 | 归属 The LineageOS Project，采用 Apache-2.0。生成模块带有原始 SPDX 归属声明，设备路径、模块名称与依赖列表来自设备清单和 ELF 元数据。 |
| `proprietary/**` | 各文件适用原有组件及固件条款。原厂 NOTICE 明确列出 186 个来源路径，其余 39 个提取路径及准确原厂源码版本仍待补齐来源对应。逐文件清单记录现有路径级及容器级依据。 |
| 收录的第三方声明及许可全文 | 保留原权利人及上游条款，来源登记于证据表。 |

随附的 Apache License 2.0 全文用于项目文档及上游模板归属。分发适用 Apache 的材料时，遵循其第 4 条中适用的版权、修改标记及 NOTICE 要求。二进制中的原始声明保留在声明表中。[Apache License 2.0](LICENSE-APACHE-2.0) · [NOTICE.md](NOTICE.md)

嵌入版本字符串标识的 `libz.so` 对应上游 zlib 1.2.11，仓库收录其 `zlib.h` 开头的完整许可块。原厂修改及准确源码对应关系继续作为来源待核实项记录。仓库随附历史 BoringSSL 及 ICU 68.2 许可全文，分别与原厂加密库及 recovery ICU 声明中的文字逐字节相同。CRYPTOGAMS 源码头部及原项目许可保留上游版权与按获取来源适用的条款。三个 i18n APEX 库及 ICU 数据的具体声明对应继续登记为待补齐项。[BoringSSL](LICENSE-BORINGSSL) · [ICU 68.2](LICENSE-ICU-68.2) · [CRYPTOGAMS](LICENSE-CRYPTOGAMS) · [原始汇编声明](NOTICE-CRYPTOGAMS-BORINGSSL.txt) · [zlib 1.2.11 声明](LICENSE-ZLIB-1.2.11) · [PROVENANCE.md](PROVENANCE.md)
