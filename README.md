# Modern Audio Controls

A Tauri 2 desktop app with a React and TypeScript interface for adjusting system volume and controlling the active media player.

> **Status:** Work in progress. Features and behavior may change or be incomplete.

![Modern Audio Controls interface](docs/screenshot.png)

The screenshot shows the frontend in a regular browser. System volume, playback metadata, and transport controls require the native Tauri process and a supported Linux desktop session.

## Features

- Read and change the system volume (0–100) through ALSA.
- Receive volume change events from the native process.
- Control the active MPRIS media player: play, pause, previous and next track.
- Seek backward or forward by 10 seconds and set playback position with a timeline slider when duration is available.
- Show the current track title and cover art when the player provides them.

## Technology

- Tauri 2 desktop shell
- React 18, TypeScript, and Vite
- Rust commands and event handling
- Native C ALSA volume access and D-Bus media controls, with the Rust MPRIS crate used for player metadata and fallback operations

The native implementation uses ALSA and the Linux session D-Bus/MPRIS interfaces. The repository does not currently include implementations for Windows or macOS audio backends.

## Project layout

- `src/App.tsx` and `src/App.css`: React controls and styles
- `src-tauri/src/lib.rs`: Tauri commands, startup initialization, and volume event watcher
- `src-tauri/src/volume_control.rs`: Rust bindings to the ALSA C volume layer
- `src-tauri/src/media_control.rs`: media operations, player state, and metadata
- `src-tauri/src/native/`: C implementations and headers for ALSA and D-Bus
- `src-tauri/tauri.conf.json`: Tauri app and build configuration

## Prerequisites

- Node.js and npm
- Rust toolchain with Cargo
- Linux desktop libraries required by Tauri
- ALSA and D-Bus development libraries and headers for the native C code
- A working ALSA mixer with a `Master` control for volume
- A session D-Bus and an active MPRIS-compatible media player for media controls

## Install and run

Install the JavaScript dependencies:

```sh
npm install
```

Start the desktop app in development mode:

```sh
npm run tauri dev
```

To run only the Vite frontend in a browser:

```sh
npm run dev
```

The browser-only mode displays the interface but cannot execute Tauri commands, so native values and actions are unavailable.

## Build

Build the frontend:

```sh
npm run build
```

Build the Tauri desktop bundle:

```sh
npm run tauri build
```

There is no test script in the current `package.json`.

## Configuration and notes

No application environment file is required. The Vite config reads the optional `TAURI_DEV_HOST` variable to set a host for Tauri development; leave it unset for the default local development setup.

The Rust startup initializes both audio and media systems and exits if initialization fails. In particular, media initialization needs an available media player through native D-Bus or MPRIS. Cover art is loaded from local `file://` paths or HTTP(S) URLs exposed in player metadata.

## License

No license file is present in this repository.
