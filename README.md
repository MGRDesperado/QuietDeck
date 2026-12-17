<p align="center"><img width="100%" src="quiet-deck.png" alt="Quiet Deck"></p>

<p align="center">
<a href="#download"><img src="version-1-0.svg" alt="Version 1.0"></a>
<img src="tests.svg" alt="16 local test suites passed">
<img src="platform.svg" alt="Android TV 8.0+">
<img src="ads.svg" alt="Free and ad-free">
</p>

<p align="center"><strong>A quiet home screen for Android TV and Google TV.</strong><br>Your apps, a rainy window and a little late-night music.<br>No ads, recommendations or accounts.</p>

<p align="center"><a href="https://github.com/MGRDesperado/QuietDeck/raw/refs/heads/main/QuietDeck-1.0.apk"><img src="download.svg" width="264" alt="Download APK · 3.3 MiB"></a><br>
<a href="https://github.com/MGRDesperado/QuietDeck/raw/refs/heads/main/QuietDeck-1.0.zip">ZIP download</a> · <a href="#setup">Setup</a> · <a href="#troubleshooting">Troubleshooting</a> · <a href="PRIVACY.md">Privacy</a></p>

> **Coming from the 2.0.0 preview or an RC?** Official 1.0 uses a new signing key. [Follow the one-time migration steps](#switching-from-a-preview) before uninstalling.

> **First time here?** Open Quiet Deck from your TV’s Apps screen and try it before changing your Home button. Keep the original launcher enabled.

## Quiet Deck

I’m Robomodo. I built Quiet Deck because I missed the little breaks between late-night shows. A streetlight in the rain, a few piano notes, a moment to breathe. I wanted my TV to feel like that when I turned it on.

<p align="center"><img src="rain.jpg" width="32%" alt="Midnight Rain wallpaper"> <img src="tokyo.jpg" width="32%" alt="Tokyo After Hours wallpaper"> <img src="snow.jpg" width="32%" alt="Frozen Indigo wallpaper"></p>
<p align="center"><em>Midnight Rain · Tokyo After Hours · Frozen Indigo</em></p>

## What you get

- **Four layouts.** Choose Hybrid, Classic, Grid or Compact. Hold OK to move, pin or hide an app.
- **Six scenes.** Change the wallpaper, accent color and icon shape. Let animated weather rest after 30 seconds or keep it moving.
- **Your own sound mix.** Adjust music, ambience and navigation tones separately. Set a sleep timer or turn them all off.
- **Quiet View.** Hide the app controls and enjoy the scene. Bumper Mode adds short messages between wallpaper changes.
- **Optional weather.** Choose a city and a refresh interval. See current conditions and a three-day forecast without GPS.
- **Comfort and accessibility.** Switch between 12- and 24-hour clocks, enlarge text, increase contrast, reduce motion or enable OLED care.
- **Backup and restore.** Export your layout and preferences before changing devices.

## Download

**Quiet Deck 1.0** · Build 25 · Android TV 8.0+ · TV remote required

[Download the signed APK](https://github.com/MGRDesperado/QuietDeck/raw/refs/heads/main/QuietDeck-1.0.apk) · [Download as ZIP](https://github.com/MGRDesperado/QuietDeck/raw/refs/heads/main/QuietDeck-1.0.zip) · [SHA-256 checksums](SHA256SUMS.txt)

The APK installs on your **TV or streaming box**. Your Android phone can transfer it. If you downloaded the ZIP, extract the APK first.

## Switching from a preview

1. Go to **Quick settings → Device & about → Backup & restore → Export to file**. Copy the .qdeck file to your phone or USB drive. Verify the copy before continuing. Uninstalling erases private backups and the app folder.
2. Turn off the Quiet Deck Home button override. Restore your TV’s original launcher and press Home to verify it works.
3. Uninstall the preview, then install the signed **1.0** APK. A direct update over the preview will fail because the signing key changed.
4. Choose **Restore from file** in Backup & restore. Set your weather city and Home preference again if desired.

[Official signing certificate](QuietDeck-1.0-cert.pem) · The public certificate identifies builds signed with this key.

## Setup

1. **Download** the APK on your Android phone. Connect your phone and TV to the same trusted home network.
2. **Install on the TV.** If you already use atvTools, connect to your TV, tap **Tools → Install** and choose the APK. You can also transfer the APK to the TV and open it with a trusted file manager.
3. **Open Quiet Deck** from your TV’s Apps screen. Try navigating the dock, then press Up and move to Settings.
4. **Make it Home if you like.** Open **Quick settings → Apps & layout → Default Home app**. Choose Quiet Deck in the system prompt if available. Some TVs reserve the Home button.

### Optional Home button override

If Home still opens the original launcher, the **Home button override** in the same menu can help on compatible TVs. It uses Android Accessibility to receive key presses across apps. Only Home is handled. Other keys pass through. Quiet Deck cannot read the screen and does not save or transmit key history.

Read the disclosure before enabling this option. You can decline and keep using Quiet Deck as an app. To turn the shortcut off, hold Home for three seconds and release, or disable **Quiet Deck Home button** in Android Accessibility settings.

## Remote controls

| Button | Action |
| --- | --- |
| Left / Right | Browse apps |
| OK | Open the selected app |
| Hold OK | Show app options |
| Up | Reach weather or Quick settings |
| Down on the dock | Open Quiet View or All Apps, depending on your preference |
| Back | Close the current menu or cancel a move |

## Troubleshooting

**Home still opens Google TV?** Check the Home selection and the optional override above. Leave the stock launcher enabled.

**The rain stopped moving?** The dock rests after 30 seconds by default. Press an arrow to resume or choose **Atmosphere → Weather effects → Dock animation → Always on**.

**Removing Quiet Deck?** Back up settings under **Device & about → Backup & restore**. Turn off the shortcut and make sure another launcher handles Home before uninstalling.

**Need help?** [Report an issue](https://github.com/MGRDesperado/QuietDeck/issues/new) or email [quietdeckapp@gmail.com](mailto:quietdeckapp@gmail.com). Include your TV model, Android TV version, Quiet Deck version and steps to reproduce. Leave out serial numbers, account details and private logs.

## Privacy and credits

Quiet Deck has no advertising or analytics SDK. Optional weather sends city or ZIP searches and selected city coordinates to Open-Meteo. [Read the privacy policy](PRIVACY.md).

Weather by [Open-Meteo](https://open-meteo.com/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Temperatures are rounded and weather codes are shown as icons. City data from [GeoNames](https://www.geonames.org/).

<p align="center"><strong>Quiet Deck</strong> · Created by Robomodo<br><em>Enjoy the quiet.</em></p>
