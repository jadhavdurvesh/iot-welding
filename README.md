# FSW Monitor

Native Windows monitoring application for a Friction Stir Welding (FSW) system.

## Project source

The reconstructed WinUI 3 / C# project is packaged as `FSW-Monitor-reconstructed-source.zip`. Upload that ZIP to the repository root (or upload the extracted project files) and push to `main`. The Windows workflow automatically extracts ZIP archives and locates `FswMonitor.csproj`.

The reconstructed source includes the app shell, BLE and telemetry infrastructure, charts, calibration, session storage, analysis, and the Live, Graphs, Analysis, Calibration, and Sessions views.

## Build locally on Windows

Requirements: Windows 10/11, .NET 8 SDK, and Windows App SDK prerequisites for WinUI 3.

```powershell
dotnet restore FswMonitor.csproj
dotnet build FswMonitor.csproj -c Release -p:Platform=x64
```

## UI direction

The app is native WinUI 3. Its current foundation uses restrained typography, neutral system surfaces, compact navigation, rounded metric cards, and focused data visualizations. The intended direction is premium and minimal, inspired by Apple's visual restraint without copying macOS or using a generic AI-dashboard aesthetic. The reconstructed views are functional foundations; a final visual-polish pass still needs review in a running Windows build.

## Build status

The GitHub Actions workflow is committed and ready. The application source archive still needs to be uploaded to this repository before the first CI build can compile it. The project has not yet been confirmed to compile in this environment.
