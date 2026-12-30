# MacBoard

Clipboard history for Mac, like Win+V on Windows. Press **⇧⌘V** anywhere to see everything you have copied: text, images and files.

- Return, a click or ⌘1–9 pastes. ⇧Return pastes plain text. ⌘P pins, ⌘⌫ deletes, typing searches.
- Open the MacBoard app to change the shortcut and other settings.
- Unpinned items are deleted after 1 day. Pin what you want to keep, or choose a longer time in settings.
- History stays on your Mac, in `~/Library/Application Support/MacBoard`. It is not encrypted. Copies that password managers mark as private are not saved.
- Updates install themselves; you can turn that off in settings.

## Install

Needs macOS 14 or later. Download `MacBoard.zip` from [the latest release](https://github.com/gmraselparvez/macboard/releases/latest), unzip it and move MacBoard to Applications.

MacBoard is not notarized by Apple, so macOS blocks it the first time. Try to open it once, then go to System Settings → Privacy & Security and choose **Open Anyway**. Then allow Accessibility when asked, so it can paste for you.

## Licence

MacBoard is released under the [MIT License](LICENSE). It includes Sparkle, covered by [its own licences](THIRD-PARTY-LICENSES.txt).
