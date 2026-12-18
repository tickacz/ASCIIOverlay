# ASCIIOverlay

**A real-time ASCII screen overlay for Windows.**

ASCIIOverlay is a portable Windows application that transforms your monitor into a live ASCII representation. It captures the screen, converts the image into colored characters and displays the result in an always-on-top overlay.

The distribution includes the main application and a separate configuration tool. It does not include the ASCIIOverlay project's source code.

## Download

**[Download ASCIIOverlay (latest release)](../../releases/latest)**

## Features

- Real-time screen capture using Windows Graphics Capture and Direct3D 11.
- Live ASCII rendering with colored characters.
- Two rendering modes:
  - **Glyph Atlas** – optimized character rendering.
  - **Native Text** – character rendering using native text drawing.
- Multiple background modes.
- Configurable appearance and performance.
- Adjustable overlay window size.
- Fullscreen mode.
- Screenshot capture.
- Screen recording with system audio.
- Separate configuration application.
- Portable distribution – no separate Python installation required.

## Screenshots

![ASCIIOverlay window](screenshots/windows.png)
![ASCIIOverlay nature](screenshots/nature.png)


## System requirements

- Windows 10 (64-bit).
- Windows 11 (64-bit).
- A compatible graphics driver supporting Windows Graphics Capture.

## Download and installation

ASCIIOverlay is distributed as a portable application.

Download the latest release from the GitHub Releases page and extract the distribution archive. No traditional installation process is required.

### Distribution structure

```text
portable/
├── ASCIIOverlay/
│   ├── ASCIIOverlay.exe
│   └── ...
├── ASCIIOverlayConfig/
│   ├── ASCIIOverlayConfig.exe
│   └── ...
└── data/
    ├── ...
```

The distribution contains three main directories: the main application, the configuration utility and shared application data.

## Launching the application

- **Main application:** `ASCIIOverlay\ASCIIOverlay.exe` – initializes screen capture and runs the ASCII overlay.
- **Configuration utility:** `ASCIIOverlayConfig\ASCIIOverlayConfig.exe` – provides access to application settings.

The configuration utility operates independently of the main rendering application.

## Configuration

ASCIIOverlay includes a dedicated settings application.

The configuration tool provides options for adjusting the application's performance and appearance.

Depending on the available settings, you can configure:

- Rendering quality and performance.
- Number of worker processes.
- Default rendering mode.
- Background appearance.
- Overlay window dimensions.
- Recording and screenshot destination folder.

Settings are stored in:

```text
data\ascii_overlay_settings.json
```

## Rendering modes

ASCIIOverlay provides two rendering modes.

### Glyph Atlas

Glyph Atlas uses a pre-rendered character atlas for displaying ASCII characters.

This mode is designed for efficient rendering and is the recommended starting point for everyday use.

### Native Text

Native Text draws characters using native text rendering.

It provides an alternative rendering implementation and can be useful for comparing rendering behavior.

## Background modes

ASCIIOverlay supports four background modes.

| Mode | Description |
| --- | --- |
| Solid gray | Uses a solid gray background. |
| Blurred frame | Displays a blurred version of the captured image. |
| Average color | Uses an average color calculated from the captured image. |
| Unblurred frame | Displays the original captured image without blur. |

## Window controls

### Fullscreen mode

The application supports fullscreen mode, which can be toggled using `Alt + F11`.

The previous window geometry is restored when fullscreen mode is disabled.

## Keyboard shortcuts

The following shortcuts are registered globally and can be used while working in other applications.

| Shortcut | Action |
| --- | --- |
| `Alt + F5` | Save a PNG screenshot. |
| `Alt + F6` | Start or stop screen recording. |
| `Alt + F9` | Cycle through background modes. |
| `Alt + F10` | Switch rendering mode. |
| `Alt + F11` | Toggle fullscreen mode. |

Global shortcuts may not work if another application has already registered the same key combination.

## Screenshots

ASCIIOverlay can capture a screenshot of the monitor with the overlay included.

Screenshots are saved as PNG files in the configured output directory.

## Screen recording

ASCIIOverlay supports screen recording with FFmpeg.

### Recording features

- MP4 video output.
- Captures the monitor image with the ASCII overlay.
- Records system audio from the default output device.
- Does not record microphone input.
- Displays a `REC` indicator while recording.
- Displays a `SAVING` indicator while the file is being finalized.

### Recording output directory

Screenshots and recordings are saved to the destination selected in the configuration tool.

If the destination field is empty, the default directory is:

```text
Videos\ASCIIOverlay
```

## FFmpeg licensing

This distribution includes FFmpeg 9.0.2 Essentials Build for Windows x86-64, provided by Gyan Doshi through the `imageio-ffmpeg` package.

The included FFmpeg binary is built with GPLv3 support (`--enable-gpl` and `--enable-version3`) and includes the `libx264` encoder.

FFmpeg is free software licensed under the GNU General Public License, version 3 or later (GPLv3+). Its redistribution is subject to the applicable license terms.

- FFmpeg build information: https://www.gyan.dev/ffmpeg/builds/
- FFmpeg 9.0.2 upstream source revision: https://github.com/FFmpeg/FFmpeg/commit/74e4393595
- GNU GPLv3: https://www.gnu.org/licenses/gpl-3.0.html

The upstream FFmpeg source revision does not by itself constitute the complete corresponding source code for the distributed binary. Applicable source-code, build-configuration and license-notice requirements for FFmpeg and its external components must also be satisfied.

## Distribution

ASCIIOverlay is distributed as a portable Windows application.

The release contains compiled application binaries and their required dependencies. It does not contain the ASCIIOverlay project's source code.
