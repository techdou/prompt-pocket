# Prompt Pocket

Prompt Pocket 是一个桌面提示词库。在任意应用中按下全局快捷键，就能搜索提示词、填写模板并复制使用。提示词以 Markdown 文件保存在本机，可按需手动同步到坚果云或 GitHub。

[下载安装](https://github.com/techdou/prompt-pocket/releases/latest) · [项目网站](https://techdou.github.io/prompt-pocket/) · [反馈问题](https://github.com/techdou/prompt-pocket/issues) · [English](#english)

![Prompt Pocket 快速调用窗口](site/assets/quick-search.png)

## 下载安装

从 [GitHub Releases](https://github.com/techdou/prompt-pocket/releases/latest) 下载适合当前系统的安装包。

| 平台 | 安装包 |
| --- | --- |
| Windows x64 | `.msi` 或 `-setup.exe` |
| macOS Apple Silicon | `.dmg` |
| Linux x64 | `.deb`、`.rpm` 或 `.AppImage` |

## 快速上手

1. 打开 Prompt Pocket。关闭窗口后可通过托盘或全局快捷键再次打开。
2. 在任意应用中按默认快捷键 `Ctrl+Alt+P`，输入标题或正文里的关键词。
3. 用上下方向键选择结果，按 `Enter`。Windows 会尝试粘贴回唤起前的窗口。macOS 和 Linux 写入剪贴板，再手动粘贴。
4. 用 `Shift+Enter` 临时切换复制格式。快捷键冲突时，可从托盘进入设置并改键。

Windows 自动粘贴失败时，应用会发送系统通知，并在下次唤起时补显提示。剪贴板发生变化时，请重新复制提示词。

切换到「整理提示词」可编辑正文、管理分类、收藏、排序和预览 Markdown。删除或覆盖前的内容可以在设置页的恢复记录中找回。

### 模板

在正文里写 `{{变量}}` 或 `{{变量|默认值}}`。调用时填写本次参数，用 `Ctrl+Enter` 应用并复制。原模板不会被改写。

```markdown
请用{{语气|自然}}的语气，面向{{读者}}总结以下内容：

{{原文}}
```

### 数据与同步

| 平台 | 默认提示词目录 |
| --- | --- |
| Windows | `%APPDATA%/com.promptpocket.app/PromptPocket/` |
| macOS | `~/Library/Application Support/com.promptpocket.app/PromptPocket/` |
| Linux | `~/.config/com.promptpocket.app/PromptPocket/` |

提示词按分类目录保存为 `.md` 文件，可以用文本编辑器打开和维护。文件开头的 Markdown 元数据兼容 `copyMode` 和 `copy_mode` 两种写法。

在「同步设置」中选择后端，填写配置并测试连接，再手动发起上传或下载。

| 后端 | 需要填写 |
| --- | --- |
| 坚果云 | 账号、在坚果云第三方应用管理中生成的 WebDAV 应用密码、远程目录 |
| GitHub 存档 | 仓库 `owner/repo`、分支、可选目录、拥有目标仓库内容读写权限的访问令牌 |

同步发现本地和云端内容分歧时会保留冲突副本。应用通过系统凭据库保存应用密码和访问令牌。GitHub 存档会把提示词写入你选定的仓库，涉及私密内容时请使用私有仓库。

## 本地开发

需要 Node.js 22.6+、Rust 1.89+ 和对应平台的 [Tauri v2 工具链](https://v2.tauri.app/start/prerequisites/)。

```bash
git clone https://github.com/techdou/prompt-pocket.git
cd prompt-pocket
npm ci
npm run tauri:dev
```

| 路径 | 内容 |
| --- | --- |
| `src/` | Svelte 桌面前端 |
| `src-tauri/` | Rust 后端和 Tauri 配置 |
| `tests/` | 浏览器回归测试 |
| `site/` | GitHub Pages 的公开静态资源 |
| `.github/workflows/` | 自动测试、Release 打包和 Pages 发布 |

### 验证与构建

```bash
npm run verify
cargo test --manifest-path src-tauri/Cargo.toml --locked
npx playwright install --only-shell chromium
npm run test:browser
npm run tauri:build
```

GitHub Actions 会在推送和提交拉取请求时运行测试与打包检查。版本标签 `vX.Y.Z` 触发 Release 流程。`site/` 存放项目网站，推送到 `main` 的网站改动会触发 GitHub Pages 流程。

## 反馈问题

如果遇到问题，请在 Issue 中说明系统、应用版本、复现步骤和错误提示。涉及同步时可一并说明所用后端。提交前请从日志和截图中移除账号、令牌、应用密码和私有提示词。[GitHub Issues](https://github.com/techdou/prompt-pocket/issues)

## English

Prompt Pocket is a local-first desktop prompt library. Press `Ctrl+Alt+P` to open it, search your library, then press `Enter` to use the selected prompt. Windows can paste back into the original app. macOS and Linux copy to the clipboard.

- Manage categories, favorites, and recent prompts, with Markdown previews and recoverable edits.
- Reuse templates with `{{variable}}` and `{{variable|default}}`.
- Store prompts as local Markdown and optionally sync manually through GitHub or Nutstore WebDAV.
- Get the installer for your platform from [Releases](https://github.com/techdou/prompt-pocket/releases/latest).

For development, install Node.js 22.6+, Rust 1.89+, and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/). Clone this repository, run `npm ci`, then run `npm run tauri:dev`. The commands under [验证与构建](#验证与构建) cover tests and desktop builds.

## License

[Apache License 2.0](LICENSE)
