# 墨栈 InkStack for Android — 更新分发（Releases）

本仓库 **只托管墨栈 InkStack for Android 的构建产物与更新清单**（由 `gh-pages` 分支通过 GitHub Pages 提供），**不包含任何源码**。

- 源码维护在私有仓库中，由其 GitHub Actions 构建、签名后推送到本仓库的 `gh-pages` 分支。
- 本仓库为公开只读分发通道：客户端匿名读取更新清单与安装包，不需要也不携带任何凭据。
- 请不要向本仓库提交 PR 或修改文件；内容会在下次发布时被覆盖。

## 更新通道

| 通道 | 更新清单 | 安装包 |
| --- | --- | --- |
| 稳定（Stable） | https://imyounge.github.io/inkstack-android-releases/android/latest.json | https://imyounge.github.io/inkstack-android-releases/android/inkstack.apk |
| Nightly（尝鲜） | https://imyounge.github.io/inkstack-android-releases/android/nightly/latest.json | https://imyounge.github.io/inkstack-android-releases/android/nightly/inkstack-nightly.apk |

- 站点首页：https://imyounge.github.io/inkstack-android-releases/
- `gh-pages` 分支由私有源码仓库的 GitHub Actions 自动推送：稳定发布工作流只更新稳定部分，每日 Nightly 工作流只更新 `android/nightly/`，两个频道互不覆盖。
- 清单字段见 `android/README.md`；历史版本的发布记录保存在私有源码仓库的 GitHub Release 中。