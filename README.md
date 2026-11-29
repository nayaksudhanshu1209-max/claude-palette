# Quick Palette

A small, offline launcher for Windows 10/11: apps, Windows settings, files in your own folders, commands, web-search bangs,
a calculator, timers, and a live-formatting Markdown note window.

## What it does and does not do
- **No network code.** Web "bangs" and typed web addresses are handed to your default browser.
- No telemetry, accounts, updates or downloads. No keyboard hooks, no clipboard watching, no screen capture.
- Files it touches: `%AppData%\QuickPalette\` and the note files YOU configure.
- Registry: one value (`HKCU\...\Run\QuickPalette`) ONLY if you answer Yes to the first-run question or turn startup on.
- File search reads file/folder NAMES only, only in the folders you list, in the background at low priority.
- Source: `main.cpp` (core), `ui.h` (palette), `note.h` (notes), `settings.h` (settings window).

## Palette
| | |
|---|---|
| Ctrl+Space | open / close (change in Settings) |
| Up / Down / Tab / Shift+Tab / PgUp / PgDn | move through results (mouse works too) |
| Enter | run |
| Ctrl+Enter | show a file in its folder |
| Ctrl+Shift+C | copy a file's path |
| Ctrl+D | pin / unpin (pinned items show first when the box is empty) |
| Ctrl+H or right-click | hide an item (type "unhide" to bring all back) |
| Esc, click outside, run something | closes the palette |

Type: `f report` (file search) · `g cats` / `yt lofi` (web searches in your browser) · `n ` (notes) ·
`2*(3+4)`, `sqrt(16)` · `date` `time` `unix` `guid` · `> notepad file.txt` · `timer 10m`, `remind 1h30m call mom`, `timer off` ·
`n+ buy milk` (adds a line to your note without opening it) · any web address such as `animex.one/home`.

## Search chips
Type a trigger and a space (`g `, `yt `, `w `, `f ` ...) and it turns into a named chip (Google, YouTube, Wikipedia, Files ...) in front of the
search box, so you only type the search itself. Backspace at the start of the box (or a click on the chip) removes it.

## Notes (`n `)
- Opens its own window with no title bar: one live Markdown editor. Esc or Ctrl+W saves and closes. Clicking elsewhere does not close it.
- Formatting appears as you type. The syntax marks (`**`, `~~`, `` ` ``, `[](url)`, `#`) are hidden while the caret is elsewhere
  and shown dimmed while the caret is inside that piece of text.
- Auto-complete: typing `*` `_` `~` `=` `` ` `` `[` `(` completes the pair; typing `**` makes bold; typing the closing mark steps over it;
  Backspace on an empty pair removes both. Enter continues lists and quotes. Click a task box to tick it. Ctrl+click opens a link.
- Bottom bar: syntax chips (click to insert / wrap your selection), ordered by your use per note file. It scrolls sideways:
  mouse wheel, drag, the arrow buttons, or a horizontal wheel/touchpad.
- Move the window by dragging the thin strip above the text (or an empty part of the bottom bar); resize from the edges.
- Ctrl+S saves; it also autosaves a few seconds after you stop typing and when the window closes.

## Settings
Tray icon > Settings (or type "settings" in the palette) opens a settings window with tabs. It only changes values in `config.ini`, which you can
still edit by hand (tray icon > Open config.ini); the window always shows what is in the file.

## Made for low-end PCs
- Searches run in about a millisecond; on a slower PC they wait a few milliseconds so typing never stutters.
- Typing more of a file name narrows the previous matches instead of rescanning every file.
- Animations are `auto`: off on small-RAM PCs (about 4 GB) and whenever Windows animations are off.
- Memory is only trimmed after a long idle and only when RAM is short (trimming earlier would make the next open slower).
- The file index leaves memory after 2 idle minutes; the note editor only exists while a note is open.
