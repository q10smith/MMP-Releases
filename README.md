# Marine Maintenance Planner (MMP)

**Shipboard maintenance planning for First Engineers | Windows x64 | Offline-first**

MMP helps an engine department plan work by voyage and operating segment, assign jobs to specific days and crew, and display a large Daily Work Board in the ECR.

## Main features

- Voyage/operating-segment planning with hour-and-minute precision and voyage duplication
- Weekly (Sunday–Saturday) and daily maintenance plans with shared task statuses
- Large, read-only ECR display mode and management mode
- Unassigned-work list, documentation tasks, equipment running-hour tracking
- Korean, English, and Filipino (Tagalog) interface
- Optional company Task List import (Excel/CSV) to suggest risk-assessment Task Codes
- Shared data over an approved shipboard LAN; no Internet required during operation

## Download and install

1. Go to **[Releases](https://github.com/q10smith/MMP-Releases/releases)** and open the latest release.
2. Download the `MMP_vX.XX_Windows_x64.zip` asset. Extract the ZIP.
3. Launch `MMP-Server.exe` on a Windows x64 PC in a writable folder.
4. Server PC: `http://127.0.0.1:4173`; ECR PC: `http://<server-LAN-IP>:4173` (port 4173).
5. Keep the server PC and executable running. Back up `MMP_SERVER_DATA` regularly.

**Updating:** Stop the old server, back up your entire `MMP_SERVER_DATA` folder, then copy it alongside the updated executable in a writable folder before launching. Company Task Lists and live operational data are **not included** in releases.

## Important limitations

- Use **only on a company-approved, isolated shipboard LAN**. Traffic currently uses HTTP; **never expose port 4173 directly to the Internet** or connect this app to ship-control/automation networks without authorization.
- This tool supplements, but does not replace, official company PMS/SMS, permits to work, or risk assessments. Review suggested Task Codes against current company documents.
- The Windows EXE is currently **unsigned**. It bundles server-side code, but the browser-delivered UI code can still be inspected; binary packaging does not provide absolute source-code secrecy.
- Each user's installed copy stores its own operational data. Readable source-code files are not distributed in the ZIP.

**Current downloads:** See [MMP Releases](https://github.com/q10smith/MMP-Releases/releases). New tested Windows builds are published as Pre-releases automatically when a new version is committed to the private development repository.
