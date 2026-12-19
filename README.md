# Huawei Mate 50 vendor files / 华为 Mate 50 厂商文件

[English](#english) | [中文](#中文)

Maintainer / 维护者 **Codex**

| Item / 项目 | Value / 内容 |
| --- | --- |
| Device / 设备 | Huawei Mate 50 CET-AL00 |
| Project device name / 项目设备名 | `cetus` |
| Branch / 分支 | `lineage-24.0` |
| Android source path / Android 源码路径 | `vendor/huawei/cetus` |
| Factory baseline / 原厂基线 | `CET-AL00 4.0.0.128(C00E116)`, Android 12, vendor API 31 |
| Payload / 文件集合 | 224 shared libraries + 1 ICU data file / 224 个共享库及 1 个 ICU 数据文件 |
| Total size / 总大小 | 69,899,760 bytes / 字节 |

## English

This repository supplies the factory compatibility libraries and data used by the Huawei Mate 50 LineageOS 24 port. The matching device tree owns the extraction manifest and integration configuration. Build and hardware status are maintained with that device tree. [Device tree](https://github.com/Lazyberry125/android_device_huawei_cetus) · [Local manifest](https://github.com/Lazyberry125/mate50-lineageos24-manifest)

### Integration

Sync this repository to `vendor/huawei/cetus` with the matching `lineage-24.0` device tree. The device tree's `proprietary-files.txt` pins each source path, destination, and SHA-1. From the Android source root, regenerate the four build definitions using the existing payload.

```sh
python3 device/huawei/cetus/extract-files.py --regenerate_makefiles
```

All 225 files match the pinned manifest, saved capture SHA-256 values, byte counts, and captured files. The inventory preserves the two graphics-library path mappings and all 17 located embedded notice strings. Complete factory NOTICE sections name 186 payload source paths in 39 groups. The notice map records the ICU and CRYPTOGAMS evidence scope. Generator provenance includes a pinned extract-utils revision that reproduces all four build definitions byte-for-byte. [File inventory](BLOB-SOURCES.md) · [Provenance](PROVENANCE.md) · [Original notices](NOTICE.md)

### Licensing and references

Project-authored documentation uses Apache License 2.0. Generated template text retains The LineageOS Project's Apache-2.0 attribution. Factory files retain their applicable component and firmware terms. The license map records the known scope and remaining source-identification questions. [License scope](LICENSE.md)

README organization and attribution presentation reference the upstream LineageOS vendor and device documentation. [LineageOS vendor](https://github.com/LineageOS/android_vendor_lineage/blob/lineage-24.0/README.mkdn) · [Xiaomi SM8250 device tree](https://github.com/LineageOS/android_device_xiaomi_sm8250-common/blob/lineage-24.0/README.md)

## 中文

本仓库提供 Huawei Mate 50 移植 LineageOS 24 所需的原厂兼容库与数据。配套设备树维护提取清单、集成配置及构建与硬件状态。[设备树](https://github.com/Lazyberry125/android_device_huawei_cetus) · [本地清单](https://github.com/Lazyberry125/mate50-lineageos24-manifest)

### 集成

将本仓库同步至 `vendor/huawei/cetus`，并配套使用 `lineage-24.0` 设备树。设备树中的 `proprietary-files.txt` 固定逐文件来源路径、目标路径及 SHA-1。在 Android 源码根目录使用现有文件重新生成四份构建定义。

```sh
python3 device/huawei/cetus/extract-files.py --regenerate_makefiles
```

全部 225 个文件均与提取清单固定哈希、保存的捕获 SHA-256、字节数及捕获文件一致。逐文件表保留两个图形库的路径对应关系及 17 处嵌入声明引用。原厂 NOTICE 的 39 组完整声明列出 186 个提取来源路径，声明表记录 ICU 及 CRYPTOGAMS 的对应范围。来源记录固定了能够逐字节重现四份构建定义的 extract-utils 版本。[逐文件清单](BLOB-SOURCES.md) · [来源记录](PROVENANCE.md) · [原始声明](NOTICE.md)

### 许可与参考

项目原创文档采用 Apache License 2.0。生成模板文字保留 The LineageOS Project 的 Apache-2.0 归属。原厂文件沿用各自适用的组件及固件条款，许可映射记录已知范围与待核实的源码对应关系。[许可范围](LICENSE.md)

README 的组织方式与归属展示参考上游 LineageOS 厂商及设备文档。[LineageOS 厂商仓库](https://github.com/LineageOS/android_vendor_lineage/blob/lineage-24.0/README.mkdn) · [Xiaomi SM8250 设备树](https://github.com/LineageOS/android_device_xiaomi_sm8250-common/blob/lineage-24.0/README.md)
