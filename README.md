# Subtitle
10ms Fast, local, word-level .srt subtitle generator for Premiere Pro powered by Cohere Transcribe 2.0 — with Windows right-click integration, customizable profanity censoring, and optional audio bleeping.


# Subtitle

A minimal, dark-mode Windows app that generates word-aligned `.srt` subtitle files for Premiere Pro and other video editors using open-source **Cohere Transcribe 2.0**—completely offline and local.

## Features
- **Right-Click to Transcribe:** Right-click any video file in Windows Explorer and select **Generate Subtitles**.
- **Flexible Pacing:** Choose between **1 to 5 words per line** for fast-paced short-form edits or standard captions.
- **Built-in Profanity Filter:** Automatically masks swear words with customizable wildcard rules (`*word*`, `word*`, exact match).
- **Optional Audio Bleeping:** Export a `_bleeped.mp4` copy with 1000Hz bleeps synced to censored words *(requires FFmpeg in PATH)*.
- **Runs in the Background:** Minimizes to the Windows System Tray and notifies you when your `.srt` is ready.
- **Custom Output Folder:** Save subtitles next to the original video or send them all to a single dedicated folder.

## Download & Install
1. Go to the **[Latest Release](https://github.com/awanedits/Subtitle/releases/latest)** page.
2. Download **`Subtitle_Setup.exe`**.
3. Run the installer and follow the setup wizard (no admin rights required).

> **Note on Windows SmartScreen:** Because this is a free, unsigned open-source app, Windows may show a *"Windows protected your PC"* popup. Click **More info** → **Run anyway** to install.

## Quick Start
1. Open **Subtitle** from your Start Menu or Desktop.
2. Go to **Settings** and toggle **Windows Right-Click Menu** on.
3. Choose whether to save `.srt` files in the **Same folder** as your video or a **Custom** folder.
4. Pick your preferred **Words per line** (`1`–`5`) on the main screen.
5. Right-click any `.mp4`, `.mov`, `.mkv`, `.avi`, `.webm`, or `.m4v` file → **Generate Subtitles** *(on Windows 11, click **Show more options** first)*.

## Editing Censor Rules
Open **Settings → Censor Words** inside the app to customize your filter list:
- `*fuck* -> f**k` — matches anywhere inside a word
- `bitch* -> b*tch` — matches words starting with it
- `ass -> a**` — matches the exact word only

Your settings and censor rules are saved automatically in `%APPDATA%\Subtitle`.

## Credits
Powered by [Cohere Transcribe 2.0](https://cohere.com/) via `openasr`.
