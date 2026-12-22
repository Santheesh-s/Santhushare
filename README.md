# WiFiDrop (SanthuShare)

A single-file peer-to-peer WiFi file sharing web app built with **WebRTC DataChannels (`iceServers: []`)** and hosted on **Firebase Hosting**.

Files transfer **directly between devices on the same WiFi / hotspot** — no file ever passes through a server.

**Live URL:** https://santhusharer.web.app

---

## Features

- **6-Digit Code Connect:** One device generates a 6-digit code; the other enters it and connects automatically via minimal Firebase Realtime Database signaling (deleted immediately after handshake).
- **Built-in Offline QR Code:** Generates a canvas-rendered QR code (pure JS, ISO/IEC 18004, no external API) encoding `https://santhusharer.web.app/?code=XXXXXX`. Scan with any phone camera or the in-app **Scan QR** button (`BarcodeDetector`) to auto-join.
- **Direct LAN-Only Transfer:** Uses `iceServers: []` and filters ICE candidates to private LAN / `.local` addresses. Includes an 8-second cross-network warning.
- **Optional Room Password:** SHA-256 hashed (with HTTP fallback) into the handshake; mismatched passwords are rejected.
- **Full-Duplex Transfers:** Separate `ctrl` and `data` DataChannels keyed by `send:<tid>` / `recv:<tid>` so both devices can send and receive multiple files simultaneously without collisions.
- **Large Multi-GB Streaming:** Direct-to-disk streaming via `showSaveFilePicker()` for files **≥ 250 MB** (default on, Chrome/Edge desktop) with 8 MB batched writes and serialized closing so RAM stays low.
- **Speed & Reliability:** Prefetched 2 MB disk reads, 64 KB wire slices, 3 MB / 1 MB flow-control buffer window, live MB/s + ETA + stall diagnostics, optional CRC32 verification, and synchronized Pause / Resume / Cancel.
- **Auto Queue Cleanup:** Sent files are automatically removed from the Ready Queue and Live Directory.
- **Queue Previews & Live Directory:** Image thumbnails, modal preview (images/video/audio/text) before sending, and real-time **Live Directory** where peers can pull queued files.
- **History & File Opener:** Last 50 transfers persisted in `localStorage` with search filter, CRC status, and session blob reopen/download.
- **Paddle Duel:** Real-time multiplayer Pong over the control channel, playable while files transfer (plus Solo Practice).
- **Refresh Guard:** `beforeunload` confirmation warns before accidentally refreshing or closing a tab mid-transfer.
- **Device Identity, Notifications & Themes:** Auto-detected editable device name, live RTT ping, Web Notifications, tab progress badge, Light/Dark themes, and timestamped activity log.

---

## Project Structure

```
SanthuShare/
├── public/
│   └── index.html          # Entire app (HTML, CSS, JS, offline QR, WebRTC, game)
├── firebase.json           # Firebase Hosting headers, rewrites & RTDB rules pointer
├── database.rules.json     # Realtime Database rules for rooms/{roomId}
├── .firebaserc             # Default Firebase project (santhusharer)
├── .gitignore
└── README.md
```

---

## Local Testing & Deploy

Requires the [Firebase CLI](https://firebase.google.com/docs/cli):

```bash
# Preview locally
firebase emulators:start --only hosting

# Deploy Hosting + Realtime Database rules
firebase deploy --project santhusharer

# Deploy Hosting only
firebase deploy --only hosting --project santhusharer
```

### Using your own Firebase project
1. Create a Firebase project with **Hosting** and **Realtime Database** enabled.
2. Update `.firebaserc` with your project ID.
3. Update `DEFAULT_FB_URL` in `public/index.html` (or click **Database settings** in the UI) with your RTDB URL.
4. Run `firebase deploy`.

---

## Browser Notes & Tips

- **5 GHz WiFi vs 2.4 GHz:** On 2.4 GHz WiFi/hotspots, real-world WebRTC speed often caps around 4–6 MB/s. Putting both devices on **5 GHz WiFi** significantly increases throughput.
- **Direct-to-disk (≥250 MB):** Requires Chrome or Edge on desktop (`showSaveFilePicker`). Mobile browsers, Firefox, and Safari fall back to in-memory `Blob` downloads.
- **QR Scanner:** Uses the browser `BarcodeDetector` API (Chrome/Edge on Android & desktop). Other browsers can use the phone's built-in camera app to scan the QR URL or type the 6-digit code.
- **Notifications:** Web Notifications work while the tab is open in the background. Keep mobile screens awake during large transfers so the OS doesn't throttle the tab.
