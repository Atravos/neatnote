# NeatNote 1.7.0

Three new themes, tighter spacing, writing defaults in Settings, and pictures you can copy.

## New
- **Three new themes: Kimbie, Plum and Sakura.** 15 themes in all, plus Auto.
- **Tight line spacing.** Single-spaced, with no gap between paragraphs, like a plain text editor. It's first in the line spacing menu.
- **Writing defaults in Settings.** Settings → Writing now has Font, Text size, Line spacing and Spell check. The default line spacing applies to every note that doesn't have its own; the toolbar button still sets it for one note. Spell check can be turned off.
- **Copy pictures.** Click a picture to select it, then copy, cut or paste it like text, or right-click → Copy Image. It pastes in other apps too (Messages, Teams…), and in a note it keeps its size.

## Improved
- **More room to write.** Less empty space around the text: it lines up under the note's title and goes almost to the bottom of the window.
- **A selected picture is safe.** Return starts a new line below it, Tab moves it over, and typing a letter does nothing. Only Delete or Cut removes it.
- **Redo with ⌘Y on a Mac** too (⌘⇧Z still works).
- **Safer shared notes folders.** If your notes folder is shared or synced, a link or file someone else puts in it can no longer redirect a save, sneak into Move my notes there, or replace a picture or PDF in your notes.

## Fixed
- **Backspace under a PDF.** Pressing Backspace on the empty line under a PDF removed the PDF. It now removes only the empty line, as it does next to a picture.

# NeatNote 1.6.1

A fix for notes folders in iCloud Drive, Dropbox, OneDrive or Google Drive.

## Fixed
- **Choosing iCloud Drive (or Dropbox, OneDrive, Google Drive) as your notes folder.** If you picked a folder that already had other files in it, like iCloud Drive itself, all of those files showed up in NeatNote as notes that wouldn't open. NeatNote now keeps your notes in a "NeatNote" folder inside it, and says so before switching. Pick the same folder on your other computers and they find the same notes.
- **Only notes show in NeatNote.** PDFs, Word files, photos and other files in your notes folder no longer appear in the sidebar, in search, or in the free version's note count.
- **Moving your notes never moves anything else.** Settings → Your notes → Move my notes there copies only your notes, folders of notes, and their pictures and PDFs. Other files stay where they are, and so does any folder that has other files in it, notes and all; NeatNote tells you which ones. If some notes aren't downloaded from iCloud yet, nothing is moved until they are.
- **Moving shows its progress.** While moving, NeatNote shows "Copying 12 of 40…", so a cloud folder that's still syncing doesn't look stuck.

If your notes folder is iCloud Drive itself: open Settings → Your notes → Change…, pick iCloud Drive again, and choose Move my notes there. Your notes move into iCloud Drive › NeatNote; nothing else is touched.

# NeatNote 1.6.0

Align your text, choose a note's line spacing, plus fixes and safety checks.

## New
- **Alignment.** Four toolbar buttons align the selected lines left, center, right or justified. Press Enter and the next line keeps the alignment. Export → PDF keeps it too.
- **Line spacing.** A toolbar button sets the spacing of the note you have open: Compact, Normal, Relaxed or Double. Each note keeps its own, and every note starts at Normal, the spacing NeatNote always had. The spacing is saved in the note, so it follows it to your other computers, and Export → PDF keeps it.

## Fixed
- **Picture sizes.** Small, Medium and Large never make a picture bigger than it is, and they now make tall pictures shorter too. Before, a small picture set to Small could come out several times its size.
- **Renaming right after opening a note.** If a note was slow to open, the rename box could lose the cursor to the note. It now keeps it.
- **Windows: quicker updates.** Installing an update no longer asks "Just me or everyone" again; it keeps what you chose the first time.
- **Windows: a failed update says so.** If an update can't be installed, NeatNote now tells you instead of doing nothing.

## Improved
- **Updates are checked again right before they install.** NeatNote already checked each download; it now checks it once more just before installing, and on macOS checks Apple's signature again after the swap. An update that fails a check is deleted and never installed.
- **Safer shared notes folders.** If your notes folder is shared or synced, NeatNote never follows a link someone else put in it, and opening a note never loads anything the note points to before NeatNote has checked it.
- **NeatNote won't start if its own files were changed.** A tampered copy of the app stops at once instead of running.
- **Tighter links.** Email links only fill in the subject, message, Cc and Bcc, and activation only opens pages on theneatnote.com.
- **Welcome note.** New installs get a tip for Export → PDF, and a last line on using NeatNote as a scratchpad: delete notes when you're done, keep the good ones in folders.

## Changed
- **Premium follows your account.** About once a day, when you're online, NeatNote checks that this computer is still on your account. If you remove it from your account, or your purchase is refunded, Premium turns off on that computer. Your notes are never touched, and nothing changes when you're offline.

# NeatNote 1.5.0

NeatNote is now free for up to 5 notes, with Premium for $9.99 once.

## New
- **Free version.** Every feature, for up to 5 notes. Your notes always open and edit; only adding a sixth needs Premium or a deleted note.
- **NeatNote Premium.** $9.99 once for unlimited notes on up to 5 of your computers. Buy it on theneatnote.com, then click **Activate…** in NeatNote and approve the computer in your browser. It keeps working offline after that.
- **Text color and highlight.** Two new toolbar buttons with six colors each. The colors adjust to every theme, and still show if the note is opened somewhere else.
- **PDFs in your notes.** Drop, paste or use the paperclip to attach a PDF. Click it to open it in your PDF app.
- **Export to PDF.** Export → PDF keeps colors, highlight, fonts, pictures and tables, on white paper.
- **Six more fonts.** Patrick Hand, Gochi Hand, Courier Prime, Arvo, Fredoka and Abril Fatface. 16 fonts in all.
- **Change notes folder.** Settings → Your notes → Change… moves your notes to another folder, or just switches to it. Put it in iCloud Drive, Dropbox, OneDrive or Google Drive to use your notes on your other computers.
- **Welcome note.** New installs start with a short checklist of tips. Delete it when you're done.

## Improved
- **Enter keeps your formatting.** Bold, italic, color, highlight, font and size carry onto the next line, like in Word and Google Docs.
- **macOS: opens with one click.** NeatNote is signed and notarized by Apple, and one download works on Apple Silicon and Intel Macs.
- **macOS and Linux AppImage: updates install themselves.** From the next update on, click **Update** and NeatNote downloads the new version, checks it and restarts with it, like on Windows. If it can't replace itself, it opens the download page and quits so you can install the new version.
- **Update check.** NeatNote now asks theneatnote.com for updates, and the release notes in the update prompt are shorter.

## Changed
- **Already using NeatNote?** Any computer that ran an earlier version stays unlimited, with nothing to sign in to.
- **No longer open source.** 1.5 and later are no longer open source. Version 1.4 and earlier stay MIT-licensed on GitHub.

## Fixed
- **No more blank notes.** Pressing Enter with no note open no longer creates an empty "Untitled" note.
- **Toolbar keeps up.** Bold, italic and underline light up the moment you press their shortcut.
- **Windows: Recycle Bin.** Messages about deleted notes now say Recycle Bin on Windows.

# NeatNote 1.4.0

## New
- **Linux.** Official builds for Linux (x64): an AppImage that runs without
  installing, and a `.deb` for Debian and Ubuntu. Everything works the same
  as on Windows and macOS. When an update is available, NeatNote opens the
  download page (as on macOS).
- **New app icon.** A note tucked into a folder, in place of the plain
  document.

## Fixed
- Settings → Updates now shows your answer to "Check for updates
  automatically?" right away. Before, it showed the old value until the
  next restart (the answer itself was always saved).

# NeatNote 1.3.0

## New
- **Checklists.** A new toolbar button turns lines into to-dos; click a box
  to tick it (ticked items are crossed out). Typing `[] ` at the start of a
  line starts one too.
- **Font and size for selected text.** Select text and press **Aa** on the
  toolbar to pick a font and a size. 10 fonts: Serif and Sans (your
  computer's own), plus 8 bundled with the app so they look the same
  everywhere and work offline — Inter, Nunito, Lora, Merriweather,
  EB Garamond, Atkinson Hyperlegible, JetBrains Mono and Caveat
  (handwriting). Sizes from 12 to 40.
- **Default font and size.** Settings → Writing sets the font and size for
  all text that doesn't have its own.
- **Pictures.** Paste, drag in, or use the picture button (PNG, JPEG, GIF,
  WebP, up to 25 MB each). Click a picture to make it small, medium, large
  or full width, or to remove it. Pictures are saved as ordinary files in
  a hidden `.neatnote-images` folder inside your notes folder, so notes stay
  small; the same picture used twice is stored once.
- **Tables.** The table button adds a 3 × 3 table. Tab and Shift+Tab move
  between cells; Enter moves down (and adds a row at the bottom); Tab on the
  last cell adds a row. Inside a table, the toolbar shows buttons to add or
  delete rows and columns, or delete the table.
- **7 new themes — 12 in all:** Light, Dark, Paper, Moss, Dusk, Midnight,
  Slate, Sand, Rose, Ocean, Ember and High Contrast. Plus **Auto**, which
  follows your computer's light/dark setting with a light and a dark theme
  you choose.
- **Markdown export** now includes checklists (`- [ ]` / `- [x]`), tables,
  and pictures (copied into an `images` folder next to the exported file).

## Good to know
- Fonts, sizes, checklists, tables and pictures need a formatted note
  (`.html`). Plain text notes (`.txt`) stay plain text.
- Markdown has no fonts or sizes, so an export keeps the text but not those.
- Pictures from web pages aren't pasted (that would make NeatNote fetch
  them from the internet). Save the picture first, then drop it in.
- Pictures stay in the hidden pictures folder when a note is deleted.

# NeatNote 1.2.0

## New
- **Updates built in — only if you allow it.** The first time it opens,
  NeatNote asks whether it may check for updates automatically. If you say
  yes, it checks GitHub for a newer version each time it opens and offers
  it: **Update**, **Later**, or **Skip This Version**. Nothing is ever
  installed without your OK.
  - Windows: downloads the installer, checks its size and SHA-256 against
    the release, then closes NeatNote (saving first) and runs the installer
    over the current version. Taskbar shows download progress.
  - macOS: opens the download page. (macOS only lets an app replace itself
    when it is signed with an Apple Developer ID, which these builds aren't.)
  - Settings → Updates: current version, the "Check for updates when
    NeatNote opens" switch (off until you agree), and a **Check for
    updates** button that works either way. macOS also has
    NeatNote → Check for Updates… in the menu bar.

## Privacy
- NeatNote connects to nothing until you allow it. The update check is the
  only network request it ever makes: a plain request for the latest public
  release on GitHub. It runs in a separate,
  in-memory session from the main process; the app's own pages are still
  blocked from the network entirely. Answering "Don't Check" (or turning
  the switch off) means NeatNote never connects unless you press **Check for
  updates**.

# NeatNote 1.1.0

Full audit pass on 1.0.5. Every item below was fixed; the Critical and most
High/Medium ones were first reproduced on 1.0.5 running in Electron.

## Critical
- **Reopening a note destroyed whitespace.** Double spaces, leading spaces,
  tabs and code-block indentation were collapsed on load, and the next save
  made it permanent. Saved notes now round-trip byte-for-byte.
- **Text typed with no note open was thrown away.** It now goes into a new
  "Untitled" note (Untitled 2, 3, ... if taken) and auto-saves.

## High
- Electron 28 (end of life) → **45.3.3**; electron-builder → 26.
- **Updates wiped settings.** The uninstall hook also ran during upgrades and
  deleted config.json and Local Storage. Now only a real uninstall cleans up,
  and the installer protects settings even when the *old* 1.0.5 uninstaller
  runs. The `pkg`-built `cleanup.exe` (and the fake one shipped in mac/Linux
  builds) is gone; cleanup is plain NSIS that never touches `notes\`.
- **A failed save on close lost edits silently.** Closing now waits for the
  save; if it failed you get "Go Back / Close Without Saving". Quit also
  waits for any write still in flight.
- **Single-instance lock**: a second launch focuses the existing window
  instead of two copies overwriting each other.
- **Linux .deb build failed** (empty `author`). Fixed in package.json.

## Medium
- No Reload / DevTools menu items or shortcuts in installed builds.
- Trashing a folder containing the open note no longer leaves a ghost note.
- Name dialog no longer submits on the Enter that commits Japanese/IME text.
- Notes edited outside the app: reloaded on window focus if you have no
  unsaved edits; if you do, the other version is kept as
  "name (conflict <date>).html" instead of being overwritten. Notes deleted
  outside the app are closed.
- Sidebar order keys rebuilt: non-ASCII folders (日本語 / 中国語), spaces vs
  underscores, and a folder named `_root` no longer share one order. Old
  orders are migrated automatically; the old data is left in place.
- Trailing blank lines kept; .txt notes keep CRLF and their final newline.
- Plain .txt notes stay plain: typing "- " or "1. " no longer deletes the
  marker (list auto-format), Ctrl+B etc. do nothing, pasted formatting and
  images are stripped instead of silently vanishing later.
- Drag and drop: dropping on itself is a no-op; dropping below the list goes
  to the top level (not into the last open folder).
- IPC hardening: every channel checks the sender; save content validated;
  25 MB cap; binary files refused instead of being corrupted by auto-save.
- Folders deleted outside the app are no longer recreated by listing; note
  creation can never overwrite (atomic `wx`).
- Uninstall button: shown only in an installed Windows build (hidden when
  running from source); launched through the shell (elevation prompt works),
  errors reported, pending edits saved before quitting. Windows only.
- Keyboard-accessible sidebar (arrows, Home/End, Enter, F2, Delete, menu key),
  right-click menu (new note/folder inside a folder, rename, reveal, trash),
  editor right-click menu with spelling suggestions and link actions.
  Ctrl/Cmd+click opens links (web/mail only).
- Notes and folders can be created inside folders.
- Sidebar refresh keeps scroll position and doesn't flicker.
- Fast clicking between notes can't show one note with another highlighted,
  and keystrokes during a switch are saved to the right note.
- Spell check works fully offline: English dictionaries are bundled
  (vendor/dictionaries) and the Google download is blocked. All web
  permissions denied; all outbound requests blocked.
- Packaging: universal mac targets (arm64 + x64), Linux category, AppUserModelId,
  Electron fuses (no run-as-node, no NODE_OPTIONS/inspect, asar-only; the
  macOS ad-hoc signature is re-applied after the fuses are set, without
  which Apple Silicon refuses to launch the unsigned build).

## Low
- No white/default-theme flash at startup (palette applied before first paint).
- Theme recovered automatically if the saved choice was wiped (as 1.0.5
  updates did).
- Word count debounced; drag-over no longer measures every row.
- Search now covers note contents (with highlighted snippets), runs in one
  call, no depth limit.
- Case-only rename ("note" → "Note") works on Windows/macOS.
- Shortcuts work on non-Latin keyboard layouts; Cmd on mac, Ctrl elsewhere
  (mac Ctrl+N/P/E text navigation no longer hijacked).
- Crash-leftover temp files cleaned up; moves are atomic renames.
- Repeated identical save errors show one toast, not one per keystroke burst.
- Window size/position, last open note and expanded folders remembered.
- `.html` hidden in the sidebar; empty-state messages; renderer-crash dialog.
- Dialog roles, focus trapping and reliable focus; keyboard theme picker.
- Dead code removed (processManager.js, cleanup.js, build-cleanup.js).

## App icon
- Added `build/icon.png` (1024×1024) and its source `build/icon.svg`.
  electron-builder generates the Mac, Windows and Linux icons from it.

## New features
- **Export as Markdown** (Export button, Ctrl/Cmd+Shift+E).
- **Full-text search** across all notes.
- **Clear formatting** button (Ctrl/Cmd+\).

## Judgment calls
- Sidebar orders saved by 1.0.5 under colliding keys are copied to every
  folder that shared them (that is the order both were already showing).
- Uninstall still keeps your notes; it now also leaves the data folder if
  any notes exist.
- Spell check languages other than English need their `.bdic` dropped into
  vendor/dictionaries (see its README). Must be refreshed on Electron upgrades.
- Version bumped to 1.1.0; `author` set to "NeatNote <theneatnoteapp@gmail.com>"
  (shown as the maintainer of the Linux .deb; Windows shows "NeatNote" as Publisher).
- Requires Node 22.12+ to build (Electron 45 / electron-builder 26).

## Tests
- `npm test`: 34 unit tests (file layer, ordering + migration, Markdown,
  URL safety, menu).
- `npm run test:e2e`: 43 end-to-end tests driving the real app against a
  throwaway data folder (needs a display; `xvfb-run -a` on headless Linux).

## Verified
- Linux AppImage and .deb built and the packaged app smoke-tested.
- Windows NSIS installer script compiled on Linux. **Not run on real
  Windows or macOS** — install/upgrade-over-1.0.5/uninstall on Windows is
  the one thing to try by hand before shipping.
