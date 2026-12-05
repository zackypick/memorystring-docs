---
description: "The MemoryString Timeline: reorder and trim slides, zoom, Go to Start, groups on the strip, the end card, and the Audioline."
---

# Timeline

The strip under the preview shows time, slides, and music. Use it to reorder, trim, and scrub.

![Photo lane: stack and filmstrip group cells with duration chips](../.gitbook/assets/timeline-full.png)

![Timeline header: clip name and zoom](../.gitbook/assets/timeline-chrome.png)

![Timeline: typing a slide caption](../.gitbook/assets/caption-edit.png)

## Layout

1. **Time ruler**: click or drag to seek
2. **Photo lane**: slides, the opening card, and group cells. Hover a cell to preview that moment; move off the strip and the moment you left stays on the preview. Hover is ignored while playing
3. **Audioline**: soundtrack clips

The header shows **Timeline**, then **|◀** (**Go to Start**). Click it and the playhead jumps to **0:00**. If the filmstrip is zoomed or scrolled, it scrolls back to the start. The same key is **⌥⌘←**. The button is dimmed only when the timeline is empty, and it highlights when you hover it.

![Timeline header: Go to Start beside Timeline](../.gitbook/assets/timeline-rewind-button.png)

The header also shows the selected clip **name**, and zoom. **1.0×** fits the whole project. Empty strip: **Nothing on the timeline yet**.

### Timeline height

Drag the **thin seam** between the preview and **Timeline** **up** to grow the photo lane, **down** to shrink. Height is remembered. **⌘+** / **⌘-** scale strip height with UI text size.

![Drag the seam to grow the filmstrip; zoom slider scales the strip live](../.gitbook/assets/timeline-expand-zoom.gif)

### Zoom and gestures

- **Zoom slider**: live zoom; all the way left for full overview
- **Pinch** on trackpad
- **Scroll wheel** over **Timeline**: up zooms in, down out
- **⌥⌘+** / **⌥⌘-**
- **Two-finger pan** or horizontal scroll
- **Middle-mouse drag** to pan

**⌘+** / **⌘-** / **⌘0** change UI text size for **Library** cards and strip height, not zoom.

Long projects scroll instead of squeezing cells. During playback the strip follows the playhead.

Dragging the playhead shows a blue time chip. **←** / **→** nudge (~0.1s); **⇧** for larger steps. **|◀** beside **Timeline**, or **⌥⌘←**, jumps to the start. After you edit, scrub still follows. The slide you stop on comes up first. A slide with no backdrop fills in while you drag.

## Reorder and trim

Drag clips on the photo lane. A space opens where the clip will land, as wide as the clip you carry. From **Library**: space = insert/move; drop on slide or group seat = **Replace**; the opening-card tile sets its background. Music reorders on the **Audioline**.

You can also drag between the **Timeline** and the two halves of the **Library**. Drag a photo from **Takes** or **Outtakes** onto the strip to move it there; an outtake dropped on the strip goes back into the show. Drag a slide from the strip down into **Outtakes** to take it out of the show; a space opens in **Outtakes** and a small label says **Drop to move to Outtakes**. A whole group moves as one block. A group that is already full refuses with a little shake. Each drag is one **⌘Z**, and a notice with **Undo** appears in the middle of the preview. See [Undo notice](library.md#undo-notice).

To move a slide without the mouse, use **Move Earlier** (**⌃⌘←**) and **Move Later** (**⌃⌘→**). The playhead is a champagne line with a white centre, so it never looks like the blue outline of a selected slide.

<!-- SCREENSHOT NEEDED: A slide being dragged from the Timeline down into the Outtakes pane, with the new space open in Outtakes and the "Drop to move to Outtakes" label. Use the our-memories demo show. A short looping GIF would show it best. -->

<!-- SCREENSHOT NEEDED: The Timeline with the tighter 2 pt spacing, one selected slide (blue outline inside the tile) and the champagne playhead. Replaces .gitbook/assets/timeline-full.png. -->

First click on a group selects the whole window. Second click on a thumb selects one seat. The two look different: the whole group gets a ring around the cell, and a single seat is highlighted on its own. See [Organizing](organizing.md#in-group-photos-and-videos).

Select a clip and drag **edge grips**:

- **Videos**: trim with frame feedback; **2 second** minimum. **Reset Video Duration** restores full file
- **Music**: edge drag auditions that point. **Set Start Here** / **Set End Here** at playhead. See [Music → Audition the Audioline](music.md#audition-the-audioline). **Reset Length** restores auto-skipped edges or full file
- **Stills**: edge drag changes hold time

Right-click a photo or video on the photo lane:

- **Slide Transition**: pick a cut or **Random** (groups: **Group Transition** / **Ungroup**)
- **Lens Effect**: Studio only
- **Rotate & Flip**
- **Set Duration…** (**⌘D**). Videos: **Timing** submenu with duration and **Set Start Here** / **Set End Here**
- **Set Caption** (**⇧⌘C**)
- **Clear Caption**
- **Move to Outtakes**
- **Remove from Project** (**⌘⌫**)

On a **grouped seat**, the top of the menu applies to **that photo**, plus **Auto Trim videos in this group** and **Reset Video Durations in this group**. Header shows **Photo 2 of 5 · Ribbon**. Below: **Group Transition**, **Entire group ▸** (rotate, lens, **Set Duration…**, **Move N photos to Outtakes**, **Remove N**), and **Ungroup**.

![Timeline grouped-seat menu: Photo 2 of 5 · Ribbon](../.gitbook/assets/timeline-grouped-seat-menu.png)

**Set Duration…** on a group opens **Group Length**. It sets the whole group, the same as dragging the group's edge. A video seat inside does not cap it. Typing a length in the Inspector does the same.

![Group Length: the whole group, same as dragging its edge](../.gitbook/assets/group-length.png)

Videos also: **Mute Video Sound** / **Unmute Video Sound**, **Auto Trim**, **Reset Video Duration**

![Timeline video menu: Auto Trim, Mute Video Sound, Timing](../.gitbook/assets/timeline-video-context-menu.png)

**Auto Trim**: about four seconds from the middle, with a small nudge toward a face. Not on import. Undo **⌘Z**. See [Auto detection](auto-detection.md#auto-trim).

Right-click video or music for **Set Start Here** / **Set End Here** and reset duration/length.

Inspector clip footer has the same trims for selected video or soundtrack.

![Slide Length for the selected slide](../.gitbook/assets/set-duration.png)

**Auto Caption** is not on this menu. Use **Library** captions bubble, **Edit**, Style → Captions, or **Generate**.

Right-click selects the clip under the pointer and seeks the playhead there. **Esc** deselects clips and music tracks.

Opening-card cell: **Set Intro Title**, **Set Background Image**, **Disable Intro Slide**, (Studio) **Lens Effect**, **Rotate & Flip** with background, **Reset Center of Interest** with background.

## Motion → Timeline (Studio)

Inspector → **Motion** → **Timeline**:

- **Sort by Date Taken**
- **Shuffle Slides**
- **Shuffle Transitions**
- **Reset Slide Durations**

Also on the **Library** Show menu. The opening card stays first. **⌘Z** undoes.

![Motion → Timeline: Sort by Date Taken, Shuffle Slides, Shuffle Transitions, Reset Slide Durations](../.gitbook/assets/inspector-motion-timeline.png)

## End card

Every show ends with a **Created with MemoryString** credit. On the photo lane this is a trailing **end** cell. You can select it but not trim or reorder it like media. Optional **closing words** (the box starts with **The End**) sit on that same card. See [Titles and captions](intro-captions.md#closing-words). Double-click the card to edit.

## Groups on the strip

Multi-photo windows collapse to one cell (stack, carousel, ribbon, pair, filmstrip, scatter). The cell may show multiple thumbs and video mute badges. See [Multi-photo groups](motion/groups.md#timeline-library).
