<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Guitar Tab Reader for KOReader

**Guitar tabs and chords on your e-reader.**<br>
Put it on the music stand: a large, calm screen, no phone needed.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-guitar-tab-reader?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-guitar-tab-reader/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-MIT-8b949e)

<a href="https://github.com/Akrota/koreader-guitar-tab-reader/releases/latest/download/guitartabreader.koplugin.zip"><img src="docs/download.svg" height="46" alt="Download the ZIP"></a>

[**Install**](#install) · [**Report a problem**](../../issues) · [**Deutsch**](README.de.md)

</div>

---

> **Status: 0.7.0.** All automated tests pass in KOReader on macOS and Linux (at the size of a Kobo Libra Colour). Tested on a Kobo Libra Colour, including the Ultimate Guitar search.

## What it does

- **Laid out for e-ink.** Chord diagrams on top, bold chords above the right syllable, page turns by tap or automatic.
- **Tap a chord, see the fingering.** Transpose and change the font size while you play.
- **Setlists.** The last page already shows the next song.
- **Add tabs from your phone.** Scan a QR code, no computer needed.
- **Many formats.** Text tabs, ChordPro and PDFs from the Ultimate Guitar app.
- **English and German:** the plugin follows KOReader's language.

<div align="center">

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/library.png" width="260" alt="Library list"><br><sub>Library list</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/chordpro-tab.png" width="260" alt="ChordPro tab with chord diagram row"><br><sub>ChordPro tab with chord diagram row</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/chord-diagram.png" width="260" alt="A tapped chord as a large diagram"><br><sub>A tapped chord as a large diagram</sub></td></tr>
</table>

</div>

<details>
<summary><b>All features in detail</b></summary>

- **Library:** every tab in the tab folder (`GuitarTabs`) and its subfolders, recently played first. New files show up automatically.
- **Formats:** text tabs (`.txt`, `.tab`), ChordPro (`.cho`, `.chopro`, `.chordpro`, `.pro`, `.crd`), the Ultimate Guitar markup (`[ch]`, `[tab]`) and **PDFs saved from the Ultimate Guitar app**: the text is read with its positions and laid out again. Other PDFs are shown as plain text.
- **Layout like a printed tab sheet:** a header with title, artist, tuning, capo and key, chord diagrams at the top, the song in a monospaced font with bold chords above the right syllable. Tabs are never wrapped in the middle of a line; wide tabs are split at bar lines.
- **Reading:** tap or swipe to turn pages, page keys work too. Font size per tab, "set as default" and "reset to default", three tab sizes (only shrink / fit the width / like the text).
- **Chords:** tap a chord to see its fingering. Transpose ♭−1 / ♯+1 (chords, key and diagrams change, tab numbers don't).
- **Automatic page turning** (seconds per page).
- **Setlists:** as many as you like. Hold a tab → "Add to setlist". Open them under library ☰ → "Setlists". Played from a setlist, the last page shows the next song, and turning the page opens it.
- **Deleting tabs:** hold a tab → "Delete", or "Select several…" to check tabs and delete them together. Always asks first.
- **From your phone, without a computer:** library ☰ → "Add tab (phone)" shows a QR code. The page lets you send files, pasted text or a link (same Wi-Fi). For PDFs from the Ultimate Guitar app, save them to Files first and then upload them. The page is protected by a secret key in its address and only runs while the library is open.
- **Ultimate Guitar module (experimental, off by default):** load tabs from links and search Ultimate Guitar on the e-reader (guitar chords and tabs only, no Pro or official tabs). See the note below.
- **Gestures / ZenOS:** actions "open library", "setlists" and "search Ultimate Guitar".
- **"How does it work?"**: a short guide as the last entry under Tools → Guitar Tab Reader.
- English and German.

</details>

<details>
<summary><b>More screenshots</b></summary>

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/ascii-tab.png" width="260" alt="ASCII tab with chords above the lyrics"><br><sub>ASCII tab with chords above the lyrics</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/viewer-menu.png" width="260" alt="Viewer menu: font size, transpose, tab size, chord diagrams, auto page turn"><br><sub>Viewer menu: font size, transpose, tab size, chord diagrams, auto page turn</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/setlist.png" width="260" alt="A setlist"><br><sub>A setlist</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/library-menu.png" width="260" alt="Library menu: setlists, add tab from phone, select and delete"><br><sub>Library menu: setlists, add tab from phone, select and delete</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/how-it-works.png" width="260" alt="Help text"><br><sub>Help text</sub></td></tr>
</table>

</details>

## Install

1. [**Download the ZIP**](https://github.com/Akrota/koreader-guitar-tab-reader/releases/latest/download/guitartabreader.koplugin.zip) and unzip it into KOReader's `plugins` folder (Kobo: `.adds/koreader/plugins`). Older versions are under [Releases](../../releases).
2. Restart KOReader.
3. Put tabs into the folder `GuitarTabs` in the main folder of the device (it is created if missing; you can choose another one in the settings).
4. Open it via **Tools → Guitar Tab Reader → Open library**, or with a gesture.

<details>
<summary><b>About the Ultimate Guitar module</b></summary>

The module is off until you switch it on (Tools → Guitar Tab Reader → Ultimate Guitar (experimental)). It reads public pages one at a time, with a pause, under KOReader's own name: no login, no Pro or official tabs, nothing that gets around a block. If Ultimate Guitar blocks a request, the module stops and says so.

It is still a grey area: automated access does not fully match Ultimate Guitar's terms of use. Use it at your own risk; Ultimate Guitar may block access at any time. This project is not affiliated with Ultimate Guitar.

</details>

<details>
<summary><b>Not yet included</b></summary>

- Strumming patterns
- Bass and ukulele
- Guitar Pro files

</details>

<details>
<summary><b>Tests</b></summary>

`tests/` holds unit tests (`luajit tests/unit_*.lua`) and KOReader test scripts (`tests/2-gtr-*.lua`, run as KOReader patches). `tests/run-tests.sh` runs everything with the KOReader build for macOS. The sample tabs and Ultimate Guitar pages in `tests/` are made up. The PDF tests need a PDF saved from the Ultimate Guitar app in `test tabs/`, which is not included.

</details>

## More KOReader plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-display"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-display/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-display"><b>Comic Display</b></a><br>Refresh against ghosting, dark borders and a clock for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tone curve for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-by-panel view (fork of JorgeTheFox's plugin)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-dual-page/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><b>Comic Dual Page</b></a><br>Double pages with detection (fork of KORComic)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Convert comics, PDF and EPUB to CBZ on the device</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-folder-to-series"><img src="https://raw.githubusercontent.com/Akrota/koreader-folder-to-series/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-folder-to-series"><b>Folder to series</b></a><br>Comic folders to series with volume numbers</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive as a cloud library</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-story-recall"><img src="https://raw.githubusercontent.com/Akrota/koreader-story-recall/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-story-recall"><b>Story Recall</b></a><br>Spoiler-free AI recap for books</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><img src="https://raw.githubusercontent.com/Akrota/koreader-wifi-while-charging/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><b>Wi-Fi while charging</b></a><br>Keep Wi-Fi on while charging</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><img src="https://raw.githubusercontent.com/Akrota/koreader-zen-page-browser-gesture/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><b>Zen page browser gesture</b></a><br>Gesture for the ZenOS page browser</td></tr>
</table>

## Who made this

The code was written entirely by **Claude**, an AI by Anthropic (in Claude Code). The owner of this repository came up with the idea, tested the plugin on a Kobo and gave feedback, but did not write the code.

There is no warranty and no guaranteed support. Bug reports are welcome as [issues](../../issues). Please attach `crash.log` from the KOReader folder.

## License

MIT, see [LICENSE](LICENSE).

---

<details>
<summary><b>Deutsche Beschreibung</b></summary>

Gitarren-Tabs und Chords auf dem E-Reader, aufbereitet für E-Ink. Den E-Reader auf den Notenständer stellen: großer, ruhiger Bildschirm, kein Handy nötig.

> **Stand: 0.7.0.** Alle automatischen Tests laufen in KOReader unter macOS und Linux (in der Größe eines Kobo Libra Colour). Auf einem Kobo Libra Colour getestet, auch die Ultimate-Guitar-Suche.

### Was es kann

- **Bibliothek:** alle Tabs im Tab-Ordner (`GuitarTabs`) und seinen Unterordnern, zuletzt gespielte zuerst. Neue Dateien erscheinen automatisch.
- **Formate:** Text-Tabs (`.txt`, `.tab`), ChordPro (`.cho`, `.chopro`, `.chordpro`, `.pro`, `.crd`), das Ultimate-Guitar-Format (`[ch]`, `[tab]`) und **PDFs aus der Ultimate-Guitar-App**: Der Text wird mit seinen Positionen gelesen und neu gesetzt. Andere PDFs erscheinen als einfacher Text.
- **Darstellung wie ein gedrucktes Tab-Blatt:** Kopf mit Titel, Interpret, Stimmung, Capo und Tonart, oben die Chord-Diagramme, darunter der Song in Festbreitenschrift mit fetten Chords über der richtigen Silbe. Tabs werden nie mitten in der Zeile umgebrochen, zu breite Tabs werden an Taktstrichen geteilt.
- **Lesen:** Blättern per Tippen, Wischen oder Blättertasten. Schriftgröße pro Tab, „Als Standard setzen“ und „Auf Standard zurücksetzen“, drei Tab-Größen (nur verkleinern / an Breite anpassen / wie Text).
- **Chords:** Einen Chord antippen zeigt sein Griffbild. Transponieren ♭−1 / ♯+1 (Chords, Tonart und Diagramme ändern sich, Tab-Zahlen nicht).
- **Automatisch blättern** (Sekunden pro Seite).
- **Setlisten:** beliebig viele. Tab gedrückt halten → „Zu einer Setlist hinzufügen“. Zu finden unter Bibliothek ☰ → „Setlisten“. Spielt man aus einer Setlist, steht auf der letzten Seite der nächste Song, und Weiterblättern öffnet ihn.
- **Tabs löschen:** Tab gedrückt halten → „Löschen“, oder „Mehrere auswählen …“, Tabs abhaken und zusammen löschen. Vorher kommt immer eine Rückfrage.

Die ausführliche deutsche Anleitung steht in der [README.de.md](README.de.md).

</details>
