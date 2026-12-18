# Codex Switch

Codex 桌面版（Windows）账号切换托盘工具：保存多个 ChatGPT 账号，一键切换，不用重复登录。

## 下载

到 [Releases](../../releases/latest) 下载 `CodexSwitch-Setup-x.y.z.exe`，安装即可。

安装包未签名，Windows SmartScreen 可能拦截，点「更多信息 → 仍要运行」。

## 用法

1. 启动后托盘出现青色圆环图标，会自动保存 Codex 当前登录的账号。
2. 菜单「添加新账号…」：Codex 会重启并进入登录页，登录后自动保存。**不要在 Codex 里点"退出登录"**，那会让已保存的 token 失效。
3. 在菜单中点账号即可切换（会自动关闭并重新打开 Codex）。

账号存档用 Windows DPAPI 加密保存在 `%APPDATA%\codex-switch\data`。
