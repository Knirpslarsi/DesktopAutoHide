# Desktop Autohide

A lightweight Windows tray app that automatically hides your desktop icons after a period of inactivity, and brings them back the moment you click on the desktop.

Enjoy a clean wallpaper without giving up your desktop shortcuts.

## Features

- **Auto-hide**: desktop icons disappear after a configurable delay (3 s to 5 min)
- **Click to reveal**: any click (left, right, middle, double-click or mouse wheel) on the desktop shows the icons again and restarts the timer
- **Drag & drop safe**: icons never hide while a mouse button is held down
- **Tray control**: double-click the tray icon to toggle the icons instantly
- **Autostart**: optionally start with Windows (per user, no admin rights needed)
- **Non-destructive**: icons are only hidden, never moved or deleted. Windows settings stay untouched, and the icons are restored when the app exits or you sign out
- **Wallpaper friendly**: works with slideshows and wallpaper tools
- **Tiny and portable**: a single executable of under 200 KB, with no installer and no background services

## Download

Download the latest `DesktopAutohide.exe` from the [**Releases**](../../releases) page.

### Requirements

- Windows 10 or Windows 11 (64-bit)
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0). If it is missing, Windows will offer to download it the first time you start the app.

## Usage

1. Run `DesktopAutohide.exe`. A small blue monitor icon appears in the system tray.
2. Leave the desktop alone, and the icons disappear after the configured delay.
3. Click anywhere on the desktop to bring them back.

Right-click the tray icon to open the menu:

| Menu item               | Description                                     |
|-------------------------|-------------------------------------------------|
| Automatisch ausblenden  | Turn auto-hide on or off                        |
| Ausblenden nach         | Choose the delay before the icons are hidden    |
| Icons jetzt ausblenden  | Hide the icons immediately                      |
| Icons einblenden        | Show the icons immediately                      |
| Mit Windows starten     | Start automatically when you sign in            |
| Beenden                 | Quit the app (icons are restored)               |

> The user interface is currently in German.

### Command line

```powershell
DesktopAutohide.exe          # start (only one instance can run at a time)
DesktopAutohide.exe --exit   # cleanly close the running instance
```

### Settings

Settings are stored in `%APPDATA%\DesktopAutohide\settings.json`. The autostart entry is stored under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

### Uninstall

1. Turn off **Mit Windows starten** in the tray menu.
2. Click **Beenden**.
3. Delete `DesktopAutohide.exe` and the folder `%APPDATA%\DesktopAutohide`.

## Troubleshooting

**Icons stay hidden after a crash.** Start the app again, because it always shows the icons on startup. Restarting Explorer (`Task Manager → Windows Explorer → Restart`) also brings them back.

**Windows SmartScreen warning.** The executable is not code-signed, so Windows may show "Windows protected your PC". Click **More info → Run anyway**.

**Antivirus warning.** Some antivirus tools flag apps that use a global mouse hook. The app only checks whether a click landed on the desktop. It does not record or send any input, and it makes no network connections.

## License

Desktop Autohide is freeware: free to use, but closed source. See [LICENSE](LICENSE) for details.
