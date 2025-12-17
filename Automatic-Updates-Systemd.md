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


