# FAQ

---

## Is this an official Cursor tool?
No. This is a community-maintained tool using Cursor’s official API.

---

## Does this modify Cursor itself?
No. It only replaces the AppImage file.

---

## Can I disable automatic updates?
Yes. Disable the timer:

```bash
sudo systemctl disable --now cursor-update.timer
````

---

## Why not Snap or Flatpak?

Cursor does not officially provide Snap or Flatpak builds.
This tool works directly with the AppImage.
