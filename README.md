<h1 align="center">Mimolive - Multi-Camera Live Production Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-166534?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Mimolive - live video production, multi-camera switching, real-time layer compositing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Mimolive on Windows, reference page banner" width="100%"></p>

<h2 align="center">Quick Setup for Windows</h2>

<p align="center">
  <a href="https://cachehighhub.github.io/mimolive/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Mimolive

Mimolive is a live video production application from Boinx Software, built for multi-camera switching, layer-based compositing, and live streaming on Windows.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core Intel i5 or Ryzen 5 | 8-core Intel i7/i9 or Ryzen 7/9 |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 compatible | Dedicated GPU with 4 GB VRAM |
| Storage | 20 GB free space | SSD with 50 GB free space |
| Video input | One webcam or capture card | Multiple cameras plus NDI sources |

## Recipes

### Recipe 1: Add a camera as a live source
​
Connect a webcam or capture device and bring it into the program as a switchable input.

1. Open the Sources panel and click the plus button.
2. Choose Camera or Capture Device from the source type list.
3. Select your device from the dropdown and confirm the resolution.
4. Drag the new source into a layer to make it visible in the canvas.

**Gotcha:** A camera already open in another app will not appear in the device list, so close other video software first.

### Recipe 2: Switch between multiple cameras during a show

Set up several camera inputs and cut or crossfade between them while broadcasting.

1. Add each camera as a separate source in the Sources panel.
2. Assign cameras to the switcher buttons in the Live view.
3. Choose cut or crossfade as your transition style.
4. Click the target camera button to switch the program output.

**Gotcha:** Switching faster than the crossfade duration can leave the output mid-transition, so wait for the fade to finish.
​
### Recipe 3: Build a picture-in-picture layout

Place a webcam feed over a screen capture or slideshow using layered compositing.

1. Add the background source to a lower layer and fill the canvas.
2. Add the second camera to a new layer above it.
3. Resize and drag that layer to a corner of the preview.
4. Adjust layer opacity and borders until the framing is clean.

**Gotcha:** Layer positions are saved relative to canvas size, so layouts made for 1080p will shift if you switch to a 4K canvas.

### Recipe 4: Stream to a custom RTMP destination

Send your production to YouTube, Twitch, or any RTMP server.

1. Open Output Settings and choose the Streaming destination.
2. Paste your RTMP URL and stream key from your platform.
3. Set the encoder bitrate and resolution to match your upload speed.
4. Click Start Streaming and verify the platform shows a live signal.

**Gotcha:** Do not let the stream key include trailing spaces when pasting, or the connection will be rejected.

### Recipe 5: Record the program output to disk

Capture the full switched production as a local file for later editing or backup.

1. Open the Recording output and choose a save folder.
2. Select the container format and quality preset.
3. Enable recording and confirm the disk has free space.
4. Use Start Recording in the output controls before going live.

**Gotcha:** Recording a 1080p program for an hour can exceed 20 GB, so keep a separate drive from your source footage.

### Recipe 6: Import a lower-third overlay as a layer

Add titles, logos, or info graphics on top of your camera feeds.

1. Prepare a PNG with transparency or a supported video file.
2. Add it as a media source in the Sources panel.
3. Place it in a top layer and position it over the canvas.
4. Toggle the layer's visibility to fade the overlay in and out.

**Gotcha:** Transparent logo files should be PNG with a real alpha channel, since JPG and most videos have no transparency.

## FAQ

### Can Mimolive use NDI sources from other machines?

Yes. Add an NDI source from the Sources panel and Mimolive will discover NDI feeds on the local network, provided the network allows discovery traffic.

### Does Mimolive support virtual cameras for Zoom or Teams?

Virtual camera output sends your program feed to other apps as a webcam. Enable the nested output in Output Settings, then select the Mimolive virtual camera inside Zoom, Teams, or OBS.

### What video file formats can I use as sources?

Common formats such as MP4, MOV, and H.264-encoded files play without additional codecs. HEVC and ProRes files may need system codec support installed on Windows.

### Why does my canvas look pixelated on a 4K monitor?

Source resolution sets the ceiling for sharpness. A 720p camera upscaled to a 4K canvas stays soft, so raise camera or source resolution before scaling the canvas.

## Notes

Mimolive is a trademark of Boinx Software. Windows is a trademark of Microsoft Corporation. Features and interface details may change with product releases.

<!-- m:ad748f57d8 -->

