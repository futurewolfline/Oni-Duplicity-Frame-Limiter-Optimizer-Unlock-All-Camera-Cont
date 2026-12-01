# Oni‑Duplicity‑Frame‑Limiter‑Optimizer‑Unlock‑All‑Camera‑Cont

**Author:** futurewolfline

**Category:** Gaming → Tools & Mods

---

## Overview

A lightweight, open‑source tool that lets you fine‑tune frame‑rate caps and camera parameters for a smoother experience in supported games. Designed for gamers who want more control over performance and visual comfort without modifying the original game files.

---

## Features

- **Adjustable frame caps** – raise or lower the maximum frames per second to match your hardware.
- **Camera control enhancements** – unlock full rotation, extend distance, and modify field‑of‑view.
- **Cross‑platform support** – works on Windows and Linux (via Wine).
- **Simple configuration** – all settings are stored in a clear, human‑readable `config.json`.
- **Automation friendly** – can be launched from scripts or batch files for quick toggling.
- **Open source** – contributions, issues, and pull requests are welcome.

---

## Getting Started

### Prerequisites

- A modern Windows 10/11 system (or Linux with Wine).
- .NET 5.0 runtime (included in the release package).

### Installation

1. Download the latest release from the link below.
2. Extract the archive to a folder of your choice.
3. Run `OniDuplicity.exe` (or `OniDuplicity` on Linux).

### Basic Usage

| Action | Command | Description |
|--------|---------|-------------|
| Set frame cap | `OniDuplicity.exe --fps 144` | Limits the game to 144 FPS. |
| Remove cap | `OniDuplicity.exe --fps 0` | Disables frame limiting (runs as fast as possible). |
| Change camera FOV | `OniDuplicity.exe --fov 110` | Sets field‑of‑view to 110°. |
| Unlock camera rotation | `OniDuplicity.exe --rotate unlimited` | Allows full 360° rotation. |
| Load config file | `OniDuplicity.exe --config path\to\config.json` | Uses a custom configuration. |

All options can be combined, e.g.:

```bash
OniDuplicity.exe --fps 120 --fov 105 --rotate unlimited
```

## Contributing

We welcome community contributions!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/awesome‑feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request targeting the `main` branch.

Please follow the existing coding style and include tests for new functionality.

---

## License

This project is licensed under the MIT License – see the `LICENSE` file for details.

---

## Download & Quick Start

<a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Now-blue?style=for-the-badge&logo=github" alt="Download"></a>

---

*Happy gaming!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```