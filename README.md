# RetroArch Screen Lab

An interactive page that shows how consoles, computers and arcade games emulated with [RetroArch](https://www.retroarch.com/) fill the screen of a handheld. It uses the same scaling math as RetroArch, so you can see the exact image size, borders and lost pixels before touching a device.

**Live page: <https://gallifabio.github.io/retroarch-screen-lab/>**

Everything is in one file, `index.html`. There is nothing to install and no server.

**Contents**

- [Quick start](#quick-start)
- [What you can control](#what-you-can-control)
- [What each section shows](#what-each-section-shows)
- [How the calculations work](#how-the-calculations-work)
- [Your own devices](#your-own-devices)
- [Saved data and privacy](#saved-data-and-privacy)
- [Where the information comes from](#where-the-information-comes-from)
- [What was verified, and how](#what-was-verified-and-how)
- [Known limits](#known-limits)
- [Editing the file](#editing-the-file)
- [License](#license)
- [Appendix A: systems and references](#appendix-a-systems-and-references)
- [Appendix B: arcade boards](#appendix-b-arcade-boards)

## Quick start

1. Open the [live page](https://gallifabio.github.io/retroarch-screen-lab/), or `index.html` from this repository, in a recent browser. The page relies on the CSS functions `light-dark()` and `color-mix()`, so old browsers will not render it properly.
2. Pick a device in the header, or type in **Find a device** (name, resolution or year, for example `thor`, `720x720`, `2026`) and press Enter to take the first match.
3. Pick one system (**Single**) or several (**Multiple**).
4. Change the scaling options and read the preview.

## What you can control

### Header

| Control | Effect |
|---|---|
| Find a device | Filters the device list |
| Device | 306 built-in entries, plus the ones you create |
| Custom device | Opens the window where you create, edit or delete your own devices |
| Theme | Auto, light or dark |
| Accent | One color for the whole interface, blue `#0080C0` by default. Tints are lightened or darkened per theme to keep text readable |

### Settings column

On desktop the vertical **Settings** bar collapses the column and enlarges the preview.

| Control | Effect |
|---|---|
| Find the best combination | Turns on *Best fit*, described below. It takes over the scaling and aspect ratio settings. Turning it off brings your own settings back |
| Maximum distortion | The highest change of shape Best fit may use, from 0 to 100% |
| Each screen / Both screens | Only for two-screen devices: separate settings for each screen, or one combination for both |
| Integer Scale | Turns whole-number scaling on or off |
| Underscale / Overscale / Smart | RetroArch's *Integer Scale Scaling* |
| Integer Scale Axis | Y, Y + X, X, and the variants with half steps |
| Crop Overscan | Removes the overscan rows or columns before scaling |
| Cropped pixels | Core defaults, or your own top/right/bottom/left values for every system |
| Force an aspect ratio | RetroArch's 25 aspect ratio entries, including Config, 1:1 PAR, Core provided, Custom and Full |
| Video Rotation | Normal, 90°, 180°, 270° |
| Systems | 110 systems, 34 arcade boards and a search over 4,893 arcade games |
| Colors | Game area and second screen in thumbnails and *Solid color*, unused screen, off-screen and overscan |
| Your devices | Second way to open the *Custom device* window |

### Preview toolbar

- **Video mode**: the resolutions a system can output, each with a short note on how common it is.
- **Screen content**: appears with dual-screen devices or systems. It decides what goes on each panel. With a single-screen system on a dual-screen device, *Game and power-up menu* lights both panels, while *Game on screen 1* and *Game on screen 2* leave the other one off.
- **Gap between screens**: appears when a dual-screen system is stacked or side by side. It leaves 0 to 200 black pixels between the two panels.
- **Fit / 1:1 pixel / Real size**: fit to the page, one device pixel per monitor pixel, or physical size. *Real size* needs calibration with the slider and a ruler.
- **Game scene / Solid color**: an original space shooter scene in pixel art, drawn at native resolution, or a flat color. With *Solid color* you pick the color of each screen, and the choice is saved. The second screen shows the shooter's loadout menu: power-ups with their levels, ship status, weapon details and submenus.
- **Rotate device**: turns the panel by 90°.

## What each section shows

| Section | Content |
|---|---|
| Main preview | Every screen of the device, with off-screen parts hatched outside the frame |
| Explanation | Which multiple was chosen and what is lost on each side |
| Best fit | With the option on: the settings found, the result, and the best alternative that keeps the original shape. On two-screen devices it also says which screen suits the system better |
| Statistics | One row per lit screen: image size, scale, visible diagonal, screen used, unlit pixels, borders. A note below shows how the visible diagonal follows from the density of each panel. When a dual-screen system shares one display, each console panel has its own row. With *Force an aspect ratio* on, or when Best fit changes the shape, a Distortion block is added |
| Systems on *device* | One card per selected system, and a sortable comparison table. On dual-screen devices it covers the main game screen |
| The four options compared | Integer Scale off, Underscale, Overscale and Smart side by side, per screen |
| Cropped pixels | What Crop Overscan removes and what runs off the screen, in original pixels and in screen pixels, per screen |
| Aspect ratio: original vs forced | Current shape against the core's own, and all 25 formats. It covers one screen, named in the text |
| How RetroArch decides | A short summary of the scaling rules, explained in full below |

## How the calculations work

### Terms

- **Native picture**: the image the hardware draws, for example 256×224 on SNES.
- **Core frame**: what the emulator hands to RetroArch. Some cores add borders or overscan. Those larger frames are separate video modes labeled *With borders* or *Core frame*.
- **DAR**: display aspect ratio, the shape of the whole image.
- **PAR**: pixel aspect ratio, the shape of one pixel. DAR = PAR × width / height.
- **ppi**: pixels per inch, the density of a panel. It is the panel's diagonal in pixels divided by its diagonal in inches.

### Order of operations

1. **Crop.** With Crop Overscan on, the overscan values are removed from the core frame.
2. **Aspect ratio.** The target shape comes from the core, or from the forced entry. For systems defined by a PAR, the shape follows the cropped frame. For systems defined by a DAR, it stays fixed.
3. **Viewport.** RetroArch's functions return the position and size of the image. The image can be larger than the panel.
4. **Losses.** Whatever falls outside the panel is converted back to native pixels and added to the cropped rows and columns.

### Integer Scale off

The image is the largest rectangle with the target aspect ratio that fits the panel. This is a port of `video_viewport_get_scaled_aspect()`.

### Integer Scale on

This is a port of `video_viewport_get_scaled_integer()`. Base height is the core height, and base width is `round(height × aspect ratio)`. Non-square pixels are the reason why the horizontal scale is often not whole.

| Mode | Multiple |
|---|---|
| Underscale | `min(floor(W / w), floor(H / h))`: the largest that fits |
| Overscale | `min(ceil(W / w), ceil(H / h))`: the next one up, running off the screen when needed |
| Smart | Goes one step higher vertically only when the rows that stay visible reach a threshold |

Smart thresholds, by content height:

| Content height | Rows that must stay visible |
|---|---|
| 192–240 | 192 |
| 384–480 | 384 |
| 241–288, not rotated by 90° | 270 |
| 481–576, not rotated by 90° | 540 |
| Any other | Height − 6 |

**Axis.** *Y* applies one multiple to both dimensions. The axes with X look for a whole horizontal multiple close to the target shape. The *half steps* variants also allow .5 multiples, under the conditions coded in RetroArch.

**When RetroArch gives up on integer scaling.** The page says so and uses the non-integer result when:

- the frame is larger than the panel even at 1×;
- Smart leaves more than 12% of the panel empty on both axes;
- the image would overshoot the panel by at least a full frame.

If the base size is below 2 pixels, the whole panel is used.

### Worked example

SNES 256×224 with a 4:3 shape, on a 1920×1080 panel, Overscale:

- base width = round(224 × 4/3) = 299;
- multiple = min(ceil(1920 / 299), ceil(1080 / 224)) = min(7, 5) = 5;
- image = 1495×1120, that is 5.84× horizontally and 5× vertically;
- the image is 40 px taller than the panel, so 8 native rows are lost: 4 at the top and 4 at the bottom.

### Visible diagonal

The visible diagonal is the physical size of the picture you see. It depends on the density of the panel, not only on the number of pixels:

1. panel diagonal in pixels = `√(width² + height²)`;
2. density = panel diagonal in pixels / panel diagonal in inches;
3. visible diagonal = diagonal of the visible picture in pixels / density.

So the same image can have different sizes on two panels. Example: Nintendo DS on Retroid Pocket Duo Lite, Underscale, 1280×960 on both screens.

| | Screen 1 | Screen 2 |
|---|---|---|
| Panel | 1920×1080, 5.5″ | 1280×960, 4.2″ |
| Density | 2203 / 5.5 = 401 ppi | 1600 / 4.2 = 381 ppi |
| Visible diagonal | 1600 / 401 = 3.99″ | 1600 / 381 = 4.2″ |

The pixels of screen 1 are smaller, so the image looks about 5% smaller there. The page shows this calculation under the statistics, with the numbers of the current case. *Fit* and *Real size* respect these proportions, while *1:1 pixel* does not: there, images with the same number of pixels look identical.

The result is as accurate as the diagonal in inches given for the device, which is usually rounded to one decimal.

### Distortion

With *Force an aspect ratio* on, the page measures how much the picture changes shape:

`distortion = (image width / image height) / core aspect ratio`

- The reference is the shape the core asks for, which is what you see with the option off.
- The image size is the final one in screen pixels, so integer rounding and *Custom* sizes are included. Differences that rounding alone explains (one screen pixel or, with Integer Scale, half a pixel of the base size that RetroArch rounds) are reported as no distortion.
- A result of 1 means no distortion. 1.333 means 33.3% wider at the same height, and 0.857 means 14.3% narrower.

The same number is shown in other ways: a circle becomes an ellipse with that ratio, and a 45° diagonal becomes `atan(1 / distortion)`. Example: SNES, 4:3 according to the core.

| Forced format | Distortion | A circle becomes | A 45° diagonal becomes | Pixel shape |
|---|---|---|---|---|
| 4:3 | 1 | circle | 45° | 1.17:1 |
| 16:9 | 1.333 | 1.33:1 ellipse | 36.9° | 1.56:1 |
| 8:7 | 0.857 | 1:1.17 ellipse | 49.4° | 1:1 |

Distorted does not mean wrong. SNES at 8:7 is narrower than on a television, but its pixels are square, and some people prefer it for that reason. For this reason the page gives numbers and no judgment. Distortion is also separate from cropping, which is reported as lost rows and columns.

### Best fit

*Find the best combination* tries every mix of Integer Scale (off, Underscale, Overscale, Smart), the six axes, Crop Overscan (on or off) and aspect ratio. The aspect ratios are the core's own, 22 forced formats and, when there is a limit, *Config* with the widest and the narrowest shape allowed. *Custom* is left out. Every attempt goes through the same engine as the rest of the page.

**Maximum distortion** is the highest change of shape you accept, 10% by default. It is compared with the percentage the page shows, for example *9.8% wider*. 0 keeps the original shape and 100 means no limit.

1. Combinations over the limit are dropped.
2. If some of the others cover at least 99.5% of the screen, only those are kept, and the lowest `distortion + lost picture` wins. Here distortion is the larger of `d` and `1 / d`, minus 1, so wide and narrow count the same. Lost picture is the share of native pixels removed by Crop Overscan or pushed off the screen.
3. If the limit does not allow a full screen, the lowest `unused screen + lost picture` wins. The page then says what a full screen would take.
4. Among results within one percentage point, the page prefers the core's aspect ratio, then Integer Scale, then less distortion.

These weights are a choice made for this page, not a rule of RetroArch.

When the result changes the shape, the page also gives the complete settings of the best combination that keeps it, with the borders that remain. **Try this combination** turns Best fit off and applies those settings, on both screens if the device has two. The axis matters here: SNES on a 1240×1080 screen fills 80% with Underscale on axis Y, and 88.9% with Underscale on axis X, which cuts 3.1% of the picture. With whole multiples, the shape on screen can also be far from the forced format. The page says so when it happens.

On devices with two screens:

- **Each screen** finds separate settings for each one. For a system with a single screen, the page compares the two and names the better one: the lower sum of unused screen, distortion and loss or, when they are within one point, the larger picture. RetroArch uses one group of settings at a time, so apply those of the screen you play on.
- **Both screens** applies the same rules to a single combination, using the average of the two screens. The limit applies to each one.

The search respects the current rotation, video mode, cropped pixel values and, for DS and 3DS, screen layout and gap. Selecting a tile under *The four options compared* or *Aspect ratio* leaves Best fit and starts from the settings it found.

### Crop Overscan

In RetroArch this setting is only a request to the core, and it does not depend on Integer Scale. Many cores ignore it and have their own option. The page simulates the result, and the *Cropped pixels* section says which case applies. Here the control is active only with Integer Scale on, which is a choice of this page.

### Rotation

Vertical arcade games are treated as rotated content, because RetroArch swaps width and height in that case. Video Rotation adds to it.

### Dual-screen devices and systems

RetroArch outputs one image. Showing the two halves of a DS or 3DS on two panels, or a game and its menu, is a **simulation**: each panel is computed on its own as if it were the output.

On a single display, *Screens: automatic*, *Stacked* and *Side by side* put both console panels in one image, as the cores do. RetroArch scales that combined image, and the page reports the size each panel ends up with. On a 1024×768 screen, a stacked DS image is 512×768, so each panel is 512×384. *Screen used* counts only the panels, not the black areas beside the narrower one, as on 3DS.

**Uneven sides.** RetroArch places the image on whole screen pixels. When it overflows by an odd number of pixels, one side loses one pixel more than the other. For example, 215 px become 107 on the left and 108 on the right, which is 18.3 and 18.5 native columns at 5.84×. The page explains this next to the numbers.

**Gap between screens** is measured in native pixels, like the *Screen Gap* option of the [DeSmuME core](https://docs.libretro.com/library/desmume/), which goes from 0 to 100. The page extends it to every dual-screen system, although other cores may not offer it. The gap is part of the image that RetroArch scales, so 10 px at 2× take 20 px on screen, and a gap can lower the integer multiple. The page says when that happens.

## Your own devices

Press **Custom device** in the header.

1. Enter brand and model. The brand is optional, and the field suggests the brands already in the list.
2. Choose one or two screens.
3. Fill in width, height and diagonal in inches for each screen.
4. With two screens, choose *Stacked* or *Side by side*.
5. Press **Save and use**.

The device joins the group of its brand in the device list, marked *(custom)*. A new brand gets its own group in alphabetical order. Devices without a brand are under *My devices*, at the top. Inside each group, devices are sorted by name.

To change or delete one of your devices, select it and press **Custom device** again. **Create another** in the same window starts a new one. When a built-in device is selected, **Copy current device** fills the form with its screens.

Under **Import or export a list** you can also paste one device per line: brand (optional), model, then resolution and diagonal in inches for each screen.

```text
Anbernic; RG35XX; 640x480 3.5
AYN; Thor; 1920x1080 6; 1240x1080 3.92
```

Accepted limits are 16 to 16384 px and 0.3 to 200 inches. **Export mine here** writes your devices in the same format.

### Importing lists from other people

An imported list is plain text and is never executed. The page reads only brand, model and numbers from each line:

- Brand and model are escaped before being displayed, stripped of control and invisible characters, and cut at 60 characters each.
- Numbers must be within the accepted limits, otherwise the line is rejected.
- At most two screens per device are read.
- Existing devices are never replaced. Identical ones are skipped, and a model already in use for that brand gets a number, such as `Thor (2)`.
- One import reads up to 200,000 characters and 400 per line. The browser keeps 500 devices at most.

The page cannot tell whether the values are *right*: check them against the real device. These protections cover the list, not the HTML file. A copy of the page received from someone else is a program, so get it from a source you trust.

## Saved data and privacy

- All choices are stored in the browser's `localStorage`, under the key `retroarch-screen-lab.v1`. Clearing site data resets the page.
- There are no accounts, analytics or uploads.
- The only external request is for the [Archivo](https://fonts.google.com/specimen/Archivo) typeface from Google Fonts. Offline, the page works with a system font.

## Where the information comes from

Sources were consulted on 29 December 2026. Links to `master` branches show the current code, which may have changed since.

### Scaling behavior

| Information | Source |
|---|---|
| Scaling functions | [RetroArch `gfx/video_driver.c`](https://github.com/libretro/RetroArch/blob/master/gfx/video_driver.c) |
| Aspect ratio list and order, axis and scaling modes | [`gfx/video_defines.h`](https://github.com/libretro/RetroArch/blob/master/gfx/video_defines.h), [`gfx/video_driver.h`](https://github.com/libretro/RetroArch/blob/master/gfx/video_driver.h) |
| Option names and descriptions | [`intl/msg_hash_us.h`](https://github.com/libretro/RetroArch/blob/master/intl/msg_hash_us.h) |
| Default values | [`config.def.h`](https://github.com/libretro/RetroArch/blob/master/config.def.h) |

### System resolutions, aspect ratios and crop values

- **[Libretro documentation](https://docs.libretro.com/)**: geometry, aspect ratio and core options. The copy used is commit [`6af93e1`](https://github.com/libretro/docs/tree/6af93e1508a25f2b1ec3b6495250ec18682f7a96).
- **Core source code**: frame sizes and default crops, for the cores linked as *source* in [Appendix A](#appendix-a-systems-and-references).
- **[Wikipedia](https://en.wikipedia.org/)**: hardware resolutions, from the articles linked as *hardware* in Appendix A.

A link in Appendix A means that the page was consulted for that system. It does not mean that every value in the row appears there. Some documentation pages give no geometry, and gaps were filled from general knowledge.

### Arcade games

| Information | Source |
|---|---|
| Main list: title, year, resolution, orientation, aspect | [FinalBurn Neo](https://github.com/libretro/FBNeo), "Arcade only" file in [`dats`](https://github.com/libretro/FBNeo/tree/master/dats) |
| Games missing from FBNeo | [MAME 2003-Plus](https://github.com/libretro/mame2003-plus-libretro), [`mame2003-plus.xml`](https://github.com/libretro/mame2003-plus-libretro/blob/master/metadata/mame2003-plus.xml) |
| Cross-check of resolutions | [MAME 2010](https://github.com/libretro/mame2010-libretro/blob/master/metadata/mame2010.xml) (MAME 0.139) |
| Detection of vector games | MAME 2010, MAME 2003-Plus and [MAME 2003](https://github.com/libretro/mame2003-libretro/blob/master/metadata/mame2003.xml) |

Processing applied:

- Clones with the same title and video mode as their parent were merged.
- 126 Neo Geo games are listed at the hardware's 320×224, with the 8 columns per side that FBNeo hides treated as a crop.
- PlayChoice-10, Mega-Tech and Nintendo Super System entries use the game picture, not the combined multi-monitor area.
- 184 games carry the **≈** symbol, because they are vector games or because their resolution is uncertain or disputed between databases.

### Devices

| Entries | Source |
|---|---|
| 288 | [Retro Catalog](https://retrocatalog.com/retro-handhelds), from a copy of the page saved in December 2026. It lists 286 devices; two of them have two screen options and became two entries each |
| 10, group *Not in catalog* | Added from general knowledge, not checked against a source: Anbernic RG300, Anbernic RG300X, Anbernic RG350, Anbernic RG350M, Miyoo Mini V4, Powkiddy RGB10 Max, RS-90, Analogue Pocket, Clockwork GameShell, Odroid Go Super |
| 8, group *Generic screens* | Typical phone, tablet, monitor and TV sizes |

Catalog values changed on purpose:

| Device | Catalog | Here | Reason |
|---|---|---|---|
| 3DS, 3DS XL, New 3DS, New 3DS XL, New 2DS XL | 800×240 | 400×240 | 800 counts both eyes of the 3D effect |
| Anbernic RG351P, RG351M | 320×480 | 480×320 | The panel is mounted rotated |
| Anbernic RG280V | 320×480 | 320×240 | The panel does not have square pixels |
| AYANEO Flip DS | missing | 1920×1080 7″ + 960×640 3.5″ | Filled in from general knowledge, to be verified |

### Usage notes on video modes

Notes such as *most games*, *some games* or *rare* come from general knowledge of each platform. They are **not** a count over a game database. Trust them more for popular consoles and less for home computers and obscure systems.

### Idea and artwork

- The idea comes from [Console to Screen](https://shauninman.com/utils/screens/) by Shaun Inman. No code was taken from it.
- The game scene (a side-scrolling space shooter) and the power-up menu are original pixel art drawn by the page's own code. They do not reproduce any existing game.

## What was verified, and how

| Check | Result |
|---|---|
| Scaling port against a mechanical translation of RetroArch's C code to Java: 17,820 combinations of panel, frame, aspect ratio and rotation, for every scaling mode and axis | 320,760 integer cases, no differences |
| Same comparison with Integer Scale off, in the first version | 17,820 cases, no differences |
| Loss totals in the explanation against the *Cropped pixels* table | 1,008 combinations, all equal |
| Statistics across preview, option tiles and *Cropped pixels*, on single- and dual-screen setups | 159 combinations, all equal |
| Every built-in device opened | No errors |
| Contrast of header, button, link and secondary text, with 14 accent colors in both themes | Lowest 4.61:1. The default blue, chosen later, gives 4.33:1 for white text on the light theme's header, slightly below the 4.5:1 recommended for small text |
| Arcade resolutions against MAME 2010 | 3,751 of 4,893 games could be compared, and 2,989 matched exactly |

Most of the 762 arcade differences are equivalent video modes: the same picture with a multiplied width, a maximum frame size, or a few border lines.

Not covered by the comparison with RetroArch: the *Custom* viewport and the crop step. The results were not compared with photos or captures of real devices.

## Known limits

- **Real cores can differ.** Core options, internal resolution, upscaling and shaders change the frame that RetroArch receives. Some cores always enlarge their output: according to their documentation, Numero (TI-83) outputs 640×480 and minivmac 1440×1080, while this page uses the native screen.
- **Viewport bias is centered.** RetroArch's bias settings, including the portrait defaults of mobile builds, are not simulated.
- **Games change resolution.** Each video mode is a fixed case, while a real game can switch between them.
- **Panels are taken at face value.** Rounded corners, notches, system bars and non-square panel pixels are ignored.
- **≈ values are indicative.**
- **1,142 arcade games** are missing from MAME 2010, so their resolution rests on a single database.
- **Less certain systems**: Super Cassette Vision, Enterprise 128, Philips P2000, NUON and other rare platforms.

## Editing the file

The HTML contains styles, markup, data and code, in that order. There is no build step: edit the file and reload.

| Constant | Content | Format |
|---|---|---|
| `DEV_RAW` | Devices | `brand\|name\|year\|WxH inches\|WxH inches`. A `*` after the year means upcoming |
| `SYS_RAW` | Systems | `id\|group\|name\|core\|aspect\|crop\|modes` |
| `NOTE_RAW` | Usage notes | `id\|WxH=note;WxH=note` |
| `BOARD_RAW`, `BOARD_FIX` | Arcade boards | See the comments in the file |
| `ARC` | Arcade games | `v` holds the video modes, `s` one game per line |

In `SYS_RAW`:

- `4:3` is a fixed DAR, `p8:7` a PAR.
- A mode is `label WxH`, optionally followed by `@aspect` and `*top,right,bottom,left` for its crop.
- Modes are separated by `;` and the first one is the default. `WxH+WxH` is a dual-screen system, and `~` marks an indicative size.

Example: `256x240*8,0,8,0` is a 256×240 frame where Crop Overscan removes 8 rows at the top and 8 at the bottom.

For testing, the console exposes `window.__lab` with the two scaling functions and the system tables.

## License

RetroArch Screen Lab is free software, released under the **GNU General Public License, version 3 or any later version** (`GPL-3.0-or-later`). The full text is in [LICENSE](LICENSE). It comes without any warranty.

### Why this license

The scaling engine is a JavaScript port of functions from RetroArch, mainly [`gfx/video_driver.c`](https://github.com/libretro/RetroArch/blob/master/gfx/video_driver.c). RetroArch is released under the [GNU GPL, version 3 or later](https://github.com/libretro/RetroArch/blob/master/COPYING), and a work based on GPL code has to be distributed under the same license. This project therefore uses the same terms.

Original notice of the ported code:

> RetroArch - A frontend for libretro.
> Copyright (C) 2010-2014 - Hans-Kristian Arntzen
> Copyright (C) 2011-2021 - Daniel De Matteis

The code was ported from C to JavaScript and modified in December 2026.

### If you share the page

- Keep the license and copyright notices, and include the `LICENSE` file.
- If you change the page, say so and add the date. Your version stays under the GPL.
- The HTML file is readable source code, so sharing it also shares the source.

### What the license does not cover

- **Data from other projects.** Device data comes from Retro Catalog, and arcade data from FBNeo and MAME. Each has its own terms, which were not reviewed. Check them before a wide or commercial distribution.
- **Names and trademarks.** Product names belong to their owners. This project is not affiliated with RetroArch, Libretro or any manufacturer.

## Appendix A: systems and references

*Crop* values are top/right/bottom/left, in native pixels. **docs** is the Libretro documentation of the core, **source** the core file that was read, **hardware** the Wikipedia article.

### Nintendo

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| NES / Famicom | FCEUmm | PAR 8:7 | `256×240` (crop 8/0/8/0) | [docs](https://docs.libretro.com/library/fceumm/) · [source](https://github.com/libretro/libretro-fceumm/blob/master/src/drivers/libretro/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Nintendo_Entertainment_System) |
| Famicom Disk System | FCEUmm | PAR 8:7 | `256×240` (crop 8/0/8/0) | [docs](https://docs.libretro.com/library/fceumm/) · [source](https://github.com/libretro/libretro-fceumm/blob/master/src/drivers/libretro/libretro.c) |
| SNES / Super Famicom | Snes9x | DAR 4:3 | `256×224` (Standard; most games)<br>`256×239` (Overscan (239 lines); crop 7/0/8/0; few games, mostly PAL)<br>`512×224` (Hi-res; rare: text, transparency effects)<br>`512×448` (Interlaced; very rare) | [docs](https://docs.libretro.com/library/snes9x/) · [source](https://github.com/libretro/snes9x/blob/master/libretro/libretro.cpp) · [hardware](https://en.wikipedia.org/wiki/Super_Nintendo_Entertainment_System) |
| Nintendo 64 | Mupen64Plus-Next | DAR 4:3 | `320×240` (most games)<br>`640×480` (Hi-res; some games, often with Expansion Pak) | [docs](https://docs.libretro.com/library/mupen64plus/) · [hardware](https://en.wikipedia.org/wiki/Nintendo_64) |
| GameCube | Dolphin | DAR 4:3 | `640×480` (standard output)<br>`640×528` (Native EFB; full internal buffer) | [docs](https://docs.libretro.com/library/dolphin/) · [hardware](https://en.wikipedia.org/wiki/GameCube) |
| Wii | Dolphin | DAR 16:9 | `640×480` (standard output)<br>`640×528` (Native EFB; full internal buffer) | [docs](https://docs.libretro.com/library/dolphin/) |
| Wii U | Cemu | PAR 1:1 | `1280×720` (TV 720p; most games)<br>`1920×1080` (TV 1080p; few games)<br>`1280×720 + 854×480` (TV + GamePad; games that use both screens) | [docs](https://docs.libretro.com/library/cemu/) |
| Game Boy | Gambatte | PAR 1:1 | `160×144` | [docs](https://docs.libretro.com/library/gambatte/) · [hardware](https://en.wikipedia.org/wiki/Game_Boy) |
| Game Boy Color | Gambatte | PAR 1:1 | `160×144` | [docs](https://docs.libretro.com/library/gambatte/) · [hardware](https://en.wikipedia.org/wiki/Game_Boy_Color) |
| Super Game Boy (with border) | mGBA | PAR 1:1 | `256×224` | [docs](https://docs.libretro.com/library/mgba/) |
| Game Boy Advance | mGBA | PAR 1:1 | `240×160` | [docs](https://docs.libretro.com/library/mgba/) · [hardware](https://en.wikipedia.org/wiki/Game_Boy_Advance) |
| Nintendo DS | melonDS DS | PAR 1:1 | `256×192 + 256×192` | [docs](https://docs.libretro.com/library/melonds_ds/) · [hardware](https://en.wikipedia.org/wiki/Nintendo_DS) |
| Nintendo 3DS | Azahar | PAR 1:1 | `400×240 + 320×240` | [docs](https://docs.libretro.com/library/azahar/) · [hardware](https://en.wikipedia.org/wiki/Nintendo_3DS) |
| Virtual Boy | Beetle VB | PAR 1:1 | `384×224` | [docs](https://docs.libretro.com/library/beetle_vb/) · [source](https://github.com/libretro/beetle-vb-libretro/blob/master/libretro.cpp) · [hardware](https://en.wikipedia.org/wiki/Virtual_Boy) |
| Pokémon Mini | PokeMini | PAR 1:1 | `96×64` | [docs](https://docs.libretro.com/library/pokemini/) · [hardware](https://en.wikipedia.org/wiki/Pok%C3%A9mon_Mini) |

### Sega

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| SG-1000 | Genesis Plus GX | PAR 8:7 | `256×192` | [docs](https://docs.libretro.com/library/genesis_plus_gx/) · [source](https://github.com/libretro/Genesis-Plus-GX/blob/master/libretro/libretro.c) · [hardware](https://en.wikipedia.org/wiki/SG-1000) |
| Master System / Mark III | Genesis Plus GX | PAR 8:7 | `256×192` (almost all games)<br>`256×224` (Extended; rare, a few PAL games)<br>`284×240` (With borders; crop 24/14/24/14) | [docs](https://docs.libretro.com/library/genesis_plus_gx/) · [source](https://github.com/libretro/Genesis-Plus-GX/blob/master/libretro/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Master_System) |
| Game Gear | Genesis Plus GX | PAR 6:5 | `160×144` | [docs](https://docs.libretro.com/library/genesis_plus_gx/) · [source](https://github.com/libretro/Genesis-Plus-GX/blob/master/libretro/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Game_Gear) |
| Mega Drive / Genesis | Genesis Plus GX | PAR 32:35 | `320×224` (H40; most games)<br>`256×224` (H32; PAR 8:7; some games)<br>`320×240` (PAL V30; rare, PAL only)<br>`320×448` (Interlaced; PAR 64:35; very rare, e.g. Sonic 2 versus mode) | [docs](https://docs.libretro.com/library/genesis_plus_gx/) · [source](https://github.com/libretro/Genesis-Plus-GX/blob/master/libretro/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Sega_Genesis) |
| Mega-CD / Sega CD | Genesis Plus GX | PAR 32:35 | `320×224` (H40; most games)<br>`256×224` (H32; PAR 8:7; some games) | [docs](https://docs.libretro.com/library/genesis_plus_gx/) · [source](https://github.com/libretro/Genesis-Plus-GX/blob/master/libretro/libretro.c) |
| 32X | PicoDrive | PAR 1:1 | `320×224` | [docs](https://docs.libretro.com/library/picodrive/) · [source](https://github.com/libretro/picodrive/blob/master/platform/libretro/libretro.c) · [hardware](https://en.wikipedia.org/wiki/32X) |
| Sega Pico | Genesis Plus GX | PAR 32:35 | `320×224` | [docs](https://docs.libretro.com/library/genesis_plus_gx/) · [source](https://github.com/libretro/Genesis-Plus-GX/blob/master/libretro/libretro.c) |
| Saturn | Beetle Saturn | DAR 4:3 | `320×224` (most games)<br>`352×224` (some games)<br>`320×240` (some games)<br>`704×448` (Hi-res; few games, interlaced) | [docs](https://docs.libretro.com/library/beetle_saturn/) · [hardware](https://en.wikipedia.org/wiki/Sega_Saturn) |
| Dreamcast | Flycast | DAR 4:3 | `640×480` | [docs](https://docs.libretro.com/library/flycast/) · [hardware](https://en.wikipedia.org/wiki/Dreamcast) |
| Dreamcast VMU | VeMUlator | PAR 1:1 | `48×32` | [docs](https://docs.libretro.com/library/vemulator/) |

### Sony

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| PlayStation | PCSX ReARMed | DAR 4:3 | `320×240` (most typical)<br>`320×224` (many games)<br>`256×224` (some games)<br>`256×240` (some games)<br>`368×240` (few games)<br>`512×240` (some games)<br>`640×480` (Hi-res; rare: mostly menus and still screens) | [docs](https://docs.libretro.com/library/pcsx_rearmed/) · [hardware](https://en.wikipedia.org/wiki/PlayStation_(console)) |
| PlayStation 2 | LRPS2 | DAR 4:3 | `640×448` (most games)<br>`512×448` (some games)<br>`640×480` (few games, progressive scan) | [docs](https://docs.libretro.com/library/lrps2/) |
| PlayStation 3 | RPCS3 | DAR 16:9 | `1280×720` (most games)<br>`1920×1080` (few games) | [docs](https://docs.libretro.com/library/rpcs3/) |
| PlayStation Portable | PPSSPP | DAR 16:9 | `480×272` | [docs](https://docs.libretro.com/library/ppsspp/) · [hardware](https://en.wikipedia.org/wiki/PlayStation_Portable) |
| PlayStation Vita | Vita3K | PAR 1:1 | `960×544` | [docs](https://docs.libretro.com/library/vita3k/) · [hardware](https://en.wikipedia.org/wiki/PlayStation_Vita) |
| PocketStation | pokketstation | PAR 1:1 | `32×32` | [docs](https://docs.libretro.com/library/pokketstation/) · [hardware](https://en.wikipedia.org/wiki/PocketStation) |

### Microsoft

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| Xbox | xemu | DAR 4:3 | `640×480` (most games)<br>`1280×720` (720p; DAR 16:9; rare) | [docs](https://docs.libretro.com/library/xemu/) |
| Xbox 360 | Xenia Edge | DAR 16:9 | `1280×720` | [docs](https://docs.libretro.com/library/xenia_edge/) |
| MSX / MSX2 | blueMSX | PAR 1:1 | `256×192` (MSX1; all MSX1 games)<br>`256×212` (MSX2; most MSX2 games)<br>`512×424` (MSX2 hi-res; rare, text and still images)<br>`272×240` (With borders; crop 24/8/24/8) | [docs](https://docs.libretro.com/library/bluemsx/) · [source](https://github.com/libretro/blueMSX-libretro/blob/master/libretro.c) · [hardware](https://en.wikipedia.org/wiki/MSX) |
| MS-DOS | DOSBox Pure | DAR 4:3 | `320×200` (VGA mode 13h; most games)<br>`320×240` (Mode X; some games)<br>`640×350` (EGA; few games)<br>`720×400` (Text; text programs)<br>`640×480` (VGA; later games)<br>`800×600` (SVGA; few late games) | [docs](https://docs.libretro.com/library/dosbox_pure/) |

### NEC

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| PC Engine / TurboGrafx-16 | Beetle PCE FAST | DAR 6:5 | `256×240` (most games)<br>`352×240` (some games)<br>`512×240` (rare) | [docs](https://docs.libretro.com/library/beetle_pce_fast/) · [hardware](https://en.wikipedia.org/wiki/TurboGrafx-16) |
| PC Engine CD | Beetle PCE FAST | DAR 6:5 | `256×240` (most games)<br>`352×240` (some games)<br>`512×240` (rare) | [docs](https://docs.libretro.com/library/beetle_pce_fast/) |
| SuperGrafx | Beetle SGX | DAR 6:5 | `256×240` (most games)<br>`352×240` (some games) | [docs](https://docs.libretro.com/library/beetle_sgx/) · [source](https://github.com/libretro/beetle-supergrafx-libretro/blob/master/libretro.cpp) · [hardware](https://en.wikipedia.org/wiki/PC_Engine_SuperGrafx) |
| PC-FX | Beetle PC-FX | DAR 4:3 | `256×240` (crop 4/0/4/0; most games)<br>`341×240` (crop 4/0/4/0; some games) | [docs](https://docs.libretro.com/library/beetle_pc_fx/) · [source](https://github.com/libretro/beetle-pcfx-libretro/blob/master/libretro.cpp) · [hardware](https://en.wikipedia.org/wiki/PC-FX) |
| PC-8800 | QUASI88 | DAR 8:5 | `640×400` (what the core outputs)<br>`640×200` (200-line; most games, the core doubles the lines) | [docs](https://docs.libretro.com/library/quasi88/) · [source](https://github.com/libretro/quasi88-libretro/blob/master/src/LIBRETRO/libretro.c) · [hardware](https://en.wikipedia.org/wiki/PC-8800_series) |
| PC-9800 | Neko Project II Kai | DAR 8:5 | `640×400` | [docs](https://docs.libretro.com/library/neko_project_ii_kai/) · [hardware](https://en.wikipedia.org/wiki/PC-98) |

### SNK

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| Neo Geo AES / MVS | Geolith | PAR 1:1 | `320×224` (crop 0/8/0/8) | [docs](https://docs.libretro.com/library/geolith/) · [source](https://github.com/libretro/geolith-libretro/blob/master/src/geo_lspc.h) · [hardware](https://en.wikipedia.org/wiki/Neo_Geo) |
| Neo Geo CD | NeoCD | PAR 1:1 | `320×224` (crop 0/8/0/8) | [docs](https://docs.libretro.com/library/neocd/) · [source](https://github.com/libretro/neocd_libretro/blob/master/src/libretro.cpp) · [hardware](https://en.wikipedia.org/wiki/Neo_Geo_CD) |
| Neo Geo Pocket / Color | Beetle NeoPop | PAR 1:1 | `160×152` | [docs](https://docs.libretro.com/library/beetle_neopop/) · [source](https://github.com/libretro/beetle-ngp-libretro/blob/master/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Neo_Geo_Pocket) |

### Atari

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| Atari 2600 | Stella 2014 | DAR 4:3 | `160×192` (typical game picture)<br>`160×210` (Core frame NTSC)<br>`160×250` (Core frame PAL) | [docs](https://docs.libretro.com/library/stella2014/) · [source](https://github.com/libretro/stella2014-libretro/blob/master/stella/src/emucore/TIA.cxx) |
| Atari 5200 | a5200 | DAR 4:3 | `320×192` (game picture)<br>`320×224` (Core frame; crop 16/0/16/0) | [docs](https://docs.libretro.com/library/a5200/) · [source](https://github.com/libretro/a5200/blob/master/libretro/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Atari_5200) |
| Atari 7800 | ProSystem | DAR 4:3 | `320×223` (NTSC; what the core outputs, NTSC)<br>`320×272` (PAL; what the core outputs, PAL)<br>`320×240` (Full hardware; hardware limit, not shown by the core) | [docs](https://docs.libretro.com/library/prosystem/) · [source](https://github.com/libretro/prosystem-libretro/blob/master/core/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Atari_7800) |
| Atari 8-bit | Atari800 | DAR 4:3 | `320×192` (game picture)<br>`336×240` (With borders; crop 24/8/24/8) | [docs](https://docs.libretro.com/library/atari800/) · [source](https://github.com/libretro/libretro-atari800/blob/master/libretro/libretro-core.c) |
| Atari Lynx | Handy | PAR 1:1 | `160×102` (most games)<br>`102×160` (Vertical; few games, held upright) | [docs](https://docs.libretro.com/library/handy/) · [source](https://github.com/libretro/beetle-lynx-libretro/blob/master/libretro.cpp) · [hardware](https://en.wikipedia.org/wiki/Atari_Lynx) |
| Atari Jaguar | Virtual Jaguar | DAR 4:3 | `320×240` | [docs](https://docs.libretro.com/library/virtual_jaguar/) · [source](https://github.com/libretro/virtualjaguar-libretro/blob/master/libretro.c) |
| Atari ST / STE | Hatari | PAR 1:1 | `320×200` (most games)<br>`640×200` (Medium-res; PAR 1:2; rare in games, tools)<br>`640×400` (High-res; monochrome monitor, rare in games)<br>`≈ 416×276` (With borders) | [docs](https://docs.libretro.com/library/hatari/) · [hardware](https://en.wikipedia.org/wiki/Atari_ST) |

### Classic consoles

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| ColecoVision | Gearcoleco | PAR 1:1 | `256×192` | [docs](https://docs.libretro.com/library/gearcoleco/) |
| Intellivision | FreeIntv | PAR 1:1 | `159×96` (game picture)<br>`352×224` (Core frame; crop 16/17/16/17) | [docs](https://docs.libretro.com/library/freeintv/) · [source](https://github.com/libretro/FreeIntv/blob/master/src/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Intellivision) |
| Vectrex | vecx | PAR 1:1 | `869×1080` | [docs](https://docs.libretro.com/library/vecx/) |
| Odyssey² / Videopac+ | O2EM | DAR 4:3 | `160×200` (game picture)<br>`340×250` (Core frame; crop 5/10/5/10) | [docs](https://docs.libretro.com/library/o2em/) · [source](https://github.com/libretro/libretro-o2em/blob/master/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Magnavox_Odyssey_2) |
| Fairchild Channel F | FreeChaF | PAR 1:1 | `102×58` (game picture)<br>`306×192` (Core frame) | [docs](https://docs.libretro.com/library/freechaf/) · [source](https://github.com/libretro/FreeChaF/blob/master/src/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Fairchild_Channel_F) |
| Arcadia 2001 / VC 4000 | AmiArcadia | DAR 4:3 | `128×208` (game picture)<br>`164×226` (Core frame NTSC)<br>`164×269` (Core frame PAL) | [docs](https://docs.libretro.com/library/amiarcadia/) · [hardware](https://en.wikipedia.org/wiki/Arcadia_2001) |
| Epoch Cassette Vision | PD777 | DAR 4:3 | `75×60` (game picture)<br>`375×240` (Core frame) | [docs](https://docs.libretro.com/library/pd777/) · [hardware](https://en.wikipedia.org/wiki/Cassette_Vision) |
| Super Cassette Vision | EmuSCV | DAR 4:3 | `≈ 288×216` (normal output)<br>`576×432` (Core frame, high-res) | [docs](https://docs.libretro.com/library/emuscv/) · [hardware](https://en.wikipedia.org/wiki/Super_Cassette_Vision) |
| 3DO | Opera | DAR 4:3 | `320×240` (all games)<br>`640×480` (Hi-res; core option, not native) | [docs](https://docs.libretro.com/library/opera/) · [source](https://github.com/libretro/opera-libretro/blob/master/libretro.c) · [hardware](https://en.wikipedia.org/wiki/3DO) |
| Philips CD-i | zcdi | DAR 4:3 | `384×280` (most PAL titles)<br>`384×240` (NTSC; NTSC titles)<br>`768×560` (Hi-res; rare, still images)<br>`768×280` (Core frame) | [docs](https://docs.libretro.com/library/zcdi/) · [hardware](https://en.wikipedia.org/wiki/CD-i) |
| Super A'Can | Funacan | DAR 4:3 | `320×240` (most games)<br>`256×240` (some games) | [docs](https://docs.libretro.com/library/funacan/) · [hardware](https://en.wikipedia.org/wiki/Super_A%27Can) |
| HyperScan | HyperScanEmu | DAR 4:3 | `640×480` | [docs](https://docs.libretro.com/library/hyperscanemu/) · [hardware](https://en.wikipedia.org/wiki/HyperScan) |
| NUON | Nuance | DAR 4:3 | `≈ 720×480` | [docs](https://docs.libretro.com/library/nuance/) |

### Other handhelds

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| WonderSwan / Color | Beetle Cygne | PAR 1:1 | `224×144` (most games)<br>`144×224` (Vertical; some games, held upright) | [docs](https://docs.libretro.com/library/beetle_cygne/) · [source](https://github.com/libretro/beetle-wswan-libretro/blob/master/libretro.c) · [hardware](https://en.wikipedia.org/wiki/WonderSwan) |
| Watara Supervision | Potator | PAR 1:1 | `160×160` | [docs](https://docs.libretro.com/library/potator/) · [source](https://github.com/libretro/potator/blob/master/platform/libretro/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Watara_Supervision) |
| Mega Duck | SameDuck | PAR 1:1 | `160×144` | [docs](https://docs.libretro.com/library/sameduck/) · [hardware](https://en.wikipedia.org/wiki/Mega_Duck) |
| Tiger Game.com | Cub Spiele.Com | PAR 1:1 | `200×160` | [docs](https://docs.libretro.com/library/cubspielecom/) · [hardware](https://en.wikipedia.org/wiki/Game.com) |
| Arduboy | Ardens | PAR 1:1 | `128×64` | [docs](https://docs.libretro.com/library/ardens/) |
| Game & Watch | GW | PAR 1:1 | `≈ 480×320` | [docs](https://docs.libretro.com/library/gw/) · [source](https://github.com/libretro/gw-libretro/blob/master/src/libretro.c) |
| Tamagotchi P1 | TamaLIBretro | PAR 1:1 | `≈ 32×16` | [docs](https://docs.libretro.com/library/tamalibretro/) |
| P/ECE | piece-emu | PAR 1:1 | `128×88` | [docs](https://docs.libretro.com/library/piece/) |
| Palm OS | Mu | PAR 1:1 | `160×160` (screen only)<br>`160×220` (With silkscreen) | [docs](https://docs.libretro.com/library/mu/) |
| Java ME | FreeJ2ME-Plus | PAR 1:1 | `240×320` (common on later phones)<br>`176×208` (older smartphones)<br>`320×240` (landscape phones) | [docs](https://docs.libretro.com/library/freej2me_plus/) |
| TI-83 (LCD) | Numero | PAR 1:1 | `96×64` | [docs](https://docs.libretro.com/library/numero/) |

### Computers

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| Commodore 64 | VICE | PAR 15:16 | `320×200` (game picture)<br>`384×272` (With borders PAL; crop 36/32/36/32)<br>`384×247` (With borders NTSC; PAR 3:4; crop 23/32/24/32) | [docs](https://docs.libretro.com/library/vice/) · [source](https://github.com/libretro/vice-libretro/blob/master/libretro/libretro-core.h) · [hardware](https://en.wikipedia.org/wiki/Commodore_64) |
| Commodore VIC-20 | VICE | PAR 169:100 | `176×184` (game picture)<br>`448×284` (With borders PAL; DAR 4:3)<br>`400×234` (With borders NTSC; DAR 4:3) | [docs](https://docs.libretro.com/library/vice/) · [source](https://github.com/libretro/vice-libretro/blob/master/libretro/libretro-core.h) · [hardware](https://en.wikipedia.org/wiki/VIC-20) |
| Amiga | PUAE | PAR 16:15 | `320×256` (PAL; most PAL games)<br>`320×200` (NTSC; PAR 44:52; many games made for NTSC)<br>`640×512` (PAL hi-res; rare in games, tools)<br>`360×288` (With borders PAL; crop 16/20/16/20)<br>`360×240` (With borders NTSC; PAR 44:52; crop 20/20/20/20) | [docs](https://docs.libretro.com/library/puae/) · [source](https://github.com/libretro/libretro-uae/blob/master/libretro/libretro-core.h) · [hardware](https://en.wikipedia.org/wiki/Amiga_500) |
| Amstrad CPC | Caprice32 | PAR 1:1 | `320×200` (Mode 1; some games, 4 colors)<br>`160×200` (Mode 0; PAR 2:1; many games, 16 colors)<br>`640×200` (Mode 2; PAR 1:2; rare in games, text)<br>`384×272` (With borders; crop 36/32/36/32) | [docs](https://docs.libretro.com/library/caprice32/) · [source](https://github.com/libretro/libretro-cap32/blob/master/libretro/libretro-core.c) · [hardware](https://en.wikipedia.org/wiki/Amstrad_CPC) |
| Amstrad PCW | ZEsarPCW | DAR 4:3 | `720×256` | [docs](https://docs.libretro.com/library/zesarpcw/) |
| ZX Spectrum | Fuse | PAR 1:1 | `256×192` (game picture)<br>`320×240` (With borders; crop 24/32/24/32) | [docs](https://docs.libretro.com/library/fuse/) · [source](https://github.com/libretro/fuse-libretro/blob/master/src/libretro.c) · [hardware](https://en.wikipedia.org/wiki/ZX_Spectrum) |
| ZX81 | EightyOne | PAR 1:1 | `256×192` (game picture)<br>`≈ 320×240` (With borders) | [docs](https://docs.libretro.com/library/eightyone/) · [hardware](https://en.wikipedia.org/wiki/ZX81) |
| BBC Micro | b2 | DAR 5:4 | `320×256` (Mode 1; some games, 4 colors)<br>`640×256` (Mode 0; rare in games, text)<br>`160×256` (Mode 2; some games, 8 colors)<br>`768×288` (Core frame; DAR 4:3) | [docs](https://docs.libretro.com/library/b2/) · [hardware](https://en.wikipedia.org/wiki/BBC_Micro) |
| Apple II | POM2 | DAR 4:3 | `280×192` (most games)<br>`560×192` (Double hi-res; few games, IIe and later)<br>`560×384` (Core frame) | [docs](https://docs.libretro.com/library/pom2/) |
| Macintosh Plus | minivmac | PAR 1:1 | `512×342` | [docs](https://docs.libretro.com/library/minivmac/) · [hardware](https://en.wikipedia.org/wiki/Macintosh_Plus) |
| Sharp X68000 | PX68k | DAR 4:3 | `512×512` (many games)<br>`256×256` (many games)<br>`768×512` (desktop and tools)<br>`800×600` (Core frame) | [docs](https://docs.libretro.com/library/px68k/) · [hardware](https://en.wikipedia.org/wiki/X68000) |
| Sharp X1 | X Millennium | DAR 8:5 | `320×200` (many games)<br>`640×200` (some games)<br>`640×400` (High-res; rare, X1 turbo only) | [docs](https://docs.libretro.com/library/x1/) · [source](https://github.com/libretro/xmil-libretro/blob/master/libretro/libretro.c) · [hardware](https://en.wikipedia.org/wiki/Sharp_X1) |
| FM Towns | Geartowns | DAR 4:3 | `320×240` (many games)<br>`640×480` (some games) | [docs](https://docs.libretro.com/library/geartowns/) · [hardware](https://en.wikipedia.org/wiki/FM_Towns) |
| Thomson MO / TO | Theodore | PAR 1:1 | `320×200` (game picture)<br>`672×432` (Core frame; crop 16/16/16/16) | [docs](https://docs.libretro.com/library/theodore/) · [hardware](https://en.wikipedia.org/wiki/Thomson_MO5) |
| Enterprise 128 | ep128emu | DAR 4:3 | `≈ 768×288` (Core frame) | [docs](https://docs.libretro.com/library/ep128emu/) |
| Philips P2000T | M2000 | DAR 4:3 | `240×240` (text and block graphics)<br>`480×480` (Core frame) | [docs](https://docs.libretro.com/library/m2000/) · [hardware](https://en.wikipedia.org/wiki/Philips_P2000) |
| Elektronika BK | bk | PAR 1:1 | `512×256` | [docs](https://docs.libretro.com/library/bk/) |
| Galaksija | Galaksija | PAR 1:1 | `256×208` | [docs](https://docs.libretro.com/library/galaksija/) · [hardware](https://en.wikipedia.org/wiki/Galaksija_(computer)) |

### Engines and fantasy consoles

| System | Reference core | Aspect | Video modes (first = default) | References |
|---|---|---|---|---|
| PICO-8 | Retro8 / FAKE-08 | PAR 1:1 | `128×128` | [docs](https://docs.libretro.com/library/retro8/) · [source](https://github.com/libretro/retro8/blob/master/src/libretro/libretro.cpp) |
| TIC-80 | TIC-80 | PAR 1:1 | `240×136` | [docs](https://docs.libretro.com/library/tic80/) |
| WASM-4 | WASM-4 | PAR 1:1 | `160×160` | [docs](https://docs.libretro.com/library/wasm-4/) |
| LowRes NX | LowRes NX | PAR 1:1 | `160×128` | [docs](https://docs.libretro.com/library/lowres_nx/) |
| Vircon32 | Vircon32 | PAR 1:1 | `640×360` | [docs](https://docs.libretro.com/library/vircon32/) |
| MicroW8 | MicroW8 | PAR 1:1 | `320×240` | [docs](https://docs.libretro.com/library/microw8/) |
| GameTank | GameTank | PAR 1:1 | `128×128` (game picture)<br>`170×128` (With borders; DAR 4:3) | [docs](https://docs.libretro.com/library/gametank/) |
| Uzebox | Uzem | DAR 630:448 | `240×224` (most games)<br>`360×224` (Core frame) | [docs](https://docs.libretro.com/library/uzem/) |
| CHIP-8 / XO-CHIP | JAXE | DAR 2:1 | `64×32` (original programs)<br>`128×64` (Hi-res; SUPER-CHIP and XO-CHIP) | [docs](https://docs.libretro.com/library/jaxe/) |
| ScummVM | ScummVM | DAR 4:3 | `320×200` (most classic adventures)<br>`640×480` (later adventures) | [docs](https://docs.libretro.com/library/scummvm/) |
| Doom | PrBoom | DAR 4:3 | `320×200` (original)<br>`640×400` (core option, not native) | [docs](https://docs.libretro.com/library/prboom/) |
| Quake | TyrQuake | DAR 4:3 | `320×200` (original)<br>`640×400` (core option, not native) | [docs](https://docs.libretro.com/library/tyrquake/) |
| Cave Story | NXEngine | DAR 4:3 | `320×240` | [docs](https://docs.libretro.com/library/nxengine/) |
| Flashback | REminiscence | PAR 1:1 | `256×224` | [docs](https://docs.libretro.com/library/reminiscence/) |
| RPG Maker 2000/2003 | EasyRPG | PAR 1:1 | `320×240` | [docs](https://docs.libretro.com/library/easyrpg/) |
| RPG Maker XP / VX | mkxp-z | PAR 1:1 | `640×480` (XP; RPG Maker XP)<br>`544×416` (VX; RPG Maker VX) | [docs](https://docs.libretro.com/library/mkxp-z/) |
| OpenBOR | OpenBOR | PAR 1:1 | `320×240` (many games)<br>`480×272` (some games) | [docs](https://docs.libretro.com/library/anybor/) |

## Appendix B: arcade boards

Each board uses the resolution of one representative game.

| Board | Representative romset |
|---|---|
| Capcom CPS-1 | `sf2` |
| Capcom CPS-2 | `ssf2` |
| Capcom CPS-3 | `sfiii3` |
| SNK Neo Geo MVS | `mslug` |
| Sega System 16 | `shinobi` |
| Sega OutRun | `outrun` |
| Sega System 32 | `ga2` |
| Sega ST-V | `ejihon` |
| Konami TMNT | `tmnt` |
| Konami X-Men | `xmen` |
| Irem M72 | `rtype` |
| Irem M92 | `inthunt` |
| Taito F3 | `bubblem` |
| Taito triple screen | `darius` |
| Namco Pac-Man | `puckman` |
| Namco Galaga | `galaga` |
| Namco System 11 | `tekken` |
| Nintendo Donkey Kong | `dkong` |
| Midway T-Unit | `mk` |
| Midway Wolf | `umk3` |
| IGS PGM | `kov` |
| Cave 68000 | `ddonpach` |
| Toaplan V2 | `batsugun` |
| Psikyo | `gunbird` |
| Atari vector | `asteroid` |
| Atari Gauntlet | `gauntlet` |
| Williams | `defender` |

These boards are not in the FBNeo and MAME 2003-Plus lists. Their values were entered by hand:

| Board | Core | Aspect | Resolution |
|---|---|---|---|
| Sega Model 2 | MAME | 4:3 | 496×384 |
| Sega Model 3 | Supermodel | 4:3 | 496×384 |
| Sega Hikaru | Odin | 4:3 | 640×480 |
| Sega NAOMI | Flycast | 4:3 | 640×480 |
| Sammy Atomiswave | Flycast | 4:3 | 640×480 |
| Laserdisc (Daphne) | HypseusHW | 4:3 | 640×480 |
| Sega Lindbergh | linuxloader | 16:9 | 1280×720 |
