# MMP v0.11 — Windows executable distribution

### What's new
- Portable Windows x64 `MMP-Server.exe` package; Node.js installation is no longer required on the user's PC.
- Bundled server and UI assets instead of distributing the original source files.
- Automated Windows build and smoke tests through GitHub Actions.
- Preserved voyage planning, weekly/daily work boards, Task Code imports, and existing data formats.

### Installation
1. Download **MMP_v0.11_Windows_x64.zip** (not a source-code archive).
2. Extract the ZIP to a writable folder and run `MMP-Server.exe`.
3. Open `http://127.0.0.1:4173` on the server PC. For another PC on the approved shipboard LAN, open `http://SERVER-LAN-IP:4173`.
4. If upgrading, stop the previous server first and **back up/copy the complete `MMP_SERVER_DATA` folder**.

### Notes
- Windows x64; unsigned executable.
- Only use on an approved isolated LAN; no public Internet exposure.
- The browser UI JavaScript is inspectable. Binary packaging reduces direct distribution of raw source files; it does not eliminate reverse engineering.
- Company Task Lists, live vessel records, and access codes are not shipped with the package.
- The official company PMS/SMS and risk assessment remain authoritative.
