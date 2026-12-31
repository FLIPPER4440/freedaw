Free DAW 0.2.0
================

Start: double-click free-daw.exe. Nothing has to be installed, and no internet connection is needed.
You can move or copy this folder anywhere. Keep the folder "plugins" beside free-daw.exe; without it
only the example effect (tremolo) is missing.

If you got the .zip file: extract it completely first, then start free-daw.exe from the new folder.

Requirements
  - Windows 10 or 11, 64-bit.
  - Microsoft Edge WebView2 Runtime. Windows 11 and up-to-date Windows 10 already have it. If the
    window does not open, get the "Evergreen Bootstrapper" from Microsoft:
    https://developer.microsoft.com/microsoft-edge/webview2/

Windows may warn about an unknown publisher
  The program is not signed. If "Windows protected your PC" appears, choose "More info" and then
  "Run anyway", provided that you got the files from someone you trust. checksums.txt lists the
  SHA-256 checksum of every file.

Phones and tablets with Android 7 or newer: Free DAW 0.3.0.apk
  The package is not in the .zip file. To install it:
  1. If an older Free DAW is on the phone, uninstall it first. Version 0.2.0 had another signature, so
     Android refuses to replace it. Later versions install over this one and keep its data.
  2. Copy Free DAW 0.3.0.apk to the phone, for example by USB cable into the folder Download.
  3. Tap it in the application "Files" or "My Files". If Android asks, allow that application to install
     unknown apps, go back and tap Install. If Play Protect warns, choose "More details" and "Install
     anyway", provided that you got the file from someone you trust.
     On Samsung phones with "Auto Blocker" (Settings > Security and privacy), turn that off for installing.
  4. If Free DAW says that it needs a newer Android System WebView (likely on older phones such as the
     Galaxy S8+), update "Android System WebView" and "Google Chrome" in the Play Store and start it again.

First steps
  - The menu Demos opens complete songs.
  - File > Import & Reverse-Engineer Audio turns a recording into drums, bass and lead.
  - File > Keyboard shortcuts shows all keys.

Where things are stored
  - Projects: wherever you save them, as .fdaw files.
  - Your own plugins and data of the window: %APPDATA%\local.daw.workstation and
    %LOCALAPPDATA%\local.daw.workstation. Delete both to remove every trace of the program.
