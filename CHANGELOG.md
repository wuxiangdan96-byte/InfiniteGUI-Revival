# Changelog

本文件记录修复版相对上游 [QCMaxcer/InfiniteGUI-Minecraft-DLL](https://github.com/QCMaxcer/InfiniteGUI-Minecraft-DLL) 的改动。

## Unreleased

### Fixed

- **1.8.x 下按键显示 / CPS 不更新**（上游 issue #1）：`IsInGameWindow()` 原来只比较
  `handle_window == GetForegroundWindow()`。Minecraft 1.8.x（LWJGL2）的 GL 上下文可能挂在子窗口上，
  前台窗口与 `WindowFromDC()` 返回的句柄不一致，导致两个依赖该判断的功能永远认为“不在游戏窗口内”。
  现在同时接受子窗口、祖先窗口和同进程前台窗口。
- `KeyState::SetKeyClick` 的 `SC_SEND_INPUT` 分支先发 `KEYEVENTF_KEYUP` 再发按下，等于把按键“按住不放”；
  改为按下 → 等待 → 抬起，并补上等待时间。
- `KeyState::GetKeyClick` 未校验 512 项状态数组的上界，越界键码会破坏对象内存。
- `GameStateDetector::IsMouseCursorVisible` 的 `CURSORINFO` 未初始化，`GetCursorInfo` 失败时读取未定义值。
- `cameraSpeed` / `cameraMoving` 成员未初始化。
- `wndproc_hook` 的 `WM_INPUT` 分支在未校验尺寸的情况下 `new BYTE[size]`，改为先校验再分配（`std::vector`）。

### Changed

- 内置 `third_party/`（GLEW 2.1.0、nlohmann/json、stb_image），修正 vcxproj 中指向已删除 `gl/` 目录的条目，
  克隆后可直接 `Release|x64` 编译。
