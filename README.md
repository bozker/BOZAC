# BOZAC

An auto clicker for **Windows, macOS and Linux**. Set how fast, which button and where, then start and stop it from anywhere with a keybind.

![BOZAC](screenshots/main.png)

**[Download the latest version](https://github.com/bozker/BOZAC/releases/latest)**

## What it does

- **Any speed**: from once every few hours down to **1,000 clicks a second**, on an exact, steady schedule
- **Left, right or middle** button, **single, double or triple** clicks
- Click a **set number of times**, or **until you stop it**
- Click **wherever the mouse is**, or at a **fixed spot** you pick on screen
- **Start and stop from anywhere** with a keybind: F6, or any key or combination you like, set right on the window
- Shows the **real clicks per second** while it runs
- **Keeps your computer responsive**: if the system gets busy delivering mouse input, BOZAC spaces its clicks out instead of piling them up, so your own mouse and keyboard never lag behind
- **Light and pitch-black themes**, and an always-on-top option
- **Updates itself** (Windows and Linux): when a new version is out, a red dot appears on the bozac logo, and one click on **Update** installs it. It never interrupts your clicking
- **Small and quick**: a download of a few megabytes on Windows and Linux, and it opens instantly

<table>
  <tr>
    <td width="50%"><img src="screenshots/main.png" alt="BOZAC in the pitch-black theme"></td>
    <td width="50%"><img src="screenshots/light.png" alt="BOZAC in the light theme"></td>
  </tr>
  <tr>
    <td align="center">Pitch black</td>
    <td align="center">Light</td>
  </tr>
</table>

## Download

From the **[latest release](https://github.com/bozker/BOZAC/releases/latest)**:

| | File |
|---|---|
| **Windows** 10 or 11 | `BOZAC-Setup-<version>.exe` |
| **Mac** with Apple silicon (M1 and newer) | `BOZAC-mac-arm64.zip`, from **[BOZAC 2.0](https://github.com/bozker/BOZAC/releases/tag/v2.0.0)** for now: 3.0 for Mac is coming soon |
| **Mac** with an Intel processor | `BOZAC-mac-x64.zip`, from **[BOZAC 2.0](https://github.com/bozker/BOZAC/releases/tag/v2.0.0)** for now |
| **Linux** (Ubuntu 22.04 and newer, Fedora, Arch, SteamOS and others) | `BOZAC-x86_64.AppImage` |

### Windows

Run the installer: it installs just for you, no admin rights needed. BOZAC isn't signed with a paid certificate, so Windows warns you the first time: click **More info**, then **Run anyway**.

### Mac

Unzip it (double-click) and drag **BOZAC** into **Applications**. It isn't signed by Apple, so the first time:

1. Open BOZAC. macOS says it can't check it: click **Done**.
2. Open **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to BOZAC.
3. Press **Start** in BOZAC: macOS asks to let BOZAC control your computer. Turn BOZAC on under **Privacy & Security > Accessibility**, then press Start again. (Clicking for you needs this; the keybind doesn't.) After installing a new version you may need to turn it on again.

macOS 13 (Ventura) or newer. (BOZAC 2.0 for Mac looks a little different from the pictures above: 3.0 for Mac is coming soon.)

### Linux

Make the AppImage executable (right-click > Properties > Allow executing, or `chmod +x BOZAC-x86_64.AppImage`) and open it.

- **On X11** it just works.
- **On Wayland** (most desktops today, the Steam Deck's included), Wayland doesn't let apps click for you or listen for keys, so BOZAC uses a virtual mouse and reads the keyboard directly, the way tools like ydotool do. The first time you press Start, BOZAC offers a **one-time setup** (it asks for your password): a rule letting the "input" group use `/dev/uinput`, and your account added to that group. Log out and back in once afterwards.

## Antivirus

Auto clickers send mouse clicks for you, which a few antivirus programs treat as suspicious by mistake; if yours does, allow BOZAC in its settings. Microsoft Defender finds nothing in BOZAC.

## Games

Some games, especially online games with anti-cheat, don't allow auto clickers, and using one can get an account warned or banned. Check a game's rules before using BOZAC in it.

## Privacy

BOZAC collects nothing about you. It goes online only for updates: when it opens, it asks GitHub for the latest version number, and it downloads a new version only when you click **Update**. GitHub sees your IP address, as any website does. To turn the check off, click the bozac logo and untick **Check for updates on opening**. Its settings are saved on your computer (Windows: `AppData\Roaming\BOZAC`, Mac: `~/Library/Application Support/BOZAC`, Linux: `~/.config/BOZAC`).

## Uninstall

- **Windows**: **Settings > Apps > BOZAC > Uninstall** (removes its settings too).
- **Mac**: drag BOZAC from Applications to the Bin.
- **Linux**: delete the AppImage.

## Made with Slint

BOZAC's window is built with [Slint](https://slint.dev), used under the Slint Royalty-free Desktop, Mobile, and Web Applications License.

<a href="https://slint.dev"><img src="screenshots/made-with-slint.png" alt="#MadeWithSlint" width="212"></a>

## About

BOZAC is an independent project from the maker of [BOZISM](https://github.com/bozker/BOZISM). This repository only hosts the downloads.
