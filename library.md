---
description: "Import photos and videos into MemoryString from folders or Photos, sort them, Peek at Outtakes, and use the Library Show menu."
---

# Library

Photos and videos for your movie appear in the **Library** on the left. Music is in Inspector → **Audio**, not here.

![Library with photos, transition names, mute badges](../.gitbook/assets/library-photos.png)

When the **Library** has items, the header has **calendar** (sort / shuffle), **captions** bubble, the stacked-slides **Show** menu, and **+**. When empty, only **Show** and **+** appear.

Cards sit close together, with one thin 2 pt gap between them. A selected card is outlined in blue inside its own edge, so the outline never covers its neighbours. A multi-photo group keeps a thin rim around its photos.

<!-- SCREENSHOT NEEDED: The Library grid with the new tighter 2 pt spacing: a few cards selected (blue outline drawn inside the tile) and one multi-photo group with its rim. Use the our-memories demo. Replaces .gitbook/assets/library-photos.png, which shows the old wider gaps. -->

Drag the right **divider** to resize. It snaps to whole columns. **View → Toggle Sidebar** (**⌃⌘S**) hides the sidebar. **⌘+** / **⌘-** / **⌘0** change UI text size for **Library** cards (same as **Timeline** strip height).

## Import

Use menus, drag-and-drop, paste, or **Import from Photos…**.

Folder and Finder imports stay **linked** to originals. If you move or delete an original, the clip breaks until you relink.

### Relink missing photos and videos

A clip whose original is gone shows a warning triangle. When you open a show with missing files, a card at the top of the preview says **N items are missing** with a **Relink…** button. The show stays usable behind it.

- Click the triangle on a clip, or **Relink…** on the card, or choose **File → Relink Missing Media…**
- Pick the file, or the folder the files moved to. A folder fixes every missing clip in it by file name. Picking one file also fixes its neighbours from the same folder.
- The preview and **Timeline** update right away, and MemoryString remembers the access, so the clip still works after you quit and reopen.

Export checks for missing files before it starts and tells you which ones to relink, instead of rendering blank slides.

<!-- SCREENSHOT NEEDED: The "N items are missing · Relink…" card at the top of the preview. Import assets/demo/our-memories from a copy of the folder, save the show, close it, rename or move one or two photos in that copy, then reopen the show. -->

**Photos.app** media is **copied** into MemoryString's own storage on your Mac, because Photos does not let apps link to its files. Pasted images with no file are copied the same way.

- Toolbar or **Library** **+** → **Photos & Videos…**, or **File → Import Media…**
- **File → Import from Photos…**: see [Import from Photos](#import-from-photos)
- Drop folders, photos, or videos on the window
- **Edit → Paste** (**⌘V**): files, folders, images from other apps, or screenshots. A `.memorystring` file **opens** when pasted.
- Drop media on the empty preview to start.

Adding media (including drops and paste) waits while an import, **Long Story Short**, or opening a saved show is in progress.

**Photos:** `.jpg` / `.jpeg` / `.jfif`, `.png`, `.heic` / `.heif`, `.tif` / `.tiff`, `.webp`, `.bmp`, `.gif`  
**Videos:** `.mp4`, `.mov`, `.m4v`, `.avi`, `.mkv`, `.mpg` / `.mpeg`, `.m2v`

Unsupported types are skipped. **⌘C** copies selected items as files. In a caption or title field, **⌘V** / **⌘C** are plain text.

Videos show a play badge and duration. Multi-select shows a count.

**Essential:** after import, if the **Library** was empty or already **Oldest First**, new stills auto-sort **Oldest First (Story Order)**. **Studio** does not. **⌘Z** undoes.

{% hint style="info" %}
**Keep Best Shots** may ask after import when photos of the same moment appear, or when some photos are blurry or unusable (screenshots, receipts, nearly black frames). A different pose is not flagged. **Keep Best** (default) or **Keep All**. Extras go to **Outtakes**. Undo **⌘Z**. Videos are not Keep Best targets. Prompt waits until import loader clears. Videos are not auto-trimmed on import. Use **Auto Trim** from a clip menu or the **Library** Show menu. Sideways and upside-down photos and videos are turned upright during import, before they land. See [Auto detection](auto-detection.md#keep-best-shots) and [Orientation](auto-detection.md#orientation).
{% endhint %}

![Keep Best import prompt: Keep All or Keep Best](../.gitbook/assets/keep-best-import-prompt.png)

{% hint style="info" %}
An import that would put more than **150** photos and videos on the show asks first: **Long story short**, **Import all**, or **Cancel**. See [Long Story Short](long-story-short.md#large-imports).
{% endhint %}

## Import from Photos

**File → Import from Photos…** (also toolbar **+**, empty-stage Add, **Library** **+**).

![Toolbar + menu includes Import from Photos…](../.gitbook/assets/toolbar-plus-menu.png)

![File menu: Import from Photos…](../.gitbook/assets/file-menu-import-photos.png)

![Import from Photos: Recent, Albums, People, By Month, Trips & Events, Media Type](../.gitbook/assets/photos-import-hub.png)

Categories:

- **Recent**: Last 7 Days / Last 30 Days / Last Year
- **Albums**
- **People**: A–Z. If empty, **Choose Photos Library…** once
- **By Month**
- **Trips & Events**
- **Media Type**: Videos, Panoramas, Screenshots, Live Photos, Bursts

![Recent: Last 30 Days, Select All / Deselect, ready to import](../.gitbook/assets/photos-import-recent.png)

![Albums: pick one or more, then Import](../.gitbook/assets/photos-import-albums.png)

![People: named faces, A–Z](../.gitbook/assets/photos-import-people.png)

![Date filter open: From / To, Apply, Clear](../.gitbook/assets/photos-import-dates.png)

![By Month: years and months](../.gitbook/assets/photos-import-by-month.png)

![Trips & Events: Photos events, or empty if none](../.gitbook/assets/photos-import-trips.png)

![Media Type: Videos, Panoramas, Screenshots, Live Photos, Bursts](../.gitbook/assets/photos-import-media-type.png)

**Select All** / **Deselect** on Recent. **From** / **To** date filter on most lists. Footer **Import** / **Cancel**.

First time, macOS asks for Photos access. Allow both prompts.

![Photo Library: Allow Access to All Photos](../.gitbook/assets/photos-permission-library.png)

![Photos automation: Allow so album counts and covers can load](../.gitbook/assets/photos-permission-automation.png)

If **Allow “MemoryString” to find devices on local networks?** appears, **Allow** is fine. MemoryString does not browse your local network.

![Local Network: Allow if it appears](../.gitbook/assets/photos-permission-local-network.png)

If Photos access is missing, the sheet says **Access Your Photos** or **Photos Access Required**. **Allow Access** asks again, or opens System Settings → Privacy & Security → Photos when macOS already has an answer. There is no second settings button.

Photos imports are **copied**. Finder folder drops stay linked. A Photos import moves through **Importing M of N** several photos at a time.

Same rules on every path: **+**, Finder drop, Photos.app drag (often one file at a time), paste. **Keep Best** counts the **whole drop**.

## Cover and show name

First import into a new show (opening title **Memories**) can set project name and cover poster. Rules: [Titles and captions → Show cover and project name](intro-captions.md#show-cover-and-project-name).

- **Photos albums:** Apple key photo may become cover unless it is already first or second on the show.
- **Name:** single album, person, or trip import; or folder name from **Add Folder** / Finder folder drop. Title Case applied. Generic names skipped.
- Manual **Choose from Library**, **Choose File…**, a drop on the opening card, or **Remove** stops automatic cover forever.

## Outtakes

**Takes** (the show) and **Outtakes** split the left column. Drag the seam to resize **Outtakes**.

![Outtakes bin with three photos](../.gitbook/assets/library-outtakes.png)

<!-- SCREENSHOT NEEDED: The Takes and Outtakes panes with their new matching headers (title and count on the left, icons on the right) and the new Outtakes sort menu open, showing Oldest First (Story Order), Newest First and Import Order with a tick. Use the our-memories demo with a few photos in Outtakes. Replaces .gitbook/assets/library-outtakes.png. -->

Both panes have the same header: the name and a count on the left (for example **Outtakes 12**), icons on the right. **Outtakes** holds shots in the project but not on the show, from **Keep Best**, [Long Story Short](long-story-short.md), or **Move to Outtakes**. On a group, **Move to Outtakes** moves one seat; **Entire group ▸** moves all. Empty: **Nothing discarded.**

Click selects; preview stays on the current slide. Drag up to return to the show, or drag straight onto the **Timeline** to put it at a spot in the show. A slide dragged from the **Timeline** down into **Outtakes** leaves the show the same way. As you drag, a space opens in the pane where the photo will land, and a small label says what will happen, for example **Drop to move to Outtakes** or **Drop to add to your show** (with a number when you drag several). Let go and the photo flies into its place. Groups move as one block. Each move is one **⌘Z**, and a notice appears with **Undo** (see [Undo notice](#undo-notice)). That photo’s focus is found on the way back, so a face does not stay in the middle of the frame. A large drop does not freeze the window. Drop on the opening card sets its background. Right-click **Peek**, **Move to Takes**, or **Remove from Project**. Calendar sort sorts **Outtakes** too. **Shuffle** is show-only.

**Sort Outtakes:** the **Outtakes** header has its own sort menu with **Oldest First (Story Order)**, **Newest First** and **Import Order**. It only changes how the bin is laid out. It never changes your show. The choice is saved with the project. When the bin is sorted by date, a photo you drop in lands at its date place. Without a choice, **Outtakes** keeps its usual order.

**Peek** inspects a parked shot over the preview without putting it in the show or moving the playhead. Double-click an Outtake, or right-click → **Peek**. Click other Outtakes to switch. Leave with **Close** (bottom-right), **Esc**, **Play**, or a Take click. Space on a peeked video plays that clip only.

![Outtake menu: Peek, Move to Takes, Remove from Project](../.gitbook/assets/library-outtakes-menu.png)

## Undo notice

When you move photos between **Takes** and **Outtakes**, a small notice appears in the middle of the preview, for example **Moved to Outtakes** or **Moved 4 photos to Outtakes**, with an **Undo** button. A thin line along its edge counts down about 4½ seconds, then the notice fades away. Hover over it and the countdown waits. **Undo** puts back exactly what that move changed, the same as **⌘Z**.

The same notice shows after **Remove from Project**, sorting and shuffling, **Auto Caption**, **Reset Style to Defaults** and **Keep Best Shots** from the **Library** Show menu.

<!-- SCREENSHOT NEEDED: The Undo notice centred on the preview after dragging two photos into Outtakes: dark oak card, "Moved 2 photos to Outtakes", the Undo button and the countdown line along the edge. Use the our-memories demo. -->

## Sort (calendar)

![Library calendar: Oldest First, Newest First, Import Order, Shuffle](../.gitbook/assets/library-menu-sort.png)

- **Oldest First (Story Order)**
- **Newest First**
- **Import Order**
- **Shuffle**

**Edit → Sort by Date Taken** and **Motion → Timeline → Sort by Date Taken** offer three date/import choices (no Shuffle). **Studio** **Motion → Timeline** has **Shuffle Slides**.

Capture date from EXIF; file date if missing. Undated at end. Opening card stays first. **⌘Z** undoes.

## Captions (bubble)

![Library captions: Auto Caption untitled, Auto Caption All, Clear All](../.gitbook/assets/library-menu-captions.png)

- **Auto Caption N Untitled Slide(s)**
- **Auto Caption All Slides…**
- **Clear All Captions…**

See [Titles and captions](intro-captions.md#auto-caption).

## Show menu

The stacked-slides icon (not ⋯) opens **Show**.

![Library Show menu: Long Story Short, Keep Best Shots, Videos, Audio](../.gitbook/assets/library-options-menu.png)

- **Show**: **Long Story Short…**, **Keep Best Shots…**, **Shuffle Transitions**, **Reset Slide Durations**
- **Videos**: **Auto Trim Videos…**, **Reset Video Durations**, **Mute Noisy Videos**, **Mute All Videos**, **Unmute All Videos**
- **Audio**: **Fit Show to Music**, **Extend to Fill**. See [Music](music.md#length)

**Import from Photos…** is on toolbar **+** and **File**, not this menu.

## Reorder and replace

Drag thumbs. A space opens in the grid where the photo will land. Drop on a group’s **first seat** to **join**. On **Timeline**: a space opens between slides = insert; slide or group seat = **Replace**; opening card = background.

To move without the mouse, use **Move Earlier** (**⌃⌘←**) and **Move Later** (**⌃⌘→**). VoiceOver offers **Move to Outtakes**, **Move to Takes**, **Move Earlier** and **Move Later** on each card.

Whole groups move together until you select one seat. See [Organizing](organizing.md#drag-to-reorder).

## Right-click a slide

On a photo or video (not empty space):

- **Slide Transition** or **Random**
- **Group Transition**: two or more singles, or change group type
- **Lens Effect**: Studio only
- Videos: **Auto Trim**, **Reset Video Duration**, **Mute Video Sound**
- **Set Duration…** (**⌘D**)

![Slide Length for the selected slide](../.gitbook/assets/set-duration.png)

- **Rotate & Flip**
- **Set Caption** (**⇧⌘C**), **Clear Caption**
- **Move to Outtakes** / **Move to Takes**
- **Remove from Project** (**⌘⌫**)

Grouped seat: the header shows **Photo 2 of 5 · Ribbon**. The top of the menu is for **that photo**, plus **Auto Trim videos in this group** and **Reset Video Durations in this group**. Below it: **Group Transition**, **Entire group ▸** for all seats, and **Ungroup**.

![Grouped seat menu: Photo 2 of 5 · Ribbon, Group Transition, Entire group, Ungroup](../.gitbook/assets/library-context-ungroup.png)

On a group, **Set Duration…** sets the length of the **whole group**, the same as dragging its edge on the **Timeline**. It works from any seat, and from the Inspector length field.

![Entire group ▸: Rotate & Flip, Lens Effect, Set Duration…, Move 5 photos to Outtakes, Remove 5 photos](../.gitbook/assets/library-entire-group-menu.png)

Opening card: **Set Intro Title**, **Set Background Image**, **Disable Intro Slide**, (Studio) **Lens Effect**, [Reset Center of Interest](preview.md#center-of-interest).

Right-click **empty** **Library**: same sort / shuffle / captions / **Shuffle Transitions** as header menus.

## Select

Click selects and seeks. Right-click opens menu and stages clip on preview. **⌘**-click toggles; **⇧**-click range. **Esc** deselects. **Library** and **Timeline** selection stay in sync.

### Videos

On import: speech stays; silence, wind, hiss, or quiet room noise may mute. Talking, music, and sharp hits stay. On-device. If you choose **Use Loudness Only**, muting uses loudness alone. Opening a show re-checks clips you have not already unmuted. [Auto detection](auto-detection.md#video-sound-auto-mute).

**Mute Video Sound** / **Unmute Video Sound**: right-click, badge, or Inspector.

**Library** Show menu **Videos**: **Mute Noisy Videos** (show stays clickable), **Mute All Videos**, **Unmute All Videos**. Mute all and unmute all stick when you reopen. **Mute Noisy Videos** decides again from the file.

**Auto Trim**: right-click or the **Library** Show menu. Not on import. Keeps about 4 seconds from the middle, with a small nudge toward a face. Hand trims have a **2 second** minimum. **Reset Video Duration** restores the full clip.

## Multi-photo badges

Badges like **carousel 2/5**, **stack 1/5**. Group select shows one outline. Click member to seek that seat. **Timeline**: click cell for whole group; click again for one seat. See [Multi-photo groups](motion/groups.md#timeline-library).

**File → Delete Project…** trashes the `.memorystring` and app-owned copies. Linked originals on disk are not deleted.
