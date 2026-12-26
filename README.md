<p align="center">
  <img src="assets/readme/cover.webp" width="100%" alt="Tiny Printer: stickers, cards and QR codes on a tiny printer, from your Mac. The name is printed on a long strip of tape, below it are a torn-off note, a cat sticker, a thank-you card, a QR code and a birthday card">
</p>

<p align="center"><a href="#install"><img src="assets/readme/install.png" width="50%" alt="Install on your Mac: macOS 14 or newer, from source"></a><a href="https://buymeacoffee.com/remdee13"><img src="assets/readme/coffee.png" width="50%" alt="Buy me a coffee"></a></p>

<h1 align="center">Tiny Printer</h1>

<p align="center">
  <b>English</b> · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-1d1d1f?logo=apple&logoColor=white" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Swift-5.10%2B-F05138?logo=swift&logoColor=white" alt="Swift 5.10+">
  <img src="https://img.shields.io/badge/UI-SwiftUI-0A84FF" alt="SwiftUI">
  <img src="https://img.shields.io/badge/Bluetooth-LE-0082FC?logo=bluetooth&logoColor=white" alt="Bluetooth LE">
  <img src="https://img.shields.io/badge/paper-57%20mm-F2609A" alt="57 mm paper">
  <img src="https://img.shields.io/badge/languages-6-FF8A5B" alt="6 languages">
  <img src="https://img.shields.io/badge/tests-30%20passing-34C759" alt="30 tests passing">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-8E8E93" alt="MIT license"></a>
</p>

<p align="center"><b>A cheap Bluetooth thermal printer becomes a regular Mac printer.</b></p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#cli">CLI</a> ·
  <a href="#development">Development</a>
</p>

<p align="center">
  <img src="assets/readme/app.webp" width="100%" alt="The Tiny Printer window in light and dark mode: modes on the left, the tape coming out of the printer in the middle, the card template gallery on the right">
</p>

Cheap 57 mm Bluetooth LE thermal printers (HOMIN, the “cat printers” and their relatives) only print from their own phone apps. **Tiny Printer** turns one into a regular Mac printer: lay out a sticker in a window with a live preview of the tape, or print from ⌘P in any app, from the menu bar or from the terminal.

## Real prints

<p align="center">
  <img src="assets/readme/prints.webp" width="100%" alt="Real output of the app: a “Thanks!” card, a QR code with a caption, a “Don’t forget to feed the cat!” note, a cat sticker with a cut-out outline, a framed “Spices” label and a dithered app icon">
</p>

<sub>Not mockups: this is the renderer’s output, `tinyprint … --preview out.png`, 1-bit at 203 dpi, exactly what goes to the printer.</sub>

## Features

<p align="center">
  <img src="assets/readme/modes.svg" width="100%" alt="Four modes: Cards ⌘1, Labels ⌘2, QR Codes ⌘3, Photo ⌘4">
</p>

- **Cards**: notes, little greeting cards and stickers. 9 templates with live previews (taped note, to-do list, birthday, thanks, love, New Year, coupon, stickers), 13 frames, decorations, calligraphy fonts, a cut-out outline for stickers, several copies in a row.
- **AI pictures**: describe a picture in words (“a kitten asleep on a book”) or redraw your photo as a sticker. Drawn by OpenAI (GPT Image) or Google (Gemini / Imagen) with your own API key, in styles that suit thermal paper: outline, woodcut, silhouette, pixel art… Every picture shows its estimated cost, and Settings keep a running total.
- **Labels**: stickers in any font, including long labels that run along the tape for folder spines and cables.
- **QR codes**: a link, text or Wi‑Fi network, with a caption on top or to the side.
- **Photos**: black-and-white with dithering (Atkinson, Floyd–Steinberg, Bayer), brightness, contrast, gamma and sharpness.
- **“Tiny Printer” system printer**: shows up in ⌘P of Safari, Preview, Pages and any other app. Paper sizes 57×20…150 mm plus custom.
- **Print the clipboard** (⇧⌘P or the menu bar): a link becomes a QR code, text becomes a label, an image becomes a photo.
- **Six languages**: English, Русский, Deutsch, Español, Français and 简体中文. The app follows the macOS language, or pick one in **Settings → General → Language**.
- **Light and dark mode**: follows the system or set it by hand in **View → Appearance**.
- **No printer needed**: jobs can be saved as PNG files, handy for checking layouts without hardware.

### The window

| Where | What’s there |
|---|---|
| Left | Modes (⌘1…⌘4) and the printer card: status, battery, connection, test print |
| Middle | The tape comes out of the printer slot; zoom “Fit” or 50…300 %, drop pictures right onto the tape; paper (sticker / receipt) and number of copies at the bottom |
| Right | Layout settings (⌃⌘I to hide). Cards have four tabs: Templates, Picture, Text, Design |
| Top | **Print** (⌘P) |

## Install

You need macOS 14+ and Xcode or the Command Line Tools (`xcode-select --install`).

```bash
git clone https://github.com/RemDee13/Tiny-Printer.git && cd Tiny-Printer
scripts/build-app.sh --install     # → /Applications/TinyPrinter.app and ~/.local/bin/tinyprint
```

Then open **Settings (⌘,)**:

1. **Printer → Print to:** “Bluetooth printer”.
2. Turn the printer on, **disconnect it from your phone** (a BLE printer keeps a single connection) and click **Connect**, here or on the printer card at the bottom left.
3. **General → Printing from Other Apps → Add**: macOS gets a “Tiny Printer” printer (no password, this Mac only).
4. For AI pictures: **AI** → paste your OpenAI or Google key.

Settings tabs: **Printer** (connection, nearby devices, protocol), **General** (appearance, language, paper, density, system printer, documents), **AI** (key, model, spending), **Log** (jobs and the Bluetooth exchange).

## How it works

<p align="center">
  <img src="assets/readme/how-it-works.svg" width="100%" alt="Jobs come from the app window, from ⌘P in any app, from the menu bar and from the terminal; Tiny Printer turns them into 1-bit 203 dpi images and sends them to the thermal printer over Bluetooth LE or saves PNG files">
</p>

```
Any app ⌘P → CUPS → ipp://localhost:8613 (ippeveprinter from macOS)
   → ipp-handler.sh → POST http://127.0.0.1:8614/print (PDF) → Tiny Printer.app
   → render at 203 dpi → 1 bit (threshold or dithering) → driver → Bluetooth LE
```

- macOS has no driver for BLE printers, so the app runs `ippeveprinter`, the IPP Everywhere emulator that ships with macOS, on `localhost` only and without announcing it on the network. CUPS hands it a PDF of the right size.
- Only the app holds the Bluetooth connection (it has its own macOS permission); the CLI and system printing talk to it through a local API on `127.0.0.1:8614`.
- If the app is closed, jobs wait in the macOS print queue.

### Protocols

Detected automatically from the device name, or, when the name says nothing, from the reply to a harmless status request (the paper doesn’t move). You can also pick the protocol by hand: **Printer → Protocol**.

| Family | Vendor app | GATT | Status |
|---|---|---|---|
| Cat printer `51 78` (GB0x, GT0x, MX0x, X6h, YT01…) | Tiny Print, iPrint | AE30 / AE01 / AE02 | bytes checked against captures |
| MXW01 / V5X `22 21` | Fun Print, iBleem | AE30 / AE01 / AE03 | implemented |
| Phomemo M02 / T02 | Phomemo | FF00 / FF02 | implemented |
| Luck Jingle `10 FF` | Luck Jingle | FF00 / FF02 | implemented |
| ESC/POS (18F0, ISSC, Gprinter; YHK) | various | — | implemented |

> [!WARNING]
> The drivers follow the sources of open projects (NaitLee/Cat-Printer, rbaron/catprinter, TiMini-Print, MXW01-catprinter, phomemo-tools and others) and **have not been tested on a real printer yet**. First run with a device: Settings → Printer → Connect → Test Print. If something is off, use Settings → Log → “Copy” (it has the GATT profile and the exchange).

### Privacy

- API keys live only in the macOS Keychain: not in preferences, not in files, not in this repository.
- AI requests go straight to OpenAI or Google; the app makes no other network requests.
- Both local services (IPP and the API) listen only on `127.0.0.1` / `::1`, so nothing on the network can reach them.
- AI pictures and the spending log are kept in `~/Library/Application Support/TinyPrinter/`.

## CLI

```bash
tinyprint status
tinyprint log                                      # log and GATT profile of the connected printer
tinyprint text "Spices" --along                    # a label along the tape, full width
tinyprint text "Top shelf\ncereal" --size 20
tinyprint qr "https://example.com" --caption "Website" --side --length 30
tinyprint image photo.jpg --dither atkinson --rotate
tinyprint file doc.pdf --mode text --trim
tinyprint card --preset birthday --image cake.png  # a card from a template; tinyprint card --list shows them all
tinyprint card --preset sticker --image cat.png --repeat 3
```

Add `--preview out.png` to any command to save the picture instead of printing; it works without the app running. The CLI speaks the same language as the app.

## Development

```bash
swift build && swift test          # 30 tests: protocols, QR, PDF, cards and sticker outline, OpenAI/Gemini requests, translations
scripts/build-app.sh               # build/TinyPrinter.app (Apple Development signing, so macOS remembers the Bluetooth permission)
scripts/check-localization.sh      # UI strings in the code that have no translation yet
swift scripts/make-icon.swift Resources/AppIcon-1024.png   # the icon (then iconutil → Resources/AppIcon.icns)
```

| Folder | What’s inside |
|---|---|
| `Sources/TinyPrinterKit` | Rendering, dithering, cards, AI client, drivers, BLE transport |
| `Sources/TinyPrinterApp` | The SwiftUI app, local API, system printer |
| `Sources/tinyprint` | CLI |
| `Resources/Localization` | Translations: `<lang>.lproj/Localizable.strings`, keyed by the Russian source strings |
| `Tests/TinyPrinterKitTests` | Tests for protocols, rendering, cards and translations |
| `assets/readme` | Pictures for this README |

To remove the system printer: **Settings → General → “Remove”** (or `lpadmin -x Tiny_Printer`).

## Acknowledgements

The printer protocols were worked out by the people behind [NaitLee/Cat-Printer](https://github.com/NaitLee/Cat-Printer), [rbaron/catprinter](https://github.com/rbaron/catprinter), [Dejniel/TiMini-Print](https://github.com/Dejniel/TiMini-Print), [jeremy46231/MXW01-catprinter](https://github.com/jeremy46231/MXW01-catprinter), [MaikelChan/CatPrinterBLE](https://github.com/MaikelChan/CatPrinterBLE), [velikodniy/meowprint](https://github.com/velikodniy/meowprint), [vivier/phomemo-tools](https://github.com/vivier/phomemo-tools) and WerWolv’s write-up. Tiny Printer is an independent Swift implementation of what they documented.

## Support

If Tiny Printer is useful to you, you can buy me a coffee.

<p align="center"><a href="#install"><img src="assets/readme/install.png" width="50%" alt="Install on your Mac: macOS 14 or newer, from source"></a><a href="https://buymeacoffee.com/remdee13"><img src="assets/readme/coffee.png" width="50%" alt="Buy me a coffee"></a></p>

## License

[MIT](LICENSE)
