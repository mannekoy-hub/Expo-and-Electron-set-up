# Electron + React (Vite) Setup

A desktop app starter using **Electron** for the shell, **React** for the UI, **Vite** for fast dev/build, and **electron-builder** for packaging installers.

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer (LTS recommended)
- npm (comes with Node) or yarn/pnpm
- Git (optional)

Check your versions:

```bash
node -v
npm -v
```

## 1. Create the project

```bash
npm create vite@latest my-electron-app -- --template react
cd my-electron-app
npm install
```

## 2. Install Electron and tooling

```bash
npm install --save-dev electron electron-builder concurrently wait-on
```

| Package | Purpose |
| --- | --- |
| `electron` | Desktop runtime |
| `electron-builder` | Builds installers (.exe, .dmg, AppImage) |
| `concurrently` | Runs Vite and Electron at the same time |
| `wait-on` | Waits for Vite to be ready before launching Electron |

## 3. Project structure

```
my-electron-app/
├── electron/
│   ├── main.cjs        # Electron main process
│   └── preload.cjs     # Safe bridge between main and React
├── src/
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── vite.config.js
└── package.json
```

> **Note:** Vite templates set `"type": "module"`, so the Electron files use the `.cjs` extension to stay CommonJS.

## 4. Electron main process

Create `electron/main.cjs`:

```js
const { app, BrowserWindow, ipcMain } = require('electron');
const path = require('path');

const isDev = !app.isPackaged;

function createWindow() {
  const win = new BrowserWindow({
    width: 1100,
    height: 750,
    minWidth: 800,
    minHeight: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.cjs'),
      contextIsolation: true,   // keep true for security
      nodeIntegration: false,   // keep false for security
    },
  });

  if (isDev) {
    win.loadURL('http://localhost:5173');
    win.webContents.openDevTools({ mode: 'detach' });
  } else {
    win.loadFile(path.join(__dirname, '../dist/index.html'));
  }
}

// Example IPC handler
ipcMain.handle('ping', () => 'pong from the main process');

app.whenReady().then(() => {
  createWindow();

  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) createWindow();
  });
});

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});
```

## 5. Preload script

Create `electron/preload.cjs`:

```js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('electronAPI', {
  ping: () => ipcRenderer.invoke('ping'),
  versions: {
    node: process.versions.node,
    chrome: process.versions.chrome,
    electron: process.versions.electron,
  },
});
```

## 6. Vite config

Replace `vite.config.js`:

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  base: './',               // required so built files load from disk
  server: {
    port: 5173,
    strictPort: true,       // fail instead of switching ports
  },
  build: {
    outDir: 'dist',
  },
});
```

## 7. React app

Replace `src/App.jsx`:

```jsx
import { useState } from 'react';

export default function App() {
  const [reply, setReply] = useState('');
  const api = window.electronAPI;

  const handlePing = async () => {
    if (!api) return setReply('Not running inside Electron');
    setReply(await api.ping());
  };

  return (
    <div style={{ fontFamily: 'sans-serif', padding: 32 }}>
      <h1>Electron + React</h1>
      {api && (
        <p>
          Electron {api.versions.electron} · Chrome {api.versions.chrome} · Node{' '}
          {api.versions.node}
        </p>
      )}
      <button onClick={handlePing}>Ping main process</button>
      <p>{reply}</p>
    </div>
  );
}
```

## 8. package.json

Add the `main` field, scripts, and the `build` config:

```json
{
  "name": "my-electron-app",
  "version": "1.0.0",
  "description": "Electron + React desktop app",
  "author": "Your Name",
  "private": true,
  "type": "module",
  "main": "electron/main.cjs",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "electron:dev": "concurrently -k \"vite\" \"wait-on tcp:5173 && electron .\"",
    "electron:start": "npm run build && electron .",
    "electron:build": "npm run build && electron-builder"
  },
  "build": {
    "appId": "com.yourname.myelectronapp",
    "productName": "My Electron App",
    "files": ["dist/**/*", "electron/**/*"],
    "directories": { "output": "release" },
    "win": { "target": "nsis" },
    "mac": { "target": "dmg" },
    "linux": { "target": "AppImage" }
  }
}
```

Keep the `dependencies` and `devDependencies` that npm already generated; only add the fields above.

## 9. Run in development

```bash
npm run electron:dev
```

This starts Vite, waits for it, then opens the Electron window with hot reload for your React code. Changes to `electron/*.cjs` need an app restart.

## 10. Test the production build locally

```bash
npm run electron:start
```

## 11. Package an installer

```bash
npm run electron:build
```

Output goes to the `release/` folder:

| OS | Output |
| --- | --- |
| Windows | `.exe` installer (NSIS) |
| macOS | `.dmg` |
| Linux | `.AppImage` |

> Build on the OS you are targeting. For example, build the `.dmg` on a Mac. Alternatively, use GitHub Actions with a matrix build for all platforms.

## 12. Add an app icon (optional)

Create a `build/` folder and add:

- `build/icon.ico` (Windows, 256x256)
- `build/icon.icns` (macOS)
- `build/icon.png` (Linux, 512x512)

electron-builder picks them up automatically.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Blank white window after build | Make sure `base: './'` is set in `vite.config.js` |
| `require is not defined` | Keep Electron files as `.cjs`, or switch them to ESM syntax |
| Electron opens before Vite is ready | Check that `wait-on tcp:5173` matches your Vite port |
| Port 5173 already in use | Close the other process, or change the port in both `vite.config.js` and the `electron:dev` script and `main.cjs` |
| `window.electronAPI` is undefined | Confirm `preload` path in `main.cjs` and that `contextIsolation` is `true` |
| Electron download fails behind a proxy | Set the `ELECTRON_MIRROR` environment variable |

## Security checklist

- Keep `contextIsolation: true` and `nodeIntegration: false`
- Expose only the specific functions you need through `contextBridge`
- Never load remote content without validating it
- Keep Electron updated

## Useful links

- [Electron docs](https://www.electronjs.org/docs/latest)
- [Vite docs](https://vite.dev/)
- [React docs](https://react.dev/)
- [electron-builder docs](https://www.electron.build/)

## License

MIT