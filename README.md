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

## Animate 默认创作方式

- 先确认目标文档和时间轴。一次状态检查后复用文档 ID，切换文档或出错再检查。已有工程先看摘要，按层定位后再查细节。
- 重复图形只绘制一次，转为库元件并复用实例。循环动作放在嵌套图形元件内，需要独立播放或 AS3 控制时用影片剪辑。主时间轴只编排镜头、动作节点和交互。
- 位移、缩放、透明度和旋转优先使用 Animate 原生补间与缓动。路径、遮罩、形变优先使用引导层、遮罩层和形状补间。连续旋转用补间圈数，避免逐帧写角度。逐帧仅用于明确要求或原生工具难以表现的局部手绘变化。
- 将同一动作或镜头的相关编辑写进一次 animate_run_jsfl，用 args 传参数，循环复用元件实例而非逐帧重画。先校验目标再编辑，返回必要的计数和异常。脚本可用 tweenSpans 和 timelineSummary，示例见 adobe-animate/references/efficient.md。不要重复提交已执行的修改。
- animate_inspect 默认摘要，startLayer 从 1 开始，layerLimit 控制范围。detail 为 keys 时只列指定层的关键帧，从 startFrame 开始。只有需要库清单、实例位置或排障才用 full。摘要中的 dense 仅提示连续关键帧，勿自动删除。
- 在构图确定、动作转折、循环接缝或交付时按需验图。导出 PNG 默认仅返回路径，视觉检查显式使用 preview:true。保存并核验 FLA，交互项目仍需实测。用户明确要求优先。

