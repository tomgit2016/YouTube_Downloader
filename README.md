# YouTube Downloader

A standalone macOS desktop application for downloading YouTube videos with authentication support, quality selection, and bot detection avoidance.

## Features

- **Simple URL Input**: Paste a YouTube URL to download videos
- **Quality Selection**: Choose from available video qualities (default: best available)
- **Subtitle Options**: Download subtitles in multiple formats (SRT, VTT, ASS)
- **YouTube Authentication**: Support for authenticated downloads via cookies
- **Bot Detection Avoidance**: Realistic headers, rate limiting, and cookie management
- **Download Progress**: Real-time progress tracking with speed and ETA
- **Recent Downloads**: View and manage your download history
- **Context Menu**: Right-click for Open, Open With (with app icons), Show in Finder, Delete
- **Save Location Picker**: Native macOS folder picker

## Prerequisites

1. **Bun** (JavaScript runtime)
   ```bash
   curl -fsSL https://bun.sh/install | bash
   ```

2. **Rust** (for Tauri)
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
   source "$HOME/.cargo/env"
   ```

3. **yt-dlp** (YouTube downloader)
   ```bash
   brew install yt-dlp
   ```

4. **ffmpeg** (for merging video and audio streams)
   ```bash
   brew install ffmpeg
   ```

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd youtube_downloader
   ```

2. Install dependencies:
   ```bash
   bun install
   ```

3. Add required binaries:

   The following binaries are excluded from the repository due to GitHub's file size limits. You need to copy them into `src-tauri/binaries/` before building:

   - Download the standalone `yt-dlp_macos` executable from the [official yt-dlp releases](https://github.com/yt-dlp/yt-dlp/releases) and save it as `src-tauri/binaries/yt-dlp`.
   - **bun**: `cp $(which bun) src-tauri/binaries/bun`

   Then make them executable:
   ```bash
   chmod +x src-tauri/binaries/yt-dlp src-tauri/binaries/bun
   ```

## Development

### Start Development Server (with hot reload)

```bash
bun run tauri:dev
```

This will start:
- Vite dev server with hot module replacement
- Tauri development window with DevTools (Cmd+Option+I)

Frontend changes (React/CSS) will hot reload instantly. Rust backend changes will trigger an automatic rebuild.

### Run TypeScript Check

```bash
npx tsc --noEmit
```

### Run Linting

```bash
bun run lint
```

## Building for Production

### Build and install on macOS

Run `bun run tauri:build --bundles app` to build the app, or `bun run tauri:build` to also create a DMG. The project uses ad hoc signing for local macOS builds.

1. Quit any installed copy with **⌘Q**.
2. In Finder, drag `target/release/bundle/macos/YouTube Downloader.app` into **Applications**. Choose **Replace** when updating.
3. Open **YouTube Downloader** from **Applications**.

To update the bundled yt-dlp, replace its executable in `src-tauri/binaries/` before building, then rebuild and reinstall. Updating a resource inside an installed app invalidates its signature. Development runs use yt-dlp from your PATH, which you can update with its original package manager.

## Usage

Select the browser where you are signed in to YouTube and click **Refresh Cookies**. Allow browser-data access if macOS prompts. A successful refresh replaces the saved cookie file in `~/.youtube-downloader/`. Keep this file private.

1. **Paste YouTube URL**: Enter a valid YouTube URL in the input field
2. **Select Quality**: Choose your preferred video quality (defaults to best available)
3. **Configure Subtitles**: English subtitles are enabled by default
4. **Choose Save Location**: Click Browse to select download folder
5. **Download**: Click the Download button to start
6. **Manage Downloads**: 
   - Double-click to open video
   - Right-click for context menu (Open With, Show in Finder, Delete, etc.)

## Project Structure

```
youtube_downloader/
├── src/                    # Frontend (React + TypeScript)
│   ├── components/         # React components
│   │   ├── URLInput.tsx
│   │   ├── QualitySelector.tsx
│   │   ├── SubtitleOptions.tsx
│   │   ├── SaveLocationPicker.tsx
│   │   ├── DownloadProgress.tsx
│   │   └── RecentDownloads.tsx
│   ├── stores/             # Zustand state management
│   │   └── app-store.ts
│   ├── types/              # TypeScript types
│   ├── utils/              # Utility functions
│   ├── App.tsx             # Main app component
│   ├── App.css             # Styles
│   └── main.tsx            # Entry point
├── src-tauri/              # Backend (Rust + Tauri)
│   ├── src/
│   │   ├── main.rs         # Tauri entry point
│   │   └── commands.rs     # Tauri commands (yt-dlp integration)
│   ├── capabilities/       # Tauri permissions
│   ├── Cargo.toml          # Rust dependencies
│   └── tauri.conf.json     # Tauri configuration
├── target/                 # Build outputs (gitignored)
│   ├── debug/bundle/       # Debug builds
│   └── release/bundle/     # Release builds
└── package.json            # Node dependencies
```

## Technology Stack

- **Desktop Framework**: Tauri 2.x (Rust)
- **Frontend**: React 19 + TypeScript + Vite
- **State Management**: Zustand
- **YouTube Backend**: yt-dlp
- **Package Manager**: Bun

## Framework Details

### Tauri

[Tauri](https://tauri.app/) is a framework for building lightweight, secure desktop applications using web technologies for the frontend and Rust for the backend. Key benefits:

- **Small Bundle Size**: Uses the system's native webview instead of bundling Chromium
- **Security**: Rust backend with fine-grained permission system
- **Cross-Platform**: Build for macOS, Windows, and Linux from a single codebase
- **IPC Communication**: Frontend communicates with Rust backend via `invoke()` commands

Configuration files:
- `src-tauri/tauri.conf.json` - App metadata, window settings, build configuration, and bundling options
- `src-tauri/capabilities/default.json` - Permission definitions for shell commands, file system access, etc.

### Cargo (Rust Package Manager)

[Cargo](https://doc.rust-lang.org/cargo/) is Rust's build system and package manager. It handles:

- **Dependency Management**: Dependencies defined in `src-tauri/Cargo.toml`
- **Building**: `cargo build` compiles the Rust backend
- **Running**: `cargo tauri dev` starts the development environment

Key Cargo files:
- `src-tauri/Cargo.toml` - Project metadata and dependencies (similar to `package.json`)
- `src-tauri/Cargo.lock` - Locked dependency versions for reproducible builds
- `target/` - Build artifacts directory

Common Cargo commands used in this project:
```bash
cargo tauri dev      # Start development with hot reload
cargo tauri build    # Build production release
cargo check          # Check for compilation errors without building
cargo clippy         # Run Rust linter
```

### Project Architecture

The app follows Tauri's recommended architecture:

```
┌─────────────────────────────────────────────────────┐
│                    Frontend (WebView)                │
│         React + TypeScript + Vite + Zustand          │
│                     src/                             │
└─────────────────────┬───────────────────────────────┘
                      │ IPC (invoke/listen)
┌─────────────────────▼───────────────────────────────┐
│                   Backend (Rust)                     │
│              Tauri Commands + yt-dlp                 │
│                   src-tauri/src/                     │
└─────────────────────────────────────────────────────┘
```

- **Frontend** (`src/`): React components handle UI, Zustand manages state, and `@tauri-apps/api` provides IPC
- **Backend** (`src-tauri/src/`): Rust commands in `commands.rs` handle file operations, yt-dlp execution, and system integration
- **IPC Bridge**: Frontend calls backend via `invoke('command_name', { args })`, backend emits events via `emit()`

## Troubleshooting

### Browser cookie database unavailable

Check that the selected browser has a regular profile where you use YouTube. For an installed build, launch the app from **Applications**, click **Refresh Cookies**, and check **System Settings → Privacy & Security → Files & Folders** for the downloader’s browser-data permission. A development run launched from Terminal can have a separate permission entry.

If the installed app fails after an update, check its signature:

```bash
codesign --verify --strict --verbose=2 "/Applications/YouTube Downloader.app"
```

If verification reports a modified resource, rebuild and replace the entire app using the installation steps above.

### YouTube requests sign-in after a refresh

Open the video in the selected browser and complete any verification YouTube requests. The app retries the video lookup once after an automatic cookie refresh. YouTube can still request verification after a successful export.

### yt-dlp not found
Install via Homebrew:
```bash
brew install yt-dlp
```

### ffmpeg not found (video and audio not merged)
Install via Homebrew:
```bash
brew install ffmpeg
```

### App won't open (macOS Gatekeeper)
Right-click the app → Open → Open (in the dialog)

## License

MIT
