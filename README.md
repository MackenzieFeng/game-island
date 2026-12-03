# 游戏灵动岛 · Game Island

[中文](#中文) · [English](#english)

**Windows 11 x64 · 1.3.19 · 正式版 / Stable release**

[下载安装版 / Download installer](https://github.com/MackenzieFeng/game-island/releases/download/1.3.19/GameIsland-1.3.19-windows-x64-Setup.exe)　·　[下载便携版 / Download portable ZIP](https://github.com/MackenzieFeng/game-island/releases/download/1.3.19/GameIsland-1.3.19-windows-x64-Portable.zip)　·　[版本说明 / Release notes](https://github.com/MackenzieFeng/game-island/releases/tag/1.3.19)

本版安装器尚未签名。安装版会请求管理员确认以安装本机帧采集服务。便携版请解压到仅自己可写的目录。首次手动启动默认开启登录自启，可在设置或托盘关闭；移走便携版前请先关闭自启。

This installer is unsigned. Setup requests administrator approval to install the local frame capture service. Extract the portable ZIP to a folder only you can write to. The first manual launch enables startup at sign-in by default. You can turn it off in Settings or the tray menu before removing the portable copy.

![CPU、GPU、RAM、实时 FPS 和 1% Low 的紧凑视图 / Compact view with CPU, GPU and RAM rings, FPS and 1% low](media/compact.png)

## 中文

Game Island 是一款适用于 Windows 11 x64 的游戏性能悬浮窗。它会识别前台游戏，在屏幕顶部显示 CPU、GPU、RAM、FPS 和 1% Low。鼠标移入即可展开详情，离开后自动收起。可独立运行，无需安装 Peripheral Desk 或 Xbox Game Bar。

### 帧率与完整性能面板

CPU 和 GPU 环的弧长代表占用率，有温度读数时以颜色表示冷热。蓝色 RAM 环表示内存使用率。可自选紧凑态指标及顺序，岛体宽度会随内容调整。

![悬停展开和收起 / Hover to expand the performance view](media/performance.gif)

| 展开区域 | 指标或操作 |
| --- | --- |
| 帧率 | 游戏名称、FPS、1% Low、0.1% Low、帧时间和 PC 延迟。延迟需要游戏和采集服务提供有效样本。 |
| 硬件 | CPU 和 GPU 的占用率、温度、功耗，以及显存和系统内存的用量与使用率。缺少有效读数时显示「—」。 |
| 磁盘 | 启用后，分别列出所选逻辑盘的读取和写入速度。 |
| 截图与录屏 | 点击相机截图，点击录像开始或停止录制。默认录制系统声音，麦克风默认关闭。 |
| 桌面与游戏 | 可跟随游戏所在显示器，调整停靠位置，或在无游戏时保留桌面岛体。桌面可显示硬件读数，已选帧指标显示「—」。 |

### 皮肤和消息

在设置中可切换经典黑、深色玻璃、浅色玻璃和奶油四款皮肤，更改会自动保存并应用。下图来自实际设置窗口，四款皮肤使用相同的低负载示例。

![设置窗口内切换四款皮肤 / Switching between all four skins in the settings window](media/skins.gif)

灵动岛支持 QQ、微信、KOOK、YY 和 Oopz 等常用语音与聊天软件的消息提醒。要添加其他软件，在通知设置中使用查找功能，选择该软件的快捷方式（`.lnk`）或可执行文件（`.exe`）完成绑定。能否显示提醒取决于客户端提供的通知信号，正文预览也取决于客户端提供的内容。

消息图标从性能岛左侧展开。悬停图标可单独查看消息列表；悬停性能区域可查看完整参数及其下方的消息。最多叠放最近三个应用图标，更多来源用省略号表示。

![QQ 正文与微信无正文提醒 / A QQ preview alongside a WeChat alert without a readable message](media/messages.gif)

- **微信**已有提醒但无法显示正文，或正文预览已关闭时，显示「你收到了一条消息」。开启预览并取得有效正文时显示对应文本。
- **QQ** 在客户端提供足够信息时，按会话显示未读数和最近一条已确认的来信。
- 通知监听与消息预览默认关闭。岛内勿扰可暂停普通提醒。

### 下载与启动

在 [Releases](https://github.com/MackenzieFeng/game-island/releases) 中选择 Windows x64 **安装版**或**便携版**。运行安装包会请求管理员确认以安装本机帧采集服务。便携版需完整解压，再运行 **Game Island.exe**。缺少可用服务且当前权限不足时，临时帧助手会请求一次授权；取消后仍可使用设置及可用的硬件指标。

安装器及自有程序尚未做发布者签名。可用 PowerShell 的 `Get-FileHash -Algorithm SHA256 <文件路径>` 与同次发布的 `SHA256SUMS.txt` 核对下载文件。独占全屏覆盖效果取决于显示模式与驱动。第三方许可及随包 PawnIO 模块对应的源码附在下载包内。

帧率与消息动图使用原生岛体渲染，指标、联系人、消息及来源图标均为演示数据。

## English

Game Island is a standalone game performance overlay for Windows 11 x64. It detects the foreground game and places CPU, GPU and RAM usage rings, FPS and 1% lows at the top of your screen. Hover to open the full view and move away to collapse it. It runs without Peripheral Desk or Xbox Game Bar.

### Performance at a glance

Arc length shows CPU and GPU utilization. Arc color reflects temperature when a sensor reading is available. The blue RAM ring shows memory utilization. Choose and reorder the compact metrics to fit your play style; the island resizes to fit them. [Watch the performance demo](media/performance.gif).

| Expanded view | Metrics and controls |
| --- | --- |
| Frame statistics | Game title, FPS, 1% and 0.1% lows, frame time and PC latency. Latency requires valid samples from the game and capture service. |
| Hardware | CPU and GPU utilization, temperature and power, plus VRAM and system memory usage. A dash marks unavailable readings. |
| Storage | Enable disk monitoring to see separate read and write rates for each selected logical volume. |
| Screenshots and recording | Click the camera to take a screenshot. Click the recorder to start or stop. System audio is on by default and the microphone is off. |
| Desktop and game behavior | Follow the game across displays, adjust the dock position or keep the island visible on the desktop. Hardware readings can stay active there; selected game frame metrics show a dash. |

### Skins and notifications

Switch between **Classic, Dark Glass, Light Glass and Cream** in Settings. Changes apply immediately and are saved automatically. The [skin demo](media/skins.gif) shows all four in the packaged settings window under the same simulated load.

Game Island supports alerts from QQ, WeChat, KOOK, YY and Oopz, among other voice and messaging apps. To add another app, use the file picker in notification settings and select its shortcut (`.lnk`) or executable (`.exe`). Alerts depend on the signals the app provides, and message previews are available when the app exposes their text.

Hover over the notification icons for a message-only list, or hover over the performance area to see messages below the full metrics. The island stacks icons from the three most recent apps and adds an ellipsis when there are more. [Watch the notification demo](media/messages.gif).

- **WeChat** shows “你收到了一条消息” (“You received a message”) when an alert arrives but its body is unavailable or previews are turned off. With previews enabled, a readable message is shown in its place.
- **QQ** can show the unread count and the latest confirmed incoming message for each conversation when the client makes them available.
- Notification monitoring and message previews are off by default. The island’s Do Not Disturb mode suppresses ordinary alerts.

### Download and run

Choose the **Windows x64 installer** or **portable ZIP** from [Releases](https://github.com/MackenzieFeng/game-island/releases). The installer requests administrator approval to install the local frame capture service. For the portable version, extract the entire archive and run **Game Island.exe**. If no compatible service is available and capture requires elevation, the temporary frame helper requests approval once. Settings and available hardware metrics still work if you decline.

The installer and first-party executables are unsigned. To verify a download, run `Get-FileHash -Algorithm SHA256 <file-path>` in PowerShell and compare it with the release’s `SHA256SUMS.txt`. Exclusive fullscreen support varies by display mode and driver. The downloads include third-party notices and the corresponding source for the bundled PawnIO modules.

The performance and notification demos use the native island renderer with illustrative data, fictional contacts and sample messages and icons.

## 致谢与第三方许可 · Credits and third-party licenses

游戏灵动岛的透明窗口、岛体轮廓、弹簧动画和部分绘制代码改编自 [Daozai v0.6.66](https://github.com/Renly1994/xiaotang-daozai/releases/tag/v0.6.66)。Daozai 采用 MIT 许可。安装版和便携版均在 `licenses/Daozai.txt` 中附有完整版权声明和许可文本。其他组件和字体的许可见随包声明。

Game Island adapts the transparent window, island shape, spring animation and parts of the renderer from Daozai. Both downloads include the full copyright notice and [MIT license](https://github.com/Renly1994/xiaotang-daozai/blob/08250c583dfda4fe3643af9e27cc93221b4170e9/LICENSE) in `licenses/Daozai.txt`. Other components and fonts are covered by their respective notices.

## 贡献者 · Contributors

- **[MackenzieFeng](https://github.com/MackenzieFeng)** — 产品设计与实机验收 / Product design and hands-on testing
- **[OpenAI Codex](https://github.com/codex)** — AI 开发助手，协助实现功能、排查问题和编写文档 / AI coding assistant for implementation, debugging and documentation
