# Installation

The current app is a Windows window. Older Mac disk images on the Releases page are the previous app.

## Windows setup

Download `WhiteBoard-<version>-Setup.exe` from [Releases](https://github.com/LapisLa2uli/WhiteBoard/releases).

You need Windows 10 or 11, 64-bit, and Microsoft Edge. Edge supplies the window. You do not need a separate Chrome install, and you do not need an administrator account.

1. Run the setup file.
2. On the shortcuts page, leave on or turn off:
   - **Create a Desktop shortcut**
   - **Add a Windows Search shortcut**
3. Both start checked. The installed app does not add them again later, so an unchecked box stays off.
4. Install location: `%LOCALAPPDATA%\Programs\WhiteBoard`.

To upgrade, run a newer setup. It replaces that same folder. Your courses stay in `%USERPROFILE%\.whiteboard_slim`.

Uninstall from Windows Settings → Apps.

## First sign-in

School URL, username, and password → **Sign in**. See [[User Guide]].

The app opens on the sign-in page. It does not open a dashboard saved by an older WhiteBoard. That older data is left in `~/.blackboard_dashboard` and is not read.

## From source

1. Clone or unzip the source.
2. Python 3.10 or newer. No extra packages are required.
3. From the repository folder, run `python run.py`.

That opens the same window. On a source run, WhiteBoard also creates a Desktop shortcut and a Start menu entry named **WhiteBoard**, so Windows Search can find it. The Windows setup uses the checkboxes above instead.
