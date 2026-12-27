# 开源录屏器 ScreenRec

一个**完全开源、完全免费、纯原生**的 Windows 桌面录屏软件。

- **不是网页**：没有浏览器内核、不开本地端口、不联网、不装运行时。就是一个单文件 `.exe`，双击即用。
- **本体 90 KB**：整个程序只有一个 92,160 字节（90 KB）的可执行文件，连图标都在里面，离 12 GB 的体积要求差了六个数量级。
- **零依赖**：只用 Windows 自带的 .NET Framework 4.x，不打包任何第三方库、不静默安装任何东西。
- **源码全给**：9 个 `.cs` 文件、一个 `build.bat`，用系统自带的 `csc.exe` 就能编出同样的 exe。
- **界面自绘**：卡片式布局、圆角按钮、分段选择、仿 iOS 开关、细滑杆、自绘下拉列表，全部自己画的，不依赖任何皮肤库；按 DPI 自动缩放，高分屏不会糊也不会错位。
- **浅色 / 深色一键切换**：右上角“深色模式”开关，切换时窗口、卡片、文字、按钮、下拉框、标题栏一起变色，并记住上次的选择。

## 功能

| 能力 | 说明 |
| --- | --- |
| 录制区域 | 整个桌面（多显示器）／主显示器／鼠标拖框自定义区域 |
| 帧率 | 5 / 10 / 15 / 20 / 24 / 30 帧每秒 |
| 输出尺寸 | 100% / 75% / 50% / 33%（原分辨率缩放到这个比例） |
| 画质 | 30–95 可调，数值越高越清晰、文件越大 |
| 鼠标指针 | 可选是否把鼠标指针录进去 |
| 声音 | 可选录麦克风（无麦克风时自动降级为无声，不中断录制） |
| 操作 | 3 秒倒计时、开始后自动最小化、全局热键 **F9** 开始/停止 |
| 主题 | 浅色 / 深色，右上角开关即时切换，第二次启动沿用上次选择 |
| 输出 | `.avi`（MJPEG 视频 + PCM 音频），资源管理器、Windows 播放器、PotPlayer、VLC 直接能放 |
| 记录 | 实时显示时长／帧数／文件体积，停止后自动写入索引保证时长准确 |

## 使用

1. 双击 `dist\ScreenRec.exe`（绿色软件，不需要安装）。
2. 选好录制区域、帧率、输出尺寸，点 **开始录制**（或直接按 **F9**）。
3. 录完再按一次 **F9**（或窗口里的“停止”）。文件会存到“保存位置”里，状态栏会显示文件名与体积。

停止后窗口上的“打开文件夹”会直接定位到刚录好的文件。

窗口右上角的 **深色模式** 开关可以随时切换浅色/深色，选择会写进 `%APPDATA%\ScreenRec\settings.ini` 的 `theme=` 项，下次打开还是这个样子。想回到默认的浅色，把那一行改成 `theme=light`（或删掉这一行）即可。

## 界面主题（浅色 / 深色）

两套配色都写在同一份代码里（`src/Theme.cs` 的 `Theme.SetDark`），切换时不需要重启、不需要换 exe：

| 元素 | 浅色 | 深色 |
| --- | --- | --- |
| 窗口底色 | `#F2F4F7` | `#16181D` |
| 卡片 | 纯白 | `#20232A` |
| 主文字 / 次文字 | `#1C2128` / `#747D8A` | `#E8EBF0` / `#9AA3AF` |
| 强调色（按钮、开关、滑杆） | `#189862` | `#2DB27A` |

实现要点：配色是可切换的静态调色板，所有自绘控件在 `OnPaint` 里读当前值，所以切主题只是“改值 + 整窗重绘”；文字类控件（Label、输入框）按设定好的角色重新上色，卡片容器与子控件的底色成对刷新，不会露出灰底。

## 文件体积参考（本机实测）

| 参数 | 每分钟 | 录满 12 GB 约 |
| --- | --- | --- |
| 50% 尺寸 / 10 帧 / 画质 70（默认） | ≈ 54 MB（实测 15 秒 13.5 MB） | ≈ 3.7 小时 |
| 100% 尺寸 / 15 帧 / 画质 70 | ≈ 230 MB（实测 3 秒 11.4 MB） | ≈ 55 分钟 |

想文件更小：把输出尺寸调到 50%，或者把帧率降到 10 帧。录教程、录会议完全够用。

## 修复记录：旧录像打不开（0xC00D36B1）

早期版本写 AVI 头时有一个**编码标记 bug**：`strf` 里的 `biCompression` 被写成 `0`（BI_RGB，即“未压缩 RGB”），而每一帧实际是 JPEG。系统播放器据此按 2560×1440 的裸 RGB 去解码，找不到解码器，于是报 **0xC00D36B1「它使用不受支持的编码设置」**——进度条能显示时长（容器解析成功），但画面出不来。

现在的版本：

1. 新录的文件把 `biCompression` 正确写成 `MJPG`（`0x47504A4D`）；
2. `/selftest` 会回读并断言 `vCodec == "MJPG"`，这个 bug 再出现会被自检拦住；
3. 老的坏文件**不需要重新录制、不需要转码**，只改 4 个字节就能救回来。

修复旧文件：

```
ScreenRec.exe /fix "C:\Users\HZ\Videos\录屏"        # 修整个目录
ScreenRec.exe /fix "D:\某个录像.avi"                # 或者只修一个文件
```

结果写到 `%TEMP%\screenrec_fix.json`：

```json
{"target":"...","files":[{"file":"录屏_20261227_144057.avi","ok":true,
  "message":"已把 biCompression 从 BI_RGB 修正为 MJPG"}]}
```

安全性：只读文件前 64 KB 做判断，**只有同时满足**「AVI 容器 + 视频流 + 40 字节 BITMAPINFOHEADER + compression 为 0 + `movi` 里第一个视频块以 `FF D8 FF` 开头（确实是 JPEG）」才会改那 4 个字节；真正的未压缩 AVI 会被拒绝（`视频块不是 JPEG 数据，这确实是未压缩视频，已拒绝修改`）。已经是 MJPG 的文件会被跳过，可以反复执行。

## 为什么输出 AVI 而不是 MP4

MP4(H.264) 需要编码器，而干净的 Windows 不自带命令行编码器（系统的 H.264 编码器只在 Media Foundation 里以 COM 组件形式提供，用它就得引一大坨互操作代码）。为了做到“零依赖、单文件、90 KB”，本项目直接手写 AVI 容器（RIFF/AVI + MJPEG 帧 + PCM 音频 + idx1 索引），不依赖 ffmpeg 之类的外部程序。

MJPEG-in-AVI 是 Windows 自带解码器支持的格式：修复后的文件在 Win11 新版「媒体播放器」里实测可正常播放（见上面的修复记录）。

AVI 的代价是文件比 H.264 大。如果你需要 MP4，可以用任意工具转一下（这一步不在本程序职责内）：

```
ffmpeg -i 录屏.avi -c:v libx264 -crf 23 -c:a aac 录屏.mp4
```

## 已知限制

- **仅 Windows**：用了 Win32 的 GDI 抓屏、winmm 录音、RegisterHotKey，不跨平台。
- **没有系统声音**：目前只能录麦克风。录“电脑里正在放的声音”需要 WASAPI 环回，尚未实现。
- **抓屏帧率上限受机器影响**：本机 2560×1440 无硬件加速时，抓一帧固定约 70 ms，所以默认给的是 10 帧/秒。降低输出尺寸不会明显提高帧率（缩放只减小体积），这点在 `SelfTest.Bench` 里有分项计时可以复现。
- **画质与体积成正比**：MJPEG 是帧内压缩，画面剧烈变化时体积会明显上升。

## 从源码构建

需要：Windows + .NET Framework 4.x（Win7 以上系统自带）。

```
build.bat
```

或者手动执行（在项目根目录）：

```
%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /target:winexe ^
  /platform:anycpu /optimize+ /codepage:65001 /langversion:5 ^
  /win32icon:res\app.ico /out:dist\ScreenRec.exe ^
  /r:System.Windows.Forms.dll /r:System.Drawing.dll ^
  src\Theme.cs src\Native.cs src\AviWriter.cs src\MicRecorder.cs src\ScreenRecorder.cs ^
  src\AreaSelectorForm.cs src\SelfTest.cs src\MainForm.cs src\Program.cs
```

不需要 Visual Studio、不需要 NuGet、不需要联网。

## 命令行模式（给自己验证用）

程序带四个无界面模式，方便在 CI 或命令行里验证录制链路是否正常：

```
ScreenRec.exe /selftest  <输出目录>                    # 生成两个测试 AVI 并回读校验，结果写 selftest.json
ScreenRec.exe /rec       <秒> <输出.avi> [帧率] [录音0/1] [缩放百分比]
ScreenRec.exe /bench     <输出.json>                    # 抓屏/编码/写盘分项计时
ScreenRec.exe /fix       <文件或目录>                   # 修复旧版本录出的、编码标记写错的 AVI，结果写 %TEMP%\screenrec_fix.json
```

`/selftest` 会把 AVI 头部、帧数、索引条目、视频编码标记逐项核对，输出类似：

```json
{"avi":{"ok":true,"width":640,"height":400,"avihFrames":30,"vCodec":"MJPG",
        "vLength":30,"idxEntries":30,"idxBad":0,"videoChunks":30}}
```

## 目录结构

```
开源录屏器\
├─ build.bat            一键编译
├─ LICENSE              MIT 协议
├─ README.md            本文件
├─ res\app.ico          程序图标
├─ src\                 全部源码（9 个 .cs）
│  ├─ Theme.cs          界面基座：浅色/深色两套配色、圆角卡片、圆角按钮、分段选择、开关、滑杆、自绘下拉列表
│  ├─ Native.cs         Win32 调用：抓屏、缩放、鼠标指针、热键、DPI、深色标题栏
│  ├─ AviWriter.cs      AVI 容器写入（头部占位 + 收尾回填 + idx1 索引）
│  ├─ MicRecorder.cs    winmm 麦克风采集
│  ├─ ScreenRecorder.cs 录制线程：按帧率抓屏 → JPEG → 写盘（落后自动补帧对齐时长）
│  ├─ AreaSelectorForm.cs 鼠标拖框选区域
│  ├─ MainForm.cs       主界面
│  ├─ SelfTest.cs       自检 / 无界面录制 / 性能基准
│  └─ Program.cs        入口（含崩溃日志）
└─ dist\ScreenRec.exe   编好的程序（90 KB）
```

文件与校验值：

```
ScreenRec.exe   92,160 字节
sha256          C9DC95F1673E0BE4B009E6197CCDEC45BCC9FEB00216DD2A77041CF4D7F8EA3F
```

## 开源协议

MIT License，见 [LICENSE](LICENSE)。可以自由使用、修改、再发布、商用，保留版权声明即可。
