# Flashback

A small Windows screen recorder and screenshot tool built with C++17, Qt 6 and FFmpeg.

## Features

- Record the full desktop to MP4 (H.264, 30 fps), with a live timer
- Take a PNG screenshot with one click
- System tray notification showing where each file was saved
- Files are timestamped and saved under `Videos\FLASHBACK\`

## How it works

The Qt interface drives FFmpeg as a child process (`QProcess`), using `gdigrab` to capture the desktop.

| Component | Role |
|---|---|
| `MainWindow` | Buttons, timer and notifications |
| `CaptureManager` | Idle, recording and processing states |
| `ScreenCaptureEngine` | Builds the FFmpeg arguments |
| `FFmpegProcess` | Starts and stops FFmpeg |
| `FileManager` | Output folders and filenames |

## Build and run

You need Windows, Qt 6, CMake 3.16+, a C++17 compiler, and `ffmpeg` on your PATH.

```powershell
cmake -S . -B build -DCMAKE_PREFIX_PATH="C:\Qt\<version>\<kit>"
cmake --build build --config Release
```

Run `FLASHBACK.exe` from the build folder, with Qt's `bin` folder on your PATH.

## Roadmap

- Audio capture
- Region selection
- Global hotkeys
- Settings for frame rate, quality and output folder
