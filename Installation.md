# Installation

You can install `cursor-updater` using a one-line installer or manually.

---

## One-Line Install (Recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/takiuddinahmed/cursor-updater/main/scripts/install.sh | bash
````

This installs:

* `update-cursor` to `/usr/local/bin`
* Optional systemd service & timer

---

## Manual Install

```bash
git clone https://github.com/takiuddinahmed/cursor-updater.git
cd cursor-updater
./scripts/install.sh
```

---

## Requirements

* Linux
* `curl`
* Optional: `python3` (recommended for reliable JSON parsing)

````

---

## ▶️ Usage

**Page name:** `Usage`

```md
# Usage

Once installed, updating Cursor is simple.

---

## Update to Latest Stable

```bash
sudo update-cursor
````

---

## Update to Insiders Track

```bash
sudo update-cursor insiders
```

---

## What Happens During Update

1. Architecture is detected (x86_64 / ARM64)
2. Cursor API is queried
3. AppImage download URL is resolved
4. Existing AppImage is backed up
5. New AppImage is installed
6. Symlink is updated