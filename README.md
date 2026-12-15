<img src="images/icon.png" width="96" align="right" alt="BildBop icon">

# BildBop (beta)

A photo booth app for **Mac, iPad, iPhone, Windows, Linux and Android**. Guests
make photo strips, GIFs and boomerangs; you design the prints and the welcome screen,
pick the camera and the printer, and lock the booth with a PIN. No account needed, and
your photos stay on your device.

This guide is for **1.0 Beta 2**. It's a beta: please tell us what works and what
breaks (which cameras, printers and devices you tried) in
[Issues](https://github.com/gabb96/bildbop-beta/issues).

The beta is free to download and try. BildBop will be a paid app once it leaves
beta.

![The Overview page on the Mac](images/mac-overview.png)

| Design: the print | Design: the welcome screen | A finished print |
|---|---|---|
| ![The print editor](images/mac-layout.png) | ![The welcome screen editor](images/mac-welcome-editor.png) | ![The result screen](images/mac-result.png) |

## Contents

- [Download](#download)
- [Installing on iPad and iPhone](#installing-on-ipad-and-iphone)
- [Setting up an event](#setting-up-an-event)
- [The pages, one by one](#the-pages-one-by-one)
- [Cameras](#cameras)
- [A phone as the camera (BildBop Companion)](#a-phone-as-the-camera-bildbop-companion)
- [Bluetooth lights](#bluetooth-lights)
- [Printers](#printers)
- [Sharing and saving](#sharing-and-saving)
- [Running the booth at an event](#running-the-booth-at-an-event)
- [Where things are](#where-things-are)
- [Troubleshooting](#troubleshooting)
- [Feedback](#feedback)

## Download

From the [latest release](https://github.com/gabb96/bildbop-beta/releases/latest):

| Device | Download | Needs |
|---|---|---|
| Mac (Apple silicon) | [BildBop-mac.zip](https://github.com/gabb96/bildbop-beta/releases/latest/download/BildBop-mac.zip) | macOS 11 or later |
| iPad or iPhone | [BildBop.ipa](https://github.com/gabb96/bildbop-beta/releases/latest/download/BildBop.ipa) | iPadOS / iOS 16 or later, sideloaded ([how](#installing-on-ipad-and-iphone)) |
| Windows PC (Intel / AMD) | [BildBop-windows-x64.zip](https://github.com/gabb96/bildbop-beta/releases/latest/download/BildBop-windows-x64.zip) | Windows 10 or 11, 64-bit |
| Windows on ARM (Snapdragon) | [BildBop-windows-arm64.zip](https://github.com/gabb96/bildbop-beta/releases/latest/download/BildBop-windows-arm64.zip) | Windows 11 on ARM |
| Linux PC (Intel / AMD) | [BildBop-linux-x64.tar.gz](https://github.com/gabb96/bildbop-beta/releases/latest/download/BildBop-linux-x64.tar.gz) | a desktop with X11 or Wayland and OpenGL; glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora 36 …) |
| Android phone or tablet | [BildBop-android.apk](https://github.com/gabb96/bildbop-beta/releases/latest/download/BildBop-android.apk) | Android 10 or later |

**BildBop Companion**, to use a phone as the booth's camera (see
[A phone as the camera](#a-phone-as-the-camera-bildbop-companion)):

| Phone | Download | Needs |
|---|---|---|
| Android phone | [BildBop-Companion-android.apk](https://github.com/gabb96/bildbop-beta/releases/latest/download/BildBop-Companion-android.apk) | Android 13 or later |
| iPhone | [BildBop-Companion.ipa](https://github.com/gabb96/bildbop-beta/releases/latest/download/BildBop-Companion.ipa) | iOS 17 or later, sideloaded like BildBop ([how](#installing-on-ipad-and-iphone)) |

Older versions are on the [releases page](https://github.com/gabb96/bildbop-beta/releases).

None of the apps comes from a store yet, so each system asks once whether to trust it:

- **Mac:** unzip, move BildBop to Applications, then right-click it › **Open** ›
  **Open**. (Or in Terminal: `xattr -dr com.apple.quarantine /Applications/BildBop.app`.)
  To use a phone as the camera over Wi-Fi, allow BildBop to find devices on your
  local network when macOS asks.
- **iPad and iPhone:** see [Installing on iPad and iPhone](#installing-on-ipad-and-iphone) below.
- **Windows:** unzip anywhere and run `BildBop.exe`. If SmartScreen says "Windows
  protected your PC", choose **More info › Run anyway**. Nothing else to install.
  (Windows "N" editions need the Media Feature Pack for the camera.)
- **Linux:** unpack it (`tar xzf BildBop-linux-x64.tar.gz`) and run
  `BildBop/bildbop`, or `BildBop/install.sh` to add it to your apps menu (in
  `~/.local`, no root needed). The file picker uses `zenity` or `kdialog`; for a webcam
  your user must be in the `video` group (most desktops already are).
- **Android:** open the `.apk` on the device and allow your browser or file app to
  install apps when asked (Settings › Apps › Special app access › Install unknown
  apps). If an older beta won't update, uninstall it first (that removes its events).

## Installing on iPad and iPhone

BildBop isn't on the App Store yet, so the `.ipa` is installed by *sideloading*: a
free tool on your computer signs it with your own Apple ID and puts it on the iPad.
You need a Mac or a Windows PC, a USB cable for the iPad or iPhone, and an Apple ID
(a free one works).

**With Sideloadly (Mac or Windows)**

1. Download and install [Sideloadly](https://sideloadly.io). On Windows, also install
   **iTunes** and **iCloud** from Apple's website (not the Microsoft Store versions):
   Sideloadly needs them to talk to the iPad.
2. Download `BildBop.ipa` from the [latest release](https://github.com/gabb96/bildbop-beta/releases/latest).
3. Connect the iPad with the cable, unlock it, and tap **Trust** if it asks whether
   to trust this computer.
4. Open Sideloadly. Check that your iPad is picked under **iDevice**, drag
   `BildBop.ipa` onto the window, type your Apple ID email under **Apple account**
   and press **Start**. Enter your Apple ID password (and the two-factor code) when
   asked: Sideloadly sends them to Apple only, to get the signing certificate. If you
   prefer, use a second Apple ID made just for this.
5. When it says **Done**, the BildBop icon is on the iPad, but it won't open yet.
   On the iPad, go to **Settings › General › VPN & Device Management**, tap your
   Apple ID under *Developer App* and tap **Trust**.
6. **Developer Mode** (iPadOS / iOS 16 and later): go to **Settings › Privacy &
   Security › Developer Mode**, turn it on and let the iPad restart. After the
   restart, tap **Turn On** and enter your passcode. (The switch only appears once a
   sideloaded app is installed.)
7. Open BildBop and allow the camera when asked.

**Good to know**

- With a **free Apple ID** the app stops opening after **7 days**. Plug the iPad in
  and press Start in Sideloadly again with the same file: your events and photos are
  kept. Sideloadly can also refresh it for you automatically while the computer is
  on the same Wi-Fi (its *Automatic refresh* option). A paid Apple Developer
  account lasts a year.
- A free Apple ID can have **3 sideloaded apps** on a device at once.
- New beta version? Install the new `.ipa` the same way, over the old one: your
  events and photos stay.
- [AltStore](https://altstore.io) (with AltServer on a Mac or PC) works too, and can
  refresh the app over Wi-Fi.

## Setting up an event

1. **All events › New event.** Rename it at the top of **Overview**; the name can
   appear on prints and on the welcome screen as `{event}`.
2. **Capture modes:** turn on Photo, GIF and/or Boomerang and set the countdowns.
3. **Design › Print:** start from a template, import your own design or build one.
   The number of photo slots is the number of photos per session.
4. **Design › Welcome screen** (optional): make the first screen guests see your own.
5. **Look & filters:** a filter, light, green screen, a sticker on every photo.
6. **Camera:** where the photos come from: a webcam, a camera by USB, or a phone
   running BildBop Companion.
7. **Guest experience:** how long the finished photo stays on screen, a disclaimer,
   and a **PIN** so guests can't leave the booth.
8. **Printing** and **Sharing:** the printer, copies, limits, and the share button.
9. Back on **Overview**, check the list under **Before guests arrive**, then press
   **Start booth**. To leave the booth, press **Exit** (top right) and type the PIN.

## The pages, one by one

The sidebar (a menu on a phone) has an event picker at the top, then the pages
below. Every setting belongs to the current event, so two events can look and work
differently.

### Overview

The event name (tap it to rename), a **Ready for guests** or **things to fix** badge,
the live view, a preview of the print, and **Before guests arrive**: a check of the
camera, capture modes, print layout, printer and PIN lock. Tap a line to go to its
page. **Start booth** opens the booth.

### Capture modes

Each mode has its own switch and settings:

- **Photo:** countdown before the first photo and between photos (1 to 10 s).
  **Show each photo** shows each photo for a moment before the next countdown (turn
  it off for quicker sessions). **Quick preview:** a phone camera sends a small
  preview first, so the next countdown starts sooner, and the full photo follows in
  the background. Its quality is under **Camera › Quality**. **Photos per session**
  comes from the photo slots in the design.
- **GIF:** the countdowns, 2 to 12 photos, the time per frame (50 to 1000 ms), and
  **Play forward, then backward**.
- **Boomerang:** the countdown, 2 to 12 photos, the loop length (0.3 to 3 s), and
  **Play forward, then backward**.

### Design

Two editors, switched at the top: **Print** and **Welcome screen**. Both have undo
and redo (⌘Z / Shift ⌘Z, or Ctrl on Windows and Linux).

**The print**

- **Templates** starts from a ready-made layout (it replaces the current one; undo
  brings it back). **Save as template** keeps the current layout under a name; it
  then shows under **Templates › Your templates** for every event.
- **Import design…** uses a whole print you made in Canva or any other editor. The
  button first shows how the file should look, then opens the file picker:
  - **File:** PNG (best), JPEG or SVG. Not PDF.
  - **Size:** the image's shape picks the paper. At print quality (300 pixels per
    inch): 2 × 6 strip 600 × 1800 px (6 × 2 wide: 1800 × 600); 4 × 6 1200 × 1800 px
    (landscape 1800 × 1200); 5 × 7 1500 × 2100 px (landscape 2100 × 1500); 5 × 5
    square 1500 × 1500 px. In Canva, set these as a custom size in pixels. Any other
    shape becomes a custom paper size.
  - **Strips:** design one strip only. BildBop prints it twice side by side on a 4 × 6
    sheet, and the printer cuts them apart.
  - **Photo spaces:** leave each one empty: see-through in a PNG (in Canva Pro:
    Download › PNG › tick "Transparent background"). No transparency? Fill them with
    pure green (`#00FF00`), which also works for JPEG. Each closed space becomes one
    photo slot, in reading order: top to bottom, then left to right.
  - **Everything else** (text, frames, logos, backgrounds) prints on top of the photos
    as designed. A design that is see-through all around (a frame or stickers) goes
    over your current photo slots; one with no empty spaces becomes the background.
  - **Names, date and time:** text in the image stays as it is. For text that changes,
    leave its place empty and, after importing, add a **Text** box there with
    `{event}`, `{date}` or `{time}` (or any words) in the font and colour you want.
- **Add:** Photo (a slot), Text, Sticker, Emoji, Image / logo. On iPad, iPhone and
  Android, **From keyboard** puts an emoji or a saved sticker from the keyboard on
  the page.
- **Every element** has its position and size, alignment, bring forward / send
  backward, **rotation**, **opacity** and **Lock** (a locked element can't be picked
  or dragged on the page; unlock it in **Layers**).
- **Photo slots:** a shape (4:3, 3:4, 1:1, 3:2, 16:9), rounded corners and a border.
  Slots are filled in their numbered order; reorder the layers to change it.
- **Text:** any font on the device, size, style, colour, alignment, and **text
  effects**: letter spacing, outline, shadow, and a box behind the text. Insert
  `{event}`, `{date}`, `{time}` or an emoji.
- **Stickers:** heart, star, circle, box, plane, barcode, dotted line, in any colour
  and opacity.
- **Page:** the paper (2 × 6 in strip tall or wide, 4 × 6 and 5 × 7 in either way
  round, 5 × 5 in square, or a custom size), the orientation, **Two per sheet** where
  the paper allows it, and the background: a colour, a **gradient** (a second colour
  and a direction) or an image.
- **Colours:** every colour field has swatches, a hex field (`#305F72`) and your
  recent colours.
- **Space photos evenly** spreads three or more slots in a line. Elements snap to
  edges, centres and the spacing between photos.
- **Preview with** shows the page with sample photos or the last session's photos.
- **Zoom:** pinch, or ⌘ / Ctrl + scroll; scroll, drag with two fingers or drag the
  empty canvas to move around. The − / % / + buttons in the corner zoom too.
- Shortcuts: ⌘D duplicates, Delete removes, the arrow keys nudge (Shift for more),
  Shift + a corner keeps the proportions.

**The welcome screen**

![A designed welcome screen](images/mac-welcome-custom.png)

Until you change it, the event uses the standard welcome screen. Change anything and
it becomes this event's own; **Back to the standard screen** undoes that.

- The **title** (`{event}`) and the **subtitle** are text elements: move them and
  style them like text on the print.
- **Behind:** the live view, or a colour, gradient or image. The **dark veil** (0 to
  150 %) darkens the background so the text and cards stand out.
- **Mode cards:** one card for each capture mode that is on, in a box you can move
  and resize. Arrange them automatically, in a row or in a column, and set the card
  colour, card opacity and icon colour.
- Add text, stickers, emoji and images, as on the print.
- The **Exit** button always stays at the top right.
- **Preview** in landscape and portrait: everything is placed as a share of the
  screen, so check both if the iPad may be turned.

### Look & filters

- **Filter:** the same for everyone, or a new one for each guest. Eight built-in
  looks, or your own 3D LUT (**Custom .cube**).
- **Light:** brightness and contrast.
- **Green screen:** replaces a green backdrop with one of the backgrounds, with a
  strength setting.
- **Sticker on every photo:** a small sticker in the corner of each photo, GIF and
  boomerang frame.

The preview shows the live view with your settings.

### Camera

See [Cameras](#cameras) and [A phone as the camera](#a-phone-as-the-camera-bildbop-companion).
The page also has **Quality** and **Bluetooth lights**.

**Quality**

- **Booth preview: Fast, Balanced or Sharp.** With a phone camera and **Quick
  preview** on, the phone first sends a preview of 640, 960 or 1600 pixels, shown at
  once, and the photo for the print follows in the background. Other cameras send the
  photo straight away.
- **Print and stitching: Standard, High or Maximum.** Standard makes the print and
  the saved image at 200 dpi (quicker to put together, send and share), High at
  300 dpi, Maximum at 600 dpi from the photos as the camera takes them (sharpest,
  slower). **Printers always get 300 dpi.**

### Guest experience

![The Guest experience page](images/mac-guests.png)

- **Photographer mode:** one photo, taken straight away with no countdown, for
  someone walking around with the booth.
- **Final preview:** the finished photo or GIF at the end, with its print and share
  buttons. **Show it for** 15 s, 30 s, 1 min, 2 min or 5 min, then back to the start
  screen once nobody touches the screen; **Never** waits for a guest to tap **Done**.
  **Save to a file automatically** (Android: **Save to the gallery automatically**)
  saves each one without anyone tapping Save. On iPad and iPhone, **Save to Photos
  automatically** adds each one to the photo library too (iOS asks for permission
  the first time).
- **Disclaimer:** a text each guest accepts before they start.
- **PIN lock:** at least 4 digits. Guests need it to leave the booth.

On Windows and Linux this page has only the **PIN lock** for now.

### Printing

The printer, **Copies** (1 to 4 sheets each time), **Print automatically** (as soon as
the print is ready; otherwise guests tap Print), **Prints per photo** and **Prints for
this event** (set it to the paper you have), the count printed so far with **Reset
count**, and **Print test**, which prints your layout with sample photos (test prints
aren't counted). See [Printers](#printers).

### Sharing

The **AirDrop** button (Mac) or **Share** button (iPad, iPhone, Android) on the result
screen, and where every photo is kept. Photo mode shares the print as a PNG; GIF and
boomerang share the animation as a GIF. Windows and Linux have no share button: use
**Save** on the result screen.

### All events

Every event as a card: **Open**, **Duplicate** or **Delete**. **New event** starts a
fresh one.

### About

The version, where things are saved, and **Experimental
features**. Turn on **Show experimental features** to try features still being
tested (for now, Direct Wi-Fi between a Mac and an iPhone). They may not work as
intended: don't rely on them at an event without trying them first.

## Cameras

On the **Camera** page, **Photos from** picks where the photos come from:

- **Mac:** **Camera | Companion**. Beside **Camera**, one menu lists the webcams, then
  the **cameras by USB**: **gphoto2 (most brands)** and **macOS (Canon, Nikon, Sony,
  Fujifilm)**.
- **iPad and iPhone:** **Webcam | Camera by USB | Companion**.
- **Android and Linux:** **Webcam | Camera by USB**.
- **Windows:** webcams only.

| | Webcam | Built-in camera | DSLR / mirrorless by USB |
|---|---|---|---|
| **Mac** | any | FaceTime camera | gphoto2 (most brands; BildBop offers to install it with Homebrew), or Canon, Nikon, Sony or Fujifilm through macOS's own camera support |
| **iPad, iPhone** | USB webcams and Android phones in webcam mode (iPad, iPadOS 17 or later) | front and back | Canon, Nikon, Sony or Fujifilm over USB-C (or Apple's camera adapter) |
| **Windows** | any | laptop camera | through the maker's webcam software (Canon EOS Webcam Utility, Sony Imaging Edge Webcam …), then picked as a webcam |
| **Linux** | any (Video4Linux2) | laptop camera | gphoto2 (`sudo apt install gphoto2`, most brands) |
| **Android** | USB webcams where the device supports them (Android 14 or later) | front and back | Canon, Nikon, Sony or Fujifilm over USB-C (or an OTG adapter) |

**Webcam settings:** the resolution (Automatic picks the best up to 1080p), **Mirror
the live view**, and **Rotation** for a camera mounted sideways or upside down.

**Flash.** When the camera in use has a flash (the back camera of a phone or tablet,
mostly), BildBop lights it from the last second of the countdown until the photo
is taken. Turn it off with **Camera › Flash**; the switch shows only for a camera with
a flash.

**A camera by USB** takes sharper photos. Its card shows the camera's state, a
**Refresh** button, **Focus** when the camera allows it, and the settings it shares
(greyed-out ones follow the camera's mode dial). **Live view** comes from the camera or
from a webcam; with a webcam, guests see the webcam and the camera only takes the
photos.

- **Canon:** set Image quality to a JPEG option (RAW + JPEG is fine). If it won't
  fire, it couldn't focus: switch the lens to MF.
- **Nikon:** nothing to set. Keep Image quality on a JPEG option.
- **Sony:** set the camera's USB connection to **PC Remote** before connecting.
- **Fujifilm:** turn on **USB tether shooting**. The live view comes from a webcam.
- Quit Image Capture, Photos and the maker's own app: only one app can use the camera.
- On Android, tap OK when it asks whether BildBop may use the camera.

Nikon, Sony and Fujifilm support hasn't been tried on those cameras yet. If one
misbehaves, send the log (`camera.log`, see [Where things are](#where-things-are)).

## A phone as the camera (BildBop Companion)

![The Camera page with Companion chosen](images/mac-camera-companion.png)

On a **Mac** or an **iPad**, a phone running **BildBop Companion** can take the
photos with its own camera, lenses and flash, and stream a sharp live view. It works
with **Android** (BildBop Companion 1.15, Android 13 or later) and **iPhone** (iOS
17 or later). Windows, Linux and Android booths can't use a phone camera yet.

### Set it up

1. Install and open BildBop Companion on the phone: the APK on Android, the `.ipa`
   on an iPhone (sideloaded the same way as BildBop). Both are in the
   [Download](#download) section.
2. In BildBop, open **Camera** and set **Photos from** to **Companion**.
3. Under **Phone**, choose **Android** or **iPhone**. Only phones of that kind are
   listed.
4. Under **Connect by**, choose the link. Only the links that work between this device
   and that phone are shown:

   | | Android | iPhone |
   |---|---|---|
   | **Mac** | USB cable, Wi-Fi, Bluetooth | USB cable, Wi-Fi (Direct Wi-Fi with experimental features on) |
   | **iPad** | USB cable, Wi-Fi, Bluetooth | Wi-Fi only |

5. Follow the numbered steps under it:
   - **USB cable, Android** (best: the sharpest, quickest live view, and no code):
     plug the phone in with a USB-C data cable, choose **USB cable** in the companion
     and turn on **USB tethering** (the companion has a button for it). An iPad needs
     tethering in **NCM** mode: see [Troubleshooting](#troubleshooting).
   - **USB cable, iPhone on a Mac** (best, no code): plug the iPhone in, tap **Trust**
     if it asks, and open the companion.
   - **Wi-Fi:** put the phone and the Mac or iPad on the same Wi-Fi network, choose
     **Wi-Fi** in the companion (an iPhone listens on Wi-Fi by itself), and type the
     **4-digit pairing code** the phone shows. Android phones and iPhones each have
     their own code field, so switching between them doesn't lose the code.
   - **Bluetooth** (Android only): choose **Bluetooth** in the companion and accept the
     pairing request on both devices the first time. It's slow: use it only when
     there's no cable or Wi-Fi, and keep **Booth preview** on Fast.
   - **Direct Wi-Fi (experimental, iPhone on a Mac):** the Mac can stay on another
     network. On the iPhone, keep Wi-Fi on but off any network, open the companion
     and type its code. The live view is less smooth. Shows only when **About ›
     Experimental features** is on.

When it connects, the card shows the phone's name. If several phones are found,
pick one under **Phone**.

### Using it

- **Lens:** Front, Fisheye (ultra-wide), Back and Zoom (telephoto), whichever the
  phone has, with every lens in the menu below.
- **Rotation:** Automatic follows the phone's sensor. For a phone on a stand, pick a
  fixed rotation: photos and video then stay upright even with the phone's screen
  locked.
- **Live view:** from the phone (HEVC video over the cable or Wi-Fi, a small picture
  over Bluetooth) or from a webcam. The card shows live figures: pictures a second,
  size, speed.
- **Live view quality:** High (1080p), Medium (720p) or Low (540p). Pick a lower one on
  a slow or busy Wi-Fi; photos keep their full quality.
- **Flash, exposure, photo size:** in the same card, sent to the phone. They are kept
  with the event and sent again each time the phone connects.
- **Photos:** with **Quick preview** on (Capture modes › Photo), the booth shows a
  quick preview at once and fetches the full photo in the background.

### Searching and reconnecting

- BildBop searches twice. If no phone turns up, it waits: press **Refresh**.
- A connected phone that drops (a cable pulled, Wi-Fi hiccup) is reconnected by
  itself, and a photo in transfer is picked up again.
- After a crash or a restart, BildBop goes back to the last phone it used.

### Limits

- An iPhone must keep the companion **open on its screen**: iOS stops the camera when
  the app is in the background or the phone is locked. Keep it charging. The
  companion keeps the screen on and dims it after 10 seconds without a touch; touch it
  to wake it. To stop guests leaving the app, tap **Set up Guided Access** in the
  companion and follow its three steps.
- An iPhone connects to an iPad over **Wi-Fi only**, and the iPhone app has no
  Bluetooth.
- An Android phone keeps working with its screen locked, as a camera service.
- After three wrong codes an Android phone pauses pairing for a while (longer each
  time) and, if it uses a random code, shows a new one: type the code on its screen
  and press **Refresh**.

## Bluetooth lights

LED strips around the booth can flash with each photo. Under **Camera › Bluetooth
lights**, press **Scan**, turn on the strips to use (one or more), then choose the
**flash colour** and **brightness**, and an optional **idle colour** shown dimmed
between photos. **Test flash** lights them for a second. They light up from the last
second of the countdown until the photo is taken, and a strip out of reach at that
moment is skipped: the photo never waits for it.

Supported controllers: BanlanX SP630E to SP64AE, SP611E, SP617E, SP620E, SP621E,
SP613E, SP614E, SP623E and SP624E, LED Hue (SP110E) and LED Chord (SP107E). Zengge /
LEDnet Bluetooth-mesh and Wi-Fi controllers are not supported. Bluetooth must be on,
and the app asks permission the first time. **Not available on Android yet.**

## Printers

| | How it prints | DNP photo printers (DS-RX1, DS-RX1HS, DI-RS1) |
|---|---|---|
| **Mac** | any printer in System Settings | by USB, with DNP's Mac driver or Gutenprint: BildBop picks the paper size and cuts 4 × 6 sheets into two 2 × 6 strips |
| **Windows** | any installed printer | by USB, with DNP's Windows driver: BildBop picks the paper by name; turn on the 2-inch cut in the printer's Printing preferences if the driver has no strip paper |
| **Linux** | any printer CUPS knows | by USB, with Gutenprint's DS-RX1 driver (`printer-driver-gutenprint`): paper size and strip cut as on the Mac |
| **iPad, iPhone** | AirPrint, over the network | not by USB (see below) |
| **Android** | Android's print window (Mopria or the maker's print service) | through a computer or print server sharing it on the network |

**iPad and iPhone can't use a printer plugged in by USB.** iPadOS and iOS print only
through AirPrint, and BildBop has no USB printer driver for them. A printer
connected straight to the iPad is never seen, whatever the cable or adapter. Put it on
the network instead:

- an **AirPrint print server** (DNP's Wireless Print Server or WCM Plus, AirCastPro,
  or a Raspberry Pi running CUPS), or
- a **Mac sharing the printer** (System Settings › General › Sharing › Printer
  Sharing).

AirPrint can't ask for the 2-inch cut, but a print server that offers 2 × 6 paper
(such as a DNP print server) can cut: with **Printing › Format** on **Automatic** or
**2 × 6 strips, cut**, BildBop sends one 2 × 6 strip, and the server prints it twice on
a 4 × 6 sheet and cuts it. Other printers get both strips on one uncut 4 × 6 sheet.
For a printer with an `ipp://` address, BildBop sends the print itself as a colour
JPEG, so it prints in colour; the iPad must be on the same network. On the iPad, **Choose printer…** sends prints straight to one printer; **Ask
each time** opens the print window for each print.

## Sharing and saving

Every saved, printed or shared photo is kept on the device (see below). On the result
screen guests can **AirDrop** (Mac) or **Share** (iPad, iPhone, Android), **Print** and
**Save**. **Guest experience › Final preview** can save each one automatically.

## Running the booth at an event

- **Set a PIN** (Guest experience). With a PIN, the booth can't be closed: the way out
  is **Exit** and the PIN. If the app is quit or crashes, it opens again on the locked
  booth.
- **Mac:** the booth fills the screen with the Dock and menu bar hidden. With a PIN it
  also turns off app switching, Force Quit, Hide and ⌘Q.
- **Android:** the booth hides the system bars, and Back does nothing in the booth.
- **iPad and iPhone:** the screen stays on while BildBop is open. To keep guests in
  the app, use iPadOS's own **Guided Access** (Settings › Accessibility).
- **Windows and Linux:** with a PIN the booth window can't be closed.
- Before guests arrive: check **Overview › Before guests arrive**, press **Print
  test**, and set **Prints for this event** to the paper you have.
- Keep phones, tablets and laptops on power.

## Where things are

| | Photos, prints and GIFs | Events and settings | Log (`camera.log`) |
|---|---|---|---|
| **Mac** | `~/Pictures/BildBop` | `~/Library/Application Support/BildBop` | with the settings |
| **iPad, iPhone** | Files › On My iPad (or iPhone) › BildBop › Photos | inside the app | Files › On My iPad (or iPhone) › BildBop |
| **Windows** | `Pictures\BildBop` | `%APPDATA%\BildBop` | with the settings |
| **Linux** | `~/Pictures/BildBop` (your desktop's Pictures folder) | `~/.config/bildbop` | with the settings |
| **Android** | Gallery › Pictures › BildBop | inside the app | `Android/data/com.gabb96.bildbop/files` |

The log records cameras, printers and crashes: attach it when something goes wrong.

## Troubleshooting

- **"Using the demo feed":** no webcam is chosen. Pick one on the Camera page, or press
  **Refresh** after plugging one in. On a Mac, iPad or iPhone, allow camera access
  when asked (or in the system's Privacy settings).
- **"No camera found" with a DSLR:** connect it by USB, turn it on, set its PC /
  remote mode if it has one, quit other photo apps, then press **Refresh**.
- **gphoto2 isn't installed** (Mac, Linux): the Camera page says so. On a Mac,
  **Install gphoto2** runs `brew install gphoto2` in Terminal; on Linux use your
  package manager. Then press **Check again**.
- **No phone found on Wi-Fi:** check both are on the same network, the companion is on
  Wi-Fi, and BildBop may use the local network (Mac: System Settings › Privacy &
  Security › Local Network; iPad: Settings › Privacy & Security › Local Network).
  Then press **Refresh**.
- **"The phone refused the pairing code":** type the code on the phone's screen now,
  check no other Mac or iPad is connected to it, then press **Refresh**.
- **Android phone on an iPad's cable isn't found:** USB tethering must be on and the
  cable must carry data. While it works, an **Ethernet** entry appears in the iPad's
  Settings. If it doesn't (many Samsung phones), the phone tethers in a mode iPadOS
  doesn't understand: in the companion open **Remote connection › USB cable ›
  Advanced USB settings** and turn on **Tethering for an iPad (NCM)**, then turn USB
  tethering off and on again. Some phones ignore it: use Wi-Fi with those. A Mac
  understands both modes.
- **Phone live view is black:** check **Live view** is set to the phone, not Webcam.
- **Phone live view lags:** use the cable or Wi-Fi rather than Bluetooth, and lower
  **Live view quality** on a busy Wi-Fi.
- **Strips print together on one sheet:** the printer's driver has no 2-inch cut. On
  Windows turn the cut on in the printer's Printing preferences; on Mac and Linux use
  Gutenprint's DS-RX1 driver (its "2x6*2" paper). On an iPad or iPhone, set
  **Printing › Format** to **2 × 6 strips, cut** with a print server that offers
  2 × 6 paper.
- **iPad prints come out grey:** put the iPad on the print server's network, so BildBop
  can send the print itself in colour; through AirPrint some print servers get grey
  pages. Check **Printing › Colour** is on **Colour**.
- **The iPad doesn't see my USB printer:** that's expected; see [Printers](#printers).
- **A save failed:** BildBop says so. Check there's space on the device.

## Feedback

Open an [issue](https://github.com/gabb96/bildbop-beta/issues) with your device,
system version, camera and printer, what you did and what happened. Screenshots and
the log (`camera.log`, see [Where things are](#where-things-are)) help a lot.
