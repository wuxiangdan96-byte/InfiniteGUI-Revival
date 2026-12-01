# 构建说明 / Building

本 fork 把原项目缺失的第三方依赖放进了 `third_party/`，克隆后无需 vcpkg 即可编译。

## 环境

- Visual Studio 2022（MSVC v143 工具集，Windows 10/11 SDK）
- 无网络依赖，依赖全部随仓库提供

## 命令行构建

```bat
msbuild InfiniteGUI-DLL.sln /p:Configuration=Release /p:Platform=x64
```

产物：`x64\Release\InfiniteGUI-DLL.dll`

## 依赖

| 依赖 | 位置 | 说明 |
| --- | --- | --- |
| GLEW 2.1.0 | `third_party/glew` | 静态链接 `glew32s.lib`，定义 `GLEW_STATIC`，使用静态 CRT |
| nlohmann/json | `third_party/nlohmann/json.hpp` | 仅头文件 |
| stb_image | `third_party/stb_image.h` | 仅头文件 |
| Dear ImGui / detours / minHook | `InfiniteGUI-DLL/imgui`、`InfiniteGUI-DLL/detours`、`InfiniteGUI-DLL/minHook` | 原仓库自带 |

## 版本与配置

`InfiniteGUI-DLL.sln` 提供 `Debug|Win32`、`Release|Win32`、`Debug|x64`、`Release|x64`、`Mine|x64`。
发布使用 `Release|x64`。
