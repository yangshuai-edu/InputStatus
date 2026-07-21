# InputStatus
Software for English and Chinese language and case sensitivity prompts

# 输入状态

一个轻量的 Windows 桌面小工具，在当前显示器正中央提示：

- 中文 / English 输入模式切换
- Caps Lock 开启 / 关闭
- 提示显示时长（0.5～5 秒）
- 系统托盘后台运行
- 可选开机自动启动
- 全局按键事件驱动检测，并以 120 ms 轮询兜底
- 普通窗口、浏览器、Office 和常见 TSF 输入框中的浮层持续置顶
- 程序/搜索框自动恢复各自输入法状态时静默同步，不产生误提示

## 使用方法

1. 运行 `InputStatus.exe`。
2. 在设置页拖动“显示时长”滑块，设置会自动保存。
3. 点击右上角关闭或“隐藏到托盘”，程序仍会在后台监听。
4. 双击系统托盘中的紫色“中”图标可再次打开设置。
5. 托盘右键菜单可预览提示或退出程序。

Windows 11 可能会把新安装程序的托盘图标自动放进任务栏右侧的“隐藏的图标”区域，
这是系统的任务栏偏好。新版首次启动会显示驻留提示，设置窗口本身也带有独立任务栏图标。

## 构建

```powershell
dotnet build -c Release
dotnet publish -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true
```

发布目录默认为 `bin/Release/net8.0-windows/win-x64/publish/`。

> 输入法状态由当前前台窗口的 Windows IME/TSF 桥接状态决定。新版会同时查询默认 IME 窗口和焦点控件，在 Shift 切换后延迟复查，并在窗口或搜索框刚获得焦点时静默同步其自动恢复的状态。Windows 安全桌面（例如 UAC 确认界面）和独占全屏程序不允许普通应用覆盖，这是操作系统限制。

