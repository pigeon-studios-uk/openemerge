# OpenEmerge Privacy Notice

> This notice explains how **OpenEmerge** ("**the app**"), our free Windows app for EmergeNYC, handles information. It sits under our main [Privacy Policy](https://pigeonstudios.co.uk/legal/privacy/), which covers our website, our Discord server, and anything you send us. The short version: **the app doesn't send us anything.** What it keeps stays on your PC. The only place the app itself goes online is GitHub, to look for a newer version, and you can turn that off.

This is the first version, for app version 2.2.1.

## 1. Who we are

The app is made by the sole trader who trades as Pigeon Studios ("**we**", "**us**", "**our**"), based in England. Email: pigeon@pigeonstudios.co.uk (put "OpenEmerge privacy" in the subject). Our full details are on our [Trader Information](https://pigeonstudios.co.uk/legal/trader-information/) page.

## 2. The short version

- No account, no sign-in, no advertising, no analytics and no tracking.
- We don't receive your settings, your mods, crash reports, or anything about how you use the app.
- The app asks GitHub for the newest version when it starts and every six hours while it's open. You can turn that off.
- The app never asks for your Steam password. To upload a mod, it uses the Steam program that's already signed in on your PC.
- You can delete everything the app keeps (section 5).

## 3. What the app keeps on your PC

**In `%LOCALAPPDATA%\OpenEmerge`:**

- **`settings.json`:** your choices in the app. That includes where the game and your mods are, the program you use for pictures, your theme and accessibility choices, window size, favourites, tags, recently opened mods, the last folder you had open, which loading screens you've seen, your update choices, which version of our terms you accepted, the author name you last put on a new mod, which of your mods you said were made without AI, and for each mod you upload, its version, the date and a fingerprint of its files, so the app can tell you when it has changed. If you use SteamCMD to upload, it also keeps where SteamCMD is and the Steam account name you type. A folder path can include your Windows user name.
- **`bundles.index`:** a list of what's in the game's files, so the app starts faster. It has nothing about you.
- **`Recovery`:** copies of a mod you're working on, in case the app or your PC stops. They're removed when you save or close normally.
- **`Painting`:** copies of your mod's pictures that you opened in another program from the app. They stay there until you delete them.
- **`Update`:** a new version while it's being downloaded and until it's installed.
- **`Workshop`:** a copy of each mod you upload to the Steam Workshop, made ready for Steam. It's removed when the upload is done. If you use SteamCMD, it stays until you delete it.
- **`Browser`:** files Microsoft's WebView2 keeps to draw models and play sounds, such as a cache.

**In your mods folder** (`Documents\EmergeNYC\Mods`, unless you choose another): the mods you make or install. A mod can hold the name you give as its author, and anything else you put in it. If you share a mod, people who get it can see that.

**Where the app is:** if you installed it, `%LOCALAPPDATA%\Programs\OpenEmerge`, with a Start menu shortcut, a desktop shortcut if you chose one, and an entry in Windows' list of installed apps with the version and the date you installed it. If you just run it, it's wherever you put it. Either way, that's `OpenEmerge.exe` itself and, for a short time around an update, the version before it and a small note that an update is under way.

**In `%TEMP%\.net`**, in a folder with the same name as the app's file, normally `OpenEmerge`: a few of the app's own program parts, which Windows needs as separate files to run it. They hold nothing about you. After an update, the app deletes the ones from older versions.

## 4. What the app reads

The app reads these things on your PC. It uses them there and doesn't send them anywhere:

- **The game's files**, to show you what's in them. The app never changes them.
- **Your mods folder and the game's Steam Workshop folder**, to list and open mods.
- **Where Steam is installed**, from Windows, and Steam's list of library folders, to find the game.
- **Whether Steam is running and who is signed in**, when you open the Mod creator and while it's open. The app reads this from Windows and from Steam's own list of accounts on this PC. It shows your Steam name at the top of the window, and can fill in your account name if you use SteamCMD. It doesn't read your password, friends, playtime or messages.
- **A few Windows settings**, so the app looks right: light or dark, text size, high contrast and whether animations are off.
- **Files you choose**, such as a picture you add to a livery or a mod folder you open.
- **The clipboard** only when you paste. The app puts something on it only when you choose a **Copy** button or command.

It doesn't use your camera, microphone, location or contacts, and it doesn't look through your other files.

## 5. Keeping or deleting it

Anyone who can use your Windows account may be able to read these files.

**How long it's kept.** The app has no time limit on what it keeps: apart from recovery copies and update files, it stays on your PC until you change it or delete it. Deleting `OpenEmerge.exe` doesn't delete the files in `%LOCALAPPDATA%\OpenEmerge`, or your mods.

**To delete everything if you installed it**, close the app and uninstall it in Windows Settings, and tick the box to delete your settings and the rest too.

**To delete everything if you just run it**, or to do it by hand, close the app, then delete the folders above and `OpenEmerge.exe`. Delete a mod from your mods folder only if you don't want it any more.

## 6. When the app goes online

- **GitHub (api.github.com and github.com).** When the app starts, every six hours while it's open, and when you choose **Check for updates**, it asks GitHub for our newest releases. GitHub sees your IP address and the app's version, and nothing about your mods, your game or you. Turn the automatic check off in **Tools → Options → General**. When you choose **Download**, or if you've turned on downloading new versions by itself, the app downloads the new version and its checksum from our release page, which hands the download to GitHub's own file servers. GitHub sees the same, and which version was downloaded. Nothing is installed until you choose it.
- **Microsoft WebView2.** Models and sounds are shown with WebView2, a part of Windows made by Microsoft. The app only gives it pages and files from your own PC, and blocks it from opening websites. Microsoft may collect diagnostic information about WebView2 itself, depending on your Windows privacy settings.
- **Steam.** If you choose **Run EmergeNYC** or **Check the game's files with Steam**, the app asks the Steam program on your PC to do it. What Steam then sends to Valve is between you and Valve.
- **The Steam Workshop.** If you press **Upload** and say yes, the app hands your mod to the Steam program on your PC, which sends it to Valve: its files, picture, name, description, what's new, and who can see it. Your Steam account is shown as its author. The app uses the Steam file that comes with the game for this, and Steam may show you as playing EmergeNYC until it's done. If you choose to use SteamCMD instead, Valve's own program does the upload, and you type your password there, not in the app.
- **Links you open.** Buttons and links such as our website, Discord, the Steam Workshop or the download page open in your web browser, which then connects to that site as usual.

The app sends nothing to us, and nothing to anyone else apart from what's listed here. Because nothing reaches us, we can't see who uses the app or how often. GitHub shows us how many times each version was downloaded, as a number only.

## 7. The law, and why the app stores things

Under the UK GDPR and the Data Protection Act 2018, an organisation is responsible for personal data when it decides why and how it's used. We don't receive or have access to what the app keeps on your PC, so we don't hold that information about you.

The Privacy and Electronic Communications Regulations 2003 cover apps that store or read information on your device. The app stores and reads the files in section 3 only to do what you ask it to do, such as remembering your settings, opening your game and keeping your work safe. It doesn't use them to track you or to advertise.

If you use the app for a business or a community and put other people's personal data into a mod, such as someone's name or photo, you're the one deciding to use it, and data protection law may apply to you.

## 8. Security

- **Updates.** The app only downloads new versions from our own release page on GitHub, over an encrypted connection, and checks each download against the checksum published with it before installing anything.
- **Kept apart from the web.** The part of the app that draws models can't open websites or download files.
- **No passwords.** The app never asks for one, and never stores one.
- **On your PC.** The files in section 3 aren't encrypted by the app. They're protected by your Windows account, so lock your PC and keep Windows up to date.
- **Mods.** Scripts in a mod run inside the game, not in the app, and we don't control what they do. Only install mods you trust.

No software is perfectly secure. If you find a weakness, please email us privately. If we learn of a problem in the app that could put your information at risk, we'll release a fix as soon as we reasonably can and explain it in the release notes. We can't contact you directly, because we don't know who uses the app.

## 9. GitHub, Microsoft and Valve

These companies decide for themselves what they do with what they receive, under their own policies, which we don't control. They may handle it outside the UK:

- [GitHub General Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
- [Microsoft Privacy Statement](https://www.microsoft.com/privacy/privacystatement)
- [Valve Privacy Policy](https://store.steampowered.com/privacy_agreement/)

Downloading the app from GitHub is covered by GitHub's policy too.

We chose GitHub to publish the app because it lets people download it, and check for updates, without an account and without telling us who they are.

## 10. Profiling, adverts and automated decisions

The app doesn't build a profile of you, show you adverts, or make decisions about you. We don't sell or share information about people who use it, and we couldn't, because we don't receive any. The app doesn't use artificial intelligence, and nothing you make is used to train it.

## 11. Cookies

The app doesn't use cookies to recognise or follow you. WebView2 keeps its own working files in the app's `Browser` folder, as section 3 explains. The app's page on our website is covered by our [Cookie Policy](https://pigeonstudios.co.uk/legal/cookies/).

## 12. If you contact us

If you email us, open an issue on GitHub, or ask for help in our [Discord server](https://discord.gg/2NFVWEUmDF), we see what you choose to send, and our main [Privacy Policy](https://pigeonstudios.co.uk/legal/privacy/) explains how we handle it, on what lawful basis, and for how long.

**Help → About** has a few details you can copy for a bug report: the app's version and theme, your Windows, .NET and WebView2 versions, and the date of your game files. They're only copied when you press **Copy**, and only sent if you paste them somewhere.

GitHub issues are public, so please don't include anything private there; email us instead.

## 13. Children

The app doesn't send us anything about anyone, including children. Steam and EmergeNYC have their own age rules. We don't knowingly collect information about children through it. If you're under 18, ask a parent or guardian before you share a mod or post in public, and don't put your real name, address or photo in one.

## 14. Your rights

Under the UK GDPR you have rights over personal data that organisations hold about you. They include the right to be told how it's used, to get a copy, to have it corrected or deleted, to restrict or object to its use, and to move it elsewhere in some cases.

Because the app doesn't send us anything, we hold nothing about you from it, so there's nothing for us to give you or delete. You can see and delete everything it keeps on your PC yourself (sections 3 and 5): `settings.json` is an ordinary text file you can open in Notepad. For information held by GitHub, Microsoft or Valve, contact them.

If you've contacted us, our main [Privacy Policy](https://pigeonstudios.co.uk/legal/privacy/) explains your rights over what you sent, and our [data protection request form](https://pigeonstudios.co.uk/legal/data-requests/) is the quickest way to use them.

## 15. Complaints

If you're unhappy with how we've handled your information, please tell us first: use our [data protection request form](https://pigeonstudios.co.uk/legal/data-requests/), or email pigeon@pigeonstudios.co.uk with "Data protection complaint" in the subject. We'll acknowledge your complaint within 30 days of receiving it, look into it without undue delay, and tell you the outcome.

You also have the right to complain to the UK's data protection regulator, the Information Commissioner's Office (ICO), at [ico.org.uk](https://ico.org.uk/make-a-complaint/) or on 0303 123 1113.

## 16. Changes to this notice

If the app starts handling information differently, we'll update this notice before releasing that version, change the "last updated" date, and say so in the app's release notes.
