# Huawei Mate 50 vendor files

Vendor files for the Huawei Mate 50 CET-AL00 (`cetus`) LineageOS device configuration.

## Integration

Sync this project to `vendor/huawei/cetus` together with the matching `android_device_huawei_cetus` device tree and `mate50-lineageos24-manifest`. The device tree contains the file mapping and integration configuration.

From the Android source root, the device tree helper can regenerate the vendor build definitions from the checked-out files.

```bash
python3 device/huawei/cetus/extract-files.py --regenerate_makefiles
```

## License and attribution

This repository contains files originating from factory software and other upstream components. Their applicable terms remain in effect. Review [LICENSE.md](LICENSE.md) and [NOTICE.md](NOTICE.md) before use or redistribution.

Project documentation is licensed under Apache License 2.0. Generated LineageOS template content retains its upstream attribution.

---

# 华为 Mate 50 vendor 文件

本仓库为 Huawei Mate 50 CET-AL00（`cetus`）的 LineageOS 设备配置提供 vendor 文件。

## 集成

将本项目同步至 `vendor/huawei/cetus`，并配套使用`android_device_huawei_cetus` 设备树和 `mate50-lineageos24-manifest`。文件映射与集成配置由设备树维护。

在 Android 源码根目录执行设备树提供的辅助脚本，可根据已同步文件重新生成 vendor 构建定义。

```bash
python3 device/huawei/cetus/extract-files.py --regenerate_makefiles
```

## 许可与归属

本仓库包含来自原厂软件及其他上游组件的文件，使用时须遵守各自适用条款。使用或再分发前请阅读 [LICENSE.md](LICENSE.md) 与 [NOTICE.md](NOTICE.md)。

项目文档采用 Apache License 2.0。LineageOS 生成模板内容保留其上游归属说明。
