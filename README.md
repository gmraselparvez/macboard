# MacBoard

Clipboard history for Mac, like Win+V on Windows. Press **⇧⌘V** anywhere to see everything you have copied: text, images and files.

- Return, a click or ⌘1–9 pastes. ⇧Return pastes plain text. ⌘P pins, ⌘⌫ deletes, typing searches.
- Open the MacBoard app to change the shortcut and other settings.
- Unpinned items are deleted after 1 day. Pin what you want to keep, or choose a longer time in settings.
- History stays on your devices. On the Mac it is in `~/Library/Application Support/MacBoard`, and it is not encrypted there. Copies that password managers mark as private are not saved.
- Share copies between your own devices on the same network: turn it on under Devices in settings, and add each device by comparing a code. Copies go straight between them, encrypted. Files are not shared. It is off until you turn it on.
- Updates install themselves; you can turn that off in settings.

## Install

Needs macOS 14 or later. Download `MacBoard.zip` from [the latest release](https://github.com/gmraselparvez/macboard/releases/latest), unzip it and move MacBoard to Applications.

MacBoard is not notarized by Apple, so macOS blocks it the first time. Try to open it once, then go to System Settings → Privacy & Security and choose **Open Anyway**. Then allow Accessibility when asked, so it can paste for you.

### Windows (test version)

For 64-bit Windows 10 or 11. Download `MacBoard-Windows.zip` from [the latest release](https://github.com/gmraselparvez/macboard/releases/latest), unzip it and open `MacBoard.exe`. It isn't signed, so Windows warns the first time: choose **More info**, then **Run anyway**. Press **Ctrl+Alt+V** to open the history. It does not update itself yet.

## Licence

MacBoard is released under the [MIT License](LICENSE). The Mac app includes Sparkle, covered by [its own licences](THIRD-PARTY-LICENSES.txt). The Windows download contains the licences of the .NET and SQLite components it includes.
