# Changelog

## 3.7 (2026-12)

New:

- **Custom actions:** Fn + F1-F12, Fn + a letter and Fn + 1-9 can open a program, file, folder or web page, or press a key combination. Set them on the Settings > Fn keys tab ("Custom action...") and on the new Custom keys tab.
- **Tells you about new versions:** once a day the app asks GitHub for the latest version number and shows a notification and a tray menu item. Nothing is downloaded or installed by itself. Can be switched off (Settings > Features); Settings > Status has a "Check for a new version" button.
- The download now includes AutoHotkey 2.0.35 (was 2.0.21), with several keyboard hook fixes.

Fixed (version 3.6 was not released separately):

- **A held key no longer repeats one-time actions.** Holding Fn + F3 / F8 / F10 etc. a bit too long flipped the monitors, play / pause or mute back and forth. Now they run once per key press; only brightness and volume repeat.
- **Holding F5 no longer starts dictation.** The key repeat was taken for a double tap.
- **Battery:** the time-left estimate starts again when the keyboard was charged while the PC was off or not connected (it gave far too many days before), the reminders are armed again in this case, and there is no "time to charge" reminder while the keyboard is on power. Clicking the battery line in the tray menu now also answers when the keyboard is not connected.
- **More robust start:** a damaged number in `settings.ini` gives the default value, and a blocked Task Scheduler (e.g. on a company PC) no longer stops the rest of the app from starting.
- Smaller fixes: the text shown when holding the Lock key fits the on-screen display, closing the Settings window while it waits for a key gives no error, `Restore original...` reports a failed restore.

## 3.5 (2026-12)

- **New Fn-key action: "Monitors: all / only the second one".** One press puts everything on the second monitor (e.g. while the main monitor is used by a laptop on its other input), the next press brings back the Windows "Extend" layout. Windows moves the windows. No admin rights needed. Choose it on the Settings > Fn keys tab (e.g. for Fn + F3). To keep a specific monitor, add `MonitorKeep=<part of its name>` to the `[Features]` section of `settings.ini`.

## 3.4 (2026-11)

- **Clearer warning when the Fn / Lock patch is missing** (e.g. after pairing the keyboard again): the tray icon gets a red "!" badge and its tooltip says so until the patch is applied. A single click on the tray icon (or the new tray menu item) applies the patch. The notification is still shown once.
- The app checks the patch every 2 minutes, not only at start-up and when the keyboard reconnects, and looks again shortly after you apply it.
- Turning off "Warn me when the Fn / Lock patch is missing" also removes the warning icon.

## 3.3 (2026-11)

First public release.

- **Download and run:** the release zip includes the AutoHotkey v2 runtime, no AutoHotkey install needed. Unzip, double-click `MagicKeyboardHelper.bat`, apply the Fn / Lock patch from the notification.
- **Laptop screen brightness:** Fn + F1 / F2 now also changes the built-in screen of laptops and tablets (WMI), next to DDC/CI external monitors.
- **Key remaps work with every keyboard layout:** remaps are stored by physical key (scan code). Settings from older versions are converted automatically.
- **Apple ISO key fix** button (Settings > Key remaps) for UK, German, Hungarian etc. keyboards, where Windows swaps the key left of 1 and the key next to the left Shift. No remaps are added by default.
- Fn + F6 defaults to Notifications / Do not disturb, like the key print. "Switch audio output" (SoundSwitch) is still available.
- The Fn / Lock patch only saves a backup of the original, unpatched descriptor.
- `MagicKeyboardHelper.bat` also finds an installed AutoHotkey v2.

## 3.2 (2026-10)

- Start with Windows through a Task Scheduler task (sign-in trigger, no administrator rights).

## 3.0 - 3.1 (2026-10)

- Fn and Lock keys without a driver (Bluetooth HID descriptor patch), Fn lock, Fn + F-key actions, globe shortcuts, Lock key hold actions, Mac-style OSD, battery level and reminders, key remaps, Settings window.
