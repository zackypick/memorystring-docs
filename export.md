---
description: "Format and export a MemoryString slideshow as H.264 MP4 on your Mac: Social and Classic frames, Social Safe, 1080p or 4K."
---

# Format and export

Inspector → **Format** sets the aspect you edit in. It is also the default for **Export**. Frame rate, quality, and resolution are in **Export Movie**, not on the **Format** tab alone.

![Inspector Format: Social order Instagram · TikTok · Pinterest · YouTube](../.gitbook/assets/inspector-format-swatches.png)

Same show, same moment, one photo on stage. Each destination frame side by side.

## Social

Frames for phones, feeds, and YouTube. Swatch order: **Instagram · TikTok · Pinterest · YouTube**.

### Instagram

Feed · 4:5 (1080×1350)

![Same show exported as Instagram 4:5 (1080×1350)](../.gitbook/assets/format-instagram.jpg)

### TikTok

Reels · Shorts · 9:16 (1080×1920)

![Same show exported as TikTok 9:16 (1080×1920)](../.gitbook/assets/format-tiktok.jpg)

### Pinterest

Pin · 2:3 (1000×1500)

![Same show exported as Pinterest 2:3 (1000×1500)](../.gitbook/assets/format-pinterest.jpg)

### YouTube

TV · 16:9 (1920×1080, default)

![Same show exported as YouTube 16:9 (1920×1080)](../.gitbook/assets/format-youtube.jpg)

## Classic

Wider stages: TV, photo print, square post, cinema ribbon.

### Classic

4:3 (1440×1080)

![Same show exported as Classic 4:3 (1440×1080)](../.gitbook/assets/format-classic.jpg)

### Photo

3:2 (1620×1080)

![Same show exported as Photo 3:2 (1620×1080)](../.gitbook/assets/format-photo.jpg)

### Square

Post · 1:1 (1080×1080)

![Same show exported as Square 1:1 (1080×1080)](../.gitbook/assets/format-square.jpg)

### Cinema

21:9 (2560×1080)

![Same show exported as Cinema 21:9 (2560×1080)](../.gitbook/assets/format-cinema.jpg)

## Social Safe

**Social Safe** is an export mode for tall frames. It reduces empty bars by filling with soft stage color and keeping photos and captions inside the crop.

**Format** tab (Inspector → **Format**) controls the **live preview** when Social Safe is on.

![Format tab: Social Safe checkbox so the preview matches the share crop](../.gitbook/assets/inspector-format-social-safe.png)

**Export Movie** applies Social Safe to **this file only**. It does not change the live preview swatch. You can compose in YouTube 16:9 on **Format**, then export TikTok 9:16 with Social Safe in the export dialog.

![Export Movie: Social Safe keeps photos and captions inside the frame](../.gitbook/assets/export-social-safe.png)

Social Safe turns **on** automatically for **9:16**, **4:5**, and **2:3**. It stays **off** for Square, 16:9, and other Classic frames unless you turn it on.

## Export Movie

Toolbar **Export** or **File → Export Movie…** (**⌘E**).

![Export Movie: Instagram-first Social swatches, folder chip, Compact→Best, Screensaver](../.gitbook/assets/export-dialog.png)

- **Save As**: filename; folder chip (click to choose). Default name uses title text, then project name, then **Untitled Memory**. File type: `.mp4`.
- **Format**: swatches for **this encode** (does not change live preview)
- **Resolution**: **1080p** (default) or **4K**. 4K takes much longer. **Cinema (21:9)** has no 4K option. If memory is low, 4K may ask you to close apps or use 1080p.
- **Social Safe**: same as on **Format**
- **Quality**: **Compact**, **Share**, **High**, **Best** (**Share** default). **Studio** also shows Mbps.
- **Frame Rate**: **30** or **60**
- **Screensaver**: see below

The footer shows projected size and duration. Click **Export**. Toolbar shows **Creating memory…** and percent. Editing pauses (*Edits paused while creating memory*). Export waits if music is still loading.

You get an H.264 MP4. The `.memorystring` project stays editable. Preview with **Space** before export.

**Where it saves.** In the Mac App Store version, the folder chip starts on a folder MemoryString is allowed to write to: the last folder you chose, or MemoryString's own **Exports** folder. If it cannot write to the folder shown, **Export** asks you to choose the folder first, before anything is rendered. If a finished movie cannot be moved into your folder at the very end, it is not thrown away: MemoryString keeps it in a safe folder, says where, and shows it in Finder.

**Missing files.** If a photo or video in the show is missing, export stops before it starts and names the files. Relink them first. See [Relink missing photos and videos](library.md#relink-missing-photos-and-videos).

## Screensaver

Check **Screensaver** when the file should loop on a Mac display, not for sharing with sound.

- **No audio**
- **Skips the opening card**
- **Fades to stage color** at start and end (Dark or Light). No branded end hold
- Needs at least one photo or video
- Per project. Turning it on sets **1080p / 30 / Share**; you can change those

After export: drop the file into **System Settings → Wallpaper** and add the folder as a screensaver.

## The MemoryString credit

Every normal movie ends with a short hold and a **Created with MemoryString** mark (name + logo). There is no toggle to turn it off. The app is free. For a loop with no end card, use **Screensaver**.

## Before you export

- Preview with **Space** and scrub for timing.
- Confirm music rights for imported audio.
- Check format matches where you will post.
- **⌘S** to save the project.
