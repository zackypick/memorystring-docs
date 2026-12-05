---
description: "The eight MemoryString Looks, Energy, Photo Size, and Dark or Light stage. One chip styles the whole movie."
---

# Looks

A **Look** sets the whole movie style from one chip in Inspector → **Style**: grade, border, stage, backdrop, lens effects, Photo Size, transitions, music mood, and which multi-photo groups run.

![Style tab: Look chips, Energy, Photo Size, and Stage](../.gitbook/assets/inspector-style.png)

<!-- SCREENSHOT NEEDED: Inspector → Style with the eight Look chips, where the old Polaroid chip now reads "Instant", at the new wider default Inspector width. Our-memories demo show on the preview. Replaces .gitbook/assets/inspector-looks.png and .gitbook/assets/inspector-style.png, which still show "Polaroid". -->

![Eight Look chips](../.gitbook/assets/inspector-looks.png)

![Energy, Photo Size, and Stage Intensity](../.gitbook/assets/inspector-masters.png)

**⌘Z** undoes Style changes. **Reset Style to Defaults** restores this tab (caption style, not caption text). With captions present, choose **Reset Styles Only** or **Reset Styles and Clear [N] Captions…**.

## The eight chips

Click a chip. The card border changes with the Look, including while you scrub. MemoryString deals a short list of transitions for that Look, more kinds as the show gets longer, and applies group settings for that Look. A group kind you turned off, such as **Perspective Pair**, stays off. Check it again under **Motion → Transitions** to bring it back.

**Click the same Look again** for a new random deal: lens effects (every Look except **Clean**), transitions, and Music Follows Show tracks if the playlist is still auto-seeded. A **Lens Effect** pinned on a slide stays.

Editing **Customize**, **Stage**, **Photo Size**, or **Motion** switches the chip to **Custom**.

Energy, export format, opening on/off, opening text, chosen opening background, closing words, and per-photo overrides are not reset. A Look **does** change opening-card styling.

Looks do not turn on **Atmosphere** or **Decals** by themselves.

A Look with many lens boxes still plays **at most one** lens effect per photo. See [Customize](customize.md#lens-effects).

### Clean

Minimal style. White mat, soft shadow, **Large** Photo Size, grayscale backdrop, **Light** stage, soft transitions (Ken Burns, depth dissolve, reveal from depth). Stacks + carousel at defaults; **Perspective Pair** every 6. A new show starts here.

![Clean Look example frame](../.gitbook/assets/look-clean.jpg)

### Instant

Instant-print feel. White mat with thick bottom margin, curl, gentle wind, playful transitions (card flip, slide, sparks, contact sheet). Dense stacks; carousel; **Perspective Pair** every 8.

![Instant Look example frame](../.gitbook/assets/look-polaroid.jpg)

### Vintage

Aged album. Black mat, torn edge, warm leak, grayscale backdrop, grain and scratches, soft transitions (layers, same-photo fan, card flip). Sparse stacks and ribbon; Filmstrip on.

![Vintage Look example frame](../.gitbook/assets/look-vintage.jpg)

### Cinematic

Wide cinematic grade. Thin black frame, strong shadow, fine grain, grayscale backdrop, **Dark** stage, dramatic transitions (spiral-in, punch-in, accordion), **Large** Photo Size. Carousel and ribbon; Filmstrip and **Scatter & Settle** on some cadences.

![Cinematic Look example frame](../.gitbook/assets/look-cinematic.jpg)

### Noir

Moody black-and-white. Soft mono grade, black frame, vignette, soft transitions; no spark trails. **Perspective Pair** every 7. Mats stay white or black paper.

![Noir Look example frame](../.gitbook/assets/look-noir.jpg)

### B&W

Soft documentary grayscale. White mat, rounded corners, soft transitions; no spark trails. **Perspective Pair** every 8. Gentler than **Noir**.

![B&W Look example frame](../.gitbook/assets/look-bw.jpg)

### Golden Hour

Warm late-day color. White mat, warm leak, stage sun wash, soft transitions. **Perspective Pair** every 8. The sun stays off faces, titles, and the end card. The exit card stays the same warm color as the slides. Preview and export match.

![Golden Hour Look example frame](../.gitbook/assets/look-golden-hour.jpg)

### Crisp

Cool editorial look. Thin white frame, strong shadow, grayscale backdrop, dramatic transitions (punch-in, flying card, spiral-in). **Perspective Pair** and Filmstrip every 8.

![Crisp Look example frame](../.gitbook/assets/look-crisp.jpg)

## Energy

Slider from **Calm** to **Intense**. Labels: **Calm · Steady · Lively · Energetic · Intense**.

Photo still duration scales with Energy, about **7.6s** at Calm, **4.0s** at default, **2.0s** at Intense. The **opening card** uses separate timing: about **7s / 6s / 4s**. Energy does not clear hand-picked Motion checkboxes.

**Fit Show to Music** on the Audio tab moves this same Energy slider so the song covers the whole film, including the end card. See [Music → Length](../music.md#length).

**Spiral-in** and **Reveal from depth** play at every Energy. Their slides run a little longer so the slow wind-in still lands.

## Photo Size

How large the hero photo sits on stage. Inspector → **Style**, under Energy. Labels: **Smallest · Small · Medium · Large · Largest**. Default for every Look: **Large**.

Sets size for single slides. Groups may fit slightly smaller to stay on stage. [Social Safe](../export.md#social-safe) clamps Photo Size to about **85–98%** on tall exports.

## Stage

**Dark** (black) or **Light** (cream gallery). Inspector → **Style**, under Photo Size. A new show is **Clean** on **Light**. **Cinematic** is the Look that starts on **Dark**. **Instant** and **Golden Hour** keep a colored backdrop. The other Looks use grayscale. Changing Stage marks Style as **Custom**.

**Studio:** **Stage Intensity** under Dark / Light controls how strong the stage background reads. Photos in front are not dimmed. Preview and export match.

A new show starts at **50%** on **Dark** and **80%** on **Light**. If you already moved the slider, that show keeps your setting.

![Stage: Dark or Light, and Stage Intensity](../.gitbook/assets/inspector-stage.png)

**Dark**

![Dark stage](../.gitbook/assets/stage-dark.jpg)

**Light**

![Light stage](../.gitbook/assets/stage-light.jpg)

## Captions on this tab

Bulk **Auto Caption** / **Clear**, and (**Studio**) **Type & Placement** (every installed font, each name in its own type). See [Titles and captions](../intro-captions.md#set-a-caption-in-the-inspector).
