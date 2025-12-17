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

[https://www.cursor.com/api/download](https://www.cursor.com/api/download)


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