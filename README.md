<p align="center"><img src="docs/logo.png" width="120" alt="Rexar Studio logo"></p>
<h1 align="center">Rexar Studio</h1>
<p align="center"><b>Animated badges, banners and stickers</b><br><a href="README.ar.md">العربية</a> · <a href="https://rexar.net">rexar.net</a> · <a href="https://forum.rexar.net">Community</a></p>

<p align="center">
<img src="docs/examples/badge-gold.gif" alt="Gold badge">
<img src="docs/examples/badge-verified.gif" alt="Verified badge">
<img src="docs/examples/badge-seal.gif" alt="New seal">
<img src="docs/examples/badge-neon.gif" alt="Neon frame">
<img src="docs/examples/badge-lights.gif" alt="Lights frame">
<img src="docs/examples/badge-fire.gif" alt="Fire frame">
</p>
<p align="center"><img src="docs/examples/banner-sale.gif" alt="Sale banner"></p>
<p align="center">
<img src="docs/examples/sticker-morning.gif" width="100" alt="Good morning">
<img src="docs/examples/sticker-friday.gif" width="100" alt="Blessed Friday">
<img src="docs/examples/sticker-coffee.gif" width="100" alt="Welcome">
<img src="docs/examples/sticker-congrats.gif" width="100" alt="Congratulations">
<img src="docs/examples/sticker-love.gif" width="100" alt="I love you all">
<img src="docs/examples/sticker-laugh.gif" width="100" alt="Laughing">
</p>

Rexar Studio is a Windows program for making animated badges, ad banners, social posts and phone stickers. Pick a size, start from a ready design, type your text, choose how it moves, and export. Every picture above was made with it, and each badge is under 50 KB.

## Download

### Install with one command (easiest)

Open PowerShell from the Start menu, paste this command and press Enter. It downloads the latest version from this page, checks that the file matches the original, then opens it.

```powershell
$ProgressPreference='SilentlyContinue'; $u='https://github.com/rexarsystems/RexarStudio/releases/latest/download'; $f="$env:TEMP\Rexar-Studio-Setup.exe"; iwr "$u/Rexar-Studio-Setup.exe" -OutFile $f -UseBasicParsing; iwr "$u/SHA256.txt" -OutFile "$f.txt" -UseBasicParsing; if ((Get-Content "$f.txt") -match (Get-FileHash $f).Hash) { & $f } else { 'File does not match, do not open it' }
```

### Or download it in your browser

**[Download Rexar Studio for Windows](https://github.com/rexarsystems/RexarStudio/releases/latest/download/Rexar-Studio-Setup.exe)** · [What's new in each version](../../releases)

Windows may show an "unknown publisher" message, because the program is new and does not carry a Windows publisher certificate yet.

## What it does

- **Ready sizes:** forum badges and ranks, standard ad banners, stories and posts, or any size of your own.
- **Real Arabic and English:** letters join correctly, and the whole program flips between right-to-left and left-to-right.
- **Drawing library:** 48 drawings of people, faces, animals, nature, sky and things. Change their colour and add a white outline.
- **Phone stickers:** ready animated designs for WhatsApp and Telegram. WhatsApp packs open on Android with the Sticker Maker app; Telegram stickers are added through the Stickers bot, with the steps shown in the program.
- **Motion:** entrances, exits and looping effects for each item, set on a simple timeline.
- **12 frames, 8 of them animated:** shine, fire, electric, neon, rainbow, lights, stars and candy stripes.
- **Maximum file size:** type the limit of your forum or ad network, and colours and motion are reduced only as much as needed to fit.
- **Export:** GIF, WebP, APNG, or a still PNG, then share with one of the buttons.
- **Private:** no account and no upload. The program only connects to check for updates, and you can turn that off.

## Screenshots

![Home](docs/screenshots/home-en.png)

![Editor](docs/screenshots/editor-en.png)

![Drawing library, in Arabic](docs/screenshots/drawings-ar.png)

## Safe downloads

- Download only from this page or from links on [rexar.net](https://rexar.net).
- Updates are digitally signed. The program refuses any update that was not signed by Rexar Systems, and warns you if its own file was changed.
- Each release comes with a `SHA256.txt`. To check your file in PowerShell:

```powershell
Get-FileHash .\Rexar-Studio-Setup.exe
```

## Project files (`.rex`)

Rexar Studio saves editable projects as `.rex` files. [What is inside a `.rex` file](docs/rex-format.md) describes the format, with a JSON Schema.

## Questions and ideas

Join us on the [Rexar forums](https://forum.rexar.net).

---

© 2026 Rexar Systems. All rights reserved. This repository holds downloads and information only; Rexar Studio is not open source.
