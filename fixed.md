---
description: "What we fixed, by version."
---

# Fixed

New features for each version are on [What's new](roadmap.md).

## Version 1.3.0

* **Long Story Short** now has its own **Energy** card, shows the length as one big time such as **~6 min**, and offers **30 sec**, **45 sec** and **~1½ min** stops for short shows.
* The **Long Story Short** sheet keeps the same height while you move **Length** or **Energy**, and the time under **Skip** and **Only** counts the photos you picked.
* Dragging in the **Library** and **Timeline** works the same way everywhere: a space opens where the photo will land, it flies into place, and **Esc** sends it back.
* Moving photos between **Takes** and **Outtakes**, **Remove from Project**, sorting, shuffling, **Auto Caption**, **Reset Style to Defaults** and **Keep Best Shots** show a notice with **Undo** in the middle of the preview.
* **Outtakes** has a sort menu, and **Takes** and **Outtakes** share one header. Dragging near the top or bottom of either pane scrolls it.
* Dragging a photo from the **Timeline** into **Outtakes** no longer flickers or leaves a ghost under the window.
* **Library** and **Timeline** tiles sit closer together, and a selected tile is outlined inside its own edge.
* Dragging the focus ring no longer blanks the photo's backdrop, and the backdrop moves together with the photo.
* The focus ring always changes the photo that is under it, even while two photos overlap in a transition.
* A slider's gold fill no longer breaks into dashes while you drag it.
* The photo on stage turns sharp when you stop hovering over it, without a click.
* **Long Story Short** no longer puts the same photo in the show twice when the project holds two copies of it.
* **Long Story Short** keeps a photo that only has a file date next to the photos taken that day, instead of in the middle of another day.
* A **Long Story Short** show no longer opens or closes on a multi-photo group.
* **Keep Best** still finds similar shots when your Mac is low on free memory. It takes a little longer instead of skipping them.
* Dragging photos to reorder the **Library** drops them where you aim. A group dropped back in its own place stays put, and a full group no longer splits when it cannot take another photo.
* A full group shakes again in the **Library** when it cannot take another photo.
* **Relink** works in one click, can fix a whole folder at once, updates the preview and **Timeline** right away, and is remembered after a restart.
* In the Mac App Store version, export no longer fails at the very end because the folder could not be written to. It asks for the folder before rendering.
* A finished export is kept, and shown in Finder, if it cannot be moved into your folder at the end.
* Export stops before it starts when a photo or video is missing, instead of making a movie with blank slides.
* Dragging many photos from Photos no longer freezes the window for a moment.
* Fixed short freezes while the preview was drawing faces, and while the website download checked for an update.
* After you scrub, the photo on stage turns sharp within a second, without another click.
* The color glow around the preview has smooth gradients, and colors no longer turn grey where they blend.
* On the **Timeline**, a whole selected group and one selected seat no longer look alike.
* Look names such as **Golden Hour** no longer shrink to fit their chip. The Inspector starts wider, and **Library** thumbnails start one size smaller.

On the Mac App Store, 1.3.0 replaces 1.2.10 and includes all of its fixes below.

## Version 1.2.10

* Opening or saving a show, adding a folder, or exporting no longer freezes the window for a few seconds.
* Fixed a crash when dragging a slider.
* The MCP server starts when you turn it on in Settings.

On the Mac App Store, 1.2.10 replaces 1.2.9 and includes all of its fixes below.

## Version 1.2.9

* The preview no longer grows to many gigabytes of memory on long shows. It stays within a limit.
* Importing a folder of music no longer loads every song into memory. Only the songs your show uses are kept.
* Switching between light and dark mode no longer hangs the app.
* A small photo no longer keeps the app busy forever.
* Fixed a crash at launch on macOS 14.
* Long story short no longer freezes on Macs with few processor cores.

## Version 1.2.8

* Save in the Mac App Store version writes the file you picked, including a show on another disk.
* The Save panel keeps the name you type.
* Show recovery: MemoryString keeps unsaved shows and can bring them back. On launch it can ask **Recover your unsaved show?**. Use **File → Recover Unsaved Show** to open a kept show later.
* Look chips apply faster.
* Refract Bubbles fade before the next slide, including filmstrip and accordion.
* Refract Bubbles no longer repeat the same pattern across slides, show the previous photo, freeze while you scrub, or turn black on the Dark stage.
* Bright skin no longer turns into flat white patches inside bubbles.
* Lens Effect **None** on a slide turns bubbles off there.
* Every lens effect fades out before the next slide.
* Playback keeps getting ready when your Mac is low on memory.
* The preview no longer freezes while it loads video frames or HEIC photos.
* A video clip stays steady while it is still loading, instead of jumping around.
* Fixed crashes and freezes: dragging a slider, scrubbing music, the export chime, a cold photo border in the Library, cache cleanup on big libraries, and Relink.
* Undo after a delete is faster and restores everything exactly. Music undo works again.
* Captions, Undo, and Auto Caption no longer stall on big shows.
* Filmstrip starts vertical on TikTok, Instagram, and Pinterest, and horizontal on YouTube, Classic, Photo, and Cinema.
* Importing several Photos albums at once asks **Keep Best** once. **Keep Best** no longer hangs on a big import.
* Opening Import from Photos keeps the window responsive.
* Double-click edits a new show's opening title the first time.
* A numbers-only date caption stays on the photo.
* Accordion photos stay on screen while you scrub.
* **Fit Show to Music** leaves **Music Follows Show** on. The fitted song stays.
* The first show points at the soundtrack lane.
* The timeline stays live on a big show.
* Long shows no longer stall while photo series are worked out.
* The ribbon background stays a steady gray while the photos slide. It does not flash when the backdrop photo changes.
* Blurred backdrops fill in while you scrub, without a click.
* A calm show fades in at the open and out at the end.
* Scatter cards keep their size and stay on the stage.
* The loading pill no longer sticks at 99% after you add photos to a show.

## Version 1.2.7

* The automatic backdrop crop no longer chops a head off the stage or drops a forehead past the top.
* Golden Hour sun stays off faces, titles, and the end card. It does not pop across the frame or stack a second sun on the fade. The exit card stays warm, matching the slides, in preview and in the exported movie.
* Filmstrip windows stay filled when the preview is still cold, and under Golden Hour.
* Editing the opening title keeps the photo on screen. The old title words do not linger as a ghost.
* A playlist song does not start on the end card. One that would only play there is left off.
* Soft heroes after a fast scrub sharpen when you stop, instead of staying blurry until you click.
* Soft-stack and other wash seams keep coverage through the crossfade (no cream flash between slides).
* Large imports stay responsive  -  identity work stays off the main thread so drops do not beach-ball.
* Large projects: the Library and timeline no longer feel heavy on shows with many clips.
* Crash upload stays silent; no false “app hung” sheet while a report sends.
* **Help → Send Feedback…** / **Report a Problem…** open Apple Mail drafts (with a crash zip for Report a Problem).


## Version 1.2.6

* Closing MCP Settings with **Close** or Escape no longer quits unexpectedly.
* On an empty project, Escape closes the **Add photos & videos** menu while the movie is playing too.

## Version 1.2.5

* **Long story short** keeps the same longest length after **Fit Show to Music**, unless you moved the Energy slider yourself.
* Changing Look updates the card border while you scrub. The old frame does not stay on the photo.
* On an empty project, Escape closes the **Add photos & videos** menu.

## Version 1.2.4

Since the **1.2.2** App Store build (no separate 1.2.3 release).

* Import from Photos: album and people cover thumbnails no longer stall on first load in large Photos libraries.
* Importing several hundred assets at once no longer spikes memory use.
* Clicking the spot Auto already chose for focus keeps the same background blur, and no longer makes the background jump.
* Adding media waits until an import, **Long story short**, or opening a show has finished, so nothing gets lost.
* Checking a lens box when none were checked keeps that effect on the slide. **How often** stays off until **Randomize Selected** or **Refract Bubbles** is on.
* On a light opening card, **Anamorphic Streaks** draws a colored line behind the title words.
* Someone lying down is left as shot. Auto-straighten no longer stands them up and tips the room.
* After you rotate a photo, the blurred backdrop turns the same way as the card.
* After **Long story short** finishes, its progress message clears from the preview and the status bar.
* While Export or Warm Now has edits paused, clicking the preview no longer moves the focus spot.
* Paste no longer leaves the loading screen stuck. Dragging from Photos.app no longer stops partway.
* Adding photos to a show that already has photos no longer covers the whole preview while they load.
* Skipping a duplicate import no longer leaves an extra step in Undo.
* Film grain and Flare stay on the photo while you scrub.
* The speech permission prompt waits until the show is on screen.
* Transition names always show under Library thumbnails.
* Long shows load music faster. Export waits until songs are ready.

## Version 1.2.2

* A big **Long story short** import no longer gets stuck partway through.

## Version 1.2.0

* Moving a lot of photos between Takes and Outtakes no longer freezes the app on the drop.
* A portrait backdrop keeps its crop when the photo size changes.

## Version 1.1.3

Since the **1.1.2** App Store build.

* Film scratches no longer crash an export.
* Photo stacks land once, without a second bounce.
* A gentle turn on a photo no longer rocks back and forth.
* Scrub still follows after an edit. The slide you stop on appears first. A slide with no backdrop fills in while you drag.
* The timeline keeps responding after you change a group's transition.
* A new show gets its music.
* Importing the same photos again does not double the count.
* Play fades the last group's backdrop into the end card.

## Version 1.1: Long story short

* Set Duration on a group is no longer capped by a video seat inside it.
* Ungrouped photos play their own length instead of keeping the old group length.
* Video lengths no longer change on their own after reopen.
* Reset Video Duration restores the full clip in one press.
* Captions no longer jump when a filmstrip enters.
* Delete is faster and keeps the playhead and timeline zoom where they were.
* Undoing a delete no longer shows an import progress message.
* Intro keeps its length when you drag the next slide's start.
* Dropping a song always lands it on the Audioline.
* Library video thumbnails no longer stay grey after reopen.
* By Month Photos imports bring in every photo in the month.
* Captions no longer show internal Photos library codes.
* Keyboard shortcuts keep working after an Open or Save dialog.
* Spiral-in and Reveal from depth play at every Energy.
* Right-click on a slide no longer scrolls the timeline.
* Essential can play the show while an export runs.
* Sideways photos are upright when the show lands. Opening a show no longer changes its length a moment later.

## Version 1.0: Photos Import

* Auto and Reset Center of Interest no longer crash on open.
* A crash that could happen when opening the app is fixed.
* Album and people covers in Import from Photos no longer freeze the sheet.
* A crash after Photos access is granted is fixed.
* Date filter no longer jumps.
* Large imports use much less memory.
* Rotating a clip on the Timeline is faster, and Set Duration on a video no longer looks stuck.
* Joining photos into a group or pulling one out no longer hangs.
* Outtakes no longer crash, and clicking a Take jumps to it.
* The Library divider no longer overlaps the Library or Style panes.
* Importing a folder with only videos no longer hangs.
* Opening an existing project skips the first-run welcome.
* Rotate and flip now apply to the clip under the pointer.
* Groups on the Timeline resize correctly.
* Auto Trim and Reset are available on the first right-click.
* Lens Effect checkmarks show correctly.
* Smoother window resizing.
* The empty-stage button stays hidden while the first-run welcome is showing.
