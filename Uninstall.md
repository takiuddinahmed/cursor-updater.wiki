# Security

- Downloads only from Cursor’s official API
- No telemetry or tracking
- No background processes without user consent
- systemd timers are opt-in

To report security issues, please open a private issue or contact the maintainer.
````

---

## 🧹 Uninstall

**Page name:** `Uninstall`

````md
# Uninstall

To remove cursor-updater:

```bash
./scripts/uninstall.sh
````

This will:

* Remove updater binaries
* Disable and remove systemd timers
* Leave Cursor AppImage untouched (optional)