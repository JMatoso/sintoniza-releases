# Sintoniza

Watch your own IPTV playlists on your computer, phone and TV.

Sintoniza is a player for Windows and Linux. You add the playlists or stream addresses you are authorized to use, and it keeps them in a library on your computer, with a programme guide, favorites and history. It has no account and no subscription, and it does not include any channels.

This repository holds the official downloads. The source code is not published here.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/library-dark.webp">
  <img src="images/library-light.webp" alt="Sintoniza playing a documentary channel, with the current programme below the player and the channels grouped by category">
</picture>

_The channels, programmes and addresses in these images are invented._

## What it does

- **Playlists:** import TXT, M3U and M3U8 files or addresses, several at once, and refresh them on demand or once a day without losing favorites and positions.
- **Programme guide:** see what is on now and next on each channel, and search programmes by name. Guides come from the playlist or from an XMLTV address that you add.
- **Another source when one fails:** if a channel stops, Sintoniza tries the same channel in your other playlists.
- **Continue watching:** films and episodes left halfway appear at the top of the list.
- **Phone and tablet:** scan a QR code, enter your PIN, and use the same library on your home network. The phone can also be a remote control for the computer.
- **TV:** send a channel to a Chromecast, or use AirPlay from Apple devices.
- **Downloads:** save films and other videos that have an end. Live broadcasts are not recorded.
- **Channel check:** find out which channels respond, and hide the ones that do not.
- **Backups:** save the whole library to one file and restore it on another computer.

The interface is in English and Portuguese, with light and dark themes.

<img src="images/guide.webp" alt="Schedule of a channel, with the current programme highlighted">

<p align="center">
  <img src="images/phone-player.webp" alt="A film on a phone, resumed where it stopped" width="280">
  <img src="images/phone-list.webp" alt="The channel list on a phone, with the video in the mini player" width="280">
</p>

## Install

Downloads are on the [Releases page](https://github.com/JMatoso/sintoniza-releases/releases). If that page is empty, the first version is not out yet.

You need a 64-bit computer (x64) with Microsoft Edge, Google Chrome, Chromium or Brave installed. Sintoniza uses it to show its window.

### Windows 10 or 11

1. Download the file that ends in `windows-x64-setup.exe` and open it.
2. The installer is not signed, so Windows may show a warning. Continue only if you downloaded the file from this repository.
3. Follow the steps. Administrator rights are not needed.

### Ubuntu 22.04, Debian 12 or later

Download the file that ends in `_amd64.deb`. In the folder where you saved it, run this command with the name of your file:

```bash
sudo apt install ./sintoniza_VERSION_amd64.deb
```

### Other Linux distributions

Download the file that ends in `linux-x64.tar.gz`. It needs glibc 2.35 or later and runs without being installed:

```bash
tar -xzf Sintoniza-VERSION-linux-x64.tar.gz
./Sintoniza/Sintoniza
```

### Check a download

Each version comes with `SHA256SUMS.txt`. Compare its line for your file with the result of:

```powershell
Get-FileHash .\Sintoniza-VERSION-windows-x64-setup.exe
```

```bash
sha256sum sintoniza_VERSION_amd64.deb
```

## Start

1. Open Sintoniza from the Start menu or your applications.
2. Choose the language and create a PIN with 6 to 12 digits.
3. Import a playlist, or open a single address.

Sintoniza stays on when you close its window, so that phones keep their connection. To turn it off, use **Settings > System > Quit Sintoniza**. The same page has the option to turn it off together with its window.

If you forget the PIN, use **Sintoniza - Redefinir PIN** in the Windows Start menu, or run `sintoniza --reset-pin` on Linux.

### Start with the computer on Linux

Turn on **Settings > System > Start with the computer**. On a computer without a screen, use the terminal:

```bash
sintoniza --install-service   # Start now and with the computer
sintoniza --reset-pin         # Set the PIN
sintoniza --remove-service    # Stop starting with the computer
```

Add `--wifi` to the first command to allow access from phones.

## Update

Sintoniza updates itself. It looks for a new version when it starts and every 12 hours, and changes to it when you are not using it. Your library, PIN and settings are kept. Phones and other devices have to enter the PIN again.

To turn this off, use **Settings > System > Update automatically**. You can then update by installing the newer version over the old one. For the `.tar.gz` file, quit Sintoniza and replace the `Sintoniza` folder.

## Privacy

Your library stays on your computer. The published installers may show one link marked "Advertising", which contacts an advertising network only if you open it. Read the [privacy policy](PRIVACY.md), in Portuguese and English.

## Help

[Open an issue](https://github.com/JMatoso/sintoniza-releases/issues) with your system, the version, and what happened. Issues are public, so leave out playlist addresses, passwords and your PIN.

## Your responsibility

Sintoniza does not supply channels, films or subscriptions. Use only sources that you are authorized to access.

## License

Sintoniza is free to install, use and redistribute, but not to modify. Selling copies requires a paid agreement with the [copyright holder](https://josematoso.com). The source code is not published. See the [LICENSE](LICENSE) file. Bundled third-party parts keep their own licences, which come with every installer.
