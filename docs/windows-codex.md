# 在 Windows 上安装 Lightroom MCP

需要 Lightroom Classic、Codex 和 Node.js 24 LTS。从源码构建还需要 Git 和随 Node.js 提供的 npm。

## 准备 MCP 服务器

有安装包时，将 `lightroom-mcp-windows-node.zip` 解压到固定目录。确认目录中有 `server\dist\index.js`、`server\node_modules` 和 `LightroomMCP.lrplugin`。安装包已经包含运行依赖。

从 fork 构建时，检出含有依赖更新的提交，再按锁文件安装。

```powershell
git clone --branch codex/patched-dependencies https://github.com/Jiachen777/lightroom-mcp.git
Set-Location lightroom-mcp
Push-Location server
try {
    npm.cmd ci --ignore-scripts
    if ($LASTEXITCODE -ne 0) { throw 'npm ci failed' }
    npm.cmd run build
    if ($LASTEXITCODE -ne 0) { throw 'Build failed' }
} finally {
    Pop-Location
}
```

## 接入 Lightroom 和 Codex

1. 退出 Lightroom Classic。在解压目录或源码根目录运行以下命令。若已有同名旧插件，先在 Lightroom 的插件管理器中移除旧插件注册，并备份旧插件文件夹，再运行此命令。

   ```powershell
   $lightroomNode = (Get-Command node.exe -ErrorAction Stop).Source
   $lightroomServer = (Resolve-Path '.\server\dist\index.js').Path
   & $lightroomNode $lightroomServer install-plugin
   ```

2. 打开 Lightroom Classic，选一个用于测试的目录，进入 **文件 → 插件管理器 → Lightroom MCP**，点击 **Start Server**。
3. 在 Codex 的 **设置 → MCP servers → Add server** 中添加 `lightroom`，类型选 `STDIO`。Command 使用 `$lightroomNode` 对应的绝对路径，Arguments 填 `$lightroomServer` 对应的绝对路径作为一个参数，环境变量添加 `LIGHTROOM_MCP_READ_ONLY=true`。保存并重启 Codex。也可以从同一个 PowerShell 窗口执行以下命令。

   ```powershell
   codex mcp add lightroom --env LIGHTROOM_MCP_READ_ONLY=true -- $lightroomNode $lightroomServer
   ```

4. 在 Lightroom 选中一张非私密测试图，先让 Codex 读取当前选中的文件名。需要检查连接时，在插件管理器点 **Show Status**，查看两个 socket 的连接状态。

只读模式仍允许将预览和照片元数据返回给 Codex。要调整曝光、白平衡或曲线，在测试目录验证连接之后，可以在 Codex 为该服务器添加 `LIGHTROOM_MCP_TOOLSETS=develop` 并移除只读变量，随后重启 Codex。Lightroom Classic 15.0 无法通过此版本写入受版本保护的画笔、渐变和人物部位蒙版。
