# BiRead

[![一键下载最新版 BiRead](assets/download-biread.svg)](https://github.com/WWeiyiWang/BiRead/releases/download/v0.1.28-beta.34/BiRead-0.1.28-beta.34.xpi)

**beta.33 用户可等待自动更新，beta.32 及更早版本请手动覆盖安装一次 beta.34。** 无需卸载旧版。首次启动后，保持 Zotero 自动检查和自动安装插件更新开启，后续兼容版本即可自动安装。

**BiRead — Bilingual PDF Reader for Zotero**

📖 **第一次使用？[从 GitHub 下载、安装到 Zotero，再到翻译与标注：保姆级中文教程](docs/GETTING_STARTED_ZH.md)**

**GPT 设置：[BiRead 配置 GPT 教程](#biread-配置-gpt-教程)**

**下载安装：[beta.34 XPI 安装包](https://github.com/WWeiyiWang/BiRead/releases/download/v0.1.28-beta.34/BiRead-0.1.28-beta.34.xpi) · [ZIP 备用包](https://github.com/WWeiyiWang/BiRead/releases/download/v0.1.28-beta.34/BiRead-0.1.28-beta.34-install.zip) · [版本说明](https://github.com/WWeiyiWang/BiRead/releases/tag/v0.1.28-beta.34)**

请在电脑浏览器下载，在 Zotero **工具 → 插件 → 齿轮 → 从文件安装插件**中选择 `.xpi`。ZIP 备用包需先解压取出 XPI；不要下载 `Source code` 来安装。手机 Zotero 和浏览器 Connector 不能安装此插件。

BiRead adds bilingual reading to Zotero’s built-in PDF reader. It extracts selectable PDF text, organizes it into reading blocks, and translates those blocks with a translation provider configured in Zotero. You can read the original and translation side by side or use an immersive view, and create Zotero annotations from selected text.

> **Beta:** BiRead is experimental. Expect bugs, layout differences, and breaking changes. Test it with a backup of your Zotero data before relying on it.

## Features

- Immersive reading with bilingual, translation-only, and source-only views; adjustable font size and line spacing.
- PDF comparison view that keeps the original PDF beside selectable translated text and preserves page furniture and layout positions as far as the extracted PDF structure allows.
- Progressive translation, pause/resume, local translation caching, and a per-document glossary.
- Embedded images and local previews for some vector figures; image contents are not translated.
- Reconstruction and translation of some text-based tables; complex or poorly structured tables may remain previews or need checking in the source PDF.
- Zotero highlight and underline annotations linked to the source PDF. Local assisted phrase matching using identical text, glossary entries and previously confirmed pairs, with direct annotation creation and manual bidirectional correction. Unmatched Chinese highlights remain local to BiRead.

PDF structure recognition is heuristic. Scanned PDFs without selectable text are not OCRed. Mobile reading is not implemented.

## Requirements

- Desktop Zotero 8–11 is declared in the add-on manifest. Beta.32 includes Zotero 11 API adaptations. See the release notes for the exact versions and checks tested; this is not a claim that every PDF or operating system has been validated. Zotero 6/7 and mobile apps are not supported by this build.
- A sentence-translation provider configured in Zotero’s Translate settings. Some providers work without an API key; others require credentials or a local service. Availability and pricing are controlled by the provider.
- The update flow was tested on Windows with Zotero 10 and 11. macOS and Linux were not tested for this release. Use the manual checklist before relying on BiRead.

## 本地模型中文教程

想启用离线中英文词组自动对齐？请看 [一键安装本地模型（Windows）](docs/LOCAL_MODEL_ZH.md)。普通翻译不需要安装这个模型；已配置的用户无需重复安装。

## Installation

1. Download the BiRead `.xpi` file attached to the [beta.34 release](https://github.com/WWeiyiWang/BiRead/releases/tag/v0.1.28-beta.34).
2. In Zotero, open **Tools → Plugins**, choose the gear menu, then **Install Plugin From File…**.
3. Select the downloaded `.xpi` and restart Zotero if it asks you to.

### 下载或安装遇到问题

- **“与当前 Zotero 不兼容”**：先在“帮助 → 关于 Zotero”（macOS：Zotero → 关于 Zotero）查看版本。beta.31 的上限是 10.9.9，会被 Zotero 11 拒绝；请安装 beta.34。Zotero 6/7 用户需要先升级到受支持的桌面版本，不要通过修改文件后缀或强行绕过版本检查安装。
- **XPI 被浏览器当成扩展拦截**：使用上方 ZIP 备用包，解压后在 Zotero 内安装 XPI，不要安装到浏览器。
- **GitHub 页面或附件加载失败**：使用电脑的系统浏览器打开上方直接下载链接，避免在社交软件内置浏览器里下载。ZIP 与 XPI 都托管在 GitHub；如果整个 GitHub 连接失败，ZIP 不会解决网络问题。
- **仍然失败**：反馈 Zotero 版本、系统、下载的文件名，以及完整报错截图。不要发送 API 密钥或私人论文。

**Independent identity:** BiRead uses its own Zotero add-on ID and preference namespace. Installing it creates a separate Plugins entry and does not migrate or delete settings or credentials from Translate for Zotero. Provider credentials must be entered again in BiRead.

## BiRead 配置 GPT 教程

**1. 准备 API 额度**

登录 [OpenAI API 平台](https://platform.openai.com/)，在 [Billing](https://platform.openai.com/settings/organization/billing/overview) 确认有可用额度。ChatGPT 会员不等于自动拥有 API 额度。

**2. 创建密钥**

打开 [API Keys](https://platform.openai.com/api-keys) → **Create new secret key**：

- Owned by：`You`
- Name：`BiRead`
- Project：`Default project` 或自己的项目
- 有效期：按需选择
- Permissions：`All`

创建后复制完整密钥。

**3. 填入 BiRead**

Zotero → **设置 → BiRead 的“翻译”页（书本图标）**：

选择 **ChatGPT**，粘贴密钥，点击 **配置**：

| 参数 | 填写内容 |
| --- | --- |
| 接口地址／Endpoint | `https://api.openai.com/v1/chat/completions` |
| 模型／Model | `gpt-4o-mini` |
| 其他参数 | 保持默认 |

**4. 开始使用**

打开 PDF → BiRead → **阅读设置**：

- 正文翻译：选 `ChatGPT`
- 导读服务：选 `ChatGPT`
- 翻译并发：先选 `1 个请求`

生成总结：**论文导读 → 生成全文 AI 导读**。

也可以正文选免费翻译，导读单独用 GPT。两者共用已保存的 API 配置，无需安装本地模型或 OCR。

在 [Usage](https://platform.openai.com/usage) 查看用量；担心超额，可在项目 **Limits** 中设置金额并开启 **Enforce a hard limit**。API 使用会消耗额度，论文文本会发送给对应服务。

## Relationship to zotero-pdf-translate

BiRead is an independent fork based on [zotero-pdf-translate by windingwind](https://github.com/windingwind/zotero-pdf-translate), version 2.4.8. It retains the translation functionality it uses and adds bilingual PDF reading. BiRead is not an official update of, or endorsed by, the upstream project. Users do not need to install zotero-pdf-translate separately to use BiRead.

Both plugins can be installed as separate entries, but simultaneous activation is **not recommended** for this beta. They register overlapping PDF selection-popup and annotation-header handlers, which can cause duplicate translation UI. BiRead namespaces its own UI elements, menus, and preferences, but the shared reader hooks still need a dedicated coexistence test. Disable the upstream plugin while BiRead is enabled; BiRead does not disable or uninstall it automatically. See [the install test and compatibility notes](docs/development/MANUAL_INSTALL_TEST.md).

## Quick start

1. In Zotero’s Translate settings, choose and configure a sentence-translation provider.
2. Open a text-based PDF in Zotero’s built-in reader.
3. Click **BILINGUAL** in the reader toolbar. Use the reading mode selector to switch between immersive reading and PDF comparison.
4. In immersive reading, choose bilingual, Chinese-only, or English-only display and adjust the reading settings.
5. Select text and use the highlight or underline controls to create a standard Zotero annotation on the source PDF. Unmatched Chinese selections are saved locally. Open a mark and choose **绑定 / 重新关联词组** to select and confirm both phrases in the same bilingual paragraph.

Annotation comments save automatically as you type; closing the editor waits for pending saves. The right-click menu contains Highlight, Underline and Comment. Correct a match afterward with the phrase-binding controls.

The [Chinese user guide](biread/BILINGUAL.md) has more details. To install the XPI locally, use the checklist in [MANUAL_INSTALL_TEST.md](docs/development/MANUAL_INSTALL_TEST.md).

## Translation providers and privacy

BiRead uses provider integrations inherited from Translate for Zotero. Translation requests send extracted text to the provider you select; academic-mode requests may also include the academic translation instruction and glossary terms. Annotation matching runs locally without additional provider requests. Optional offline ONNX alignment can be installed with the one-click installer on Windows x64 (about 194 MB from Python.org, PyPI and Hugging Face). Downloads are checksum-verified and the runtime is checked before activation. Manual configuration remains available on other systems. BiRead does not operate a translation server. Provider terms, retention, privacy, and billing apply to your requests.

The add-on stores extracted document text, translations, glossary data, and mapping data in the local Zotero data directory under `biread-bilingual-v1/`. Provider credentials are stored through BiRead’s separate local preference namespace; this code does not add a separate encryption layer. Image previews are generated locally from the opened PDF and are not sent for translation. Existing upstream credentials are not read or changed.

## Known limitations

- PDF reading order, headings, page furniture, figures, and table structure are inferred heuristically and can be wrong on complex layouts.
- Scanned pages without selectable text are unsupported; no OCR is performed.
- Figure previews are limited to extractable images and some caption-associated vector regions. Diagram text stays in the original language.
- Text tables are reconstructed only when rows and columns can be identified reliably.
- Phrase matching uses local known pairs and optionally an offline contextual alignment model. Check the resulting highlights; omissions, paraphrases and repeated words may still require manual binding. Local Chinese annotations and phrase mappings do not sync through Zotero; changing a translation invalidates its old text offsets. See [local model setup](biread/BILINGUAL.md) for runtime requirements.
- Provider speed, quality, availability, rate limits, and API costs are outside BiRead’s control.
- Mobile support and translated-PDF export are not implemented.

## Development

From the `biread/` directory, with Node.js 22 or newer:

```sh
npm ci
npm run typecheck
npm run lint:check
npm run test:bilingual
npm run build
```

`npm test` runs Zotero-based integration tests and may need a Zotero binary and test fixtures. Do not run live-provider tests with private PDFs or real paid credentials.

### Plugin updates

Beta.32 and earlier require one manual installation of beta.34 or later. On first startup the new version resets the old forced-off setting to the Zotero default. Subsequent changes to the plugin update preference are preserved. Automatic installation requires Zotero update checks and automatic plugin updates to be enabled.

For maintainers, publish the tested XPI first. From `biread/`, run `node prepare-update.mjs` against the same build. Review and publish the generated root `update-beta.json` on main only after the public XPI matches. Confirm that the [live update feed](https://raw.githubusercontent.com/WWeiyiWang/BiRead/main/update-beta.json) serves the expected version and hash. Uploading a release alone does not change this feed.

## Contributing

Bug reports, feature requests, and pull requests are welcome through [GitHub Issues](https://github.com/WWeiyiWang/BiRead/issues). Include the Zotero and BiRead versions, operating system, provider name, reproduction steps, expected behavior, and actual behavior. Remove keys, tokens, private PDF text, and personal paths from logs before sharing them.

## Credits

BiRead is an independent fork based on [zotero-pdf-translate by windingwind](https://github.com/windingwind/zotero-pdf-translate), version 2.4.8. It retains upstream translation functionality under a separate add-on identity and preferences. Upstream copyright and license notices are retained; no endorsement by the upstream maintainer is implied.

## License

The upstream package metadata declares **AGPL-3.0-or-later** and its AGPL license text is retained. See [LICENSE](LICENSE). The appropriate copyright notice for BiRead-specific contributions has not been legally reviewed; do not infer authorship from the package metadata.
