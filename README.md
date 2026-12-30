# Android USB Game Streamer

A single-file Chromium web app for low-latency Android screen streaming over USB using WebUSB, scrcpy 3.3.4, and hardware WebCodecs decoding. Video is rendered directly to a canvas; the app does not fall back to software decoders.

## Open the hosted app

Open **https://welcome-1-home-guys-its-great.github.io/android-usb-game-streamer/** in a current Chrome/Chromium browser on ChromeOS or desktop. The app is served over HTTPS, so you do not need to download the HTML file or run a local web server. On first connection, the app downloads and caches the official 90 KB scrcpy server binary in the browser.

If the hosted URL is not available yet, enable GitHub Pages in the repository's **Settings → Pages** and choose **GitHub Actions** as the build and deployment source. Then wait for the **Deploy to GitHub Pages** workflow to finish.

## Connect your phone

1. Enable **Developer options → USB debugging** on the Android phone and connect it with a data-capable USB cable.
2. Open the hosted app, click **Connect**, choose the phone in the USB picker, and approve the Android debugging prompt.
3. If the server download is unavailable, use **Server file** to select the matching `scrcpy-server-v3.3.4` binary from the official [scrcpy v3.3.4 release](https://github.com/Genymobile/scrcpy/releases/tag/v3.3.4). The binary is cached in the browser for later sessions.

The library modules load from esm.sh on first page load; after they have been cached by the browser, the app can be used with a poor connection. USB access requires a Chromium browser that supports WebUSB and WebCodecs.

## Local development

To run from a local checkout, serve the folder rather than opening the file directly (WebUSB is unavailable to ordinary `file://` pages):

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Controls

- Select 540/720/960 output size and 1–6 Mbps bitrate before connecting; stream is capped at 60 FPS and audio is disabled.
- Click the video to capture the mouse for camera movement. Press **Esc** to leave pointer lock.
- Focus the canvas to send keyboard keys (WASD, Shift, arrows, and common game keys). Mouse buttons and wheel are forwarded to scrcpy.
- **Screen off** toggles the phone display without stopping the stream; **Fullscreen** hides the toolbar until hovered.

The displayed millisecond statistic is average decoder processing time, not total USB-to-display latency; WebUSB/browser/device buffering varies. No software-decoding fallback is attempted if hardware WebCodecs decode is unavailable.
