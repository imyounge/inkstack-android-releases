---
name: install-kavita-books-android
description: 在 Android 手机或平板上安装或更新墨栈 InkStack（KavitaBooks）客户端。当用户要求安装、部署、升级或通过 adb 安装 InkStack APK 时使用。Downloads the official InkStack APK from the signed update manifest, verifies its size and SHA-256, installs it over adb when a device is available (or saves it for manual install), and verifies the installed version.
---

# 安装 / 更新 墨栈 InkStack（Android 客户端）

从官方更新源获取最新版 APK，校验后安装到 Android 设备。适用于首次安装与覆盖升级（同一签名可保留本地数据与阅读进度）。

## 安全边界（必须遵守）

- 只从官方更新清单 `https://imyounge.github.io/inkstack-android-releases/android/latest.json` 指向的地址下载 APK；`apkUrl` 必须是 HTTPS，且主机为 `imyounge.github.io`（与清单同域）。不要使用第三方网盘、镜像或用户临时提供的地址。
- 下载后必须校验 `size` 与 `sha256`（64 位十六进制），不一致就停止并报告。
- 不索取、不记录用户的 Kavita 服务器地址或 Auth Key；首次启动时由用户在设备上自行填写。
- 不要擅自执行卸载、清空应用数据或修改系统安全设置。若因签名/包名不一致无法覆盖安装，先向用户说明「卸载会清除应用数据、阅读进度与已下载文件」，得到明确同意后才能卸载重装。
- 无 adb 时，只把已校验的 APK 放到用户可访问的位置并说明手动安装步骤，不要自动开启「未知来源安装」。

## 包信息与清单校验

- 包名：`io.github.imyounge.kavitabooks`（公开版）。旧内部测试版包名 `com.younge.kavitabooks` 不能覆盖升级，本 Skill 只处理公开版。
- 清单字段校验：`app` 必须为 `KavitaBooks`；`package` 必须等于上面的包名；`apkUrl` 为 HTTPS 且主机为 `imyounge.github.io`；`sha256` 为 64 位十六进制；`size > 0`；`versionName`、`versionCode` 非空。

## 第 1 步：下载并校验 APK

1. 获取 `https://imyounge.github.io/inkstack-android-releases/android/latest.json`，按上面的规则校验字段。
2. 把 `apkUrl` 下载到临时文件（如 `mktemp` 路径），校验文件大小 == `size`、SHA-256 == `sha256`。不一致就停止。
3. 可选：若本机有 `apksigner`，可执行 `apksigner verify --print-certs <apk>` 确认签名有效（不替代哈希校验）。

## 第 2 步：安装

先检查是否可用 adb：`adb devices`。

### 有已授权的设备（状态为 `device`）

多台设备时向用户确认目标设备，用 serial 指定：

`adb -s <serial> install -r <apk路径>`

- 成功：进入第 3 步。
- 报 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`（签名不一致）：说明设备上装的是不同签名的旧版本（例如旧内部测试版）。卸载会清空应用数据与下载文件——只有用户明确同意后才可 `adb -s <serial> uninstall io.github.imyounge.kavitabooks` 后重新安装，否则停止并说明原因。
- 报 `INSTALL_FAILED_VERSION_DOWNGRADE`：设备上已有的版本更高，先向用户确认是否确实要降级，不要擅自加 `-d`。

### 没有 adb / 设备未连接

- 把已校验的 APK 复制到用户可访问的位置（电脑下载目录，或通过 USB/MTP 复制到手机 `Download` 目录），告诉用户在手机上打开 APK，按系统提示允许「安装未知应用」并完成安装。

## 第 3 步：验证与收尾

- adb 安装后执行：`adb -s <serial> shell dumpsys package io.github.imyounge.kavitabooks | grep -E "versionName|versionCode"`，确认与清单的 `versionName` / `versionCode` 一致。
- 首次启动：提醒用户打开应用，在连接向导中自行填写 Kavita 服务器地址与 Auth Key（Kavita → 用户设置 → OPDS / KOReader 密钥）。
- 汇报：版本号、包名、安装方式（adb / 手动）、校验结果。
- 后续升级：重复本 Skill，或直接在应用内「设置 → 应用更新」更新（同一签名可覆盖安装并保留数据）。

## 常见问题

- 安装报 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`：多为旧内部测试版或 Debug 签名版本，按第 2 步处理。
- `adb` 找不到设备：检查 USB 调试授权、数据线/驱动，或让用户改用无线调试；不要反复盲目重试。

## 从源码构建（可选，仅开发用途）

仅在用户明确要求时：需要 JDK 17 与 Android SDK（compileSdk 35、build-tools 35.0.1），在仓库根目录执行 `./gradlew assembleDebug`，产物为 `app/build/outputs/apk/debug/app-debug.apk`。Debug 包使用调试签名，与正式版签名不同，不能覆盖安装正式版；日常使用请安装官方 Release APK。