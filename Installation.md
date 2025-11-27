# Installation

MineManage is designed to run on **macOS**, **Linux**, and **Windows (via WSL)**.

## Prerequisites

Before installing, ensure you have the following dependencies:

1.  **Python 3.8+**: Required to run the application.
2.  **Java (JDK)**: Required to run the Minecraft server.
    *   Java 17 for Minecraft 1.18+
    *   Java 21 for Minecraft 1.20.5+
3.  **Screen**: Used to run the server in the background.
    *   macOS: Pre-installed (usually).
    *   Linux: `sudo apt install screen` (Debian/Ubuntu) or equivalent.

## Automatic Installation

Run the following command in your terminal:

```bash
curl -sL https://raw.githubusercontent.com/Lionportal1/minemanage/v1.5/install.sh | bash
```

This will:
1.  Check for required dependencies (`python3`, `java`, `screen`).
2.  Offer to install missing dependencies using `sudo` (supports apt, dnf, pacman).
3.  Create a private Python virtual environment (`venv`) to avoid system conflicts.
4.  Install MineManage to `~/.minemanage`.
5.  Add the `minemanage` command to your PATH.

> [!NOTE]
> The installer will refuse to run as root/sudo to protect your file permissions. It will ask for sudo password only if it needs to install dependencies.

### Development Build
To install the latest unstable code from the `main` branch, use the `--dev` flag:
```bash
curl -sL https://raw.githubusercontent.com/Lionportal1/minemanage/main/install.sh | bash -s -- --dev
```

## Manual Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/Lionportal1/minemanage.git
    cd minemanage
    ```
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Run the manager directly:
    ```bash
    python3 manager.py dashboard
    ```

## Post-Installation

Verify the installation by running:

```bash
minemanage --help
```

If the command is not found, ensure `~/.local/bin` is in your PATH.
[[Troubleshooting#command-not-found]]
