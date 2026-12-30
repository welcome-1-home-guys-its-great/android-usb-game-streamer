# Android USB Game Streamer

A single-file Chromium web app for low-latency Android screen streaming over USB using WebUSB, scrcpy 3.3.4, and hardware WebCodecs decoding. Video is rendered directly to a canvas; the app does not fall back to software decoders.

## Run

1. Use a current Chrome/Chromium browser on ChromeOS or desktop. Enable **Developer options → USB debugging** on the Android phone and connect it with a data-capable USB cable.
2. Serve this folder from localhost (WebUSB is unavailable to ordinary `file://` pages):
   ```sh
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000`, click **Connect**, choose the phone, and approve the Android debugging prompt. The app downloads and caches the official 90 KB scrcpy server binary on first connection.
4. If the download is unavailable, use **Server file** to select the matching `scrcpy-server-v3.3.4` binary from the official [scrcpy v3.3.4 release](https://github.com/Genymobile/scrcpy/releases/tag/v3.3.4), then connect. The binary is cached in the browser for later offline sessions.

The library modules load from esm.sh on first page load; after they have been cached by the browser, the app can be used with a poor connection. For a fully offline start, preload those modules once while online. USB access requires a secure context (`localhost` or HTTPS) and a Chromium browser that supports WebUSB and WebCodecs.

## Controls

- Select 540/720/960 output size and 1–6 Mbps bitrate before connecting; stream is capped at 60 FPS and audio is disabled.
- Click the video to capture the mouse for camera movement. Press **Esc** to leave pointer lock.
- Focus the canvas to send keyboard keys (WASD, Shift, arrows, and common game keys). Mouse buttons and wheel are forwarded to scrcpy.
- **Screen off** toggles the phone display without stopping the stream; **Fullscreen** hides the toolbar until hovered.

The displayed millisecond statistic is average decoder processing time, not total USB-to-display latency; WebUSB/browser/device buffering varies. No software-decoding fallback is attempted if hardware WebCodecs decode is unavailable.
