# Server Manager GUI

A professional Java Swing wrapper designed to manage headless Minecraft servers (Paper, Spigot, Fabric, Forge). It handles process I/O, memory management, and automated backups via 7-Zip.

## Features

-   **GUI Console**: Real-time log monitoring with auto-scrolling and professional dark mode.
-   **Dynamic RAM Allocation**: Automatically detects system memory and allocates resources based on percentage presets.
-   **Aikar's Flags**: Pre-configured with optimized G1GC garbage collection flags for performance.
-   **Automated Backups**: Integrated support for 7-Zip to archive server files before restarts.
-   **Remote Hooks**: Detects specific log patterns to trigger restarts or backups via external commands.

## Prerequisites

-   Java Runtime Environment (JRE) 17 or higher.
-   7-Zip (Required for backup functionality).

## Installation

1.  **Clone or download** this repository.
2.  **Compile the Java source code**:

    ```bash
    javac MinecraftServerManager.java
    ```

## Configuration

1.  Run the application once. It will ask you to select your server folder.
2.  This generates a `config.properties` file. You can edit it manually if needed:

    ```properties
    # --- CONFIGURATION ---
    serverPath=C\:\\Path\\To\\Your\\Server
    ramIndex=1
    serverJarName=server.jar
    ```

3.  **`ramIndex` Values**: `0` (35% - Lite), `1` (50% - Balanced), `2` (70% - Performance).

## Usage

Run the compiled application from your terminal:

```bash
java MinecraftServerManager

## Remote Automation (Hooks)

The wrapper listens to the server console output for specific trigger phrases. This allows plugins, RCON tools, or Discord bots to trigger system-level restarts or backups by simply printing to the chat/log.

**Trigger Syntax:**
To trigger an action, the server log must contain the string `[MANAGER_CMD]`. The standard method is using the Minecraft `/say` command.

**Format:**
```text
/say [MANAGER_CMD] <ACTION> <RAM_PERCENT>
