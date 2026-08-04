# SWE40006 Deployment Activity 3

[English README](README.md)

这是一个使用 **C#** 和 **ASP.NET Core Razor Pages** 开发的简易网页应用。项目使用 Visual Studio 2022 编写，运行后会显示一个基础网页。

## 项目功能

- 首页
- 隐私页面
- 简易计算机页面
- 支持加法、减法、乘法和除法

## 开发环境要求

在运行项目之前，请先安装以下工具：

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Visual Studio Code](https://code.visualstudio.com/) 或 [Visual Studio 2022](https://visualstudio.microsoft.com/vs/)

如果你使用 Visual Studio 2022，请安装以下工作负载：

- `ASP.NET and web development`

如果你使用 VS Code，请安装：

- C# 扩展
- .NET SDK

## 项目结构

- `Program.cs` - 应用程序入口
- `WebApplication.csproj` - 项目配置文件
- `Pages/` - Razor Pages 页面
- `wwwroot/` - 静态资源
- `Properties/launchSettings.json` - 本地启动设置

## 安装与配置

你可以任选以下两种方式之一。

### 方式一：使用 Visual Studio 2022

1. 将项目克隆或下载到本机。
2. 在 Visual Studio 中打开 `WebApplication.sln`。
3. 等待 Visual Studio 自动还原所需套件。
4. 将 `WebApplication` 设为启动项目。
5. 按 `F5` 开始调试，或按 `Ctrl + F5` 直接运行。
6. 浏览器会自动打开页面。

### 方式二：使用 VS Code

1. 将项目克隆或下载到本机。
2. 使用 VS Code 打开项目资料夹。
3. 确认已安装 .NET 8 SDK。
4. 打开终端并执行：

```bash
dotnet restore
dotnet run
```

5. 在浏览器中打开终端显示的地址。

## 本地启动地址

根据 `Properties/launchSettings.json`，本地开发常用地址如下：

- `http://localhost:5066`
- `https://localhost:7125`

如果使用 IIS Express，Visual Studio 会自动分配本机地址。

## 使用说明

启动后：

1. 打开首页即可看到默认页面。
2. 通过导航栏进入 `Calculator` 页面。
3. 输入两个数字，选择运算方式后点击 `Calculate`。

## 常见问题

### 1. 项目无法启动

请确认已安装 .NET 8 SDK，并且目标框架是 `net8.0`。

### 2. 浏览器没有自动打开

你可以手动访问：

- `http://localhost:5066`
- `https://localhost:7125`

### 3. 出现除以 0 的情况

这是预期行为。应用会在除以 0 时显示提示信息。

## 许可

本项目使用 `LICENSE` 文件中定义的许可。
