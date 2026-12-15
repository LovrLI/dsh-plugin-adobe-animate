# Adobe Animate for DeepSeek Harness

仅提供 adobe-animate 一个技能。通过本地 Node CLI 和 Codex Animate 面板操作 Windows 上的 Adobe Animate 2020–2024。无需运行 Codex 客户端。DeepSeek 的账号、模型和用量单独配置。

## 安装

解压或克隆到固定目录，在包含 package.json 的目录打开 PowerShell。若 dsh 不在 PATH，将第一行改为本机 dsh.cmd 的完整路径。

~~~powershell
$dsh = "dsh"
node .\test.mjs
& $dsh plugin --profile desktop add "link:$($PWD.Path)"
~~~

重启 Harness，确认插件已启用，进入有本地命令执行权限的新会话。保留此文件夹，link 安装会引用它。Windows 需要 Node.js 22+。插件按 Harness 0.3.0-rc.2 的技能提供者接口编写，15 个操作通过随包 CLI 调用。

## 首次连接

打开 Animate，在「窗口 → 扩展」打开 Codex Animate 并保持面板运行。已有对应面板可直接使用。若缺失，先看 [连接指南](adobe-animate/references/connection.md)。安装面板会写入当前用户的 CEP 扩展目录并启用对应版本的调试设置。只执行可信的 JSFL。

~~~powershell
node .\adobe-animate\scripts\server.mjs --animate-version 2024 --call animate_status
~~~

## 续做示例

> 使用 adobe-animate，先检查面板和当前 FLA，列出图层及帧数，暂不修改。之后根据我提供的工程路径和剩余任务继续制作，另存副本并验证。

切换前保存 FLA，并记下文件路径、最后完成的帧、下一步和参考素材。插件不转移对话历史，也不负责自动切换模型。若状态离线，核对年份、面板、Windows 用户及 LOCALAPPDATA 是否一致。
