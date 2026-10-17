[English](VRChat-and-VR) | [한국어](VRChat과-VR) | [日本語](VRChat-と-VR) | [中文](VRChat-与-VR)

在 VRChat 和 SteamVR 中使用 VRCLT。

<p align="center">
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-subtitles-zh.png" width="620" alt="SteamVR 中的字幕"><br><br>
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-wrist-zh.png" width="300" alt="手腕菜单">&nbsp;&nbsp;
<img src="https://raw.githubusercontent.com/VRCLT/VRCLT/main/docs/images/vr-dashboard-zh.png" width="300" alt="SteamVR 仪表板页面">
</p>

字幕浮在眼前，手腕菜单可切换翻译、字幕和语言，SteamVR 仪表板页面可调整语言、音频设备和面板布局。

## VRChat 功能

VRChat 模式可使用:

- 翻译文本的 OSC 聊天框输出
- `VRCLT_Enabled`、`VRCLT_Lang` 等角色 OSC 参数
- 用于入站字幕的 SteamVR 字幕叠加层
- 降低高度的紧凑 SteamVR 手腕菜单。首页**对话**集中翻译、字幕、输出/字幕语言、连接状态、独立的**语音 / 文本**选择按钮及运行时重启。**设置**集中 UI 语言、字幕字号、面板移动/位置重置和 Soniox 说话人上下文保持。保留原有的视线与握持操作
- 手腕菜单默认宽度为 **14 厘米**，面板高度也已降低。保留已保存的宽度，可在应用设置中调整手腕菜单宽度。小于 16 厘米的设置现在也能正确生效
- 分为**对话 / 音频 / 位置与应用**三页的 SteamVR 仪表板（在 SteamVR 菜单中选择 vrclt 图标）。**对话**集中翻译、字幕、语言及连接/错误状态；**音频**包含麦克风、语音输出选择及翻译语音音量；**位置与应用**集中面板位置和应用控制。设备变更会在最后一次点击稍后随运行时重启一起生效
- SteamVR 仪表板可设置 Qwen 3.5 的语音语言及 Soniox 的可选识别提示；手腕菜单可选择翻译输出语言和字幕语言。选择 Soniox 时，两个 VR 面板均显示**保持说话人上下文**及当前生效的静音超时时间，与 PC UI 共用保存值。关闭此开关后，说话人分离本身仍保持开启
- 随 SteamVR 自动启动: 发布版 exe 会自动注册到 SteamVR 设置 > 启动/叠加层应用，可在 SteamVR 设置或 vrclt 设置中开关自动启动
- 更新到新版本后请先运行一次新 exe。注册本身会保留，但自动启动指向的 exe 路径需要首次运行时才会更新为新文件
- VR 字幕编辑 laser/cursor 显示和角落尺寸调整手柄

使用 `ui.mode: auto` 时，SteamVR 运行后会启用 VR 功能。使用 `ui.mode: vr`
可强制启用 VR 叠加层，使用 `ui.mode: desktop` 可保持禁用。
