<div align="center">

# Sidelight

A calm Home screen for Windows 11. The things you use sit at the sides, and the middle stays free for a slow, live picture.

<a href="https://github.com/sidelight-desktop/sidelight/releases/latest/download/Sidelight-Setup.exe"><img src="docs/img/download.png" width="250" alt="Download Sidelight for Windows"></a>

One file, 50 MB. Free, with no account and no ads.

<img src="docs/img/rainy-evening.jpg" alt="Sidelight on a monitor: time, weather, search and apps on the left, music, notes and to-dos on the right, streetlights behind a rainy window in the middle">

</div>

1. **Open the file you downloaded.** If Edge holds it back, point at it in the list of downloads, click the three dots and choose Keep.
2. **Click More info, then Run anyway.** Windows shows that for apps that are new and not signed with a paid certificate.
3. **Home opens by itself.** Pick a look, a wallpaper and the apps you want to see.

By installing Sidelight you accept its [terms](TERMS.txt). In short: free to use, not to copy or sell, and without warranty.

To take it off again: Windows Settings > Apps > Installed apps > Sidelight > Uninstall. Your own wallpaper and desktop icons come back.

<br>

<details>
<summary>The technical part</summary>

- `Sidelight-Setup.exe` is everything: the app, its wallpapers and its own copy of Node.js. It installs to `%LOCALAPPDATA%\DesktopOS`, for your Windows account only, without admin rights. WebView2 comes with Windows 11; if it is missing, setup gets it from Microsoft.
- It looks for a newer version at every start and once a day, and installs it while nobody is using the PC. The list of versions is signed with Ed25519, and the package is checked against it before anything in it runs. If a new version doesn't start, the one before comes back. Customize > About turns this off or goes back a version.
- What it asks the internet for: the weather (Open-Meteo.com, with a rough position or the city you type), new versions (GitHub.com), and only when you use them: weather warnings, exchange rates, your calendar's address, public holidays, free photos from Wikimedia Commons. There is no account and no usage data. All of it, one by one: [PRIVACY.txt](PRIVACY.txt).
- The two "Source code" files on a release page are made by GitHub. They hold this page, not the app.
- Who made the pictures: [CREDITS.txt](CREDITS.txt). The licenses of parts by others are in [NOTICES.txt](NOTICES.txt).

</details>

Sidelight is a project of its own. It is not made, approved or supported by Microsoft, Google, Spotify or any other company whose name it shows. Those names belong to their owners.
