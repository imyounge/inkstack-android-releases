# 墨栈 InkStack · Android 下载与更新清单

Android 安装包与在线更新清单托管在公开分发仓 `inkstack-android-releases` 的 `gh-pages` 分支，由 GitHub Pages 发布。

- 下载与版本说明首页：https://imyounge.github.io/inkstack-android-releases/
- 公开更新记录页：https://imyounge.github.io/inkstack-android-releases/releases.html
- 安装指南 Skill（供 AI 助手读取）：https://raw.githubusercontent.com/imyounge/inkstack-android-releases/main/skills/install-kavita-books-android/SKILL.md

## 固定下载地址

| 通道 | 更新清单 | 安装包直链 |
| --- | --- | --- |
| 稳定版（默认） | `https://imyounge.github.io/inkstack-android-releases/android/latest.json` | `https://imyounge.github.io/inkstack-android-releases/android/inkstack.apk` |
| Nightly（尝鲜） | `https://imyounge.github.io/inkstack-android-releases/android/nightly/latest.json` | `https://imyounge.github.io/inkstack-android-releases/android/nightly/inkstack-nightly.apk` |

手动覆盖安装（同签名且 `versionCode` 更高时保留应用数据）：

```bash
adb install -r inkstack.apk
```

## 更新清单字段

客户端 `UpdateChecker.parseManifest` 读取以下字段（UTF-8 JSON）：

- `app`：固定 `"KavitaBooks"`（客户端强制校验）
- `package`：固定 `"io.github.imyounge.kavitabooks"`（客户端校验包名）
- `versionName`：完整展示版本号（如 `0.1.1`；Nightly 为 `0.1.1-nightly.20261222` 格式）
- `versionCode`：正整数，客户端以它与本机 `versionCode` 比较判断新旧
- `apkUrl`：对应通道 APK 的绝对 HTTPS 地址（必须与清单同域同端口）
- `size` / `sha256`：APK 字节大小与小写十六进制 SHA-256 校验值
- `notes`（可选）：面向用户的分行要点摘要（内部工程记账已过滤）
- `updatedAt`：构建完成 UTC 时间字符串

## 通道切换与回退说明

- 更新只提示、不静默安装：切换通道后会立即检查一次更新，弹出更新对话框后由用户确认下载并通过系统安装器安装。
- 从 Nightly 切回稳定通道不会自动降级或替换已安装版本。新规则下的稳定版 `versionCode` 高于旧 Nightly，可直接覆盖安装；若当前稳定版 `versionCode` 低于已装的 Nightly，应用会提示等待更高版本码的稳定版。
- 立即装回低 `versionCode` 旧稳定版只能先卸载再安装，会清除本机应用数据，请先备份。

## 分支维护说明

CI 发布时只叠加文件、不清理 `gh-pages` 上其它目录：

- 稳定版发布更新站点静态文件、`releases.html` / `releases.json` 和 `android/` 根下的稳定文件；
- Nightly 发布只更新 `gh-pages` 下的 `android/nightly/` 目录，不改动站点首页、稳定清单或公开更新记录页。
