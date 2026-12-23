# R50 Timelapse

A free web page that turns your phone or computer into a timelapse remote for the **Canon EOS R50**, over Bluetooth. Nothing to install, no account, no extra hardware.

**[Open the page](https://fabricyo.github.io/canontest/)**

It presses the shutter at a steady interval. You then turn the photos into a video, or combine them into one picture, in your favourite editor.

## Features

- **Ready-made modes:** timelapse, moonrise, clouds, sunset, star trails, car light trails, removing people from a place, and a simple remote shutter
- **Video planner:** choose the frame rate and video length, and it works out how many photos you need
- **Steady timing:** every photo has a fixed place on the clock, so small delays never add up
- **Checks your settings:** warns you when the interval is too short and the camera would skip photos
- **Change the length while shooting:** add or remove 10 minutes without stopping
- **Reconnects** if Bluetooth drops, and tells you when a photo command failed
- **Tips** with camera settings for each mode

## What you need

- A Canon EOS R50. Other Canon cameras that work with the BR-E1 remote may work too, but are not tested.
- A browser with Web Bluetooth:

| Device | Browser |
|---|---|
| iPhone / iPad | [Bluefy](https://apps.apple.com/us/app/bluefy-web-ble-browser/id1492822055) (Safari does not support Web Bluetooth) |
| Android | Chrome or Edge |
| Mac / Windows | Chrome or Edge |

## How to use it

1. On the camera, choose the **self-timer** drive mode (2 or 10 seconds). Canon cameras use it for remote shooting.
2. On the camera, open **Wireless features > Connect to Wireless Remote > Add a device to connect to**.
3. Open the page, tap **Connect** and choose your camera.
4. Tap **Take a photo**. If the camera counts down first, choose the same countdown on the page.
5. Choose a mode, check the settings and tap **Start timelapse**.

**Before a long session**

- Use manual focus. If autofocus fails, the camera takes no photo.
- Turn off the photo preview: **Image review > Review duration > Off**.
- Set auto power-off to the longest option and start with a full battery.
- Keep the page open and the phone's screen on, within about 5 metres of the camera.
- Do a 10-photo test and count the photos on the camera.

## Good to know

- **The page cannot confirm that a photo was saved.** It counts the commands the camera accepted. Always check the photo count on the camera.
- **It stops if the phone locks** or you switch apps, because the browser gets paused.
- **It cannot change camera settings** or show your photos. The Bluetooth remote connection does not allow it.
- **The camera's countdown** cannot be turned off from the page.

## Privacy

Everything runs in your browser. The page has no tracking and does not send your data anywhere.

## Credits

This page exists because other people worked out how Canon's Bluetooth remote talks to the camera, and shared it:

- **[Ian Douglas Scott](https://iandouglasscott.com/2018/07/04/canon-dslr-bluetooth-remote-protocol/)**, who reverse engineered the Canon Bluetooth remote protocol
- **[eos-remote-web](https://github.com/RReverser/eos-remote-web)** by RReverser, a Web Bluetooth remote and intervalometer for Canon cameras
- **[ESP32-Canon-BLE-Remote](https://github.com/maxmacstn/ESP32-Canon-BLE-Remote)** by maxmacstn, and **[BR-M5](https://github.com/ArthurFDLR/BR-M5)** by ArthurFDLR, which it is based on
- **[cbremote](https://github.com/iebyt/cbremote)** by iebyt, an Android remote for Canon cameras
- **[furble](https://github.com/gkoh/furble)** by gkoh, a Bluetooth remote for many camera brands

Created by [fabricyo](https://github.com/fabricyo), with help from [Claude](https://claude.com/claude-code).

## Disclaimer

This is an unofficial project. It is not made, approved or supported by Canon. Canon and EOS are trademarks of Canon Inc. Use it at your own risk.
