# Inkshelf

Handschriftliche Notizen, Notizbücher und Schulplaner für Windows.
Handwritten notes, notebooks and a school planner for Windows.

**[⬇ Download / Herunterladen: Releases](../../releases/latest)**

## Deutsch

- Schreiben mit Stift, Finger oder Maus: viele Stifte, Radierer, Lasso, Formen, Ebenen, unendliche Leinwand
- Bibliothek mit Ordnern, Suche, Favoriten und Papierkorb
- Schule: Stundenplan als Wochenraster (mit WebUntis, auch ohne Login), Hausaufgaben, Noten, Prüfungen, Lernkarten
- PDF importieren, beschriften und exportieren
- Teilen und gemeinsam bearbeiten (mit deinem eigenen Firebase-Projekt)
- Deine Notizen bleiben auf deinem PC. Anmeldedaten für WebUntis werden verschlüsselt gespeichert.

### Installation

1. `Inkshelf-Setup-*.exe` unter **Releases** herunterladen und starten.
2. **Hinweis:** Der Installer ist noch nicht mit einem Code-Zertifikat signiert. Windows zeigt deshalb beim ersten Start evtl. «Der Computer wurde durch Windows geschützt». Mit **Weitere Informationen → Trotzdem ausführen** geht es weiter.
3. Wer will, vergleicht vorher die Prüfsumme (SHA-256, steht bei jedem Release):

```powershell
Get-FileHash .\Inkshelf-Setup-3.3.0.exe -Algorithm SHA256
```

## English

- Write with pen, finger or mouse: many pens, eraser, lasso, shapes, layers, infinite canvas
- Library with folders, search, favourites and trash
- School: timetable as a week grid (with WebUntis, also without a login), homework, grades, exams, flashcards
- Import, annotate and export PDFs
- Share and edit together (with your own Firebase project)
- Your notes stay on your PC. WebUntis login details are stored encrypted.

### Install

1. Download `Inkshelf-Setup-*.exe` from **Releases** and run it.
2. **Note:** the installer is not yet signed with a code-signing certificate, so Windows may show "Windows protected your PC" on first start. Choose **More info → Run anyway**.
3. To verify the download, compare the SHA-256 checksum given with each release:

```powershell
Get-FileHash .\Inkshelf-Setup-3.3.0.exe -Algorithm SHA256
```

Bugs and ideas: please open an [issue](../../issues).
