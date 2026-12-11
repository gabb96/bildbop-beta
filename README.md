<img src="images/icon.png" width="96" align="right" alt="Shutterpop icon">

# Shutterpop (beta)

A free photo booth for **Mac, iPad, iPhone, Windows, Linux and Android**: photo strips,
GIFs and boomerangs, with a print layout editor, filters and looks, a guest mode with a
PIN lock, printing (DNP photo printers included) and sharing. No subscription.

This is a **beta**. Please tell us what works and what breaks (which cameras, printers
and devices you tried) in [Issues](https://github.com/gabb96/shutterpop-beta/issues).

☕ If Shutterpop made your event better, you can support it at
**[buymeacoffee.com/shutterpop](https://buymeacoffee.com/shutterpop)**: it keeps the app
free and pays for test cameras and printers.

![The overview page on the Mac](images/mac-overview.png)

| Print layout editor | The booth | A finished strip |
|---|---|---|
| ![Print layout](images/mac-layout.png) | ![Welcome screen](images/mac-welcome.png) | ![Result screen](images/mac-result.png) |

| iPad (portrait) | iPhone | Windows |
|---|---|---|
| ![iPad](images/ipad-portrait.png) | ![iPhone](images/iphone-overview.png) | ![Windows](images/windows-overview.png) |

## Download

From the [latest release](https://github.com/gabb96/shutterpop-beta/releases/latest):

| Device | File | Needs |
|---|---|---|
| Mac (Apple silicon) | `Shutterpop-mac.zip` | macOS 11 or later |
| iPad or iPhone | `Shutterpop.ipa` | iPadOS / iOS 16 or later, sideloaded ([how](#installing-on-ipad-and-iphone)) |
| Windows PC (Intel / AMD) | `Shutterpop-windows-x64.zip` | Windows 10 or 11, 64-bit |
| Windows on ARM (Snapdragon) | `Shutterpop-windows-arm64.zip` | Windows 11 on ARM |
| Linux PC (Intel / AMD) | `Shutterpop-linux-x64.tar.gz` | a desktop with X11 or Wayland and OpenGL; glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora 36 …) |
| Linux on ARM (Raspberry Pi 4 / 5 …) | `Shutterpop-linux-arm64.tar.gz` | the same, 64-bit |
| Android phone or tablet | `Shutterpop-android.apk` | Android 10 or later |

None of the apps comes from a store yet, so each system asks once whether to trust it:

- **Mac:** unzip, move Shutterpop to Applications, then right-click it › **Open** ›
  **Open**. (Or in Terminal: `xattr -dr com.apple.quarantine /Applications/Shutterpop.app`.)
- **iPad and iPhone:** see [Installing on iPad and iPhone](#installing-on-ipad-and-iphone) below.
- **Windows:** unzip anywhere and run `Shutterpop.exe`. If SmartScreen says
  "Windows protected your PC", choose **More info › Run anyway**. Nothing else to
  install. (Windows "N" editions need the Media Feature Pack for the camera.)
- **Linux:** unpack it (`tar xzf Shutterpop-linux-x64.tar.gz`) and run
  `Shutterpop/shutterpop`, or `Shutterpop/install.sh` to add it to your apps menu
  (in `~/.local`, no root needed). The file picker uses `zenity` or `kdialog`;
  for a webcam your user must be in the `video` group (most desktops already are).
- **Android:** open the `.apk` on the device and allow your browser or file app to
  install apps when asked (Settings › Apps › Special app access › Install unknown
  apps).

## Installing on iPad and iPhone

Shutterpop isn't on the App Store yet, so the `.ipa` is installed by *sideloading*: a
free tool on your computer signs it with your own Apple ID and puts it on the iPad.
You need a Mac or a Windows PC, a USB cable for the iPad or iPhone, and an Apple ID
(a free one works).

**With Sideloadly (Mac or Windows)**

1. Download and install [Sideloadly](https://sideloadly.io). On Windows, also install
   **iTunes** and **iCloud** from Apple's website (not the Microsoft Store versions):
   Sideloadly needs them to talk to the iPad.
2. Download `Shutterpop.ipa` from the [latest release](https://github.com/gabb96/shutterpop-beta/releases/latest).
3. Connect the iPad with the cable, unlock it, and tap **Trust** if it asks whether
   to trust this computer.
4. Open Sideloadly. Check that your iPad is picked under **iDevice**, drag
   `Shutterpop.ipa` onto the window, type your Apple ID email under **Apple account**
   and press **Start**. Enter your Apple ID password (and the two-factor code) when
   asked: Sideloadly sends them to Apple only, to get the signing certificate. If you
   prefer, use a second Apple ID made just for this.
5. When it says **Done**, the Shutterpop icon is on the iPad, but it won't open yet.
   On the iPad, go to **Settings › General › VPN & Device Management**, tap your
   Apple ID under *Developer App* and tap **Trust**.
6. **Developer Mode** (iPadOS / iOS 16 and later): go to **Settings › Privacy &
   Security › Developer Mode**, turn it on and let the iPad restart. After the
   restart, tap **Turn On** and enter your passcode. (The switch only appears once a
   sideloaded app is installed.)
7. Open Shutterpop and allow the camera when asked.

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

1. **All events › New event**, and give it a name (it can appear on the prints as `{event}`).
2. **Capture modes:** choose Photo, GIF and/or Boomerang, how many photos, the countdowns.
3. **Print layout:** start from a template or build your own: photos, text
   (`{event}`, `{date}`, `{time}`), stickers, emoji, your logo, a background image.
   Drag to place things; they snap to edges, centres and to the spacing between
   photos, and **Space evenly** spreads the photos out. Paper: 2 × 6 in strips,
   4 × 6 and 5 × 7 in prints either way round, 5 × 5 in square or a custom size;
   two strips per 4 × 6 sheet.

   **Your own design (Canva and the like):** **Import design…**, next to Templates at
   the top of the editor, picks your design as a PNG with a transparent background
   and the photo spaces left empty (in Canva: Download › PNG › Transparent
   background, a Pro option). No transparency? Fill the photo spaces with pure green
   (`#00FF00`) and download a PNG or JPEG. SVG works too; PDF doesn't. The empty
   spaces become photo slots, in reading order, and the design lies on top of the
   photos. The paper size comes from the design's shape. A design with no photo
   spaces becomes the background.

   **Your templates:** **Save as template** keeps the current layout under a name
   (photos, text, stickers and background). It then shows under **Templates › Your
   templates** for every event; × deletes one.

   **Stickers from the keyboard** (iPhone, iPad, Android): **+ Add › From keyboard**
   opens the emoji keyboard; tap one of your saved stickers (or an emoji) to put it on
   the layout.

   **Zoom:** pinch, or ⌘ / Ctrl + scroll, to zoom in on the page; scroll, drag with
   two fingers or drag the empty canvas to move around. The − / % / + buttons in the
   canvas's corner zoom too; the percentage goes back to the whole page.
4. **Look & filters:** a filter for everyone or a new one for each guest, or your own `.cube` LUT.
5. **Camera:** pick the camera and its picture size (see Cameras below).
6. **Guest experience:** a disclaimer each guest accepts, a PIN that guests need
   to leave the booth, photographer mode, and when to go back to the start screen.
7. **Printing** and **Sharing:** the printer, copies, printing automatically,
   limits per photo or per event; the AirDrop / Share button.
8. **Overview** checks everything; press **Start booth**. To leave the booth,
   press **Exit** (top right) and enter the PIN if one is set.

Every saved, printed or shared photo is also kept on the device (see *Where things are*).

## Cameras

| | Webcam | Built-in camera | DSLR / mirrorless |
|---|---|---|---|
| **Mac** | any | FaceTime camera | gphoto2 (`brew install gphoto2`, most brands), or Canon, Nikon, Sony or Fujifilm through macOS's own camera support |
| **iPad, iPhone** | USB webcams and Android phones in webcam mode (iPad, iPadOS 17+) | front and back | Canon, Nikon, Sony or Fujifilm over USB-C: shutter, ISO, aperture, shutter speed, exposure, white balance; live view on Canon, Nikon and Sony (Fujifilm: the webcam shows the live view) |
| **Windows** | any | laptop camera | through the maker's webcam software (Canon EOS Webcam Utility, Sony Imaging Edge Webcam, Nikon Webcam Utility …), then picked as a webcam |
| **Linux** | any (MJPEG or YUYV) | laptop camera | gphoto2 (`sudo apt install gphoto2`, most brands) |
| **Android** | USB webcams where the device supports them (Android 14+) | front and back | Canon, Nikon, Sony or Fujifilm over USB-C (or an OTG adapter): the same controls as the iPad |

**Flash.** On a phone or tablet, when the camera in use has a flash on its side
(the back camera, mostly), Shutterpop lights it from the last second of the
countdown until the photo is taken, so the camera has time to set its exposure.
Turn it off with **Camera › Flash**; the switch shows only for a camera with a flash.

For a Canon EOS on the Mac, iPad, iPhone or Android: set Image quality to a JPEG option
(RAW + JPEG is fine). If it won't fire, it couldn't focus: switch the lens to MF.
On Android, tap OK when it asks whether Shutterpop may use the camera; when the
camera is plugged in, Android also offers to open Shutterpop.

Other brands on the iPad, iPhone, Android or the Mac's built-in connection:

- **Nikon:** nothing to set. Photos come from the camera's memory, so keep
  Image quality on a JPEG option.
- **Sony:** set the camera's USB connection to **PC Remote** (in its USB
  connection menu) before connecting.
- **Fujifilm:** turn on **USB tether shooting** in the camera's connection
  settings. Live view then comes from the webcam: turn off "Live view from the
  camera" in Camera settings.

Nikon, Sony and Fujifilm support is new and hasn't been tried on those cameras
yet: please report how yours does, with the log attached (`camera.log`, see
*Where things are*).

## Bluetooth lights

LED strips around the booth can flash with each photo. Under **Camera › Bluetooth
lights**, press **Scan**, turn on the strips to use (one or more), then choose the flash
colour and brightness; **Test flash** lights them for a second. They light up from the
last second of the countdown until the photo is taken, whether or not the camera has a
flash, and go dark afterwards, or show a dim idle colour if you pick one. A strip that
is out of reach at the moment of the shot is skipped; the photo never waits for it.

Supported controllers: BanlanX SP630E to SP64AE, SP611E, SP617E, SP620E, SP621E,
SP613E, SP614E, SP623E and SP624E, LED Hue (SP110E) and LED Chord (SP107E). Zengge /
LEDnet Bluetooth-mesh and Wi-Fi controllers are not supported. Bluetooth needs to be
on, and the app asks permission the first time. Not on Android yet.

This is new and hasn't been tried with real strips yet: if you have one of these
controllers, please report whether it works.

## Printers

| | How it prints | Photo printers (DNP DS-RX1, DS-RX1HS, DI-RS1) |
|---|---|---|
| **Mac** | any printer in System Settings | install DNP's Mac driver or Gutenprint: Shutterpop picks the paper size and cuts 4 × 6 sheets into two 2 × 6 strips |
| **Windows** | any installed printer, through its own driver | install DNP's Windows driver: Shutterpop picks the paper by name; turn on the 2-inch cut in the printer's Printing preferences if the driver has no strip paper |
| **Linux** | any printer CUPS knows (the desktop's printer settings) | Gutenprint's DS-RX1 driver (`printer-driver-gutenprint`): Shutterpop picks the paper size and cuts strips, as on the Mac |
| **iPad, iPhone** | AirPrint, over the network only: a printer plugged in by USB is not seen | connect it to an AirPrint print server, or to a Mac sharing it (System Settings › General › Sharing › Printer Sharing); AirPrint can't ask for the cut |
| **Android** | Android's print window (Mopria or the maker's print service) | share it from a computer or print server on the network |

**iPad and iPhone can't use a printer plugged in by USB.** iPadOS and iOS print only
through AirPrint, which finds printers on the network, and they don't let apps drive a
USB printer themselves. A printer connected straight to the iPad or iPhone is never
seen, whatever the cable or adapter. Put it on the network instead: an AirPrint print
server (DNP's Wireless Print Server or WCM Plus, AirCastPro, or a Raspberry Pi running
CUPS), or a Mac sharing it. Strips then come out uncut, two on one 4 × 6 sheet.
Direct USB printing to DNP printers is planned for iPads with an M-series chip (M1 or
later): they are the only iPads that allow an app its own USB printer driver.

Printing → **Test print** prints the current layout with sample photos.

## Where things are

| | Photos, prints and GIFs | Events and settings | Log (`camera.log`) |
|---|---|---|---|
| **Mac** | `~/Pictures/Shutterpop` | `~/Library/Application Support/Shutterpop` | with the settings |
| **iPad, iPhone** | Files › On My iPad (or iPhone) › Shutterpop › Photos | inside the app | Files › On My iPad (or iPhone) › Shutterpop |
| **Windows** | `Pictures\Shutterpop` | `%APPDATA%\Shutterpop` | with the settings |
| **Linux** | `~/Pictures/Shutterpop` (your desktop's Pictures folder) | `~/.config/shutterpop` | with the settings |
| **Android** | Gallery › Pictures › Shutterpop (and the app's own folder) | inside the app | `Android/data/com.gabb96.shutterpop/files` |

The log records cameras, printers and crashes: attach it to your issue when
something goes wrong.

## Feedback

Open an [issue](https://github.com/gabb96/shutterpop-beta/issues) with your device,
system version, camera and printer, what you did and what happened. Screenshots and
the log help a lot.
