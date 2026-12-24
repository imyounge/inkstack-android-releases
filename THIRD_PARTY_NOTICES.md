# Third-Party Notices / 第三方组件声明

墨栈 InkStack（KavitaBooks）使用或内置了以下第三方组件。各组件的版权归其作者所有，并分别按其许可证使用；本项目自身的许可证（AGPL-3.0-or-later）不改变这些组件原有的许可条件。

## Bundled frontend libraries / 内置前端库

| 组件 | 版本 | 许可证 | 仓库内位置 | 上游 |
| --- | --- | --- | --- | --- |
| epub.js | 0.3.93 | BSD-2-Clause | `app/src/main/assets/reader/vendor/epub.min.js` | https://github.com/futurepress/epub.js |
| JSZip | 3.10.1 | MIT（双许可 MIT OR GPL-3.0-or-later；本项目选择 MIT） | `app/src/main/assets/reader/vendor/jszip.min.js` | https://github.com/Stuk/jszip |
| pako（随 JSZip 打包） | 1.0.x（JSZip 3.10.1 依赖 `~1.0.2`） | MIT | 内置在 `jszip.min.js` 中 | https://github.com/nodeca/pako |
| PDF.js（pdfjs-dist） | 3.11.174 | Apache-2.0 | `app/src/main/assets/reader/vendor/pdf.min.js`、`pdf.worker.min.js` | https://github.com/mozilla/pdf.js |

说明：

- 上述版本通过 npm 发布包核对：`epub.min.js`、`jszip.min.js`、`pdf.min.js` 和 `pdf.worker.min.js` 的 SHA-256 分别与 `epubjs@0.3.93`、`jszip@3.10.1`、`pdfjs-dist@3.11.174` 对应的 `dist/` / `build/` 文件一致。
- JSZip 的浏览器构建中随附了 pako 及其他 MIT 许可的运行时小依赖；pako 的 MIT 声明随 JSZip 许可一并列于 `licenses/MIT-JSZip-pako.txt`。
- 对应的完整许可证文本：
  - epub.js（BSD-2-Clause）：[`licenses/BSD-2-Clause-epub.js.txt`](licenses/BSD-2-Clause-epub.js.txt)
  - JSZip / pako（MIT）：[`licenses/MIT-JSZip-pako.txt`](licenses/MIT-JSZip-pako.txt)
  - PDF.js（Apache-2.0）：[`licenses/Apache-2.0.txt`](licenses/Apache-2.0.txt)

### 许可要点（非法律意见）

- **epub.js**：BSD-2-Clause，分发时保留版权声明、条件列表与免责声明即可；完整声明见 `licenses/BSD-2-Clause-epub.js.txt`。
- **JSZip**：原作者以 MIT 或 GPL-3.0-or-later 双许可发布，本项目按 **MIT** 使用，降低与 AGPL-3.0 组合时的许可解释成本；再分发时保留 `licenses/MIT-JSZip-pako.txt`。
- **PDF.js**：Apache-2.0，保留版权与许可声明，并附上 Apache-2.0 全文；完整文本见 `licenses/Apache-2.0.txt`。

## Android runtime dependencies / Android 运行时依赖

以下直接依赖随 APK 分发，均采用 **Apache-2.0**（完整文本见 [`licenses/Apache-2.0.txt`](licenses/Apache-2.0.txt)）。其传递依赖沿用各自许可证；以 Gradle 依赖树及各组件发布包中的许可文件为准。

| 组件 | 版本 / 范围 | 许可证 |
| --- | --- | --- |
| Kotlin Standard Library / kotlinx.coroutines | 由 Kotlin 插件与依赖解析确定 | Apache-2.0 |
| AndroidX Core KTX | 1.15.0 | Apache-2.0 |
| AndroidX Activity Compose | 1.10.0 | Apache-2.0 |
| AndroidX Lifecycle（runtime-ktx / viewmodel-compose） | 2.8.7 | Apache-2.0 |
| Jetpack Compose（BOM 2024.12.01：UI、Material3、Material Icons） | BOM 2024.12.01 | Apache-2.0 |
| Coil（coil-compose） | 2.7.0 | Apache-2.0 |
| OkHttp / Okio | 4.12.0 / 由 OkHttp 解析确定 | Apache-2.0 |

仅用于构建或测试、不随 APK 分发的依赖（例如 JUnit 4、kxml2、org.json）不在上述运行时清单中。

## Updating this file / 维护说明

升级 `app/src/main/assets/reader/vendor/` 中的前端库时，请同时更新本文件中的版本号、许可证文本与对应链接，并用发布包中的许可证文件核对版权声明。
