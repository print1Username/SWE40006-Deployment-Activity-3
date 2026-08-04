# SWE40006 Deployment Activity 3

[中文说明](README.zh-CN.md)

This is a simple web application built with **C#** and **ASP.NET Core Razor Pages**. The project was created in Visual Studio 2022 and displays a basic web page when run.

## Features

- Home page
- Privacy page
- Simple calculator page
- Supports addition, subtraction, multiplication, and division

## Requirements

Before running the project, install the following:

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Visual Studio Code](https://code.visualstudio.com/) or [Visual Studio 2022](https://visualstudio.microsoft.com/vs/)

If you are using Visual Studio 2022, install the following workload:

- `ASP.NET and web development`

If you are using VS Code, install:

- C# extension
- .NET SDK

## Project Structure

- `Program.cs` - application entry point
- `WebApplication.csproj` - project configuration
- `Pages/` - Razor Pages
- `wwwroot/` - static assets
- `Properties/launchSettings.json` - local launch settings

## Installation and Setup

You can use either of the two methods below.

### Option 1: Visual Studio 2022

1. Clone or download the project to your computer.
2. Open `WebApplication.sln` in Visual Studio.
3. Wait for Visual Studio to restore the required packages.
4. Set `WebApplication` as the startup project.
5. Press `F5` to start debugging, or `Ctrl + F5` to run without debugging.
6. The browser will open automatically.

### Option 2: VS Code

1. Clone or download the project to your computer.
2. Open the project folder in VS Code.
3. Make sure the .NET 8 SDK is installed.
4. Open a terminal and run:

```bash
dotnet restore
dotnet run
```

5. Open the address shown in the terminal in your browser.

## Local URLs

According to `Properties/launchSettings.json`, the common local development URLs are:

- `http://localhost:5066`
- `https://localhost:7125`

If you use IIS Express, Visual Studio will assign the local address automatically.

## Usage

After starting the application:

1. Open the home page to see the default landing page.
2. Use the navigation menu to go to the `Calculator` page.
3. Enter two numbers, choose an operation, and click `Calculate`.

## Troubleshooting

### 1. The project will not start

Make sure the .NET 8 SDK is installed and the target framework is `net8.0`.

### 2. The browser does not open automatically

You can manually visit:

- `http://localhost:5066`
- `https://localhost:7125`

### 3. Division by zero appears

This is expected behavior. The application will show a message when division by zero is attempted.

## License

This project is licensed under the terms defined in the `LICENSE` file.
