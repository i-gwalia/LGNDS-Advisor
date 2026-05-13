# LGNDS Advisor — Desktop App

## Folder Structure

```
lgnds-electron/
├── main.js           ← Electron entry point
├── package.json      ← App config & build settings
├── src/
│   └── index.html    ← The LGNDS Advisor app
├── assets/
│   ├── icon.png      ← App icon (PNG, at least 512×512)
│   └── icon.ico      ← App icon for Windows (convert from PNG)
└── README.md
```

---

## Setup Instructions (One Time)

### 1. Install Node.js
Download and install from: https://nodejs.org (choose LTS version)

### 2. Open Terminal / Command Prompt
Navigate to this folder:
```
cd path/to/lgnds-electron
```

### 3. Install dependencies
```
npm install
```

---

## Run the App (Test before building)
```
npm start
```
This opens LGNDS Advisor as a desktop window instantly.

---

## Build the Installer

### Windows (.exe installer)
```
npm run build:win
```
Output: `dist/LGNDS Advisor Setup 1.0.0.exe`
→ Send this `.exe` to your team — they double-click to install like any normal Windows app.

### Mac (.dmg installer)
```
npm run build:mac
```
Output: `dist/LGNDS Advisor-1.0.0.dmg`
→ Share the `.dmg` — drag to Applications folder.

### Both at once
```
npm run build:all
```

---

## Convert icon.png to icon.ico (Windows)
Use any free online converter: https://convertio.co/png-ico/
Upload `assets/icon.png` → download `icon.ico` → place in `assets/` folder.

---

## Updating the App
1. Replace `src/index.html` with the new version
2. Run `npm run build:win` or `npm run build:mac`
3. Distribute the new installer to your team

---

## Notes
- All client data is stored in the browser's localStorage on each machine
- No internet connection required after installation
- Works on Windows 10/11 and macOS 11+
