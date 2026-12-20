# FSW Monitor

Native Windows monitoring application for a Friction Stir Welding (FSW) system.

## Current project

This repository contains the reconstructed WinUI 3 / C# application source, including the application shell, BLE and telemetry infrastructure, charts, calibration, session storage, analysis, and reconstructed Live, Graphs, Analysis, Calibration, and Sessions views.

## Build on Windows

Requirements: Windows 10/11, .NET 8 SDK, and the Windows App SDK prerequisites for WinUI 3.

```powershell
dotnet restore FswMonitor.csproj
dotnet build FswMonitor.csproj -c Release -p:Platform=x64
```

## UI direction

The interface uses a restrained native Windows design with Mica materials, a compact navigation rail, clear typography, neutral surfaces, and focused data visualizations. The intent is premium and minimal, inspired by Apple's visual restraint while remaining a native WinUI application.

## Build status

GitHub Actions builds the Windows x64 application on pushes and pull requests. The first CI run will validate the reconstructed source. The project has not yet been confirmed to compile locally in this environment.
