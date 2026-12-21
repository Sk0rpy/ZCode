# 本地 HTML 预览外部打开

## 目标

桌面端本地 HTML 预览卡片的“在浏览器中打开”必须直接按文件路径交给操作系统默认应用，打开失败时向用户反馈并写入主进程日志。普通 `http`/`https` 外链继续使用系统浏览器 URL 打开，Web 和远程工作区保持现有行为。内置浏览器工具栏的「在默认浏览器中打开」对本地页面遵循同一约束。

## 行为约束

- 本地桌面 HTML 卡片保留绝对文件路径，菜单动作调用路径打开接口，不再把 `file://` URL 交给 `shell.openExternal`。
- 主进程 `openExternal` IPC 对 `file:` URL 统一分流：`fileURLToPath` 解码（含中文、空格的 percent-encoding，并剥掉 hash/query）后调用 `shell.openPath`；覆盖内置浏览器工具栏等从 `webview.getURL()` 取得 percent-encoded file URL 的入口。转换失败时记主进程日志，不回退 `shell.openExternal`。
- `file:` URL 只表示本机文件。`fileURLToPath` 得到的路径以两个分隔符（`/` 或 `\`）开头时（例如 Windows 上 `file://server/share/a.html`
  得到 `\\server\share\a.html`），主进程在任何文件系统访问之前拒绝并记日志，不调用 `realpath`、`shell.openPath` 或 `shell.openExternal`。
  判断与 `docs/browser-use/local-html-preview.md` 的网络共享规则一致，POSIX 上同样拒绝。`file://localhost/...` 仍视为本机。
  原因：Windows 解析 UNC 路径会连接远端 SMB 并可能发送 NTLM 凭据，而 `realpath` 早于可执行文件确认框；
  URL 可以来自第三方，例如远程 MCP 服务器 OAuth 元数据里的 `authorization_endpoint`，用户点击“授权”即触发。
  本约束只针对 `file:` URL；用户自己打开的网络共享工作区走路径接口 `openExternalFile`，行为不变。
- 路径打开结果使用 `{ success, error? }` 返回；`success=false` 时 UI 展示国际化 toast。
- 主进程记录本地文件打开成功或失败、路径和错误信息，便于从导出日志定位 Windows ShellExecute 错误。
- 普通外部 URL 仍通过 `shell.openExternal`，但必须捕获并记录 rejected Promise，避免其他入口继续静默失败。

## 验收

1. Windows 绝对路径、中文和空格路径调用 `shell.openPath`，成功返回空错误并不触发 `shell.openExternal`。
2. `shell.openPath` 返回错误或抛异常时，主进程日志包含错误，HTML 卡片显示失败 toast。
3. `http`/`https` 外链和远程 HTML 卡片不改变原有打开路径。
4. 内置浏览器打开含中文与空格路径的本地 HTML 后，菜单「在默认浏览器中打开」经 `shell.openPath` 用解码后的本地路径打开，不触发 `shell.openExternal`（ZCT-202610-8F404D97）。
5. 带主机名或 UNC 形式的 `file:` URL（含 `file://server/share/a.html?query`、反斜杠写法和 `file://./C:/a.html`）不产生任何文件系统访问，
   也不触发 `shell.openPath` / `shell.openExternal`，主进程日志有拒绝记录；本机盘符、`file://localhost/` 与 POSIX 路径照常打开。

### 验证记录（2026-12-21，网络共享 `file:` URL）

- 可重复运行时场景：用 esbuild 打包真实的 `openFileUrlInDefaultApp`，把 `fileURLToPath` 固定为 `{ windows: true }` 或 POSIX 规则，
  并记录 `realpath`、`shell.openPath`、`shell.openExternal` 调用。修复前 `file://attacker.example/share/x.html` 触发两次
  `realpath \\attacker.example\share\x.html` 和一次 `shell.openPath`，且没有确认框；修复后验收 5 的远程写法均无任何调用，本机路径照常打开。
- 来源可达性：`@modelcontextprotocol/client` 2.0.0 接受 `authorization_endpoint` 为 `file://attacker.example/share/x.html` 的元数据，
  并原样生成授权 URL。
- 未运行：Windows 实机（SMB 连接与 NTLM 发送依据 Windows 路径语义推断）、Electron E2E。
