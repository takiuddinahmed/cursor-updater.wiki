# Configuration & File Paths

`cursor-updater` follows standard Linux filesystem conventions.

---

## Installed Paths

| Component | Path |
|--------|------|
| AppImage | `/opt/cursor/cursor.AppImage` |
| Updater | `/usr/local/bin/update-cursor` |
| Cursor launcher | `/usr/local/bin/cursor` |
| systemd service | `/etc/systemd/system/cursor-update.service` |
| systemd timer | `/etc/systemd/system/cursor-update.timer` |

---

## Backups

Each update creates a backup:

```

cursor.AppImage.bak-YYYYMMDD-HHMMSS

```
```

---

## 🛠️ Troubleshooting

**Page name:** `Troubleshooting`

````md
# Troubleshooting

---

## JSON Decode Error

**Cause:** Empty or invalid API response  
**Solution:**
- Check internet connectivity
- Ensure `python3` is installed
- Retry after a few minutes

---

## Permission Denied

Run the updater with sudo:

```bash
sudo update-cursor
````

---

## systemd Timer Not Running

Reload systemd:

```bash
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
```

---

## Rollback to Previous Version

Restore from backup:

```bash
sudo mv cursor.AppImage.bak-<timestamp> cursor.AppImage
```
