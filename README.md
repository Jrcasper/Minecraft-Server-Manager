# Server Manager GUI

![Java](https://img.shields.io/badge/Java-17%2B-ed8b00?style=flat-square&logo=openjdk&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Stable-success?style=flat-square)

A robust, lightweight Java Swing wrapper designed to manage headless Minecraft servers (Paper, Spigot, Fabric, Forge). It encapsulates the server process to provide a GUI dashboard, automated memory management, and crash recovery tools.

## Table of Contents
- [Features](#features)
- [Technical Highlights](#technical-highlights)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Remote Automation (Hooks)](#remote-automation-hooks)
- [License](#license)

---

## Features

* **GUI Dashboard**: Replaces the command line with a clean, dark-mode Swing interface including real-time log monitoring and auto-scrolling.
* **Dynamic RAM Allocation**: Automatically queries system memory and allocates Heap Size (`-Xmx`) based on percentage presets (Lite, Balanced, Performance).
* **Automated Backups**: Seamless integration with **7-Zip** to archive the full server state before shutdowns or restarts.
* **Process Isolation**: Wraps the server JAR in a `ProcessBuilder` instance, allowing for safe I/O redirection and preventing "zombie" processes.

## Technical Highlights

### Aikar's Flags Optimization
The wrapper automatically injects **Aikar's Flags** into the JVM startup arguments. These are industry-standard garbage collection (G1GC) parameters designed to:
* Minimize "Stop-The-World" lag spikes.
* Prevent memory allocation delays (`-XX:+AlwaysPreTouch`).
* Optimize CPU usage for garbage collection threads.

### Remote Command Hooks
The application listens to the `StandardOutput` stream for specific trigger phrases. This allows external tools (Discord bots, RCON clients, or in-game plugins) to trigger system-level operations by printing to the log.

---

## Prerequisites

1.  **Java Runtime Environment (JRE)**: Version 17 or higher.
2.  **7-Zip** (Optional but recommended): Required for the backup module.
    * *Default paths checked:* `C:\Program Files\7-Zip\7z.exe` or `C:\Program Files (x86)\7-Zip\7z.exe`.

## Installation

### 1. Build the Project
Since this is a single-file utility, you can compile it directly with `javac`.

```bash
javac ServerManager.java
