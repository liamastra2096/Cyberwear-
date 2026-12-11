# Cyberware Loadout Builder

Offline desktop app (Windows, macOS, Linux). No browser, no install of anything else needed.

## Get the app
Go to **Releases** on this repo and download the file for your system:
- Windows: `.exe` (installer or portable)
- macOS: `.dmg`
- Linux: `.AppImage` or `.deb`

## Build it yourself
```
npm install
npm start        # run it
npm run dist     # build installer into dist/
```

## Notes
- Everything (3D engine, sounds, art) ships inside the app; it works with no internet.
- The in-app Comms (chat/calls) feature needs a network connection to reach other players.
