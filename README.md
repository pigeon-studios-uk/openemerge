<div align="center">
  <img src=".github/banner.png" alt="OpenEmerge by Pigeon Studios" width="100%" />

  <h1>OpenEmerge</h1>

  <p><strong>Look through EmergeNYC, see any vehicle in 3D, and make your own mods.</strong><br />
  Free for Windows. Unofficial. No account, no ads.</p>

  <p>
    <a href="https://github.com/pigeon-studios-uk/openemerge/releases/latest"><img src="https://img.shields.io/github/v/release/pigeon-studios-uk/openemerge?label=release&color=2ea043" alt="Latest release" /></a>
    <a href="https://github.com/pigeon-studios-uk/openemerge/releases"><img src="https://img.shields.io/github/downloads/pigeon-studios-uk/openemerge/total?label=downloads&color=d0342c" alt="Downloads" /></a>
    <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white" alt="Windows 10 and 11" />
    <a href="https://pigeonstudios.co.uk/legal/app-licence/"><img src="https://img.shields.io/badge/licence-Free%20App%20Licence-6f42c1" alt="Licence: Free App Licence" /></a>
    <a href="https://discord.gg/2NFVWEUmDF"><img src="https://img.shields.io/badge/support-Discord-5865F2?logo=discord&logoColor=white" alt="Discord support" /></a>
  </p>

  <p>
    <a href="https://github.com/pigeon-studios-uk/openemerge/releases/latest"><strong>Download</strong></a> ·
    <a href="#features">Features</a> ·
    <a href="#getting-started">Get started</a> ·
    <a href="#updating">Updating</a> ·
    <a href="#faq">FAQ</a> ·
    <a href="https://pigeonstudios.co.uk/apps/openemerge/">Website</a> ·
    <a href="https://github.com/pigeon-studios-uk/openemerge/blob/main/CHANGELOG.md">Changelog</a> ·
    <a href="https://discord.gg/2NFVWEUmDF">Support</a>
  </p>

  <img src=".github/screenshots/model.png" alt="A fire engine open in the 3D window, with its parts and their triangle counts" width="100%" />
</div>

---

## Features

### Look

- **The whole game in one explorer.** Vehicles, world, textures, sounds and files, with a list, tags, favourites and a search over everything.
- **Any vehicle in 3D.** Turn it, open its parts, measure it, see its triangle count, and see it in any livery you have installed.
- **It starts by only looking.** Nothing can be changed until you turn on **Edit mode**.

### Make

- **Replace pictures** with your own, or open yours in a program such as Photoshop and see it change as you save.
- **Edit mod files** in a code editor that knows every field of all 24 mod types in the official mod kit (1.2.0), suggests them as you type, and points out mistakes.
- **Create a mod** from 24 types, from sirens and liveries to calls and scripts. The app makes the folder and tells you what to do next.
- **Warning lights, sirens and calls without code.** Three editors with buttons instead of text. Lights and sirens run on a truck in 3D, on a street from the game.
- **Find out why it doesn't work.** The app looks inside your Unity build, starts the game with your mod in test mode, and shows what the game said about it.
- **See which mods clash**, switch them on and off, and keep sets of them.
- **Share it** on the Steam Workshop through the Steam app you're signed in to, or as one zip. The app checks it against the game's rules first.
- **Check, export and install** your mod. Everything goes into your own mod, and the game's files are never changed.

### And

- **100 loading screens to collect**, all pixel art from 1998: fire, police and ambulance calls, with a few surprises. 14 more only turn up on the right day of the year.
- **Three looks:** it starts light or dark, the same as Windows, and you can choose Light, Dark or 98 Mode in Options.
- **Works from the keyboard**, with bigger text, high contrast and less movement when you want them.
- **Updates inside the app**, when you choose.

<table>
  <tr>
    <td width="50%"><img src=".github/screenshots/explorer.png" alt="The explorer: folders of vehicles on the left, and the ladders in a list" /></td>
    <td width="50%"><img src=".github/screenshots/checker.png" alt="The code editor with a siren file open, pointing out a wrong word and a misspelt field" /></td>
  </tr>
  <tr>
    <td align="center"><sub>The explorer</sub></td>
    <td align="center"><sub>The code editor finding mistakes</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/screenshots/98-mode.png" alt="A police car in the 3D window in 98 Mode" /></td>
    <td width="50%"><img src=".github/screenshots/loading.png" alt="Six of the pixel-art loading screens, from a building fire to New Year's Eve" /></td>
  </tr>
  <tr>
    <td align="center"><sub>98 Mode</sub></td>
    <td align="center"><sub>Six of the loading screens</sub></td>
  </tr>
</table>

## What it won't do

OpenEmerge shows you the game's files, but it isn't for copying them. You can save textures, from the game or from a mod, as pictures to paint on, after a warning that says who made them. If you make mods, one tick in the Mod creator turns this off for yours. Models and sounds can't be saved. Please don't put other people's work in your mods without asking them.

## Requirements

| Requirement | Notes |
|---|---|
| Windows 10 or 11, 64-bit | No .NET to install |
| EmergeNYC | Your own copy. It doesn't have to be running |
| Microsoft Edge WebView2 | Already part of Windows 11, and of most copies of Windows 10. It draws the models |
| About 200 MB of space | The app is one file, and keeps its list of the game's files beside your settings |

## Getting started

1. **Download** `OpenEmerge.exe` from the [latest release](https://github.com/pigeon-studios-uk/openemerge/releases/latest).
2. **Open it.** It's one file, so there's nothing to unzip. The app isn't code-signed, so Windows SmartScreen may say it "protected your PC". Choose **More info**, then **Run anyway**.
3. **Accept the terms**, then choose **Install** or **Just run it**. Installing needs no administrator, and gives you a Start menu entry. You can delete the file you downloaded afterwards.
4. **Check the folders.** It usually finds EmergeNYC by itself.

To make something, turn on **Edit mode**, choose **New mod**, then open a vehicle.

<details>
<summary><strong>Checking your download (optional)</strong></summary>

<br />

Each release has a `.sha256` file next to the app. In PowerShell, in the folder you downloaded to:

```powershell
Get-FileHash .\OpenEmerge.exe -Algorithm SHA256
```

It should match the one on the release page exactly. If it doesn't, delete the file and download it again from here.

</details>

## Updating

The app looks for a new version when it starts and every six hours. When there is one you can read what changed, download it while you work, and choose to restart now or let it go in when you close the app. It checks the download against the published checksum first. If a new version won't start, the old one comes back by itself. Your settings and mods are kept.

You can turn the check off in **Tools > Options**.

## Data and privacy

**The app sends nothing to Pigeon Studios.** It has no accounts, ads, analytics or tracking. The only place it goes online by itself is GitHub, to look for a new version. Settings stay on your PC in `%LOCALAPPDATA%\OpenEmerge`, and your mods in `Documents\EmergeNYC\Mods`. The [Privacy Notice](https://pigeonstudios.co.uk/legal/openemerge-privacy/) has the details.

## FAQ

**Is it really free?**
Yes. There's no paid version and there won't be one.

**Is it made by the developers of EmergeNYC?**
No. It's an unofficial tool, and not made or approved by FlipSwitch Games.

**Does it change my game?**
No. It only opens the game's files to read them. Your mods go in your mods folder, where the game looks for them.

**Can I save the game's models or textures with it?**
Textures, yes, in Edit mode, so you can paint your own livery on them. It works for the game's textures and for those in mods you have installed. They still belong to whoever made them, so don't share the originals, and ask a mod's maker before you share anything made from theirs. Models and sounds can't be saved.

**Why does a truck say "Not recommended"?**
The game's official mod kit advises 300,000 triangles or fewer for a vehicle, to keep big fires running smoothly. Some of the game's own trucks have more. The warning is there for models you make.

**Does it work on Mac or Linux?**
No, only Windows.

**Is it open source?**
No. The app is free, but the source code is private. This repository holds the releases, the changelog and the legal documents.

**Can I share it?**
Please share the link to this page, not the file. That way everyone gets the real, latest version.

## Uninstalling

**If you installed it:** open Windows Settings, then Apps, find OpenEmerge and choose Uninstall. It asks whether to delete your settings too.

**If you just ran it:** delete `OpenEmerge.exe`. To remove what it kept too, delete `%LOCALAPPDATA%\OpenEmerge` and `%TEMP%\.net\OpenEmerge`. Your mods in `Documents\EmergeNYC\Mods` stay until you delete them.

## Support

- **Ask a question or suggest an idea** in our [Discord](https://discord.gg/2NFVWEUmDF).
- **Report a bug** with a [bug report](https://github.com/pigeon-studios-uk/openemerge/issues/new/choose). Include your version, from **Help > About**. Issues are public, so don't post anything private.
- See [pigeonstudios.co.uk/support](https://pigeonstudios.co.uk/support/) for more.

The game's developers can't help with OpenEmerge, so please don't ask them.

## Security

Please don't report vulnerabilities in public issues. Use **Report a vulnerability** in this repository's **Security** tab, or follow our [Security Policy](https://github.com/pigeon-studios-uk/.github/blob/main/SECURITY.md).

## Licence

OpenEmerge is free, and licensed to you under the **[Free App Licence](https://pigeonstudios.co.uk/legal/app-licence/)** (also in [LICENSE.md](https://github.com/pigeon-studios-uk/openemerge/blob/main/LICENSE.md)). In short: use it for free and share the link, but don't sell it, pass the file on, or take it apart. The full version is what counts. Using the app also means accepting its [Terms of Use](https://pigeonstudios.co.uk/legal/openemerge-terms/). Software by others keeps its own licence: see the [third-party notices](https://github.com/pigeon-studios-uk/openemerge/blob/main/THIRD-PARTY-NOTICES.md).

---

<sub>Developed by [Pigeon Studios](https://pigeonstudios.co.uk/). Not affiliated with, made by or endorsed by FlipSwitch Games, the City of New York or any of its departments. EmergeNYC and the vehicles shown belong to their owners.</sub>

<sub>© Pigeon Studios</sub>
