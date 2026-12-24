# 墨栈 InkStack — Android 分发仓

本仓库负责公开发布 **墨栈 InkStack Android 客户端**的安装包（APK）、在线更新清单与下载说明页，使安装与自动更新无需访问私有源码仓。

- **下载首页（GitHub Pages）**：https://imyounge.github.io/inkstack-android-releases/
- **公开更新记录页**：https://imyounge.github.io/inkstack-android-releases/releases.html
- **AI 一键安装 Skill（公开可直接读取）**：https://raw.githubusercontent.com/imyounge/inkstack-android-releases/main/skills/install-kavita-books-android/SKILL.md
- **第三方组件声明**：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) ｜ **许可**：[LICENSE](LICENSE)（AGPL-3.0-or-later）

## 分支说明

| 分支 | 内容 | 维护方式 |
| --- | --- | --- |
| `main` | 本 README、`LICENSE`、`THIRD_PARTY_NOTICES.md` 与公开 AI 安装 Skill（供人类浏览和 AI 助手通过 raw 链接读取） | 人工维护；**不要把 APK 传到 `main`** |
| `gh-pages` | GitHub Pages 下载首页、`releases.html` / `releases.json`、稳定版 APK 与 Nightly APK 及各自 `latest.json` | GitHub Actions 自动构建发布 |

- 稳定版工作流（`release.yml`，推送 `v*` tag 触发）发布站点文件、`releases.html` 与 `android/` 下的稳定文件；**不推 `main` 分支**。
- Nightly 工作流（`nightly.yml`，每日定时或手动触发）只更新 `gh-pages` 上的 `android/nightly/` 目录，不会覆盖站点首页、公开更新记录页或稳定版文件。

## 固定下载与清单地址

| 通道 | 更新清单 | APK 直链 |
| --- | --- | --- |
| 稳定版（默认） | `https://imyounge.github.io/inkstack-android-releases/android/latest.json` | `https://imyounge.github.io/inkstack-android-releases/android/inkstack.apk` |
| Nightly（尝鲜） | `https://imyounge.github.io/inkstack-android-releases/android/nightly/latest.json` | `https://imyounge.github.io/inkstack-android-releases/android/nightly/inkstack-nightly.apk` |

安装与覆盖升级命令（同签名且高 `versionCode` 时保留数据）：

```bash
adb install -r inkstack.apk
```

## 给 AI 助手的安装提示词

把下面这段提示词发给能运行终端命令的 AI 助手：

```text
请读取并严格按这份安装说明帮我安装 Android 版墨栈 InkStack：
https://raw.githubusercontent.com/imyounge/inkstack-android-releases/main/skills/install-kavita-books-android/SKILL.md
请先核对设备架构与签名信息，安装前告诉我将执行的 adb 命令；如需连接我的手机请先征求同意。
```

Skill 校验 `app` 必须为 `KavitaBooks`、包名为 `io.github.imyounge.kavitabooks`、清单与 APK 同源 HTTPS、大小与 SHA-256 一致。目录名 `install-kavita-books-android` 与清单标识 `KavitaBooks` 是历史协议常量，为兼容保留。

## 通道选择与回退注意

- **稳定版与 Nightly 升级**：未来新发布的稳定版使用单调递增时间 `versionCode`（高于已发布的 Nightly），可直接提示覆盖安装；当前线上稳定版 `0.1.1` 仍为旧的 `versionCode=17`。
- **更新不静默安装**：切换通道会立即检查一次更新，但下载与安装均需用户在弹窗和系统安装器中确认。
- **回旧版风险**：Android 不能低版本号覆盖降级。立即装回低 `versionCode` 的旧稳定版必须先卸载，会清空本机配置、已下载书籍和阅读进度，请先备份。
- **`0.1.0` 及更早用户**：若收不到更新提示，请手动下载稳定版 `inkstack.apk` 用 `adb install -r` 覆盖一次。
- 完整功能说明见 Pages 首页与公开更新记录页；本仓库 `README` 与客户端内应用名称统一为「墨栈 InkStack」。
