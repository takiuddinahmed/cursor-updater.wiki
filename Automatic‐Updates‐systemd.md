# Automatic Updates Using systemd

`cursor-updater` integrates with systemd timers for unattended updates.

---

## Enable Automatic Updates

```bash
sudo systemctl enable --now cursor-update.timer
````

---

## Check Timer Status

```bash
systemctl status cursor-update.timer
```

---

## View Logs

```bash
journalctl -u cursor-update.service
```

---

## Change Update Frequency

Edit the timer file:

```bash
sudo nano /etc/systemd/system/cursor-update.timer
```

Example values:

* `OnCalendar=daily`
* `OnCalendar=weekly`
* `OnCalendar=Mon *-*-* 09:00:00`

````

---

## 🔍 How It Works

**Page name:** `How-It-Works`

```md
# How cursor-updater Works

The updater follows a simple, safe workflow.

---

## Architecture Detection

The system architecture is detected using `uname -m`:

- `x86_64` → linux-x64
- `aarch64` / `arm64` → linux-arm64

---

## API Integration

Cursor’s official download API is used:

````

[https://www.cursor.com/api/download](https://www.cursor.com/api/download)

```

Parameters:
- platform
- releaseTrack

---

## JSON Parsing

- Uses `python3` if available
- Falls back to `sed/grep` if not
- Fails safely on empty or invalid responses

---

## Safety Measures

- Timestamped backups before update
- Download retries
- Clear error messages
```